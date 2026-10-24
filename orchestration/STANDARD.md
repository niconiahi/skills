# Orchestration — the standard

This file carries **source material only**: what the published guidance on multi-agent systems, work breakdown, interface-first decomposition and merge gating says, in its own wording, with no repo decision. How the /implement flow applies it lives in [SKILL.md](./SKILL.md). Every quote was fetched 2026-10-17 and is copied verbatim from the research notes that hold its full context: [agent-orchestration-sources.md](../../../docs/research/agent-orchestration-sources.md), [agent-context-handoff.md](../../../docs/research/agent-context-handoff.md), [parallel-coding-agents.md](../../../docs/research/parallel-coding-agents.md), [contract-first-decomposition.md](../../../docs/research/contract-first-decomposition.md), [work-breakdown-slicing.md](../../../docs/research/work-breakdown-slicing.md) and [batched-gate-verification.md](../../../docs/research/batched-gate-verification.md).

## Sources

The keys below are how [SKILL.md](./SKILL.md) and a grilling question cite a passage.

```
MARS      Anthropic, How we built our multi-agent research system      anthropic.com/engineering/multi-agent-research-system
BEA       Anthropic, Building effective agents                         anthropic.com/engineering/building-effective-agents
CTX       Anthropic, Effective context engineering for AI agents       anthropic.com/engineering/effective-context-engineering-for-ai-agents
HAR       Anthropic, Effective harnesses for long-running agents       anthropic.com/engineering/effective-harnesses-for-long-running-agents
HDA       Anthropic, Harness design for long-running application dev   anthropic.com/engineering/harness-design-long-running-apps
TOOLS     Anthropic, Writing effective tools for agents                anthropic.com/engineering/writing-tools-for-agents
CCC       Anthropic, Building a C compiler with parallel Claudes       anthropic.com/engineering/building-c-compiler
SCI       Anthropic, Long-running Claude for scientific computing      anthropic.com/research/long-running-Claude
CC-SUB    Claude Code docs, Create custom subagents                    code.claude.com/docs/en/sub-agents
CC-TEAM   Claude Code docs, Agent teams                                code.claude.com/docs/en/agent-teams
CC-BP     Claude Code docs, Best practices                             code.claude.com/docs/en/best-practices
PROMPT    Claude platform docs, Prompting best practices               platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
COOP      Khatua, Zhu et al., CooperBench                              arxiv.org/abs/2601.13295
CAID      Geng et al., CAID                                            arxiv.org/abs/2603.21489
COCODER   Nie, Chandra et al., Co-Coder                                arxiv.org/abs/2606.00953
NPB       Muku, NP-Bench                                               arxiv.org/abs/2610.07261
STALE     Xia, Wu and Park, stale                                      arxiv.org/abs/2609.25396
METAGPT   Hong et al., MetaGPT                                         arxiv.org/abs/2308.00352
PC        Fowler (Sato), ParallelChange                                martinfowler.com/bliki/ParallelChange.html
BBA       Fowler, BranchByAbstraction; Hammant                         martinfowler.com/bliki/BranchByAbstraction.html · trunkbaseddevelopment.com/branch-by-abstraction
KEY       Fowler, KeystoneInterface                                    martinfowler.com/bliki/KeystoneInterface.html
PUB       Fowler, PublishedInterface                                   martinfowler.com/bliki/PublishedInterface.html
WS        Cockburn, Walking skeleton (Wayback 2015-02-13)              web.archive.org/web/20150213112042/http://alistair.cockburn.us/Walking+skeleton
MIK       Ellnestam and Brolund, The Mikado Method ch. 1               manning.com (chapter 1 PDF)
PARNAS    Parnas 1972, On the Criteria … Decomposing Systems           doi.org/10.1145/361598.361623
MEYER     Meyer 1992, Applying "Design by Contract"; Eiffel I2E        se.inf.ethz.ch/~meyer/publications/computer/contract.pdf
GO        Go wiki CodeReviewComments; Effective Go                     go.dev/wiki/CodeReviewComments · go.dev/doc/effective_go
WAKE      Wake, INVEST; Independent; Small–Scalable                    xp123.com
HW        Lawrence and Green, Guide to Splitting User Stories          humanizingwork.com/the-humanizing-work-guide-to-splitting-user-stories
PMI       Norman et al. 2006, PMI WBS Practice Standard paper          pmi.org/learning/library/practice-standard-work-breakdown-structures-8063
REIN      Reinertsen, Is One-Piece Flow the Lower Limit                reinertsenassociates.com
DORA      DORA, Working in small batches; Trunk-based development      dora.dev/capabilities
CI        Fowler, Continuous Integration                               martinfowler.com/articles/continuousIntegration.html
NRS       Hoare, "not rocket science" (Wayback 2024-12-31)             web.archive.org/web/20241231195947/https://graydon2.dreamwidth.org/1597.html
BORS      bors-ng README; bors documentation                           github.com/bors-ng/bors-ng/blob/master/README.md · bors.tech/documentation
GHMQ      GitHub docs, Managing a merge queue; Merging a PR with one   docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue · docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/merging-a-pull-request-with-a-merge-queue
TAP       Memon et al. 2017, Taming Google-Scale Continuous Testing    static.googleusercontent.com/media/research.google.com/en//pubs/archive/45861.pdf
SQ        Ananthanarayanan et al. 2019, Keeping Master Green at Scale  dl.acm.org/doi/10.1145/3302424.3303970
```

