# Project Documentation & Planning Playbook

A battle-tested documentation system for running **owner-led, AI-assisted projects** across many sessions and multiple models — without losing context, re-deriving decisions, or silently drifting from prior agreements.

Neither you nor any AI model carries memory across sessions except what is written down. **These files ARE the project's long-term memory.** This repo gives you the complete system: a 14-file structure, role definitions, a session boot protocol, an operating rhythm, and the anti-patterns that were each learned the hard way.

## How to use it

1. Read [`PLAYBOOK.md`](./PLAYBOOK.md) — the full method (~15 min).
2. Copy the [`templates/`](./templates) folder into your project as its docs root.
3. Hand `PLAYBOOK.md` to your model at project start and run the bootstrap procedure (§8). The model builds the system; you answer the owner interview.

## Why the docs are in English (even if you aren't)

Your durable layer — documentation, prompts, tool schemas — should be written in the model's highest-resource language, which for practically every frontier model is English. Two reasons, both measurable:

1. **Token cost.** Tokenizers compress high-resource languages far better. The same content in Turkish, Greek, or Thai can cost 2–15× more tokens than in English ([Petrov et al., NeurIPS 2023](https://arxiv.org/abs/2305.15425)). Documentation is loaded into the context window on *every* session, so this premium is billed forever.
2. **Reliability.** Instruction-following and tool-calling training data is overwhelmingly English, and models internally lean on English as a pivot language ([Wendler et al., ACL 2024](https://arxiv.org/abs/2402.10588)). In agentic runs, per-step reliability compounds: a small per-step degradation becomes a large task-level failure rate over a 20-step chain.

Talk to the model in whatever language you like — but write the layer that persists in English.

## What's inside

```
PLAYBOOK.md        # the full method
templates/         # skeleton versions of all 14 core files + README index
LICENSE            # MIT
```

## License

MIT — use it, adapt it, ship it. Attribution (keeping the copyright notice) is all that's asked.
