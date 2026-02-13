# CLAUDE.md — Debug Agent System

通用科学计算 debug agent 框架，作为 Claude Code Skill 族运行。DFT（ABACUS）作为第一个可插拔的领域适配器。

---

## 项目状态

**阶段：MVP 已实现，待 E2E 验证**

### 已确定的决策

| 决策项 | 结论 |
|--------|------|
| 使用场景 | 通用框架 + DFT 领域插件 |
| 集成方式 | Claude Code Skill |
| Agent 编排 | 主 Skill 自动调度，内部 spawn Task 子 agent |
| 状态持久化 | 文件系统（`.debug-session/` 目录，JSON/YAML） |
| MVP 范围 | 核心框架优先（DAG 二分、HVTT、状态注入），DFT 审计作为后续迭代 |
| 选定方案 | 方案 B：Skill 族 + 文件系统状态机 |
| 数据策略 | 双轨制：Probe 输出轻量 JSON 特征，Isolate 使用二进制 dump/replay |

### 已完成

- [x] 设计细节审批（每个 skill 的职责边界、数据格式、调用协议）
- [x] 写 design doc 到 `docs/plans/`
- [x] 创建 implementation plan
- [x] 实现 4 个 skill 文件
- [x] 创建 DFT 领域配置
- [x] 探针模板增加 includes 字段（防止插桩后编译失败）
- [x] 新增 `probe_policy`（限制探针数据输出大小）
- [x] 新增 `snapshot_templates`（二进制 dump/load 模板）
- [x] debug-probe 增加 includes 自动处理和数据输出规则
- [x] debug-isolate 重写为 4 阶段二进制捕获/重放工作流

### 待完成

- [ ] 用 ABACUS nspin=2 案例端到端验证（见下方"E2E 验证"章节）
- [ ] 根据验证结果迭代改进

---

## 架构概览

### Skill 族组成

```
debug-orchestrator (主调度)
├── debug-probe     (探针植入 + 运行 + HVTT 收集)
├── debug-audit     (不变量审计)
└── debug-isolate   (二进制捕获/重放隔离测试)
```

- `debug-orchestrator`：读取 DAG 定义和 HVTT 数据，执行空间二分策略，调度子 skill
- `debug-probe`：在目标代码中插入探针埋点（自动处理 includes），运行程序，收集轻量 HVTT 快照（遵循 `probe_policy` 限制）
- `debug-audit`：基于领域配置文件中的不变量规则，校验 HVTT 数据
- `debug-isolate`：4 阶段二进制捕获/重放测试（Plan → Capture → Generate → Verify），从运行中 dump 函数输入的真实内存，生成独立重放测试

### 领域插件机制

领域知识通过配置文件注入，不硬编码在 skill 中：

```
.debug-session/
├── session.json          # 当前 debug session 状态
├── dag.json              # 变量依赖 DAG
├── hvtt/                 # HVTT 快照目录
│   ├── run-001.json
│   ├── run-001-probes.json  # 探针插入清单（用于 revert）
│   └── run-002.json
├── hypotheses.json       # 假设日志（已验证/已排除）
└── snapshots/            # 二进制状态快照（debug-isolate 使用）
    └── add_onsite_proj/
        ├── psi_input.bin
        ├── psi_input.json     # 元数据（dtype, count, features）
        ├── capture-manifest.json
        └── test_isolate.cpp

domains/
└── dft.yaml              # DFT 领域配置（156 行）
    # - 变量层级定义（L1/L2/L3）
    # - 不变量规则（Tr(ρ)=N_e, S>0, ...）
    # - DAG 模板（SCF 循环的标准依赖图 + DFT+U 扩展）
    # - probe_policy（探针数据输出限制）
    # - probe_templates（C++ 探针代码片段，含 includes）
    # - snapshot_templates（二进制 dump/load 模板，供 isolate 使用）
```

### 核心工作流

```
用户触发 /debug
    │
    ▼
debug-orchestrator
    ├─ 1. 读取/创建 session
    ├─ 2. 分析症状，构建初始 DAG
    ├─ 3. DAG 二分：选择最优探测点
    ├─ 4. spawn debug-probe → 植入探针、运行、收集 HVTT
    ├─ 5. spawn debug-audit → 校验不变量
    ├─ 6. 更新假设日志，缩小嫌疑范围
    ├─ 7. 若需隔离 → spawn debug-isolate → 状态注入测试
    └─ 8. 循环 3-7 直到定位 root cause
```

---

## 方案对比记录

### 方案 A：单体 Skill + 内嵌 DAG 引擎

