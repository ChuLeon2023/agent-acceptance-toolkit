# agent-acceptance-toolkit

Checklists from a working multi-agent production system: how to dispatch tasks to AI agents and *verify* what comes back, instead of trusting it.

The premise: when every agent can produce, production stops being the bottleneck — verification becomes the bottleneck. These checklists are distilled from a working multi-agent collaboration (a personal agent dispatching to external models and harnesses, with a second long-lived agent handling repetitive research), written down so the practice can be inspected and reused.

## What's inside

- **`task-instruction-template.md`** — the spec every dispatched task carries: outcome, inputs, constraints, acceptance criteria, cost and red lines. The dispatcher writes instructions and runs acceptance; executors execute.
- **`mechanical-acceptance-checklist.md`** — number-level and paragraph-level verification for agent output: counts that must match, figures that must reconcile, claims that must trace to a primary source. Includes the rule that an impossible figure stops the line — never write it down and fix it later.
- **`medium-adaptation-checklist.md`** — for content that changes medium (text → audio, video → subtitles, article → post): visual information must be converted into what ears or players can actually receive — tables become spoken sequences, image-internal text gets read in, subtitles respect reading speed (CPS) and player control safe areas.

## Principles

1. **Acceptance is a separate job from execution.** The agent that produces never grades its own work.
2. **Verify against the source, not the summary.** Terms, prices, eligibility and figures are checked against primary text before they are believed.
3. **Progress counts only when written down.** A claim of completion without an artifact or a log entry is not completion.
4. **Adaptation is translation between media, not reformatting.** Moving text into a new container without converting how information is received is shipping, not adapting.

## License

MIT
