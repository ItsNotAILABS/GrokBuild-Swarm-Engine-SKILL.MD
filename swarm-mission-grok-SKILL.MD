---
name: swarm-mission-grok
description: >
  Grok Build swarm mission execution engine — end-to-end workflows with ST-φ
  transformers, tri-agent squads, DAG decomposition, verify loops, and longevity
  via mission state + Loom vault. Use for /swarm-mission-grok, long-running missions,
  multi-step release, never-stop tasks, transformer workflows, Grok Build orchestration.
---
 
# Swarm Mission Engine — Grok Build
 
Read `references/MISSION_WORKFLOW_SCHEMA.md` first. Pair with `nova-swarm-runtime` for never-stop fleets.
 
## When to invoke
 
- User gives a **multi-hour or multi-day mission** (release, audit, research, deploy)
- Task needs **decomposition**, **parallel subagents**, and **resume after context loss**
- User says: swarm mission, end-to-end workflow, longevity, transformer pipeline
 
## Grok Build primitives
 
| Primitive | Use |
|-----------|-----|
| **Skills** | Load domain skills per DAG node (`mesie-*`, `check-work`, `implement`) |
| **Subagents** | `Task` tool — one subagent per DAG branch (max parallel 3–4) |
| **Shell** | Execute; never tell user to run — run yourself |
| **MCP Loom** | `loom` vault persist/retrieve for cross-session memory |
| **MESIE :8750** | Embed, match, compute encode, processor status |
 
## Mission boot (always)
 
```powershell
# 1. Encode mission brief with ST-φ
python -m mesie.compute.hub --encode "<user goal in one paragraph>"
 
# 2. Create mission folder
$mid = "sm-$(Get-Date -Format yyyyMMdd)-<slug>"
New-Item -ItemType Directory -Force "deliverables/swarm_missions/$mid"
 
# 3. Write mission_brief.json + mission_dag.json (see schema)
```
 
## Seven-phase execution loop
 
### 1 INTAKE
- Restate goal, constraints, success criteria in `mission_brief.json`
- Ask only if blocking ambiguity; otherwise infer from repo + conversation arc
 
### 2 TRANSFORM
- `MESIEComputeHub().encode(brief)` → store `mission_embedding.json`
- φ-Kernel slice ID goes in every receipt for retrieval
 
### 3 DECOMPOSE
Build `mission_dag.json`:
 
```json
{
  "mission_id": "sm-20260629-example",
  "nodes": [
    {"id": "n1", "task": "research", "squad": "research-triad", "deps": []},
    {"id": "n2", "task": "implement", "squad": "quality-triad", "deps": ["n1"]},
    {"id": "n3", "task": "verify", "squad": "ops-triad", "deps": ["n2"]}
  ]
}
```
 
Topological sort → execute ready nodes; **max 3 parallel** Task subagents.
 
### 4 EXECUTE
Per node:
1. Assign tri-agent squad role (α planner, β executor, γ reviewer)
2. Launch `Task` subagent with **full node context** + file paths
3. Append receipt to `mission_receipts.jsonl`:
   `{"node":"n1","ok":true,"ts":"...","phi_slice":"...","tail":"..."}`
 
### 5 VERIFY
- `python -m mesie.compute.tri_agent_squads --squad quality-triad`
- Or `/check-work` skill for diff review
- Zero failures required before PERSIST
 
### 6 PERSIST
- Write deliverables to `deliverables/swarm_missions/<mid>/`
- Loom `persist` with key `swarm-mission/<mid>` + lineage `prior_hash`
 
### 7 LONGEVITY
- Update `mission_state.json`: `phase`, `completed_nodes`, `resume_command`
- If mission is **ongoing** (monitoring, runtime): delegate to `nova-swarm-runtime`
- End turn with resume instructions: `Read deliverables/swarm_missions/<mid>/mission_state.json`
 
## Tri-agent mapping for Grok
 
| Phase | Squad | Grok action |
|-------|-------|-------------|
| Research | research-triad | `acoustic_metamaterial_agent`, papers, domain suites |
| Build | quality-triad | implement + pytest |
| Ship | ops-triad | Deploy scripts, processor health, colony bridge |
| Intel | intel-triad | embed library, match corpus, native AI deliverables |
 
## Transformer workflow (spectral memory)
 
Before each new node after context summary:
1. Loom `retrieve` key `swarm-mission/<mid>`
2. ST-φ encode last 3 receipts → match against `library/` corpus
3. Inject top match as context (honest: similarity score, not hallucinated recall)
 
## Anti-patterns
 
- Do not start 10 subagents — cap at 3 parallel, queue the rest
- Do not skip VERIFY to "save time"
- Do not lose mission state — write `mission_state.json` every phase
- Do not replace running NOVA runtime — extend it
 
## Quick commands
 
```powershell
python -m mesie.compute.tri_agent_squads --list
python -m mesie.compute.tri_agent_squads --squad ops-triad
python -m mesie.compute.hub --benchmark --trials 20
.\Deploy-FullRelease.ps1 -PackageOnly
```
