# Debug Agent Skill族 Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build 4 Claude Code skills (orchestrator, probe, audit, isolate) that form a debug agent framework for scientific computation, with DFT/ABACUS as the first domain adapter.

**Architecture:** Skill族 + file-system state machine. The orchestrator is the user-facing entry point (`/debug`), which sequentially spawns sub-skills via the Task tool. All inter-skill communication happens through JSON files in `.debug-session/`. Domain knowledge lives in `domains/*.yaml` config files, not in skill code.

**Tech Stack:** Claude Code Skills (YAML frontmatter + Markdown), JSON for state, YAML for domain config.

**Key references:**
- Design doc: `docs/plans/2026-02-13-debug-agent-skill-design.md`
- Design principles: `design.md`
- Real-world case: `/root/abacus-dftu-pw-port/debug_log_nspin2.md`

**Constraints:**
- Each skill file < 200 lines
- No domain knowledge hardcoded in skills
- YAGNI — only what's needed for MVP

---

### Task 1: Create directory structure and .gitignore

**Files:**
- Create: `.claude/skills/` (directory)
- Create: `domains/` (directory)
- Create: `.gitignore`

**Step 1: Create directories**

```bash
mkdir -p /root/debug-agent/.claude/skills
mkdir -p /root/debug-agent/domains
```

**Step 2: Create .gitignore**

```gitignore
.debug-session/
```

**Step 3: Commit**

```bash
git add .gitignore .claude/ domains/
git commit -m "chore: add directory structure and gitignore"
```

---

### Task 2: Create DFT domain config

**Files:**
- Create: `domains/dft.yaml`

**Step 1: Write the domain config**

This is the DFT adapter — all domain-specific knowledge lives here. Copy the full `domains/dft.yaml` from the design doc (Section 3: `docs/plans/2026-02-13-debug-agent-skill-design.md` lines 238-354).

The file must contain these sections:
- `domain`, `description`, `language` — metadata
- `variables` — L1/L2/L3 variable hierarchy with `name`, `description`, `extract`, `per` fields
- `dag_template` — standard SCF loop nodes + DFT+U extension nodes, each with `id`, `level`, `stage`, `depends`
- `invariants` — rules with `check`, `severity`, `description` fields
- `probe_templates` — C++ code snippets (`scalar_norm`, `matrix_sample`, `conditional_wrapper`) with `{placeholder}` substitution
- `build` — `cmd`, `build_dir`
- `run` — `cmd`, `output_marker`, `stderr_capture`

**Step 2: Validate YAML syntax**

```bash
python3 -c "import yaml; yaml.safe_load(open('domains/dft.yaml'))" && echo "YAML valid"
```

Expected: `YAML valid`

**Step 3: Commit**

```bash
git add domains/dft.yaml
git commit -m "feat: add DFT domain config with HVTT variables, DAG template, invariants, and probe templates"
```

---

### Task 3: Create debug-audit skill

**Files:**
- Create: `.claude/skills/debug-audit.md`

**Why audit first:** It's the simplest skill — reads HVTT JSON + domain config, checks invariants, returns a report. No file editing, no builds, no state mutation. Good foundation to validate the skill format.

**Step 1: Write the skill file**

The skill must follow this structure (< 200 lines total):

