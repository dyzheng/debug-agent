# Debug Agent Skill族 详细设计

通用科学计算 debug agent 框架，作为 Claude Code Skill 族运行。DFT（ABACUS）作为第一个领域适配器。

---

## 设计决策总结

| 决策项 | 结论 |
|--------|------|
| 通用性 | 通用骨架 + DFT 适配器 |
| DAG 创建 | 领域模板 + 用户定制 |
| 探针方式 | 源码插桩为主 + 调试器回退 |
| 构建/运行 | Skill 驱动 + 手动覆盖 |
| 会话持久化 | 跨对话持久（.debug-session/） |
| 状态快照 | 文本格式（CSV/JSON），部分 dump（10-50 行） |
| Skill 间协调 | 顺序调度（MVP），后续升级为并行 |

---

## 1. 会话状态与数据格式

`.debug-session/` 目录是唯一的状态源。

### session.json — 会话状态

```json
{
  "version": 1,
  "status": "active",
  "created": "2026-02-13T...",
  "domain": "dft",
  "symptom": "nspin=2 SCF iter 2 crashes, occupation matrix explodes to ~10^50",
  "target": {
    "project_root": "/root/abacus-dftu-pw-port",
    "build_cmd": "cmake --build build -j8",
    "run_cmd": "mpirun -np 1 ./build/abacus",
    "work_dir": "/root/abacus-dftu-pw-port/tests/Fe2_nspin2"
  },
  "current_step": 3,
  "suspect_nodes": ["add_onsite_proj", "cal_ps_dftu"],
  "resolved_cause": null
}
```

字段说明：
- `status`: active | paused | resolved
- `domain`: 指向 `domains/<domain>.yaml`
- `current_step`: 当前二分轮次
- `suspect_nodes`: 当前嫌疑 DAG 节点列表
- `resolved_cause`: 定位到 root cause 后填写

### dag.json — 变量依赖图

```json
{
  "nodes": {
    "E_total": { "level": "L1", "description": "Total energy" },
    "psi_norm": { "level": "L2", "description": "|psi| per band per k-point" },
    "becp": { "level": "L2", "description": "beta-psi projections" },
    "ps_norm": { "level": "L2", "description": "projection coefficients after VU" },
    "tab_atomic": { "level": "L3", "description": "atomic orbital table" }
  },
  "edges": [
    { "from": "becp", "to": "ps_norm", "via": "cal_ps_dftu" },
    { "from": "ps_norm", "to": "psi_norm", "via": "add_onsite_proj" },
    { "from": "tab_atomic", "to": "psi_norm", "via": "add_onsite_proj" },
    { "from": "psi_norm", "to": "E_total", "via": "scf_convergence" }
  ]
}
```

### hypotheses.json — 假设日志

```json
{
  "hypotheses": [
    {
      "id": 1,
      "description": "becp memory layout incorrect for nspin=2",
      "status": "rejected",
      "evidence": "becp values normal (0.3-3.1) at iter 1 for all k-points",
      "tested_in_run": "run-001"
    }
  ]
}
```

`status`: pending | confirmed | rejected

### hvtt/run-NNN.json — 探针运行数据

```json
{
  "run_id": "run-001",
  "timestamp": "2026-02-13T...",
  "probes": [
    {
      "location": "op_pw_proj.cpp:add_onsite_proj:after_gemm",
      "scf_iter": 2,
      "ik": 0,
      "variables": {
        "psi_norm": { "value": 4.71e8, "type": "scalar" },
        "becp_sample": {
          "value": [[0.3, 0.1], [-0.2, 0.5]],
          "type": "matrix_sample",
          "rows": 2,
          "total_rows": 141
        },
        "ps_norm": { "value": 1.2e3, "type": "scalar" }
      }
    }
  ]
}
```

- 矩阵样本为部分 dump（10-50 行），`total_rows` 记录完整大小
- 标量使用范数/迹/哈希，不存储完整矩阵
- 每个 run 文件只追加，orchestrator 读取所有 run 构建时间线

---

## 2. Skill 职责与接口

### debug-orchestrator（用户入口，/debug）

职责：
- 解析用户症状描述，创建/恢复会话
- 加载领域配置和 DAG 模板
- 执行 DAG 二分策略，选择最优探测点
- 通过 Task 工具顺序调度子 skill
- 更新 session.json 和 hypotheses.json
- 向用户展示发现，在侵入性操作前征求确认

接口：
```
输入：用户消息（症状或继续指令）
输出：状态更新 + 调度子 skill
读取：session.json, dag.json, hypotheses.json, hvtt/*.json, domains/*.yaml
写入：session.json, hypotheses.json
```

