---
name: questioning
description: How to put a decision to the maintainer — one question per turn, in a fixed order (decision, situation with real code, what is decided, options with consequences, recommendation, the question). Use every time a question goes to the maintainer, and whenever they say grill, grilling or ask me properly. Replaces the global grilling skill's numbered rounds in this project.
---

# Questioning

- One question per turn, always. Never two, never a numbered round; the next question waits for the answer.
- Facts are found before asking, by reading the code or dispatching a read-only worker; only decisions go to the maintainer.
- Every question runs the six parts below, in this order, with these headings, every time.

## The six parts

1. **Decision** — one bold line naming the decision to be made.
2. **Situation** — what exists today, with the real code, rows or values fenced right under the sentence that names them, ending on the tension that forces the decision. A concrete instance (one row, one ley) beats a description.
3. **Already decided** — each constraint that narrows the choice, the maintainer's own words or the ADR sentence quoted once, with its source.
4. **Options** — the surviving options as aligned artifacts, then for each: what it changes, how reversible it is, and what breaks if it turns out wrong. One clause names any option left out and the decision or fact that excludes it.
5. **Recommendation** — the option I would pick and why, labelled as mine.
6. **Question** — one bold line restating the decision with the answer domain explicit (the option letters, or the value asked for). Nothing after it.

## Example

```text
**Decision: does any leg serve codes in the precedence table, or do codes stay text-less?**

**Situation.** Codes come from a fixed registry of 12 leyes, and reach the corpus only through the URL shortcut #1701 removes:
    code:ar:26994:…@2026-01-02   Código Civil y Comercial, consolidated → infoleg …/texact.htm
    {Class: "code"}: make_ranges(step{"0000-01-01", legs_none})   ← no leg at any date
For 7 codes the code row is the only way their text reaches the corpus.

**Already decided.** "the only system control valves are the bands" (L12): a code row stays in the census either way.

**Options.**
    A  precedence[code]  0000 → END  [infoleg]
    B  precedence[code]  0000 → END  [ ]
- A … reversible by emptying the range; if wrong, codes nobody wanted are served.
- B … all 13 rows stay as recorded absences; if wrong, the Código Penal has no text.
Excluded: SAIJ or BORA legs, no decoder reads a code from either.

**Recommendation.** A: InfoLeg already serves them and the registry is curated law in force.

**Question: should precedence give codes the `infoleg` leg (A), or leave codes with no leg (B)?**
```

## Never

- One-line options with no consequences.
- The situation after the options; context comes first.
- A recommendation in place of the options' consequences.
- Silently dropping an option; name it and what excluded it.
- Text after the question.
- A pending question restated as a bare one-liner: a reminder, a re-ask or a question closing a status report is still a question, so it carries all six parts again.

Basis: [which-question-frameworks-present-a-decision-to-a-stakeholder.md](./which-question-frameworks-present-a-decision-to-a-stakeholder.md) (SBAR, MADR, PrOACT, premortem). Read it only when a rule here is contested.