## When multi-agent fits

The sources grant parallel agents a benefit only on independent work, and name dependency and shared context as the condition that defeats them.

> Sectioning: Breaking a task into independent subtasks run in parallel. (BEA)

> Parallelization is effective when the divided subtasks can be parallelized for speed, or when multiple perspectives or attempts are needed for higher confidence results. For complex tasks with multiple considerations, LLMs generally perform better when each consideration is handled by a separate LLM call, allowing focused attention on each specific aspect. (BEA)

> In the orchestrator-workers workflow, a central LLM dynamically breaks down tasks, delegates them to worker LLMs, and synthesizes their results. (BEA)

> Further, some domains that require all agents to share the same context or involve many dependencies between agents are not a good fit for multi-agent systems today. For instance, most coding tasks involve fewer truly parallelizable tasks than research, and LLM agents are not yet great at coordinating and delegating to other agents in real time. (MARS)

> Agent teams add coordination overhead and use significantly more tokens than a single session. They work best when teammates can operate independently. For sequential tasks, same-file edits, or work with many dependencies, a single session or subagents are more effective. (CC-TEAM)

> A Boltzmann solver, on the other hand, is a deeply coupled pipeline … which may be better suited to a single agent working sequentially, spawning subagents as needed (SCI)

> Evaluating state-of-the-art coding agents, we observe the curse of coordination: agents achieve on average 30% lower success rates when working together compared to performing both tasks individually. (COOP)

> when a project exhibits near-complete coupling (i.e., almost every file depends on almost every other), the partition algorithm produces a single group, and execution degrades to sequential. (COCODER)

## Ownership and task boundaries

A parallel unit owns its files; shared ownership is where overwrites, drift and duplicated work come from.

> Each subagent needs an objective, an output format, guidance on the tools and sources to use, and clear task boundaries. Without detailed task descriptions, agents duplicate work, leave gaps, or fail to find necessary information. (MARS)

> Two teammates editing the same file leads to overwrites. Break the work so each teammate owns a different set of files. (CC-TEAM)

> For N = 8 … Multiple engineers are assigned different functions within the same file (notably events.py), creating overlapping write regions within a shared module. While these edits are logically separable at the function level, they introduce integration risk at the file level. … This fragmentation of responsibility prevents clean consolidation and ultimately limits performance to 44.3%. (CAID; the four-engineer run, one file each, reaches 92.1%)

> Merge conflicts are fundamentally a spatial coordination problem: agents must agree on who edits which lines. … However, task success requires semantic coordination: understanding what to implement, not just where (COOP)

> In the blind condition, GPT-5.5 produced interference in 105/108 runs (97%), with failures on all 12 helpers despite clean textual merges. (STALE; the authors add that "the constructed failure rates do not estimate how often these problems occur in practice")

