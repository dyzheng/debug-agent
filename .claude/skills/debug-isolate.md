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
