# Project Documentation & Planning Playbook

**What this is:** a standalone guide for setting up the documentation-and-planning system for a new project, from a fresh context window. Hand this file to the model at project start; the model builds the system described here. It encodes a proven method for running a multi-session, multi-model, owner-led project without losing context, re-deriving decisions, or drifting from prior agreements.

**Scope note:** this playbook is domain-agnostic — the folder structure, roles, and operating rhythm apply to any owner-led, AI-assisted project (SaaS, data product, content system, internal tooling). It was distilled from building data-heavy products, so a few principles in §7 use that lens as their worked example; they are marked as such and generalize by analogy.

**The core problem this solves:** neither the owner nor any AI model carries memory across sessions except what is written down. These files ARE the project's long-term memory. Without them, every session re-derives context from scratch, relitigates settled questions, or silently contradicts earlier decisions. With them, any session — any model — can be productive within minutes of reading.

---

## 1. Roles

Three roles, regardless of which specific models/people fill them:

- **Owner** — the human. Sets vision, makes strategic calls, approves phase gates, holds domain expertise. The owner's domain knowledge overrides model reasoning on domain questions; when the owner corrects a model's assumption from sector experience, that correction is recorded as a decision so it is never re-litigated.
- **Strategist model** — handles ideation, analysis, planning, phase-gate reviews, documentation stewardship. Drafts and maintains the strategy-level docs. Produces implementation plans for the implementer.
- **Implementer model** — executes build work session-by-session against the current phase doc and sprint plans. Logs what it built, flags what it couldn't decide, never makes strategic calls unilaterally.

Any document states which role owns it. Ambiguity about who decides something is itself a bug — log it.

## 2. Folder layout

```
<project-docs-root>/
├── README.md                          # index — links every file below, states reading order
├── 00-DOCUMENTATION_STANDARD.md       # the meta-spec (this playbook, adapted to the project)
├── 01-PRODUCT_SCOPE.md
├── 02-ARCHITECTURE.md
├── 03-DECISIONS.md
├── 04-ROADMAP.md
├── 05-CURRENT_PHASE.md
├── 06-ITERATION_LOG.md
├── 07-OPEN_ISSUES.md
├── 08-DATA_MODEL.md                   # or the project's equivalent core-asset spec
├── 09-CONVENTIONS.md
├── 10-RISK_REGISTER.md
├── 11-METRICS.md
├── 12-GLOSSARY.md
├── 13-STAGES.md                       # post-MVP stage gates (added when launch approaches — see §3)
├── llm_notes/                         # TEMPORARY workspace: ideation, analyses, plans, handoffs
└── zz-backup/                         # archive — never read for context
```

Rules that make the layout work:
- **Numbered files, stable names.** Cross-reference by number (`see 03-DECISIONS.md`) so links survive content growth.
- **README declares the source of truth** explicitly: "these N files are current and standalone; no other folder should be read for project context." When old material is superseded, say so *in the docs*, and quarantine obsolete folders (`zz-backup/`) with an explicit "ignore this" instruction.
- **`llm_notes/` is a temporary workspace, never a store.** Ideas, external-model analyses, sprint plans, and handoff notes are drafted there — but nothing in it is ever load-bearing. The lifecycle is strict: draft in `llm_notes/` → promote anything crucial into the numbered files → move the source file to `zz-backup/`. Before archiving any llm_notes file, run an explicit absorption check: list what exists *only* in that file, and give each such item a home in 00–13 (a stage gate, a risk entry, a roadmap line, a parked-ideas entry) or consciously drop it. A "temp" file that quietly becomes the only record of a live plan is the drift this whole system exists to prevent.
- **README carries a context-discipline section**: which doc slices to load per task type (see §5), which files are reference-only, and an instruction to keep additions lean. Documentation weight is context-window cost paid on every future session — the README is where that budget is enforced.

## 3. The core file set — content, owner, cadence

