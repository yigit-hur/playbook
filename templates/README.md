# <PROJECT NAME> — Documentation Index

**Source of truth:** the numbered files 00–13 in this folder are current and standalone. No other folder should be read for project context. `llm_notes/` is a temporary workspace; `zz-backup/` is archive — never read it for context.

## Reading order (fresh session)
1. This file (30 seconds)
2. `05-CURRENT_PHASE.md` — what's active, whether a STOP is in force. **If a STOP is in force: do not build, ask the owner.**
3. `03-DECISIONS.md` — most recent entries
4. `07-OPEN_ISSUES.md` — known problems
5. Only then, the files relevant to this session's task.

## Context discipline (which files to load per task)
| Task type | Load |
|---|---|
| Routine build session | README + 05 + latest 03 entries + 07 + 09 |
| Schema / core-asset work | + 08 |
| Strategy / phase-gate review | + 01, 04, 10, 11, 13 |
| Ideation | + ideas doc in `llm_notes/` |

Keep additions lean. Every kilobyte written here is context-window cost billed to every future session.

## File index
- `00-DOCUMENTATION_STANDARD.md` — the meta-spec governing these docs
- `01-PRODUCT_SCOPE.md` — why this exists, for whom, IN/OUT of scope
- `02-ARCHITECTURE.md` — the system as it exists today, and why
- `03-DECISIONS.md` — append-only decision log
- `04-ROADMAP.md` — multi-month sequencing
- `05-CURRENT_PHASE.md` — what's being built right now
- `06-ITERATION_LOG.md` — append-only session log
- `07-OPEN_ISSUES.md` — gaps, questions, tech debt
- `08-DATA_MODEL.md` — core-asset spec
- `09-CONVENTIONS.md` — working conventions and non-negotiable patterns
- `10-RISK_REGISTER.md` — risks, mitigations, tripwires
- `11-METRICS.md` — what winning means, numeric triggers
- `12-GLOSSARY.md` — domain terms
- `13-STAGES.md` — post-MVP stage gates (created near first launch)
