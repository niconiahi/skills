---
name: orchestration
description: machina_iuris profile over multi-agent orchestration — orchestrator-workers, file ownership, producer-before-consumer ordering, handoff artifacts, verification, gate placement and batching, breakdown depth and parallel cost, quoted from Anthropic's engineering posts and docs, the parallel-coding-agent papers, the merge-gating tools, Fowler, Parnas and Wake. Use when changing the /implement flow or an agent definition under .claude/agents/, cutting slices, shaping a handoff file between agents, changing how a wave is gated and landed, or grading an orchestration option in a grilling.
---

# Orchestration — machina_iuris profile

The standard, every source's own wording grouped by the decision it rules on, is in [STANDARD.md](./STANDARD.md); read it alongside this file. This file records how the /implement flow, [implement/SKILL.md](../implement/SKILL.md) and the agents under [.claude/agents/](../../agents/), stands against it today, and how an option that changes the flow is graded. Source keys (`MARS`, `CAID`, `PC`, …) are the ones STANDARD.md § Sources fixes.

## The flow is orchestrator-workers

/implement is the orchestrator-workers workflow `BEA` defines: the window dispatches, the slicer decides the subtasks from the specific issue, and one implementer per slice carries each out. Implementers of slices no After line orders run at once, which is sectioning, so every benefit `BEA` grants it rests on those slices being independent.

```
orchestrator   window + slicer          decides subtasks from the reader's ground rows
workers        implementer per slice    sectioning across slices no After line orders
judges         gate per check           separate from the producer
```

## Handoff is an artifact system

Every agent writes its report to the handoff folder and hands back one line naming it, which is the artifact system `MARS` describes: output persisted independently, a lightweight reference passed back. The window relays the line and never the content.

The reader writes `ground.md` as fixed-field rows, a seam row per declaration and a criterion row per behavioural criterion, the structured state `HAR` and `PROMPT` ask for. The slicer cuts from the rows and opens source only at the rows that decide a boundary, the cheap check on arrival `HAR`, `HDA` and `CC-BP` grade apart from rebuilding the artifact; a row the code refutes gains an appended `correction (slicer)` line and is never rewritten.

```
seam       <file>:<line> · <declaration in words> · new | changed | existing · consumed by c<k>, …
criterion  c<k> · <criterion> · writes … · single-point … · new … · consumes …
```

A brief's Ground is the rows its slice touches, copied verbatim with the corrections applied, and no code: the implementer loads the code behind each `file:line` just in time, as `CTX` describes. The slicer fixes the deliverables and leaves every design choice inside a slice to its implementer, which is the constraint `HDA` draws from planners whose granular details cascaded into the implementation.

## A unit owns its files

Two slices can run concurrently when neither reaches the other through After lines, and no two such slices own the same code file, the rule `CC-TEAM` states, "each teammate owns a different set of files", and `CAID` measures, with its numbers and caveats in the next section. A slice may edit a file a slice it reaches owned, since that one merged before it was cut.

## The cut follows independence, wired at a keystone

A slice is one behavioural criterion. Two criteria are one slice when both edit the same existing code file, whichever declarations inside it each one touches. That is the configuration `CAID` measures failing, engineers "assigned different functions within the same file", and the "same-file edits" `CC-TEAM` gives a single session.

```
simpy, 4 engineers, one file each              92.1%
simpy, 8 engineers, functions of events.py     44.3%
```

The measurement is narrower than the rule it backs. It is one case study on one repository, and its two runs differ in team size as well as in sharing, four engineers against eight, so it shows the direction the same-file rule takes, not the size of what it saves; `CC-TEAM` states the rule as practice, with no number behind it.

A criterion that needs only a value of another's output is cut at its own seam and built concurrently over fixture values. Its implementer picks the parameter type from its own use, the order `GO` gives for an interface, "Do not define interfaces before they are used", and the slicer leaves that type unfixed because a planner's wrong granular detail would "cascade into the downstream implementation", as `HDA` warns. The calls that wire the two go to one integration slice in the aggregator, which adapts the producer's output to the consumer's type: the out-hub `COCODER` groups "into a single integration group" and the consumer-facing entry point `KEY` builds last, its latent code "tested to the same degree". That slice is where the risk `COCODER` measures in file-parallel generation lands, files that "frequently violate cross-file type contracts", absorbed once under the integration slice's own tests rather than inside every consumer. A criterion whose test runs another's behaviour end to end is a call, and has that slice in its After line.

```
data   c5 checks the wordings c3 reads   →  1a c3 ∥ 1b c5   2a integration wires c3 → c5
call   c1 serves the row c6 stores       →  c1 after c6
```

A chain of calls is never split into a relay of one agent per link. `CAID` finds "wall-clock runtime is not substantially reduced" when integration "remains sequential and test-gated", and `REIN` finds "transaction cost dominates at very small batches", so splitting buys only a narrower context, at the price of every agent's fixed read.

