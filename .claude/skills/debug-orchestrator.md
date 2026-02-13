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
Phase 1: INIT -> create session, load DAG, confirm with user
Phase 2: BROAD SWEEP -> probe L1+L2 nodes, audit results
Phase 3: BISECTION -> iteratively narrow suspects
Phase 4: ISOLATION -> snapshot test on single suspect
Phase 5: RESOLUTION -> present root cause + evidence
```

### Bisection Strategy (Phase 3)

1. Mark each DAG node as `ok`, `bad`, or `unknown` from HVTT data
2. Find the **error frontier**: nodes where inputs are `ok` but output is `bad`
3. If frontier is clear (1 node) -> go to Phase 4
4. If too many `unknown` nodes -> pick the one that maximally bisects the suspect set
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

- Build failure after probe -> cleanup probes, try different location or GDB fallback
- Run crash -> parse partial output, treat missing probes as evidence
- DAG mismatch -> flag to user, ask to review edges

## Integration

**Calls:** debug-probe, debug-audit, debug-isolate (via Task tool)
**Reads:** all `.debug-session/` files, `domains/*.yaml`
**Writes:** `session.json`, `dag.json`, `hypotheses.json`