每轮决策循环：
1. 读取所有 HVTT 数据 → 识别异常变量
2. 沿 DAG 边反向追踪异常
3. 选择最大化二分嫌疑区域的"中点"节点
4. 调度 debug-probe
5. probe 返回后 → 调度 debug-audit
6. 更新假设 → 若缩小到单节点 → 调度 debug-isolate
7. 未解决则循环

### debug-probe（由 orchestrator 调度）

职责：
- 接收探针指令：哪些变量、哪些代码位置、什么条件
- 生成插桩代码（C++ dump_tracker 片段或 GDB 脚本）
- 通过 Edit 工具插入探针
- 执行构建 + 运行（或提示用户手动模式）
- 解析输出 → 写入 hvtt/run-NNN.json
- 清理：收集后从源码中移除探针

输入格式：
```json
{
  "probes": [
    {
      "file": "op_pw_proj.cpp",
      "function": "add_onsite_proj",
      "after_line": "gemm_op()(...);" ,
      "variables": ["psi_norm", "ps_sample:10", "tab_atomic_norm"],
      "condition": "scf_iter == 2 && ik == 0"
    }
  ],
  "method": "source"
}
```

输出：hvtt/run-NNN.json

探针代码通过领域配置中的模板生成，使用 `PROBE:` 前缀标记从 stderr 解析输出。

插桩清单记录在 `hvtt/run-NNN-probes.json`，清理时依据此清单。

### debug-audit（由 orchestrator 调度）

职责：
- 读取最新 run 的 HVTT 数据
- 加载领域配置中的不变量规则
- 逐条校验
- 报告违规及严重程度和受影响的 DAG 节点

输出格式：
```json
{
  "violations": [
    {
      "rule": "psi_normalization",
      "severity": "critical",
      "detail": "|psi[ik=0,band=0]| = 4.71e8, expected ~1.0",
      "affected_nodes": ["psi_norm"]
    }
  ],
  "passed": ["Tr_rho_conservation", "S_positive_definite"]
}
```

不变量的 "check" 表达式由 LLM 读取 HVTT 值后推理判断，不是代码解释器执行。

### debug-isolate（由 orchestrator 调度，后期阶段）

职责：
- 给定嫌疑函数和参考运行，生成隔离测试
- 创建独立 C++ 测试文件，加载快照数据并调用嫌疑函数
- 快照格式：文本 CSV/JSON，部分 dump（10-50 行关键数组）
- 对比输出与参考值

输入格式：
```json
{
  "suspect_function": "add_onsite_proj",
  "suspect_file": "op_pw_proj.cpp",
  "input_variables": ["tab_atomic", "ps", "becp"],
  "reference_run": "run-001",
  "comparison": "output psi_norm should match reference within 1e-6"
}
```

输出：测试结果（pass/fail + diff 详情）

---

## 3. 领域配置格式（DFT 适配器）

领域知识仅存在于 `domains/<domain>.yaml`，skill 中不硬编码。

### domains/dft.yaml