| File | What it answers | Owner | Cadence |
|---|---|---|---|
| `01-PRODUCT_SCOPE.md` | Why this exists; why it can win (defensibility thesis); who it's for; explicit IN and OUT of scope; monetization thesis | Strategist drafts, owner approves | Rarely — only when the thesis shifts |
| `02-ARCHITECTURE.md` | The system as it exists **today** (not history, not plans) and *why* it's built that way | Strategist at gates; implementer proposes updates | Every structural change |
| `03-DECISIONS.md` | Append-only decision log: what was decided, alternatives, why, date | Both models log; owner approves strategic entries | Every significant decision |
| `04-ROADMAP.md` | Multi-month sequencing: what's next, what's after, dependencies, what's deliberately later | Strategist; owner sets priorities | At phase gates |
| `05-CURRENT_PHASE.md` | What's being built RIGHT NOW, acceptance criteria, what "done" means, what's explicitly not in scope right now | Strategist defines; implementer works against it | Every phase change — immediately |
| `06-ITERATION_LOG.md` | Dated, append-only, session-by-session summary of what actually happened | Whoever did the session | End of every significant session |
| `07-OPEN_ISSUES.md` | Known gaps, unresolved questions, tech debt, items awaiting owner decision — with a "deliberate, not bugs" section so intentional gaps aren't mistaken for oversights | Implementer logs; strategist triages; owner resolves | As encountered |
| `08-DATA_MODEL.md` | The core-asset spec — whatever the project's central asset is (a database schema, a content taxonomy, a design system, an API contract), its structure and planned evolution live here. If the project's defensibility rests on that asset (e.g. a data product), this is the most important file and the most likely to drift — updates are mandatory on every structural change, no exceptions | Strategist | Every schema change, no exceptions |
| `09-CONVENTIONS.md` | Coding/working conventions, folder structure, non-negotiable patterns, tooling quirks discovered the hard way | Implementer proposes, strategist curates | As conventions solidify |
| `10-RISK_REGISTER.md` | Business + technical risks with mitigations, **competitive landscape by market with named tripwires**, numeric checkpoints | Strategist | At gates + when new risks surface |
| `11-METRICS.md` | What "winning" means per stage; the metrics that actually price this kind of business; calibrated probability estimates (labeled as judgment, not data); numeric triggers already agreed | Strategist, owner calibrates | Quarterly review rhythm |
| `12-GLOSSARY.md` | Domain terms not obvious from code — only terms actually used in the project, never padded | Anyone | As terms accrue |
| `13-STAGES.md` | Post-MVP business-stage lifecycle: named stages with **entry criteria, exit criteria, and kill/pivot tripwires** — what evidence unlocks each step. Also the durable home for parked/rejected ideas so they aren't re-litigated | Strategist maintains; owner rules on stage transitions | At phase gates once it exists |

**On `13-STAGES.md`:** create it when the project approaches its first launch/MVP gate, not on day one — before that, `04-ROADMAP.md` + `05-CURRENT_PHASE.md` suffice. The gap it closes is real and easy to miss: engineering-gate documentation (sprints, STOPs) answers "is the build done," but post-launch the questions become "did we get the signal that justifies the next investment" — a different document shape. Division of labor: `04-ROADMAP` says *what, in what order*; `13-STAGES` says *what has to be true first*; `11-METRICS` holds the numbers both point at. Without it, post-MVP sequencing ends up scattered across roadmap sections marked "not yet folded into a sprint" and strategy notes in the workshop folder — which is exactly the unowned state that erodes.

## 4. The `llm_notes/` working area — proven artifact types

- **Ideas document** (one file, revision-numbered): the ideation corpus. Sections grow by round (schema gaps → domain insights → external research → UX research → synthesis). Every idea gets a stable ID (`A1`, `B3`, `K2`…) for later traceability. Rejected ideas stay in the file under explicit "rejected/parked, with reasons" sections **so they are never re-proposed**. A header changelog records what each revision added.
- **External-model review intake:** when the owner runs the corpus through other models, their outputs land as dated files; the strategist dedupes against the ideas doc and adds a single "intake" section — *accepted items (with credit), rejected items (with reasons)*. Never merge wholesale.
- **Sprint/implementation plans** (dated folder, e.g. `YYMMDD-sprints/`): `00-OVERVIEW.md` (execution rules, global design constraints, dependency map, hard out-of-scope list) + one file per sprint. **Every step tagged with its idea ID** so the owner can strike items line-by-line; the strike-through review doubles as the formal accept/decline pass, logged afterward as a decision table in `03-DECISIONS.md`.
- **Handoff/context-recovery notes:** after any session producing decisions or plans, a dated standalone note captures the state and the pending next action — written so the owner, or any model with zero context, can resume from it alone.
- **Test-findings intake** (when human testing starts): one file, three-line entries (*who / task / what broke or confused*), consumed by the implementer as fix-lists so feedback doesn't die in chat apps.

