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
      - **Cap N at `probe_policy.max_sample_rows`** (default 50)
   d. **Collect all `includes` from used templates. Deduplicate. Check which are already present in the file. Insert missing includes at the top of the file (after existing includes block).**
   e. Insert the generated code after the anchor line using Edit tool
   f. Record insertion in manifest: `{file, line, code_inserted, original_content, added_includes}`
4. Write manifest to `{session_dir}/hvtt/run-NNN-probes.json`

### Phase 2: Build & Run

1. Read `session.json` for `target.build_cmd` and `target.run_cmd`
2. If method is "source":
   a. Run build command. If build fails -> go to Phase 3 (cleanup), report error
   b. Run the computation with stderr capture
   c. If run times out (default 300s) -> go to Phase 3, report partial results
3. If method is "gdb":
   a. Generate GDB script with breakpoints and print commands
   b. Run under GDB with `-batch -x script.gdb`

### Phase 3: Collect & Clean

1. Parse stderr for `PROBE:` markers:
   - `PROBE:{name}:{value}` -> scalar
   - `PROBE:{name}:BEGIN:{rows}` ... `PROBE:{name}:END` -> matrix sample
2. Assemble into HVTT JSON format
3. Determine next run number from existing `hvtt/run-*.json` files
4. Write `{session_dir}/hvtt/run-NNN.json`
5. **Cleanup:** Read the probe manifest, revert all source file changes:
   - Use `git checkout -- {file}` for each modified file listed in manifest
6. Verify cleanup: `git diff` should show no changes in target project

## Data Output Rules

**Hard rule: probes must never output large data.**

Read `probe_policy` from the domain config. For every variable:
- Compute scalar features (norm, trace, min/max, hash) rather than dumping raw values
- Raw element samples are allowed only when total elements ≤ `max_sample_elements` (default 500)
- Sample rows are capped at `max_sample_rows` (default 50)
- If a probe spec requests more rows than the cap, silently reduce to the cap

This ensures HVTT files stay small, human-readable JSON. No binary files are ever produced by probes.

## Error Handling

- **Build failure:** Revert probes immediately, return error with build output
- **Run crash:** Parse any partial PROBE output before cleanup, note which probes didn't fire
- **Parse failure:** Report which probes had malformed output, return partial HVTT

## Common Mistakes

- Forgetting to clean up probes after collection — ALWAYS revert, even on error
- Inserting probes that break compilation (e.g. missing includes) — use the `includes` field from probe templates to auto-insert required headers
- Using `git checkout .` instead of targeted file reverts — too broad, may discard user's uncommitted work

## Integration

**Called by:** debug-orchestrator
**Reads:** `session.json`, `domains/*.yaml`, target source files
**Writes:** `hvtt/run-NNN.json`, `hvtt/run-NNN-probes.json`, temporarily modifies target source files