## Producer before consumer

Where units share an interface, the sources land the producer first and the consumers after it, and isolate widely-depended-upon files off every group's critical path.

> order the merges along the producer → consumer dependency graph so that whoever changes a contract lands before whoever consumes it. (NPB)

> The planner lifts clean-integration from 1/9 to 9/9 scenarios and cuts merge conflicts from 13 to 0 … the clean-integration rate rises from 0 (no coordination and reactive detection) to 1.0 on a frontier model (NPB; scopes hand-seeded, five-run pilots)

> Vertices v_i with high in-degree are widely depended-upon utilities (constants, shared schemas, exception hierarchies), which we call in-hubs … Singleton-isolating each in-hub therefore leaves C(P) essentially unchanged but lifts v_i off every group's critical path. (COCODER, abridged from its math markup)

> Grouping all out-hubs into a single integration group concentrates this late-stage serialization at one agent without polluting the critical paths of the cohesive groups. (COCODER)

> Ambiguity about a changing interface leaves one agent implementing against an outdated contract. (COOP)

> The structured PRD is then passed to the Architect, who translates the requirements into system design components, such as File Lists, Data Structures, and Interface Definitions. (METAGPT)

> Parallel change, also known as expand and contract, is a pattern to implement backward-incompatible changes to an interface in a safe manner, by breaking the change into three distinct phases: expand, migrate, and contract. (PC)

> In the expand phase you augment the interface to support both the old and the new versions. … Once all usages have been migrated to the new version, you perform the contract phase to remove the old version (PC)

> By building the consumer's interface last, and keeping it simple, we can build and integrate even large features in small chunks. (KEY)

## What a shared interface holds

The interface fixed first is the set of decisions that affect more than one unit, with semantics attached; a shared data layout is the expensive kind.

> The modularizations include the design decisions which must be made before the work on independent modules can begin. … in all cases the intention is to describe all "system level" decisions (i.e. decisions which affect more than one module). (PARNAS)

> In the second modularization the interfaces are more abstract; they consist primarily in the function names and the numbers and types of the parameters. These are relatively simple decisions and the independent development of modules should begin much earlier. (PARNAS)

> A data structure, its internal linkings, accessing procedures and modifying procedures are part of a single module. They are not shared by many modules as is conventionally done. (PARNAS)

> This enables you, as a designer, to attach precise semantics to a module at the design stage long before you will make any implementation choices. (MEYER, Eiffel I2E on deferred routines)

> Do not define interfaces before they are used: without a realistic example of usage, it is too difficult to see whether an interface is even necessary, let alone what methods it ought to contain. (GO, CodeReviewComments)

> The reason is that with a non-published interface you can change it and update the calling code since it is all within a single code base. (PUB)

> File-based Parallel increases cost by 60% ($1.65 vs. $1.03) relative to Sequential yet gains only 3.2% in pass rate, since concurrently generated files frequently violate cross-file type contracts, leading to expensive yet unproductive iterations. (COCODER)

## Unfinished work on the shared line

Every integration source requires the shared line to build and run correctly at each step; none endorses a panicking placeholder.

> Ensure that the system builds and runs correctly at all times, so you can continue to use Continuous Delivery while you are doing the replacement. (BBA)

> Introduce an abstraction around the code that is to be replaced, and commit that for all to see. If needed, this can take multiple commits. None of those are allowed to break the build (BBA, Hammant)

> The latent code does need to be tested to the same degree of confidence that it would be if it were active. (KEY)

> the question there is, "what is the (actually or nearly) empty behavior of each component so you can connect them. (WS)

> A walking skeleton, on the other hand, is permanent code, built with production coding habits, regression tests, and is intended to grow with the system. (WS)

> In general, commit if all the following are true: The code compiles. The tests run. The product is all good. The changes make sense to check in. (MIK)

> This is only an example but real library functions should avoid panic. (GO, Effective Go)

> The downside of using parallel change is that during the migrate phase the supplier has to support two different versions … If the contract phase is not executed you might end up in a worse state than you started, therefore you need discipline to finish the transition successfully. (PC)