A single-point file several criteria write is a contract to land before its consumers, the merge order `NPB` gives "so that whoever changes a contract lands before whoever consumes it". The slice that owns it is cut with role `producer` when that frees two or more slices: it lands first, and the other criteria become slices with it in their After line. `COCODER` calls such a file an in-hub and isolates it in a group of its own, off the other groups' critical paths, which backs giving it its own slice; it says nothing about landing it first, which rests on `NPB` alone. Its lines are finished work with their own tests, never a placeholder, as `BBA`, `KEY` and `WS` require of anything on the shared line. Short of two, the criteria sharing it stay one slice, the same-file work `CC-TEAM` gives a single session.

```
collapsed   c4 c9 write 00001_baseline.sql + its golden  →  one slice, serial commits
producer    1a producer writes every baseline line + its own criterion  →  2a, 2b, … after 1a
```

A change to an existing declaration's signature, type or return is the one place the same-file rule would collapse an issue into a single slice spanning the repo, since every caller becomes a file every criterion touches. It is cut as `PC`'s parallel change instead: an expand slice adds the new declarations beside the old, "to support both the old and the new versions", one migrate slice per calling package moves that package's callers and owns only its files, so the migrate slices run concurrently under the ownership rule `CC-TEAM` states, and a contract slice removes the old version "once all usages have been migrated". `PC`'s own downside, that "if the contract phase is not executed you might end up in a worse state than you started", is ruled out by the contract slice being part of the issue, so the issue is not ready until it merges.

```
collapsed   1a c1 c2 c4, 45 files across 8 packages, one implementer, serial commits
parallel    1a expand · 2a … 2f migrate, one package each, concurrent · 3a contract
```

No source measures this cut on agents. Its width is bought with a fixed read per migrate slice, the transaction cost `REIN` warns of, which is why packages whose callers sit in one file share a migrate slice.

## After lines are the schedule

A slice is dispatched the moment every slice in its After line is merged and checked, with no barrier across slices, the synchronous wait `MARS` names as a bottleneck. The id's digit is the slice's depth in the After graph and orders the display only, keeping the schedule apart from the containment hierarchy as `WAKE` (Independent) asks.

Merges onto the issue branch are serialized: one slice is cherry-picked, then checked by a gate agent over its own and every merged slice's narrow tests, and only a PASS releases the next merge. That is the sequential, test-gated integration `CAID` observes in parallel coding and `NPB`'s producer-before-consumer merge order.

## Issues are ordered by consumption alone

Across a wave the unit is an issue, and what orders two issues is consumption: one whose new code uses a symbol the other introduces or changes the contract of waits behind it, the merge order `NPB` gives, "whoever changes a contract lands before whoever consumes it", against the outdated contract `COOP` names. Two issues that only rewrite the same file run in the same wave, and the second to stack rebases onto `main` once the first lands, since `COOP` places merge conflicts in "a spatial coordination problem" apart from the semantic one, and the wave gates test the integrated combination as `NRS` requires.

```
issues   consumes what another introduces or changes   → after it
         same file only                                → same wave, second to stack rebases
slices   same existing file                            → one slice
```

The ownership rule stays at the slice. `CAID`'s same-file failure is one task's module split across engineers, the slices of one issue, and says nothing about independent issues, each of which owns its whole design; `CC-TEAM`'s overwrites come from a shared working tree, which every issue's own worktree removes.

## A wave lands as rolling gated batches

An issue is ready once every slice of it is merged and checked. Whenever no wave gate is running and at least one issue is ready, the window stacks every ready issue onto the `wave` branch, the four gates run once over the stack, and `main` fast-forwards onto the exact commit all four gates passed, which `land` checks against the verdicts the gate recipe records. That is the rule `NRS` states, "automatically maintain a repository of code that always passes all the tests", run as the staging batch `BORS` describes, after which "the main branch gets fast-forwarded to meet the staging branch".

```
ready     every slice merged and checked
batch     no wave gate running, ≥ 1 issue ready → stack every ready issue → gates ∥ once → PASS → land main
```

Both orders `NRS` calls wrong are ruled out. Landing each issue and gating `main` afterwards is "code being accepted before testing (leaving a potentially broken tree)", whose price `TAP`, running its batched suite after submit, states as "no way to pinpoint the cause of a breakage"; landing each issue on its own branch's checks is "tested in isolation and then integrated on the basis of that test".

The batch rolls rather than waits for the whole wave. An issue that becomes ready while the gates run joins the next batch, and a paused or stopped issue never becomes ready and holds nothing back. That is the answer to the regrouping `DORA` names as a pitfall, which "delays the feedback on whether the changes have defects": a batch regroups only issues already ready, while the gates are busy anyway, so no ready issue waits on an unfinished sibling, and the delay left is the remainder of the gate run already going. DORA's page sets no size below which regrouping stops mattering, so the rolling batch shrinks the cost and does not remove it.

