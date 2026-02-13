# Probe Includes & Dual-Track Data Strategy Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Add probe template includes to prevent compilation failures, and implement dual-track data strategy (lightweight JSON for probes, binary capture for isolation).

**Architecture:** Modify `dft.yaml` to add `includes` fields, `probe_policy`, and `snapshot_templates`. Update `debug-probe.md` with includes handling and data output rules. Rewrite `debug-isolate.md` with 4-phase workflow (Plan/Capture/Generate/Verify).

**Tech Stack:** YAML config, Markdown skills, C++ probe/snapshot templates

---

### Task 1: Add includes to probe_templates in dft.yaml

**Files:**
- Modify: `domains/dft.yaml:89-105`

**Step 1: Edit probe_templates to add includes fields**

Replace the `probe_templates` section with:

```yaml
# Probe templates (C++ code snippets)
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

**Step 2: Verify YAML is valid**

Run: `python3 -c "import yaml; yaml.safe_load(open('domains/dft.yaml')); print('OK')"`
Expected: `OK`

**Step 3: Commit**

```bash
git add domains/dft.yaml
git commit -m "feat(dft): add includes field to probe_templates"
```

---

### Task 2: Add probe_policy to dft.yaml

**Files:**
- Modify: `domains/dft.yaml` (insert after `invariants` section, before `probe_templates`)

**Step 1: Insert probe_policy section**

Add between the `invariants` block and `probe_templates` block:

```yaml
# Probe data output policy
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

**Step 2: Verify YAML is valid**

Run: `python3 -c "import yaml; yaml.safe_load(open('domains/dft.yaml')); print('OK')"`
Expected: `OK`

**Step 3: Commit**

```bash
git add domains/dft.yaml
git commit -m "feat(dft): add probe_policy for lightweight data output"
```

---

### Task 3: Add snapshot_templates to dft.yaml

**Files:**
- Modify: `domains/dft.yaml` (append after `run` section at end of file)

**Step 1: Append snapshot_templates**

Add at end of file:

```yaml
# Snapshot templates for debug-isolate binary capture
snapshot_templates:
  binary_dump:
    language: cpp
    includes: ["<cstdio>", "<cstdlib>", "<iostream>"]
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

**Step 2: Verify YAML is valid**

Run: `python3 -c "import yaml; d=yaml.safe_load(open('domains/dft.yaml')); assert 'snapshot_templates' in d; assert 'probe_policy' in d; print('OK')"`
Expected: `OK`

**Step 3: Commit**

```bash
git add domains/dft.yaml
git commit -m "feat(dft): add snapshot_templates for isolate binary capture"
```

---

### Task 4: Update debug-probe.md with includes handling and data output rules

**Files:**
- Modify: `.claude/skills/debug-probe.md`

**Step 1: Update Phase 1 step 3**

Replace the current Phase 1 step 3 block (lines 43-51) with:

```markdown
3. For each probe in the spec:
   a. Read the target source file
   b. Find the `after_line` anchor in the specified `function`
   c. Generate probe code using domain templates:
      - For each variable, select `scalar_norm` or `matrix_sample` template
      - Wrap in `conditional_wrapper` if `condition` is specified
      - Variable format `name:N` means matrix_sample with N rows
      - **Cap N at `probe_policy.max_sample_rows`** (default 50)
   d. **Collect all `includes` from used templates. Deduplicate. Check which are already present in the file. Insert missing includes at the top of the file (after existing includes block).**
   e. Insert the generated code after the anchor line using Edit tool
   f. Record insertion in manifest: `{file, line, code_inserted, original_content, added_includes}`
```

**Step 2: Update Phase 3 cleanup to handle includes**

In Phase 3 step 5, the `git checkout -- {file}` already reverts all changes including added includes. No change needed — but update the manifest note in "Common Mistakes":

Replace the line about missing includes:
```markdown
- Inserting probes that break compilation (e.g. missing includes) — use the `includes` field from probe templates to auto-insert required headers
```

**Step 3: Add "Data Output Rules" section before "Error Handling"**

Insert new section:

```markdown
## Data Output Rules

**Hard rule: probes must never output large data.**