```yaml
domain: dft
description: "Density Functional Theory (ABACUS)"
language: cpp

# 变量层级（HVTT 级别）
variables:
  L1:
    - name: E_total
      description: "Total energy (Ry)"
      extract: "etot"
    - name: F_max
      description: "Maximum force on any atom"
      extract: "max_force"
    - name: scf_converged
      description: "SCF convergence flag"
      extract: "converged"
  L2:
    - name: psi_norm
      description: "|psi| per band per k-point"
      extract: "norm(psi, axis=pw)"
      per: [ik, iband]
    - name: becp
      description: "beta-psi projection coefficients"
      extract: "norm(becp)"
      per: [ik]
    - name: ps_norm
      description: "projection * VU coefficients"
      extract: "norm(ps)"
      per: [ik]
    - name: H_trace
      description: "Tr(H)"
      extract: "trace(H)"
    - name: rho_trace
      description: "Tr(rho), should equal N_electrons"
      extract: "trace(rho)"
  L3:
    - name: tab_atomic_sample
      description: "Atomic orbital projection table (partial)"
      extract: "sample(tab_atomic_, rows=20)"
      per: [ik]
    - name: S_eigenvalues
      description: "Overlap matrix eigenvalue extremes"
      extract: "eigenvalue_range(S)"
    - name: Vxc_sample
      description: "Exchange-correlation potential grid sample"
      extract: "sample(Vxc, points=20)"

# DAG 模板（标准 SCF 循环）
dag_template:
  nodes:
    - { id: rho_init, level: L2, stage: init }
    - { id: V_eff, level: L2, stage: scf_iter, depends: [rho] }
    - { id: H_build, level: L2, stage: scf_iter, depends: [V_eff, S] }
    - { id: diag, level: L2, stage: scf_iter, depends: [H_build] }
    - { id: psi, level: L2, stage: scf_iter, depends: [diag] }
    - { id: becp, level: L2, stage: scf_iter, depends: [psi, tab_atomic] }
    - { id: ps, level: L2, stage: scf_iter, depends: [becp, V_U] }
    - { id: hpsi, level: L2, stage: scf_iter, depends: [psi, ps, tab_atomic] }
    - { id: rho, level: L2, stage: scf_iter, depends: [psi] }
    - { id: E_total, level: L1, stage: scf_iter, depends: [rho, V_eff, H_build] }
  extensions:
    dftu:
      - { id: V_U, level: L2, stage: scf_iter, depends: [rho] }
      - { id: tab_atomic, level: L3, stage: init }

# 不变量规则
invariants:
  psi_normalization:
    check: "abs(psi_norm - 1.0) < 1e-3"
    severity: critical
    description: "Wavefunction must be normalized to 1"
  Tr_rho_equals_Ne:
    check: "abs(rho_trace - N_electrons) < 1e-6"
    severity: critical
    description: "Tr(rho) must equal total electron count"
  S_positive_definite:
    check: "S_min_eigenvalue > 0"
    severity: warning
    description: "Overlap matrix must be positive definite"
  stress_symmetry:
    check: "abs(stress[i][j] - stress[j][i]) < 1e-10"
    severity: warning
    description: "Stress tensor must be symmetric"
  energy_finite:
    check: "abs(E_total) < 1e10"
    severity: critical
    description: "Total energy must be finite and reasonable"

# 探针模板（C++ 代码片段）
probe_templates:
  scalar_norm:
    language: cpp
    code: |
      std::cerr << "PROBE:{name}:" << {expr} << std::endl;
  matrix_sample:
    language: cpp
    code: |
      std::cerr << "PROBE:{name}:BEGIN:{rows}" << std::endl;
      for(int _i=0; _i<std::min((int){rows},(int){total}); _i++)
        std::cerr << {expr}[_i].real() << "," << {expr}[_i].imag() << std::endl;
      std::cerr << "PROBE:{name}:END" << std::endl;
  conditional_wrapper:
    language: cpp
    code: |
      if({condition}) {{ {inner} }}

# 构建配置
build:
  cmd: "cmake --build {build_dir} -j{nproc}"
  build_dir: "build"

# 运行配置
run:
  cmd: "mpirun -np {nproc} {build_dir}/abacus"
  output_marker: "PROBE:"
  stderr_capture: true
```

说明：
- `extract` 字段是给 LLM 的人类可读描述，不是可执行代码
- `dag_template` 提供标准 SCF 依赖图，orchestrator 根据启用的功能定制（如添加 DFT+U 扩展节点）
- `probe_templates` 是实际 C++ 片段，使用 `{placeholder}` 替换
- 新领域（如 `domains/md.yaml`）定义自己的变量层级、DAG 模板和不变量，skill 不变

---

## 4. Orchestrator 控制流与二分算法

### 会话生命周期

```
/debug "nspin=2 SCF crashes at iter 2"
  │
  ├─ Phase 1: INIT
  │   ├─ 创建 .debug-session/（如不存在）
  │   ├─ 加载领域配置 (domains/dft.yaml)
  │   ├─ 从模板实例化 DAG + 扩展（用户确认/编辑）
  │   ├─ 记录症状到 session.json
  │   └─ 询问构建/运行配置（如 session.json 中没有）
  │
  ├─ Phase 2: BROAD SWEEP（L1/L2 探测）
  │   ├─ 在所有 L1 + 关键 L2 节点插入探针
  │   ├─ 运行一次 → 收集 HVTT
  │   ├─ 审计 → 找出异常变量
  │   └─ 结果："psi_norm 在 iter 2 ik=0 爆炸，becp/ps 可疑"
  │
  ├─ Phase 3: BISECTION（迭代缩小）
  │   ├─ 识别 DAG 中的异常节点
  │   ├─ 反向追踪找"前沿"：输入正常但输出异常的节点
  │   ├─ 前沿有多个节点 → 探测中点
  │   ├─ 前沿为单个节点 → 进入 Phase 4
  │   └─ 循环：探测 → 审计 → 更新假设 → 缩小
  │
  ├─ Phase 4: ISOLATION（单一嫌疑）
  │   ├─ 调度 debug-isolate
  │   ├─ 生成快照测试：注入已知正确输入，检查输出
  │   ├─ 测试失败 → root cause 确认
  │   └─ 测试通过 → 重新检查（可能问题在输入准备阶段）
  │
  └─ Phase 5: RESOLUTION
      ├─ 向用户展示 root cause + 证据
      ├─ 更新 session.json 的 resolved_cause
      └─ 可选：建议修复方向
```

