# Task Instruction Template

Every task dispatched to an external model, harness or agent carries this spec. The dispatcher owns decomposition, specification and acceptance; executors own execution.

## Template

```
## Outcome
One sentence: what "done" looks like, in the requester's terms.

## Inputs
Exact files, links, identifiers and prior decisions the executor needs.
Nothing the executor must guess; nothing irrelevant to leak.

## Constraints
- Scope limits and explicit non-goals
- Attempt limits and stop conditions (rate limits, locks, denials are terminal for the attempt)
- Red lines: what must never happen (publish, pay, delete, contact people) without separate approval

## Acceptance criteria
- Checkable statements, each decidable without taste:
  counts, figures, formats, coverage (e.g. "109/109 paragraphs present, 18/18 images embedded")
- What evidence the executor must return (artifact path, log, screenshot, source links)

## Cost
Expected model/tool cost and time budget. Cheap verification before expensive generation.

## Report format
What was done, what was verified, what remains unresolved — stated separately.
A completed step is not a completed task.
```

## Rules

- Preserve the requester's boundary between checking, preparing and committing. Reaching a page is a prerequisite, not the work requested on it.
- Carry forward attempt limits across retries; a new task does not reset them.
- If the outcome of an irreversible action is unknown, establish whether it took effect before repeating it.
- The executor's report is evidence, not proof. Acceptance re-checks the decisive claims independently.