All of these are temporary by definition. Each artifact has a natural end of life — a sprint plan when the sprint closes, an ideas doc when its items are all dispositioned, an analysis when its intake section lands — at which point it goes through the absorption check (§2) and moves to `zz-backup/`. The workshop should trend toward empty between work cycles.

## 5. Session boot protocol

A fresh session must not read everything, and must not read nothing. Boot order:

1. `README.md` (the index — 30 seconds).
2. `05-CURRENT_PHASE.md` — what's active, what's gated, whether a STOP is in force. **If a STOP is in force, do not build; ask the owner.**
3. `03-DECISIONS.md` — at minimum the most recent entries since the last known state.
4. `07-OPEN_ISSUES.md` — so known problems aren't rediscovered.
5. Then *only* the files relevant to the session's task (`08` for schema work, `09` before writing code, `10`/`11`/`13` for strategy work, the ideas doc for ideation).

Reading all core files is right for a first encounter or a phase-gate review, wasteful for a routine build session. The index and `05` exist precisely so a session can find its footing in two files. This is an economics rule, not just hygiene: every kilobyte of documentation a session loads is context-window cost paid on *every* future iteration, across every model in the workflow. The two levers are load discipline (this protocol, enforced via the README's context-discipline section) and write discipline (§6) — both matter, because a doc set that is individually well-written but collectively heavy still taxes every session.

## 6. Operating rhythm

- **Phase gates with hard STOPs.** Work proceeds in explicitly bounded batches. At each gate: everything verified green, docs updated, then **STOP — nothing further until the owner reviews**. The stop is written into the docs ("awaiting owner review") so a fresh session cannot accidentally continue.
- **One step = one commit = verifiably green.** The implementer never batches unverified work.
- **Append-only discipline:** `03-DECISIONS.md` and `06-ITERATION_LOG.md` are never rewritten, only appended. Superseded decisions get a *new* entry that supersedes, never an edit.
- **Flag, don't decide:** when the implementer hits ambiguity, it logs the question in `07-OPEN_ISSUES.md` with its provisional choice and continues with the least-destructive interpretation. Owner-level questions are punted to the owner explicitly, one at a time.
- **Promote ruthlessly, then archive:** insights born in `llm_notes/` that turn out to be load-bearing (risk items, schema principles, process rules, stage tripwires) get promoted into the numbered docs after owner approval, and the source file then moves to `zz-backup/` — the workshop is not the record, and it should not accumulate.
- **Write lean:** state the decision and the why, link instead of repeating, and let `03`/`06` carry the detail. One fact lives in exactly one file; every other mention is a cross-reference. Verbose docs aren't just slow to read — they are context-window cost billed to every future session.
- **Drift checks at gates:** documentation describing current state (`02`, `08`, `09`) is spot-verified against reality at every phase gate, and carries a "verified as of {date}" line so later sessions know how much to trust it versus re-audit. A doc that says "already verified, treat as source of truth" saves every future session an audit — but only if the claim is dated and true.
- **Growth management for append-only files:** when `03` or `06` outgrows comfortable single-read size, roll the oldest entries up into a dated summary block at the top of the file and move the raw entries to an `archive/` file — summarized, never deleted, with the archive linked. Append-only means nothing is lost, not that files grow forever.
- **No secrets in docs, ever.** Credentials, tokens, and personal data never enter the documentation tree — models will read these files into every future session and may quote them.

## 7. Method principles that earned their place

Principles 1–3 were earned building data products and use that lens as their worked example; translate them to your project's own expensive operations and core assets. Principles 4–7 are universal.

1. **The capture-superset / one-pass principle.** Before any *expensive, hard-to-repeat operation* (field data gathering, user interviews, migrations, vendor negotiations), enumerate everything any *future* feature might need from that operation and capture the superset in one pass. Schema can trail; capture cannot. The checklist for that pass becomes its own operational spec document.
2. **Partial data is the normal state.** Design every surface to render gracefully with most information absent, displaying absence neutrally ("not on file"), never as broken UI or an accusation. Completeness itself can become a ranking/incentive mechanism.
3. **Provenance as a primitive.** Every displayed fact should be able to answer "how do we know this" (declared / documented / measured / editorial + date). Build this in from the first schema, not retrofitted.
4. **Owner expertise is data.** When the owner corrects a plan from domain experience, record the correction *and its reasoning* as a decision, marked owner-decided. Models must not re-argue it later.
5. **Evidence-tagged ideation.** Research rounds (industry studies, competitor scans, academic literature) enter the ideas doc with sources attached, and each finding states what it *changes* in the plan — validation, upgrade, or new item. Research that changes nothing is noted and dropped.
6. **Reject visibly.** An idea considered and rejected is written down with the reason. The most expensive failure mode in multi-model work is the same idea returning every session wearing a new hat.
7. **Traceability over trust.** Plans reference idea IDs; decisions reference alternatives; docs cross-reference by file number. Any claim should be walkable back to its origin without the original chat.

## 8. Bootstrap procedure for a new project

**Session 1 — foundations (owner interview → first docs):**
1. Interview the owner: vision, who it's for, what winning looks like, domain background (record expertise explicitly — it calibrates everything), hard constraints, explicit non-goals, monetization thesis, risk appetite.
2. Extract and confirm the first strategic decisions (D1…Dn) — scope boundaries, stack directions, sequencing calls. Write `03-DECISIONS.md` first; it anchors everything else.
3. Write `01-PRODUCT_SCOPE.md` (including OUT-of-scope) and a skeletal `04-ROADMAP.md` + `05-CURRENT_PHASE.md`.
4. Create `README.md` index + this playbook adapted as `00-DOCUMENTATION_STANDARD.md`. Create empty-but-structured `06`, `07`, `12`.

**Session 2 — system and risk:**
5. Write `02-ARCHITECTURE.md` (target design if greenfield; as-is if existing) and `08-DATA_MODEL.md` for the core asset.
6. Write `10-RISK_REGISTER.md` (business + technical + competitive scan with tripwires) and `11-METRICS.md` (stage definitions, honest probability calibration, numeric triggers).
7. Write `09-CONVENTIONS.md` as soon as the first real technical choices exist — not before.

**Approaching the first launch/MVP gate:**
8. Write `13-STAGES.md`: name the post-MVP stages, give each entry criteria, exit criteria, and kill/pivot tripwires; move any parked/rejected ideas still living in the workshop into its ledger. This is also the moment to sweep `llm_notes/` — absorb or archive everything, so launch starts with an empty workshop and a self-contained numbered set.

**Then the loop:** ideate in `llm_notes/` (ID-tagged ideas doc) → owner reviews/strikes → decision table into `03` → sprint plan folder → implementer executes gate-by-gate → iteration log per session → docs updated at every gate → workshop files absorbed and archived when their cycle closes → repeat. External-model reviews and human testing feed in through their intake patterns (§4).

## 9. Anti-patterns (each of these was learned, not theorized)

- Documentation that describes history instead of current state (except the two append-only logs).
- A single giant document instead of separated concerns — models then update nothing because everything is everywhere.
- Ideas, decisions, and facts mixed in one file with no promotion path.
- "We discussed this in chat" as a storage medium. If it isn't in a file, it didn't happen.
- Sprint plans without item-level IDs — the owner can then only accept/reject wholesale.
- Editing append-only files to "clean them up."
- Letting the implementer redefine scope mid-sprint instead of flagging and continuing.
- Padding the glossary/docs with generic content to look complete — every line must earn its place, because models *will* treat it all as true.
- Skipping the docs update at a gate "just this once" — drift always starts there.
- The workshop becoming the record: strategy notes, staging plans, or owner directives living permanently in `llm_notes/` while the numbered docs merely point at them. If a core doc has to say "see the note in the workshop folder," the promotion step was skipped.
- Roadmaps without stage gates: an ordered post-MVP list ("ads, then affiliate, then direct deals") with no entry/exit evidence criteria. Order without gates means every future session re-derives *when* — that's what `13-STAGES.md` exists for.
- Treating documentation size as free. A history log or reference doc that grows unbounded gets loaded into context windows for years; weight is a recurring cost, managed by the growth-management and write-lean rules in §6.