```markdown
---
name: debug-audit
description: Use when validating computation correctness against physical/mathematical invariants after collecting HVTT data
---

# Debug Audit — Invariant Validator

## Overview

Check HVTT snapshots against domain-specific invariant rules. Report violations with severity and affected DAG nodes.

**Core principle:** Physical laws don't lie. If Tr(ρ) ≠ N_e, something is wrong — even if the code didn't crash.

## Input

This skill is spawned by debug-orchestrator via Task tool with a prompt containing:
- `run_id`: which HVTT run to audit (e.g. "run-001")
- `session_dir`: path to `.debug-session/` directory
- `domain_config`: path to domain YAML file

## Process

1. Read the HVTT file at `{session_dir}/hvtt/{run_id}.json`
2. Read the domain config YAML and extract the `invariants` section
3. For each invariant rule:
   a. Find the relevant variable(s) in the HVTT probes
   b. Evaluate whether the `check` condition holds by comparing HVTT values
   c. If violated, record: rule name, severity, detail message, affected DAG nodes
   d. If passed, record rule name in passed list
4. Read `{session_dir}/dag.json` to map violated variables to DAG nodes
5. Return the audit report as structured JSON

## Output Format

Return a JSON audit report to the orchestrator:

```json
{
  "run_id": "run-001",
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

## Evaluation Guidelines

The `check` field in invariant rules is a human-readable expression, not executable code. Use these guidelines:

- **Scalar comparison:** `abs(X - expected) < tolerance` → read X from HVTT, compare
- **Positivity:** `X > 0` → check if value is strictly positive
- **Symmetry:** `abs(A[i][j] - A[j][i]) < tol` → check matrix sample symmetry
- **Finiteness:** `abs(X) < bound` → check value is not inf/nan and within bound

If a variable referenced by an invariant was not collected in this run, skip that rule and note it as "not_checked" (do not report it as passed or violated).

## Common Mistakes

- Reporting "passed" for rules whose variables weren't probed — always check if the variable exists in HVTT first
- Ignoring `per` dimensions — if a variable is `per: [ik, iband]`, check ALL instances, not just the first
- Missing NaN/Inf detection — always check for non-finite values before numeric comparison

## Integration

**Called by:** debug-orchestrator (after each probe run)
**Reads:** `.debug-session/hvtt/run-NNN.json`, `.debug-session/dag.json`, `domains/*.yaml`
**Writes:** nothing (returns result to orchestrator via Task output)
```

Line count target: ~80 lines.

**Step 2: Count lines to verify < 200**

```bash
wc -l .claude/skills/debug-audit.md
```

Expected: < 200

**Step 3: Commit**

```bash
git add .claude/skills/debug-audit.md
git commit -m "feat: add debug-audit skill for invariant validation"
```

---

### Task 4: Create debug-probe skill

**Files:**
- Create: `.claude/skills/debug-probe.md`

**Step 1: Write the skill file**

The skill must follow this structure (< 200 lines total):

```markdown
---
name: debug-probe
description: Use when you need to instrument source code with probes, execute the build, and collect HVTT snapshots from a scientific computation
---

# Debug Probe — Instrumentation & Collection

## Overview

Plant lightweight probes into source code, run the computation, parse output into HVTT snapshots. Clean up probes after collection.

**Core principle:** Probes must be reversible. Every insertion is tracked in a manifest and reverted after collection.

## Input

Spawned by debug-orchestrator via Task tool with a prompt containing:
- `session_dir`: path to `.debug-session/`
- `domain_config`: path to domain YAML
- `probe_spec`: JSON object describing what to probe

Probe spec format:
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

## Process

### Phase 1: Instrument

1. Read `session.json` for `target.project_root`
2. Read domain config for `probe_templates`
3. For each probe in the spec:
   a. Read the target source file
   b. Find the `after_line` anchor in the specified `function`
   c. Generate probe code using domain templates:
      - For each variable, select `scalar_norm` or `matrix_sample` template
      - Wrap in `conditional_wrapper` if `condition` is specified
      - Variable format `name:N` means matrix_sample with N rows
   d. Insert the generated code after the anchor line using Edit tool
   e. Record insertion in manifest: `{file, line, code_inserted, original_content}`
4. Write manifest to `{session_dir}/hvtt/run-NNN-probes.json`

### Phase 2: Build & Run

1. Read `session.json` for `target.build_cmd` and `target.run_cmd`
2. If method is "source":
   a. Run build command. If build fails → go to Phase 3 (cleanup), report error
   b. Run the computation with stderr capture
   c. If run times out (default 300s) → go to Phase 3, report partial results
3. If method is "gdb":
   a. Generate GDB script with breakpoints and print commands
   b. Run under GDB with `-batch -x script.gdb`

### Phase 3: Collect & Clean

1. Parse stderr for `PROBE:` markers:
   - `PROBE:{name}:{value}` → scalar
   - `PROBE:{name}:BEGIN:{rows}` ... `PROBE:{name}:END` → matrix sample
2. Assemble into HVTT JSON format (see design doc Section 1)
3. Determine next run number from existing `hvtt/run-*.json` files
4. Write `{session_dir}/hvtt/run-NNN.json`
5. **Cleanup:** Read the probe manifest, revert all source file changes:
   - Use Edit tool to restore original content at each insertion point
   - Or use `git checkout -- {file}` for each modified file
6. Verify cleanup: `git diff` should show no changes in target project

## Error Handling

- **Build failure:** Revert probes immediately, return error with build output
- **Run crash:** Parse any partial PROBE output before cleanup, note which probes didn't fire
- **Parse failure:** Report which probes had malformed output, return partial HVTT

## Common Mistakes

- Forgetting to clean up probes after collection — ALWAYS revert, even on error
- Inserting probes that break compilation (e.g. missing includes) — probe templates should be self-contained
- Using `git checkout .` instead of targeted file reverts — too broad, may discard user's uncommitted work

## Integration

**Called by:** debug-orchestrator
**Reads:** `session.json`, `domains/*.yaml`, target source files
**Writes:** `hvtt/run-NNN.json`, `hvtt/run-NNN-probes.json`, temporarily modifies target source files
```

Line count target: ~120 lines.

**Step 2: Count lines to verify < 200**

```bash
wc -l .claude/skills/debug-probe.md
```

Expected: < 200

**Step 3: Commit**

```bash
git add .claude/skills/debug-probe.md
git commit -m "feat: add debug-probe skill for source instrumentation and HVTT collection"
```

---

### Task 5: Create debug-isolate skill

**Files:**
- Create: `.claude/skills/debug-isolate.md`

**Step 1: Write the skill file**

The skill must follow this structure (< 200 lines total):

```markdown
---
name: debug-isolate
description: Use when narrowing a bug to a single function — extracts state snapshots from reference runs and generates isolated test cases with injected inputs
---

# Debug Isolate — State Injection Testing

## Overview

Extract variable snapshots from a known-good (or known-bad) run, generate a standalone test that calls the suspect function with injected inputs, and compare output against reference values.

**Core principle:** Turn an E2E failure into a single-function test by cutting the dependency chain with snapshots.

## Input

Spawned by debug-orchestrator via Task tool with a prompt containing:
- `session_dir`: path to `.debug-session/`
- `isolation_spec`: JSON object describing what to isolate

Isolation spec format:
```json
{
  "suspect_function": "add_onsite_proj",
  "suspect_file": "op_pw_proj.cpp",
  "input_variables": ["tab_atomic", "ps", "becp"],
  "reference_run": "run-001",
  "comparison": "output psi_norm should match reference within 1e-6"
}
```

## Process

### Phase 1: Extract Snapshots

1. Read HVTT data from `{session_dir}/hvtt/{reference_run}.json`
2. For each `input_variable`:
   a. Find the variable in the HVTT probes
   b. If it's a scalar → record the value
   c. If it's a matrix_sample → record the partial dump (10-50 rows)
3. Write snapshots to `{session_dir}/snapshots/{suspect_function}/`:
   - One JSON file per variable: `{variable_name}.json`
   - Format: `{"name": "...", "type": "scalar|matrix_sample", "value": ..., "rows": N, "total_rows": M}`

### Phase 2: Generate Test

1. Read the suspect source file to understand the function signature
2. Generate a standalone C++ test file that:
   a. Includes necessary headers from the target project
   b. Loads snapshot data from JSON files (hardcoded paths or embedded values)
   c. Sets up minimal required state (allocate arrays, fill from snapshots)
   d. Calls the suspect function
   e. Captures output and compares against reference values
   f. Prints PASS/FAIL with diff details
3. Write test to `{session_dir}/snapshots/{suspect_function}/test_isolate.cpp`

### Phase 3: Build & Run Test

1. Compile the test (may need project include paths from session.json)
2. Run the test
3. Parse output for PASS/FAIL
4. Return result to orchestrator with:
   - pass/fail status
   - If fail: which values differed and by how much
   - If pass: note that the function works correctly with these inputs (suspect may be elsewhere)

## Snapshot Format

Text-based JSON, partial dumps only:

```json
{
  "name": "tab_atomic",
  "type": "matrix_sample",
  "value": [
    [0.123, 0.0], [0.456, 0.0], [-0.789, 0.001]
  ],
  "rows": 3,
  "total_rows": 141,
  "context": {
    "ik": 0,
    "scf_iter": 2,
    "npw": 141,
    "npwx": 148
  }
}
```

## Limitations

- Partial snapshots (10-50 rows) may not reproduce the bug if it depends on specific array elements beyond the sample
- Complex state setup (singletons, global variables) may be hard to replicate in isolation
- When isolation test passes but E2E fails, the issue is likely in how inputs are prepared, not in the function itself

## Common Mistakes

- Generating tests that depend on the full project build system — keep tests as standalone as possible
- Not including enough context in snapshots (e.g. missing npw/npwx that affect array strides)
- Assuming isolation test failure = root cause found. It confirms the function is buggy with these inputs, but the actual root cause may be upstream

## Integration

**Called by:** debug-orchestrator (Phase 4, after bisection narrows to single suspect)
**Reads:** `hvtt/run-NNN.json`, target source files
**Writes:** `snapshots/{function}/` directory with JSON snapshots and test file
```

Line count target: ~110 lines.

**Step 2: Count lines to verify < 200**

```bash
wc -l .claude/skills/debug-isolate.md
```

Expected: < 200

**Step 3: Commit**

```bash
git add .claude/skills/debug-isolate.md
git commit -m "feat: add debug-isolate skill for state injection testing"
```

---

### Task 6: Create debug-orchestrator skill

**Files:**
- Create: `.claude/skills/debug-orchestrator.md`

**Why last:** The orchestrator references all other skills and data formats. Writing it last ensures consistency.

**Step 1: Write the skill file**

This is the most complex skill. It must fit in < 200 lines while covering: session management, DAG loading, bisection strategy, sub-skill dispatch, and user interaction. Structure:

```markdown
---
name: debug-orchestrator
description: Use when debugging scientific computation failures — orchestrates DAG bisection, HVTT collection, invariant auditing, and state injection across iterative debug cycles
---

# Debug Orchestrator — Main Controller

## Overview

Entry point for the debug agent framework. Manages the debug session lifecycle: analyze symptoms, build a variable dependency DAG, iteratively bisect the suspect space using probes and audits, and isolate the root cause.

**Core principle:** Minimize probe rounds by exploiting the DAG structure. Each round should halve the suspect space.

## Invocation

User triggers with `/debug` followed by a symptom description:
```
/debug "nspin=2 SCF crashes at iter 2, occupation matrix explodes"
```

Or to resume an existing session:
```
/debug continue
```

## Session Management

### New Session

1. Create `.debug-session/` directory in the target project root
2. Load domain config from `domains/{domain}.yaml` (ask user which domain if ambiguous)
3. Instantiate DAG from `dag_template` + relevant extensions
4. Write `session.json` with symptom, target config (ask user for build/run commands if not known)
5. Write `dag.json` from template
6. Write empty `hypotheses.json`
7. Present DAG to user: "Here's the dependency graph I'll use. Look right?"

### Resume Session

1. Read `.debug-session/session.json`
2. Check `status` — if `resolved`, ask if user wants to start fresh
3. Read all `hvtt/run-*.json` files to reconstruct current state
4. Read `hypotheses.json` for context
5. Present summary: "Session has N runs, M hypotheses (X rejected). Current suspects: [nodes]. Continuing from step {current_step}."

## Debug Loop

```
Phase 1: INIT → create session, load DAG, confirm with user
Phase 2: BROAD SWEEP → probe L1+L2 nodes, audit results
Phase 3: BISECTION → iteratively narrow suspects
Phase 4: ISOLATION → snapshot test on single suspect
Phase 5: RESOLUTION → present root cause + evidence
```

### Bisection Strategy (Phase 3)

1. Mark each DAG node as `ok`, `bad`, or `unknown` from HVTT data
2. Find the **error frontier**: nodes where inputs are `ok` but output is `bad`
3. If frontier is clear (1 node) → go to Phase 4
4. If too many `unknown` nodes → pick the one that maximally bisects the suspect set
   - Heuristic: prefer nodes with the most downstream `bad` dependents
5. Spawn debug-probe for selected nodes
6. Spawn debug-audit on new HVTT data
7. Update `hypotheses.json` with new evidence
8. Update `session.json` with narrowed `suspect_nodes`
9. Loop until frontier has 1 node

### Sub-Skill Dispatch

Spawn sub-skills via Task tool (subagent_type: "general-purpose"):

**Probe dispatch:**
```
Task prompt: "You are debug-probe. Read the skill at .claude/skills/debug-probe.md and follow it exactly.
Session dir: {project_root}/.debug-session/
Domain config: {project_root}/domains/{domain}.yaml
Probe spec: {JSON probe spec}"
```

**Audit dispatch:**
```
Task prompt: "You are debug-audit. Read the skill at .claude/skills/debug-audit.md and follow it exactly.
Session dir: {project_root}/.debug-session/
Domain config: {project_root}/domains/{domain}.yaml
Run ID: run-{NNN}"
```

**Isolate dispatch:**
```
Task prompt: "You are debug-isolate. Read the skill at .claude/skills/debug-isolate.md and follow it exactly.
Session dir: {project_root}/.debug-session/
Isolation spec: {JSON isolation spec}"
```

## User Interaction Points

Always ask before:
- Inserting probes into source code
- Running build + execute
- Moving to isolation phase

After each round, present:
- What was probed and what was found
- Which hypotheses were confirmed/rejected
- What the next step is and why

User can override at any time:
- "skip to isolation" — jump to Phase 4
- "probe X instead" — override bisection choice
- "reset" — start fresh session

## Error Recovery

- Build failure after probe → cleanup probes, try different location or GDB fallback
- Run crash → parse partial output, treat missing probes as evidence
- DAG mismatch → flag to user, ask to review edges

## Integration

**Calls:** debug-probe, debug-audit, debug-isolate (via Task tool)
**Reads:** all `.debug-session/` files, `domains/*.yaml`
**Writes:** `session.json`, `dag.json`, `hypotheses.json`
```

Line count target: ~150 lines.

**Step 2: Count lines to verify < 200**

```bash
wc -l .claude/skills/debug-orchestrator.md
```

Expected: < 200

**Step 3: Commit**

```bash
git add .claude/skills/debug-orchestrator.md
git commit -m "feat: add debug-orchestrator skill — main controller with DAG bisection and sub-skill dispatch"
```

---

### Task 7: Smoke test with mock session data

**Files:**
- Create: `.debug-session/session.json` (temporary, for testing)
- Create: `.debug-session/dag.json` (temporary)
- Create: `.debug-session/hypotheses.json` (temporary)
- Create: `.debug-session/hvtt/run-001.json` (temporary)

**Purpose:** Create realistic mock data matching the nspin=2 case to verify all JSON schemas are consistent and the skills can read them.

**Step 1: Create mock session.json**

```json
{
  "version": 1,
  "status": "active",
  "created": "2026-02-13T10:00:00Z",
  "domain": "dft",
  "symptom": "nspin=2 (Fe2) SCF iter 2 crashes, occupation matrix explodes to ~10^50",
  "target": {
    "project_root": "/root/abacus-dftu-pw-port",
    "build_cmd": "cmake --build build -j8",
    "run_cmd": "mpirun -np 1 ./build/abacus",
    "work_dir": "/root/abacus-dftu-pw-port/tests/Fe2_nspin2"
  },
  "current_step": 1,
  "suspect_nodes": [],
  "resolved_cause": null
}
```

**Step 2: Create mock dag.json from DFT template**

Instantiate the `dag_template` from `domains/dft.yaml` with the `dftu` extension enabled. Convert YAML node format to the JSON edge-list format from the design doc.

**Step 3: Create mock hypotheses.json**

```json
{
  "hypotheses": []
}
```

**Step 4: Create mock hvtt/run-001.json**

Use real values from the nspin=2 debug log:

```json
{
  "run_id": "run-001",
  "timestamp": "2026-02-13T10:05:00Z",
  "probes": [
    {
      "location": "op_pw_proj.cpp:add_onsite_proj:after_gemm",
      "scf_iter": 2,
      "ik": 0,
      "variables": {
        "psi_norm": { "value": 4.71e8, "type": "scalar" },
        "becp_norm": { "value": 2.1, "type": "scalar" }
      }
    },
    {
      "location": "op_pw_proj.cpp:add_onsite_proj:after_gemm",
      "scf_iter": 2,
      "ik": 1,
      "variables": {
        "psi_norm": { "value": 1.0, "type": "scalar" },
        "becp_norm": { "value": 1.8, "type": "scalar" }
      }
    }
  ]
}
```

**Step 5: Validate all JSON files**

```bash
for f in .debug-session/*.json .debug-session/hvtt/*.json; do
  python3 -c "import json; json.load(open('$f')); print('OK: $f')"
done
```

Expected: all files print OK

**Step 6: Clean up (don't commit test data)**

```bash
rm -rf .debug-session/
```

The `.gitignore` already excludes `.debug-session/`, so even if we forget, it won't be committed.

**Step 7: Commit any fixes discovered during smoke test**

If any schema inconsistencies were found and fixed in the skill files or domain config, commit those fixes.

---

### Task 8: Update CLAUDE.md with completed status

**Files:**
- Modify: `CLAUDE.md`

**Step 1: Update project status**

Change the status from "设计中" to "MVP 已实现" and update the checklist:

- Change: `**阶段：设计中（brainstorming → 方案已选定，待设计细节审批）**`
- To: `**阶段：MVP 已实现**`

Update the checklist:
```markdown
### 已完成

- [x] 设计细节审批（每个 skill 的职责边界、数据格式、调用协议）
- [x] 写 design doc 到 `docs/plans/`
- [x] 创建 implementation plan
- [x] 实现 4 个 skill 文件
- [x] 创建 DFT 领域配置

### 待完成

- [ ] 用 ABACUS nspin=2 案例端到端验证
- [ ] 根据验证结果迭代改进
```

**Step 2: Commit**

```bash
git add CLAUDE.md
git commit -m "docs: update project status to MVP implemented"
```

---

## Task Dependency Graph

```
Task 1 (directories)
  └─→ Task 2 (domain config)
  └─→ Task 3 (audit skill)
  └─→ Task 4 (probe skill)
  └─→ Task 5 (isolate skill)
        └─→ Task 6 (orchestrator skill — depends on all sub-skills existing)
              └─→ Task 7 (smoke test)
                    └─→ Task 8 (update CLAUDE.md)
```

Tasks 2-5 can be done in parallel after Task 1. Task 6 depends on 3-5. Tasks 7-8 are sequential at the end.