单个 skill 文件包含完整工作流，DAG 和 HVTT 以 JSON 存储。

- 优点：部署简单
- 缺点：skill 文件过长（500+ 行），DAG 解析全靠 prompt 不可靠，领域耦合

### 方案 B：Skill 族 + 文件系统状态机 ✅ 已选定

拆分为 4 个协作 skill，文件系统持久化，领域插件解耦。

- 优点：关注点分离，每个 skill < 200 行，领域可插拔，跨对话连续
- 缺点：skill 间需约定数据格式，初始开发量稍大

选定理由：
1. skill 族天然对应 design.md 的 4 个 Agent 角色
2. 文件系统状态机支持长周期 debug session
3. 领域解耦，未来可扩展 VASP/QE 等
4. 单个 skill < 200 行，LLM 执行可靠性高

### 方案 C：单主 Skill + 外部 Python 工具链

主 skill 调度，Python 脚本处理 DAG/数值计算。

- 优点：复杂算法用 Python 更可靠
- 缺点：引入依赖，部署复杂，过度工程化

---

## 设计原理（来自 design.md）

### 1. 物理量分级追踪表 (HVTT)

将连续计算切分为离散状态节点，分三级：

- L1 宏观层：总能量、最大受力、总磁矩、收敛步数
- L2 模块层：H 的迹、ρ、特征值分布、电荷密度积分
- L3 微观层：S_ij 元素、动能积分极值、V_xc 网格值

实现：在 C++ 关键节点埋点，输出矩阵范数/迹/哈希（非完整矩阵）为 JSON。

### 2. DAG 空间二分查找

主 Agent 读取物理量依赖 DAG 和 HVTT，以最少测试次数缩小 bug 空间：

1. 首轮 E2E 探测 → 提取 L1/L2 追踪表
2. 物理依赖回溯 → 沿 DAG 反向追踪异常传播路径
3. 最优测试组合 → 规划下一轮精准探测

### 3. 状态注入机制

从参考运行 dump 变量快照，在单元测试中 load 快照作为输入，孤立测试嫌疑模块。将 E2E 追踪斩断为单步映射验证。

### 4. 不变量审计

基于物理/数学定律的硬规则校验：

- 对称性：应力矩阵对称性
- 守恒律：Tr(ρ) = 电子数
- 半正定性：S 特征值 > 0
- 规范不变性：Berry 相位模 2π 连续性

---

## 参考文档和案例

### 核心设计文档

| 文档 | 路径 | 内容 |
|------|------|------|
| 设计原理 | `/root/debug-agent/design.md` | HVTT、DAG 二分、状态注入、不变量审计的完整设计 |
| 技术分析 | `/tmp/detailed_analysis.md` | ABACUS add_onsite_proj 移植的详细技术分析，含 API 适配、内存布局、bug 分析 |
| Debug 日志 | `/root/abacus-dftu-pw-port/debug_log_nspin2.md` | nspin=2 实战 debug 记录，展示了完整的排查过程 |

### 实战案例：ABACUS nspin=2 波函数爆炸

这是本框架要解决的典型问题，记录在 `debug_log_nspin2.md`：

**症状**：nspin=2 (Fe2) 第2次 SCF 迭代崩溃，占据矩阵爆炸到 ~10^50

**关键发现**：爆炸仅发生在 npw < npwx 的 k 点（npw=141 爆炸，npw=148=npwx 正常）

**排查过程**（体现了 DAG 二分思想）：
1. 检查了 12 个文件、9+ 个函数的完整调用链
2. 排除了 11 个假设（becp 布局、内核索引、VU 计算等）
3. 最终锁定嫌疑：`tab_atomic_` 的 stride 与 GEMM lda 不匹配

**发现的 bug**（来自 detailed_analysis.md）：
1. `cal_ps_delta_spin` 对 npol=1 的内存分配错误（nat*4 应为 nat*1）
2. 遗留 debug print 违反 CLAUDE.md Gate 4

**此案例对框架设计的启示**：
- HVTT 可以在每个 SCF 迭代自动捕获 |psi|、|becp|、|ps| 范数 → 立即发现爆炸
- DAG 二分可以自动沿 hPsi → act → update_becp/cal_ps_dftu/add_onsite_proj 链回溯
- 不变量审计可以检测 |psi| 归一化破坏
- 状态注入可以从正常 k 点 dump 输入，注入到异常 k 点的函数中对比

### ABACUS 项目参考