Read `probe_policy` from the domain config. For every variable:
- Compute scalar features (norm, trace, min/max, hash) rather than dumping raw values
- Raw element samples are allowed only when total elements ≤ `max_sample_elements` (default 500)
- Sample rows are capped at `max_sample_rows` (default 50)
- If a probe spec requests more rows than the cap, silently reduce to the cap

This ensures HVTT files stay small, human-readable JSON. No binary files are ever produced by probes.
```

**Step 4: Verify line count**

Run: `wc -l .claude/skills/debug-probe.md`
Expected: < 200 lines

**Step 5: Commit**

```bash
git add .claude/skills/debug-probe.md
git commit -m "feat(probe): add includes handling and data output rules"
```

---

### Task 5: Rewrite debug-isolate.md with 4-phase workflow

**Files:**
- Modify: `.claude/skills/debug-isolate.md`

**Step 1: Rewrite the full skill file**

Replace the entire content of `debug-isolate.md` with the 4-phase design. Key sections:

```markdown
---
name: debug-isolate
description: Use when narrowing a bug to a single function — captures binary snapshots of function inputs, generates standalone replay tests, and verifies by comparing output features against HVTT data
---

# Debug Isolate — Binary Capture & Replay Testing

## Overview

Capture the exact memory state entering a suspect function via binary dump, generate a standalone test that replays the function call, and verify output against known HVTT features.

**Core principle:** Features diagnose, binaries replay. Probes give you norms and hashes to find the bug. Isolate gives you real bytes to reproduce it.

## Input

Spawned by debug-orchestrator via Task tool with a prompt containing:
- `session_dir`: path to `.debug-session/`
- `domain_config`: path to domain YAML
- `isolation_spec`: JSON object describing what to isolate

Isolation spec format:
```json
{
  "suspect_function": "add_onsite_proj",
  "suspect_file": "source/source_pw/module_pwdft/op_pw_proj.cpp",
  "input_variables": [
    {"name": "psi", "ptr_expr": "psi_in", "type": "std::complex<double>", "count_expr": "npw * nbands"},
    {"name": "tab_atomic", "ptr_expr": "tab_atomic_", "type": "double", "count_expr": "tnp * npw"}
  ],
  "output_variables": [
    {"name": "hpsi", "ptr_expr": "hpsi_in", "type": "std::complex<double>", "count_expr": "npw * nbands"}
  ],
  "reference_run": "run-002",
  "trigger_condition": "scf_iter == 2 && ik == 0"
}
```

## Process

### Phase 1: Plan

1. Read HVTT data from `{session_dir}/hvtt/{reference_run}.json`
2. Read the suspect source file to understand function signature and context
3. For each `input_variable`, verify it appears in HVTT data (by feature: norm/hash)
4. Determine insertion point: first line inside the suspect function, before any computation
5. Plan output capture point: after the function's main computation, before return
6. Create `{session_dir}/snapshots/{suspect_function}/` directory

### Phase 2: Capture

1. Read domain config for `snapshot_templates`
2. For each `input_variable`:
   a. Generate `binary_dump` code using the template, with `output_path` pointing to `snapshots/{function}/{name}_input.bin`
   b. Insert at the function entry point (after variable declarations, before computation)
3. For each `output_variable`:
   a. Generate `binary_dump` code with `output_path` pointing to `snapshots/{function}/{name}_output.bin`
   b. Insert after the function's main computation
4. **Collect all `includes` from snapshot_templates. Deduplicate. Insert missing includes at file top.**
5. Wrap all dump code in `trigger_condition` if specified
6. Record insertions in manifest: `{session_dir}/snapshots/{suspect_function}/capture-manifest.json`
7. Build and run the computation (same as debug-probe Phase 2)
8. Parse stderr for `SNAPSHOT:` markers to confirm dumps succeeded
9. **Cleanup:** Revert all source changes via `git checkout -- {file}`
10. Write metadata JSON for each captured binary:
    ```json
    {
      "variable": "psi",
      "shape_expr": "npw * nbands",
      "dtype": "std::complex<double>",
      "element_size": 16,
      "count": 1410,
      "data_file": "psi_input.bin",
      "features": { "norm": 12.345, "hash": "abc123" },
      "context": { "ik": 0, "scf_iter": 2, "npw": 141, "npwx": 148 }
    }
    ```