## Handoff artifacts

Agents hand state through files, referenced by lightweight identifiers, structured where they carry state, complete enough that the next agent picks up cleanly.

> Rather than requiring subagents to communicate everything through the lead agent, implement artifact systems where specialized agents can create outputs that persist independently. Subagents call tools to store their work in external systems, then pass lightweight references back to the coordinator. This prevents information loss during multi-stage processing and reduces token overhead from copying large outputs through conversation history. (MARS)

> good context engineering means finding the smallest possible set of high-signal tokens that maximize the likelihood of some desired outcome. (CTX)

> Rather than pre-processing all relevant data up front, agents built with the "just in time" approach maintain lightweight identifiers (file paths, stored queries, web links, etc.) and use these references to dynamically load data into context at runtime using tools. (CTX)

> In certain settings, the most effective agents might employ a hybrid strategy, retrieving some data up front for speed, and pursuing further autonomous exploration at its discretion. (CTX)

> Start by maximizing recall to ensure your compaction prompt captures every relevant piece of information from the trace, then iterate to improve precision by eliminating superfluous content. (CTX)

> A reset provides a clean slate, at the cost of the handoff artifact having enough state for the next agent to pick up the work cleanly. (HDA)

> Communication was handled via files: one agent would write a file, another agent would read it and respond either within that file or with a new file that the previous agent would read in turn. (HDA)

> if the planner tried to specify granular technical details upfront and got something wrong, the errors in the spec would cascade into the downstream implementation. It seemed smarter to constrain the agents on the deliverables to be produced and let them figure out the path as they worked. (HDA)

> After some experimentation, we landed on using JSON for this, as the model is less likely to inappropriately change or overwrite JSON files compared to Markdown files. (HAR)

> Use structured formats for state data … Use unstructured text for progress notes (PROMPT)

> Each subagent starts with a fresh, isolated context window. … Claude composes a delegation message that summarizes the task, and the subagent works from there. (CC-SUB)

## Verification

The agent that produced a result is a poor judge of it; the next agent checks the inherited state cheaply on arrival instead of trusting or rebuilding it.

> When asked to evaluate work they've produced, agents tend to respond by confidently praising the work—even when, to a human observer, the quality is obviously mediocre. (HDA)

> Separating the agent doing the work from the agent judging it proves to be a strong lever to address this issue. (HDA)

> Start the session by reading the progress notes file and git commit logs, and run a basic test on the development server to catch any undocumented bugs. (HAR)

> A reviewer running in a fresh subagent context sees only the diff and the criteria you give it, not the reasoning that produced the change, so it evaluates the result on its own terms. (CC-BP)

> every component in a harness encodes an assumption about what the model can't do on its own, and those assumptions are worth stress testing (HDA)

## Gate placement

Every source that owns a merge-gating tool tests the integrated combination before the main line moves, and the batching ones split a failing batch to find the change that broke it.

> The Not Rocket Science Rule Of Software Engineering: automatically maintain a repository of code that always passes all the tests (NRS)

> That is, everywhere I saw "continuous integration" in practice, it was being done in the wrong order: code being accepted before testing (leaving a potentially broken tree), or tested in isolation and then integrated on the basis of that test (with no guarantee that the integrated combination works). (NRS)

> It tests that temporary revision and advances your integration branch to point to the integration revision if and only if the tests pass. If the tests fail, the integration revision is discarded and a comment in the pull request is left showing the failures. (NRS)

> Trunk is never broken. […] It does mean that your integration cycle time is bounded by your test cycle time, and it means that some changes take a number of attempts to integrate (NRS)

> Based on the assumption that the tests usually pass once they're r+-ed, bors actually tests them in batches (and bisects if a batch fails). (BORS)

> To run a batch, bors creates a merge commit, merging the main branch with all the pull requests that make up the batch. Instead of pushing the merge commit immediately, however, it will instead push it to the `staging` branch. (BORS)