A failing gate first reruns once on the same commit, so a flaky test alone never starts a bisection. No source prescribes the single rerun; the one that names "intermittent test failures", `GHMQ`, lets a later passing cumulative build vouch for the group instead. A second FAIL bisects the stack over its prefixes, the gate rerun through each issue in stack order, which is `BORS`'s bisection ("splits the batch into two batches") run over `GHMQ`'s cumulative shape, each entry grouped with the "changes from pull requests ahead of it in the queue".

```
FAIL      rerun the failing gate once on the same commit → FAIL → bisect over stack prefixes
          → land the green prefix → eject the culprit → regate the rest as the next batch
culprit   repaired as a fix rebased onto main → ready again once its fix merges and its check passes
```

The green prefix lands, and the culprit is ejected: `wave` is rebuilt from `main` with every remaining issue but it, and those are regated as the next batch. The culprit goes back to its implementers for repair, as a batch of one failing change in `BORS` "gets kicked back to the creator so they can fix it", on a fix rebased onto `main`, since a culprit that fails only beside the landed prefix and is repaired without it is "tested in isolation and then integrated on the basis of that test", the order `NRS` rules out and as `GHMQ` merges the entries behind a failing one "without pull request #1 included". A green prefix lands only once all four gates passed through it on `wave-bisect`, so `main` holds "the exact contents that were just tested, bit-for-bit" as `BORS` requires. A culprit stacked first lands no prefix and is only ejected, and two failing gates eject each culprit in turn.

One window owns the wave, and after every landing it reruns the snapshot and the tracker to claim the room the landed issues freed, so the flow drains the board instead of waiting on the maintainer to fire again, the continuous batching `BORS` runs; another session waits for the wave to end, the single orchestrator `MARS` favours because agents are "not yet great at coordinating and delegating to other agents in real time". The sources and their grades are in [batched-gate-verification.md](../../../docs/research/batched-gate-verification.md).

## A commit per criterion

A slice lands one commit per behavioural criterion, preceded by at most one enabling commit, which is the few-hours chunk `CI` describes and the three planning levels `WAKE` names: issue, slice, criterion. Producer, integration, expand, migrate and contract are a role on a slice, never a level.

## Producing and judging are separate agents

A gate agent judges each slice check and gate and never fixes; the implementer that wrote the code repairs it, in a fix worktree of its own that merges through the same queue as a slice. That is the separation `HDA` calls "a strong lever" against self-evaluation.

## Vocabulary the sources already own

The words below carry a meaning in the sources that a new term must not collide with.

```
contract    PC: the phase that removes the old interface, after every client migrated
expand      PC: the phase that adds the new interface beside the old one
migrate     PC: the phase that moves every client from the old interface to the new one
keystone    KEY: the consumer-facing entry point, added last to complete a feature
in-hub      COCODER: a widely-depended-upon file, isolated off every group's critical path
out-hub     COCODER: a top-level aggregator, grouped into one final integration unit
horizontal  HW: a work item changing one layer, valuable only once combined with others
```

Landing a new interface before its consumers is `PC`'s expand phase, not its contract phase, and the slice roles `expand`, `migrate` and `contract` carry exactly `PC`'s meanings. "Shim", "weave" and "atom" as planning levels have no primary source.

## Grading an orchestration option

An option that changes the flow is graded under [grilling/SKILL.md](../grilling/SKILL.md) § Weighing the options, standard fit first, against the STANDARD.md section that rules on what the option changes.

```
splitting or merging work across agents     § When multi-agent fits · § Ownership and task boundaries
ordering units, shared files, hubs          § Producer before consumer · § What a shared interface holds
what a first-landed unit may contain        § Unfinished work on the shared line
what one agent writes for the next          § Handoff artifacts · § Verification
adding or removing a planning level         § Breakdown depth and unit size
adding agents, queues or barriers           § Cost
where the gates run, batching, a culprit    § Gate placement · § Cost
```

The sources are thin where /implement is specific. No source measures a producer slice against a collapsed slice on the same task, against existing code, with cherry-pick merging, and no source compares copying against referencing between two pipeline agents. Most parallel-coding numbers are small 2026 arXiv preprints, not peer-reviewed, and `CAID`'s and `COCODER`'s library benchmarks generate code from specifications rather than change an existing repository. The batched-gate sources measure nothing as small as a wave: `BORS` prices bisection only in big-O, `SQ` finds batches "divided and retried frequently" at thousands of commits a day, and none of them gates a batch whose every member already passed its own checks against the same base. `BEA`'s bar, complexity added "only when it demonstrably improves outcomes", makes a measurement on a real issue part of any option that adds structure, which is what a replay arm per [implement/SKILL.md](../implement/SKILL.md) § Replay records.
