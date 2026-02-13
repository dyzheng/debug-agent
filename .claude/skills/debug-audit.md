---
name: debug-audit
description: Use when validating computation correctness against physical/mathematical invariants after collecting HVTT data
---

# Debug Audit — Invariant Validator

## Overview

Check HVTT snapshots against domain-specific invariant rules. Report violations with severity and affected DAG nodes.

**Core principle:** Physical laws don't lie. If Tr(rho) != N_e, something is wrong — even if the code didn't crash.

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
  "passed": ["Tr_rho_conservation", "S_positive_definite"],
  "not_checked": ["stress_symmetry"]
}
```

## Evaluation Guidelines

The `check` field in invariant rules is a human-readable expression, not executable code. Use these guidelines:

- **Scalar comparison:** `abs(X - expected) < tolerance` — read X from HVTT, compare
- **Positivity:** `X > 0` — check if value is strictly positive
- **Symmetry:** `abs(A[i][j] - A[j][i]) < tol` — check matrix sample symmetry
- **Finiteness:** `abs(X) < bound` — check value is not inf/nan and within bound

If a variable referenced by an invariant was not collected in this run, skip that rule and note it as "not_checked" (do not report it as passed or violated).

## Common Mistakes

- Reporting "passed" for rules whose variables weren't probed — always check if the variable exists in HVTT first
- Ignoring `per` dimensions — if a variable is `per: [ik, iband]`, check ALL instances, not just the first
- Missing NaN/Inf detection — always check for non-finite values before numeric comparison

## Integration

**Called by:** debug-orchestrator (after each probe run)
**Reads:** `.debug-session/hvtt/run-NNN.json`, `.debug-session/dag.json`, `domains/*.yaml`
**Writes:** nothing (returns result to orchestrator via Task output)