| 资源 | 路径 | 用途 |
|------|------|------|
| ABACUS 项目规范 | `/root/abacus-dftu-pw-port/CLAUDE.md` | 4-Gate 验收规则、API 映射、构建命令 |
| 参考实现 (zdy-tmp) | `/root/abacus-zdy-tmp/` | DFT+U PW 的参考代码 |
| 上游 develop | `/root/abacus-develop/` | ABACUS 主分支 |
| 目标代码 | `/root/abacus-dftu-pw-port/source/source_pw/module_pwdft/op_pw_proj.cpp` | 当前 debug 目标文件 |

### Claude Code Skill 开发参考

- Skill 文件格式：YAML frontmatter + Markdown body，放在 `.claude/skills/` 或通过插件注册
- Task 子 agent：通过 `Task` 工具 spawn，指定 `subagent_type` 和 `prompt`
- 文件系统状态：skill 可通过 Read/Write/Edit 工具操作 `.debug-session/` 目录
- 现有 skill 示例：`superpowers:systematic-debugging`、`superpowers:brainstorming` 等

---

## 使用方法

### 启动 debug session

在目标项目目录下，以 orchestrator 角色运行：

```
/debug "症状描述"
```

Orchestrator 会：
1. 创建 `.debug-session/` 目录
2. 加载领域配置（`domains/dft.yaml`）
3. 从模板实例化 DAG，征求用户确认
4. 进入 probe → audit → bisect 循环

### 恢复已有 session

```
/debug continue
```

### 手动覆盖

- `skip to isolation` — 跳过二分，直接进入隔离测试
- `probe X instead` — 覆盖二分选择，指定探测目标
- `reset` — 重置 session

---

## 项目结构

```
debug-agent/
├── CLAUDE.md                                    # 本文件
├── design.md                                    # 设计原理（HVTT、DAG 二分、状态注入、不变量审计）
├── .gitignore                                   # 排除 .debug-session/
├── .claude/skills/
│   ├── debug-orchestrator.md                    # 主调度 skill（123 行）
│   ├── debug-probe.md                           # 探针植入 + 运行 skill（107 行）
│   ├── debug-audit.md                           # 不变量审计 skill（74 行）
│   └── debug-isolate.md                         # 二进制捕获/重放 skill（120 行）
├── domains/
│   └── dft.yaml                                 # DFT 领域配置（156 行）
├── docs/plans/
│   ├── 2026-02-13-debug-agent-skill-design.md   # 详细设计文档（Skill 职责、数据格式、控制流）
│   ├── 2026-02-13-debug-agent-implementation.md # 初始实现计划（8 个 Task）
│   ├── 2026-02-13-probe-includes-and-dual-track-design.md  # 探针 includes + 双轨数据策略设计
│   └── 2026-02-13-probe-includes-dual-track-impl.md        # 双轨策略实现计划（7 个 Task）
└── .debug-session/                              # 运行时状态（gitignore，不提交）
    ├── session.json
    ├── dag.json
    ├── hypotheses.json
    ├── hvtt/
    │   ├── run-NNN.json
    │   └── run-NNN-probes.json
    └── snapshots/
        └── {function}/
            ├── *_input.bin / *_output.bin
            ├── *.json (metadata)
            ├── capture-manifest.json
            └── test_isolate.cpp
```

---

## 约束和规范

1. 每个 skill 文件不超过 200 行
2. skill 间通过 `.debug-session/` 目录下的 JSON 文件通信
3. 领域知识只存在于 `domains/*.yaml`，不硬编码在 skill 中
4. 双轨数据策略：Probe 只输出轻量 JSON 特征（受 `probe_policy` 约束），Isolate 使用二进制 dump/load（通过 `snapshot_templates`）
5. 探针插桩必须可逆：通过 manifest 跟踪所有修改，收集后用 `git checkout -- {file}` 恢复
6. 假设日志必须记录每个假设的验证方法和结论
7. 遵循 YAGNI — 只实现当前需要的功能

---

## E2E 验证：ABACUS nspin=2 案例

### 验证目标

用已知的 nspin=2 波函数爆炸 bug 作为测试用例，验证框架能否通过 DAG 二分 + HVTT + 不变量审计定位到 root cause。

### 已知答案（用于对照）