### Phase 3: Generate

1. Read the suspect function signature from source
2. Read all metadata JSON files from `snapshots/{function}/`
3. Generate standalone `test_isolate.cpp`:
   a. Include necessary headers from target project
   b. For each input: generate `binary_load` code from snapshot_templates
   c. Add sanity checks: compute norm/hash of loaded data, assert matches metadata features
   d. Call the suspect function with loaded inputs
   e. For each output: compute features (norm/hash), compare against HVTT reference
   f. Print PASS/FAIL with details
4. Generate a minimal `CMakeLists.txt` or compile command that links against the target project
5. Write files to `{session_dir}/snapshots/{suspect_function}/`

### Phase 4: Verify

1. Compile the isolation test
2. Run the test
3. Parse output for PASS/FAIL
4. Return result to orchestrator:
   - **FAIL:** function is buggy with these inputs — report which outputs diverged and by how much
   - **PASS:** function works correctly — suspect may be upstream (inputs were already corrupted)
   - **BUILD_ERROR:** test couldn't compile — report error, may need additional includes or link flags

## Error Handling

- **Capture build failure:** Revert probes, report error. May need to adjust ptr_expr or count_expr.
- **No SNAPSHOT markers in output:** Trigger condition may not have fired. Check condition logic.
- **Test build failure:** Missing includes or link dependencies. Add project include paths from session.json.
- **Sanity check failure:** Loaded binary doesn't match HVTT features. Binary may be corrupted or from wrong run.

## Common Mistakes

- Using JSON for large array replay — always use binary dump/load for function inputs
- Forgetting to revert capture probes after binary collection
- Not verifying loaded data with sanity checks before replay — always assert norm/hash matches
- Generating tests that require the full project build system — minimize link dependencies

## Integration

**Called by:** debug-orchestrator (Phase 4, after bisection narrows to single suspect)
**Reads:** `hvtt/run-NNN.json`, `domains/*.yaml`, target source files
**Writes:** `snapshots/{function}/` directory with binary files, metadata JSON, test source, and manifest
```

**Step 2: Verify line count**

Run: `wc -l .claude/skills/debug-isolate.md`
Expected: < 200 lines (target ~130 lines)

**Step 3: Commit**

```bash
git add .claude/skills/debug-isolate.md
git commit -m "feat(isolate): rewrite with 4-phase binary capture/replay workflow"
```

---

### Task 6: Update CLAUDE.md E2E validation section

**Files:**
- Modify: `CLAUDE.md`

**Step 1: Update the E2E validation Step 6 (Isolation)**

Replace the current Step 6 content to reflect the new 4-phase isolate workflow:

> #### Step 6: Isolation (4-phase)
>
> Phase 1 (Plan): Identify `add_onsite_proj` inputs: `psi` (complex<double>, npw*nbands), `tab_atomic_` (double, tnp*npw)
>
> Phase 2 (Capture): Insert fwrite probes at function entry for inputs, after computation for outputs. Build, run with trigger `scf_iter==2 && ik==0`. Collect `.bin` files. Revert probes.
>
> Phase 3 (Generate): Create `test_isolate.cpp` that loads binaries, sanity-checks norm against HVTT, calls `add_onsite_proj`, checks output norm.
>
> Phase 4 (Verify): Compile and run. Expect FAIL — output psi_norm diverges, confirming the function is buggy with npw < npwx inputs.

**Step 2: Commit**

```bash
git add CLAUDE.md
git commit -m "docs: update E2E validation for 4-phase isolate workflow"
```

---

### Task 7: Final validation

**Step 1: Verify all YAML is valid**

Run: `python3 -c "import yaml; d=yaml.safe_load(open('domains/dft.yaml')); print('Keys:', list(d.keys())); assert 'probe_policy' in d; assert 'snapshot_templates' in d; assert 'includes' in d['probe_templates']['scalar_norm']; print('ALL CHECKS PASS')"`

**Step 2: Verify all skills are under 200 lines**

Run: `wc -l .claude/skills/debug-*.md`
Expected: all < 200

**Step 3: Verify git is clean**

Run: `git status`
Expected: nothing to commit
