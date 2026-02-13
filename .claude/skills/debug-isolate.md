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
   b. If it's a scalar -> record the value
   c. If it's a matrix_sample -> record the partial dump (10-50 rows)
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