| 项目 | 值 |
|------|-----|
| 症状 | nspin=2 (Fe2) 第2次 SCF 迭代崩溃，占据矩阵爆炸到 ~10^50 |
| 关键线索 | 爆炸仅发生在 npw < npwx 的 k 点（npw=141 爆炸，npw=148=npwx 正常） |
| Root cause 1 | `tab_atomic_` 的 stride 与 GEMM lda 不匹配 |
| Root cause 2 | `cal_ps_delta_spin` 对 npol=1 的内存分配错误（nat*4 应为 nat*1） |
| 目标文件 | `/root/abacus-dftu-pw-port/source/source_pw/module_pwdft/op_pw_proj.cpp` |

### 验证步骤

#### Step 1: 创建 session

在 `/root/abacus-dftu-pw-port/` 下创建 `.debug-session/`，填入：
- `session.json`：symptom、target（build_cmd、run_cmd、work_dir）
- `dag.json`：从 `domains/dft.yaml` 的 `dag_template` + `dftu` 扩展实例化
- `hypotheses.json`：空

#### Step 2: 模拟 Broad Sweep（Phase 2）

由于无法实际编译运行 ABACUS，使用 debug_log_nspin2.md 中的已知数据手动填写 `hvtt/run-001.json`：

```json
{
  "run_id": "run-001",
  "probes": [
    { "location": "act:after_add_onsite_proj", "scf_iter": 2, "ik": 0,
      "variables": {
        "psi_norm": { "value": 4.71e8, "type": "scalar" },
        "becp_norm": { "value": 2.1, "type": "scalar" }
      }
    },
    { "location": "act:after_add_onsite_proj", "scf_iter": 2, "ik": 1,
      "variables": {
        "psi_norm": { "value": 1.0, "type": "scalar" },
        "becp_norm": { "value": 1.8, "type": "scalar" }
      }
    },
    { "location": "act:after_add_onsite_proj", "scf_iter": 2, "ik": 2,
      "variables": {
        "psi_norm": { "value": 6.52e12, "type": "scalar" },
        "becp_norm": { "value": 2.5, "type": "scalar" }
      }
    },
    { "location": "act:after_add_onsite_proj", "scf_iter": 2, "ik": 3,
      "variables": {
        "psi_norm": { "value": 1.0, "type": "scalar" },
        "becp_norm": { "value": 1.9, "type": "scalar" }
      }
    }
  ]
}
```

#### Step 3: 运行 Audit

对 run-001 执行 debug-audit，预期结果：
- `psi_normalization`: **CRITICAL violation** — ik=0 和 ik=2 的 psi_norm >> 1.0
- `energy_finite`: **CRITICAL violation**（如果有 E_total 数据）
- `becp` 值正常 → 不触发违规

#### Step 4: DAG 二分（Phase 3）

根据 audit 结果标记 DAG 节点：
- `becp`: **ok**（所有 k 点值 1.8-2.5，合理）
- `psi`: **bad**（ik=0,2 爆炸）
- `ps`: **unknown**（未探测）
- `tab_atomic`: **unknown**（未探测）

Orchestrator 应选择探测 `ps` 和 `tab_atomic`（becp→ps→hpsi 链的中间节点）。

#### Step 5: 模拟 Round 2

手动填写 `hvtt/run-002.json`，加入 ps_norm 和 tab_atomic 数据。
根据 debug_log 的分析，预期 ps_norm 异常但 tab_atomic 正常 → 前沿缩小到 `cal_ps_dftu` 或 `add_onsite_proj`。

#### Step 6: Isolation (4-phase)

对 `add_onsite_proj` 执行 debug-isolate：

Phase 1 (Plan): 确定嫌疑函数输入 — `psi` (complex<double>, npw*nbands), `tab_atomic_` (double, tnp*npw)，从 HVTT run-002 获取特征值用于 sanity check

Phase 2 (Capture): 在函数入口插入 fwrite 探针 dump 输入，在计算后 dump 输出。触发条件 `scf_iter==2 && ik==0`。编译运行，收集 `.bin` 文件到 `snapshots/add_onsite_proj/`。运行后 revert 所有源码修改。

Phase 3 (Generate): 生成 `test_isolate.cpp`，用 fread 加载二进制数据，sanity-check norm 与 HVTT 一致，调用 `add_onsite_proj`，检查输出 psi_norm。

Phase 4 (Verify): 编译运行。预期 FAIL — 输出 psi_norm 发散，确认函数在 npw < npwx 输入下有 bug。

### 验证成功标准

1. Audit 正确识别 psi_normalization violation
2. DAG 二分在 ≤3 轮内将嫌疑缩小到 `add_onsite_proj` / `cal_ps_dftu`
3. 假设日志正确记录每轮的 confirmed/rejected 假设
4. 最终 root cause 指向 stride/lda 不匹配或 npol=1 内存分配错误
