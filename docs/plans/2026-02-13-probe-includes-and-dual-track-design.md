# 改进设计：探针依赖 + 双轨数据策略

日期：2026-02-13

## 背景

E2E 验证前发现两个设计缺陷：
1. 探针模板缺少 `includes` 字段，插入后可能编译失败
2. 隔离测试需要真实内存数据重放，但 probe 只输出 JSON 特征 → isolate 无法生成可运行的测试

## 改进 1：探针模板 includes

### 变更

`domains/dft.yaml` 的 `probe_templates` 每个模板新增 `includes` 字段：

```yaml
probe_templates:
  scalar_norm:
    language: cpp
    includes: ["<iostream>", "<cmath>"]
    code: |
      std::cerr << "PROBE:{name}:" << {expr} << std::endl;
  matrix_sample:
    language: cpp
    includes: ["<iostream>", "<algorithm>"]
    code: |
      std::cerr << "PROBE:{name}:BEGIN:{rows}" << std::endl;
      for(int _i=0; _i<std::min((int){rows},(int){total}); _i++)
        std::cerr << {expr}[_i].real() << "," << {expr}[_i].imag() << std::endl;
      std::cerr << "PROBE:{name}:END" << std::endl;
  conditional_wrapper:
    language: cpp
    includes: []
    code: |
      if({condition}) {{ {inner} }}
```

`debug-probe.md` Phase 1 (Instrument) 步骤 3 扩展：

> 3. For each probe in the spec:
>    a. Read the target source file
>    b. Find the `after_line` anchor in the specified `function`
>    c. Generate probe code using domain templates
>    d. **Collect all `includes` from used templates. Deduplicate. Check which are already present in the file. Insert missing includes at the top of the file (after existing includes block).**
>    e. Insert the generated code after the anchor line using Edit tool
>    f. Record insertion in manifest: `{file, line, code_inserted, original_content, added_includes}`

Cleanup phase 也需要移除 `added_includes`。

## 改进 2：双轨数据策略

### 核心原则

**诊断轨（Probe）**：轻量 JSON 特征，用于 DAG 二分定位嫌疑函数。
**重放轨（Isolate）**：二进制内存 dump，用于生成可运行的隔离测试。

两条轨道由不同的 skill 负责，互不干扰。

### Probe 策略（不变）

`output_policy` 改名为 `probe_policy`：

```yaml
probe_policy:
  max_sample_rows: 50
  max_sample_elements: 500
  prefer_features: true
  allowed_features: [norm, trace, min_max, hash, shape]
  rule: >
    Probes must never output large data. Always compute scalar features.
    Raw element samples limited to max_sample_rows.
    This policy applies to debug-probe only. debug-isolate uses
    snapshot_templates for binary capture, which bypasses these limits.
```

### Isolate 策略（新增）

`debug-isolate` 扩展为 4 个阶段（原来 3 个）：

```
Phase 1: Plan        — 读取 HVTT 特征数据，确定嫌疑函数的输入变量列表和插桩位置
Phase 2: Capture     — 在嫌疑函数入口插入 fwrite 代码，编译运行，收集二进制快照
Phase 3: Generate    — 生成独立 main.cpp，用 fread 加载二进制数据，调用嫌疑函数
Phase 4: Verify      — 编译运行测试，对比输出与 HVTT 中的特征（norm/hash），报告 pass/fail
```

关键设计决策：
- Isolate 自己插桩（Phase 2），不依赖 probe
- 插桩代码用 `fwrite` 直接 dump 内存，不走 stderr/JSON
- 二进制文件存到 `.debug-session/snapshots/{function}/`
- 生成的测试代码用 `fread` 加载，调用前用 HVTT 中的 hash/norm 做 sanity check

### 新增 snapshot_templates

在 `domains/dft.yaml` 中新增：

```yaml
snapshot_templates:
  binary_dump:
    language: cpp
    includes: ["<cstdio>", "<cstdlib>"]
    code: |
      {
        FILE* _f = fopen("{output_path}", "wb");
        fwrite({ptr}, sizeof({element_type}), {count}, _f);
        fclose(_f);
        std::cerr << "SNAPSHOT:{name}:DUMPED:{count}" << std::endl;
      }
  binary_load:
    language: cpp
    includes: ["<cstdio>", "<cstdlib>", "<cassert>"]
    code: |
      {element_type}* {name} = ({element_type}*)malloc({count} * sizeof({element_type}));
      {
        FILE* _f = fopen("{input_path}", "rb");
        assert(_f != nullptr);
        size_t _n = fread({name}, sizeof({element_type}), {count}, _f);
        assert(_n == {count});
        fclose(_f);
      }
```

### Snapshot 元数据格式

二进制文件旁边放一个 JSON 元数据文件：

```json
{
  "variable": "psi",
  "shape": [141, 10],
  "dtype": "complex<double>",
  "element_size": 16,
  "count": 1410,
  "data_file": "psi_input.bin",
  "features": {
    "norm": 12.345,
    "hash": "abc123"
  },
  "context": { "ik": 0, "scf_iter": 2, "npw": 141, "npwx": 148 }
}
```

### 生成的隔离测试示例

```cpp
#include <cstdio>
#include <cstdlib>
#include <cassert>
#include <cmath>
#include "op_pw_proj.h"

int main() {
    // Phase 3: Load binary snapshots
    std::complex<double>* psi = (std::complex<double>*)malloc(1410 * sizeof(std::complex<double>));
    {
        FILE* f = fopen("psi_input.bin", "rb");
        assert(f != nullptr);
        assert(fread(psi, sizeof(std::complex<double>), 1410, f) == 1410);
        fclose(f);
    }

    // Sanity check: verify loaded data matches HVTT features
    double norm = 0.0;
    for(int i = 0; i < 1410; i++) norm += std::norm(psi[i]);
    norm = std::sqrt(norm);
    assert(std::abs(norm - 12.345) < 1e-3);  // from HVTT run-002

    // Replay the suspect function
    add_onsite_proj(psi, tab_atomic);

    // Check output features
    // ...

    free(psi);
    return 0;
}
```

## 受影响的文件

| 文件 | 变更 |
|------|------|
| `domains/dft.yaml` | probe_templates 加 includes；output_policy → probe_policy；新增 snapshot_templates |
| `.claude/skills/debug-probe.md` | Phase 1 加 includes 处理逻辑；加 "Data Output Rules" 章节 |
| `.claude/skills/debug-isolate.md` | 重写为 4 阶段（Plan/Capture/Generate/Verify） |
| `.claude/skills/debug-orchestrator.md` | 无变更（已通过 isolate spec 传递参数） |
| `.claude/skills/debug-audit.md` | 无变更 |