> If the build passes, the main branch gets fast-forwarded to meet the staging branch. Since the main branch contains the exact contents that were just tested, bit-for-bit, it's not broken. (at least, not in any way that the automated tests are able to detect) (BORS)

> If the build fails, bors will follow a strategy called "bisecting". Namely, it splits the batch into two batches, and pushes those to the queue. (BORS)

> When a batch cannot be bisected (because it only contains one PR), it gets kicked back to the creator so they can fix it. (BORS)

> A merge queue helps increase velocity by automating pull request merges into a busy branch and ensuring the branch is never broken by incompatible changes. (GHMQ)

> When a pull request is added to the merge queue, the changes in the pull request are grouped into a merge_group with the latest version of the base_branch as well as changes from pull requests ahead of it in the queue. (GHMQ)

> When the GitHub API receives a failing status for main/pr-1, the merge queue automatically removes pull request #1 from the merge queue. When the GitHub API receives successful CI responses for merge_group branch main/pr-2, the temporary branch main/pr-2 will be merged in to the target branch without pull request #1 included. (GHMQ)

> Leaving this checkbox unselected can be useful if you have intermittent test failures, but don't want false negatives to hold up the queue. (GHMQ, on "Only merge non-failing pull requests")

> because TAP does not run each affected target at each CL, we have no way to pinpoint the cause of a breakage or fix. (TAP, which runs its batched suite after submit)

> As the batch size grows, which is the case when there are thousands of commits every day, the probability of failure (e.g., due to a conflict) increases significantly. This leads to batches getting divided and retried frequently. (SQ)

## Breakdown depth and unit size

The sources want vertical units of hours to days, three planning levels, and the schedule kept apart from the containment hierarchy.

> When we split a story, we're serving up only part of that cake. We want to give the customer the essence of the whole cake, and the best way is to slice vertically through the layers. (WAKE, INVEST)

> This is in contrast with a horizontal slice, which refers to a work item representing changes to one component or architectural layer that will need to be combined with changes to other components or layers to have observable value to users. (HW)

> It's helpful to think about stories at three levels: high, medium, and low. (WAKE, Small–Scalable)

> I like Jeff Patton's analogy of overly-atomized stories as a bag of leaves, stripped of structure and burying you in details. How can you deal with too-small stories? Merge them. (WAKE, Small–Scalable)

> The biggest caveat about a hierarchical decomposition is that while it's a helpful strategy for organizing and understanding a large set of stories, it doesn't make a good scheduling strategy. (WAKE, Independent)

> The rule applies at all levels within the hierarchy: the sum of the work at the "child" level must equal 100% of the work represented by the "parent" (PMI)

> We can't always achieve this; once in a while we may say things like "3 points for the first report, then 1 point for each of the others." (WAKE, INVEST)

> Just right: self-contained units that produce a clear deliverable, such as a function, a test file, or a review (CC-TEAM)

> Frequent commits encourage developers to break down their work into small chunks of a few hours each. (CI)

> Any batch of code that takes longer than a week to complete and check is too big. (DORA)

## Cost

Parallel agents spend tokens and transaction cost, and the sources set the bar for added structure at a measured improvement.

> In our data, agents typically use about 4× more tokens than chat interactions, and multi-agent systems use about 15× more tokens than chats. (MARS)

> Currently, our lead agents execute subagents synchronously, waiting for each set of subagents to complete before proceeding. This simplifies coordination, but creates bottlenecks in the information flow between agents. (MARS)

> In our experiments, multi-agent execution consistently incurs higher API cost than single-agent baselines, and wall-clock runtime is not substantially reduced despite parallel execution. … while engineers operate concurrently, integration remains sequential and test-gated, limiting end-to-end acceleration. (CAID)

> It rarely makes sense to transfer single dimensions because transaction cost dominates at very small batches and the value of receiving an isolated dimension is often quite small. (REIN)

> Working in small batches but then regrouping the batches before sending them downstream for testing or release. Regrouping work in this way delays the feedback on whether the changes have defects, and whether your users and your organization agree the changes were the right thing to build in the first place. (DORA, a named pitfall)

> To repeat: you should consider adding complexity only when it demonstrably improves outcomes. (BEA)
