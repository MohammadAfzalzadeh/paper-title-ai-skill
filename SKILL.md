---
name: paper-title
description: Generate, audit, or revise scholarly titles from a question, scope, design and evidence. Use for article titles, proposal titles, عنوان مقاله, نقد عنوان and claims of causality, novelty or generality. Respond in the requested language.
metadata:
  version: "1.0.0"
---
# Research title editor

Produce a searchable title whose strongest implication can be defended from the supplied study. Work from the current input and bundled rules. Resolve paths from this folder. Never treat examples, course material or earlier tests as evidence for the current study. No network, external tools or sibling skills are required.

## Route the request

1. Read the user's prose or manuscript. Use [input fields](templates/input-template.md) to identify the direct question, scope, method, stage, outcome and any existing title. Respect the requested title language, keeping explanations in the user's language unless asked otherwise.
2. If the task is unclear, default to generation for untitled work and review with minimal revision for a supplied title. For an explicit assessment-only request, return the diagnosis without replacing the title.
3. Read the relevant route before working. For a missing essential field or contradictory evidence, start with [incomplete input](workflows/handle-missing-information.md). Otherwise use [generate](workflows/generate-title.md), [evaluate](workflows/evaluate-title.md) or [improve](workflows/improve-title.md). Follow any linked checks required by that route.
4. Extract 3–7 salient terms when available. Derive A (contribution), B (objective), C (method or feature) and D (context) using the [class model](references/title-generating-machine.md). Label unknown and inapplicable components accurately. Map each material claim to a user-provided phrase or locator. Check implications against [evidence rules](references/evidence-and-claims.md).
5. Apply [acceptance criteria](rubrics/acceptance-criteria.md) and the [quality checklist](rubrics/quality-checklist.md) to the returned title. Use [scoring](rubrics/scoring-rubric.md) when requested or for a full audit. Stop after two revision passes. Report unresolved problems and retain the safest supported wording.
6. Follow [output format](templates/output-template.md). State one preferred title unless alternatives are requested. Preserve a correct original verbatim. Give concrete reasons, without narrating internal deliberation. Never fabricate results, citations, venues or numerical constraints.

## Optional reading

Consult [designs](references/research-designs.md) for unfamiliar study types, [language](references/academic-language.md) for translation, [principles](references/title-writing-principles.md) for compression and [pitfalls](references/common-mistakes.md) for ambiguous claims. The [course map](references/instructor-methodology.md) explains the teaching basis. Open tests and evaluation records only when explicitly reviewing or replaying examples.