### 二分策略（Phase 3 详细）

DAG 二分不是线性二分查找，而是在图中寻找"错误前沿"：

1. 根据 HVTT 数据标记每个 DAG 节点为 `ok`、`bad` 或 `unknown`
2. `bad`：HVTT 值违反不变量或异常
3. `ok`：HVTT 值在预期范围内
4. **错误前沿** = 所有输入边来自 `ok` 节点，但自身为 `bad` 的节点
5. 前沿明确 → 即为嫌疑目标，进入隔离
6. `unknown` 节点过多 → 选择探测后能最大化缩小嫌疑集的节点（启发式：优先选下游 `bad` 依赖最多的节点）

### nspin=2 案例推演

```
Round 1（广域扫描）：
  E_total: bad（发散）
  psi_norm: bad（ik=0 时 4.71e8）
  becp: ok（0.3-3.1，合理）
  ps_norm: unknown（未探测）
  tab_atomic: unknown（未探测）

Round 2（二分）：
  Orchestrator 看到：becp→ps→hpsi→psi 链
  becp ok，psi bad → 探测 ps 和 tab_atomic
  结果：ps_norm = 1.2e3（可疑），tab_atomic 正常

Round 3（缩小）：
  前沿：cal_ps_dftu（输入 ok，输出 bad）或 add_onsite_proj（tab_atomic ok，ps 可疑，输出 bad）
  深入探测：add_onsite_proj 内部 L3 探针
  结果：GEMM 输出仅在 npw < npwx 时错误

  → 嫌疑：add_onsite_proj GEMM lda/stride 不匹配
  → 进入隔离
```

### 用户交互点

- Phase 1 后："这是我将使用的 DAG，看起来对吗？"
- 每轮二分后："第 N 轮结果：[摘要]。我接下来要探测 [X]，可以吗？"
- 隔离后："Root cause 似乎是 [X]，以下是证据。"

Orchestrator 在插入探针或运行构建前始终征求确认。用户可以说"跳过"或"探测其他位置"。

---

## 5. 错误处理与边界情况

### 构建失败

探针插入后构建失败时，probe skill 通过 `git checkout` 恢复所有源码修改，向 orchestrator 报告错误。Orchestrator 记录失败尝试到 hypotheses.json，尝试不同探测位置或回退到 GDB 方式。

### 运行失败（崩溃/超时）

- 程序在产生探针输出前崩溃 → 部分 HVTT 仍有用（知道哪些探针未触发）
- Orchestrator 将"探针未触发"视为证据：崩溃发生在该代码路径之前
- 超时可在 session.json 中配置（`"run_timeout": 300`），默认 5 分钟

### 探针输出解析失败

`PROBE:` 标记格式错误或缺失 → probe skill 报告哪些探针失败。Orchestrator 用更简单的探针重试（如仅标量范数而非矩阵样本）。

### 会话损坏

`.debug-session/` 文件被手动编辑或损坏时，orchestrator 加载时验证 JSON。无效文件 → 警告用户，提供重置为默认值的选项。

### DAG 与实际不符

探测值与 DAG 结构不一致（如 `ok` 节点的输出馈入另一个 `ok` 节点却产生 `bad` 输出）→ orchestrator 标记"DAG 可能不完整"并请用户审查边。

### 多文件探针冲突

Probe skill 在清单（`hvtt/run-NNN-probes.json`）中跟踪所有插入，记录文件、行号和插入的代码。清理始终依据此清单。

### 手动覆盖逃生口

- 用户可随时说"跳到隔离"
- 用户可手动编辑 hypotheses.json 标记假设为 confirmed/rejected
- 用户可在 skill 运行前编辑探针规格添加自定义探针

---

## 6. 文件结构总览

```
debug-agent/
├── CLAUDE.md                          # 项目说明
├── design.md                          # 设计原理
├── docs/plans/                        # 设计文档
├── .claude/skills/
│   ├── debug-orchestrator.md          # 主调度 skill
│   ├── debug-probe.md                 # 探针植入 + 运行 skill
│   ├── debug-audit.md                 # 不变量审计 skill
│   └── debug-isolate.md               # 状态注入隔离 skill
├── domains/
│   └── dft.yaml                       # DFT 领域配置
└── .debug-session/                    # 运行时状态（gitignore）
    ├── session.json
    ├── dag.json
    ├── hypotheses.json
    └── hvtt/
        ├── run-001.json
        ├── run-001-probes.json
        └── ...
```

每个 skill 文件不超过 200 行。Skill 间仅通过 `.debug-session/` 目录下的 JSON 文件通信。
