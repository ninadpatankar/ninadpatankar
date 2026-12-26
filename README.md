# Hey, I'm Ninad. ☕

**I build small AI tools that make permissions, evidence and failure modes easier to inspect.**

I'm an AI enthusiast, a curious builder and a lifelong learner. I have a bad habit of asking one more question when something already seems to work. How does an agent know what it can do? What happens when two systems disagree? And how do we know an answer is actually correct rather than merely convincing?

**[Start with the projects](#open-workbench)** · [Watch the introduction](#intro-film) · [How I build](#how-i-like-to-build)

![AI-assisted illustrated portrait of Ninad Patankar in his workshop: A little chaos. A lot of chai.](assets/chaos-and-chai-portrait.webp)

<div align="center">

[LinkedIn](https://www.linkedin.com/in/patankarninad) &nbsp;·&nbsp; [X @chaosandchaii](https://x.com/chaosandchaii) &nbsp;·&nbsp; [Say hello](mailto:patankar.ninad@gmail.com)

</div>

Nearly two decades around software, data systems and developer platforms have taught me to enjoy the things beneath the interface: APIs, boundaries, failure modes, and that satisfying moment when a complicated system becomes understandable. These days, I turn those questions into original, small experiments with AI-assisted engineering.

My other ingredients are detective stories, chai, and a frankly ridiculous enthusiasm for cheese names. If you've spotted the pattern in my repositories, now you know. 🧀

## Open workbench

Five original, human-directed, AI-assisted local prototypes. Each has an inspectable synthetic fixture and an explicit limit. No live integrations or production adoption claimed.

- [CurdLatch](https://github.com/ninadpatankar/curdlatch) — agent handoff rules; rejects an unapproved simulated send.
- [WheyWitness](https://github.com/ninadpatankar/wheywitness) — deterministic API/MCP fixture gate; a required check blocks release.
- [CheddarSeal](https://github.com/ninadpatankar/cheddarseal) — local skill manifest inspector; flags declared permissions outside its policy.
- [Wire Preflight](https://github.com/ninadpatankar/wire-preflight) — hypothetical conflicting payment instructions; HOLD instead of guessing.
- [CurdCompare](https://github.com/ninadpatankar/curdcompare) — fictional quote comparison; holds incomplete offers.

[See the evidence and commands below](#project-case-studies).

<a name="intro-film"></a>

## Who am I? A little chaos, a lot of chai.

[![Watch Ninad's 71-second visual introduction: personal story and five real synthetic project demonstrations](assets/intro-poster.jpg)](assets/intro.mp4)

[▶ Open or download the introduction](assets/intro.mp4) · Silent, text-led, 71.5 seconds · [Read the story](#from-systems-to-agents)

This is an AI-assisted visual introduction, not footage of me speaking. It includes a real portrait, original illustration and selected results from local synthetic demonstrations.

<details>
<summary>Read the complete video text alternative</summary>

A little chaos. A lot of chai. Meet Ninad Patankar: curious human, AI builder, lifelong learner. Good mysteries, good chai, how things work, and cheese as a debugging companion. Different chapters, same curiosity: software foundations (2006–2010), cloud and data platforms (2010–2020), developer ecosystems (2020 onward). The workshop is always evolving: he explores MCP, A2A, Rust and repeatable evals. Five human-directed, AI-assisted prototypes are shown with synthetic evidence: CurdLatch completes two tasks and denies an unapproved send; WheyWitness blocks on a required assertion; CheddarSeal flags three errors and three warnings; Wire Preflight holds a purpose mismatch instead of guessing; CurdCompare ranks two comparable fictional quotes and holds one incomplete offer. See the five project cards and their repositories for enlarged readable output, exact commands and full evidence. Questions become experiments: ask, build, test, learn. Not every idea needs to become a product. Still learning, still building; let's build something interesting.

</details>

## Project case studies

### 01. CurdLatch — Who gets to act?

Imagine asking one AI assistant to research a topic, another to write a response, and a third to send it. Who can authorize that send? What information may the next agent inherit? If the draft changes, should the old approval still count?

**How I think.** A smarter orchestrator alone doesn't solve the authority problem. The right to perform a task should be as explicit as the task itself. Permission to do one thing should not automatically grant permission to do everything downstream.

**My experiment.** CurdLatch is a local broker that checks named capabilities, declared data boundaries, exact actions and task approvals. It records task relationships and metadata in a hash-chained SQLite ledger, then gives you a reason for each allow or deny result. The sample workflow deliberately denies a simulated send while earlier tasks complete.

[![CurdLatch synthetic fixture: task-1 and task-2 completed; task-3 denied, exact approval required](assets/proof/curdlatch.svg)](https://github.com/ninadpatankar/curdlatch#60-second-demo)

**Observed result:** Two tasks completed; the third was denied because exact approval was missing. Expected exit: 2.

After following the linked repository setup instructions, use a fresh disposable demo database, then run:

```bash
python -m curdlatch run --policy examples/policy.json --plan examples/plan.json --db demo.db
```

[Source](https://github.com/ninadpatankar/curdlatch) · [Runnable demo](https://github.com/ninadpatankar/curdlatch#60-second-demo) · [Architecture](https://github.com/ninadpatankar/curdlatch#architecture) · [Checked revision](https://github.com/ninadpatankar/curdlatch/commit/2e6ef5a77b5c7bfe46f578751a54d1de7e797d0f) · [CI](https://github.com/ninadpatankar/curdlatch/actions/runs/51676853148)

*Local simulation only, not a live integration or production security boundary.*

### 02. WheyWitness — Can we trust the green light?

A tool returned HTTP 200. The agent says it succeeded. The dashboard looks green. But an expected field disappeared, a type changed, or an error was hiding in the response. Yesterday's successful demo cannot prove today's contract holds.

**How I think.** Quality should be a set of explicit and reproducible statements, not a reassuring percentage. A mandatory requirement should not disappear into an average.

**My experiment.** WheyWitness evaluates assertions against recorded synthetic HTTP or MCP fixtures, produces a deterministic gate decision and minimizes raw response data. If a required assertion fails, the release-check example blocks even when the overall passing threshold would otherwise allow it. No model is needed to decide whether the fixture satisfies the assertion.

[![WheyWitness synthetic check: breaking-contract failed, one required failure, decision BLOCK](assets/proof/wheywitness.svg)](https://github.com/ninadpatankar/wheywitness#example-suite)

**Observed result:** One required check failed; the release gate returned BLOCK. Expected exit: 1.

After following the linked repository setup instructions, run:

```bash
python -m wheywitness examples/block.json
```

[Source](https://github.com/ninadpatankar/wheywitness) · [Example suite](https://github.com/ninadpatankar/wheywitness#example-suite) · [Checked revision](https://github.com/ninadpatankar/wheywitness/commit/6934656035c55e3fc7c3b11521afeca073167b56) · [CI](https://github.com/ninadpatankar/wheywitness/actions/runs/51677752421)

*Recorded fixtures, not live endpoint health or model safety.*

### 03. CheddarSeal — Read the label before installing

Skills and plugins are becoming another layer of the agent ecosystem. An exciting new package can also declare broad permissions, reference missing files or contain surprising instructions. Installation is a bad moment to discover that its expectations do not match yours.

**How I think.** A declared permission and an effective runtime capability are different things. A static checker should show that distinction, not conceal uncertainty behind a magic safety score.

**My experiment.** CheddarSeal inspects a local skill directory without executing its code. It checks frontmatter, local links, declared tools and permissions, and a narrow set of instruction patterns against an explicit policy. A digest ties the report to the scanned content. The risky sample deliberately violates the local-only allowlist.

[![CheddarSeal synthetic skill: tools and permissions outside allowlist, traversal path; three errors and three warnings](assets/proof/cheddarseal.svg)](https://github.com/ninadpatankar/cheddarseal#checks)

**Observed result:** Three errors and three warnings, including tools and permissions outside the configured allowlist and an absolute/traversal path. Expected exit: 1.

After following the linked repository setup instructions, run:

```bash
python -m cheddarseal examples/risky --policy examples/local-only.toml --strict
```

[Source](https://github.com/ninadpatankar/cheddarseal) · [Checks and examples](https://github.com/ninadpatankar/cheddarseal#checks) · [Checked revision](https://github.com/ninadpatankar/cheddarseal/commit/b86ee2b6d14af97244912f6ab7da6d6345077104) · [CI](https://github.com/ninadpatankar/cheddarseal/actions/runs/51693336720)

*Static analysis only; not a sandbox or proof that a skill is safe.*

### 04. Wire Preflight — Make the unknowns visible

Instructions for an international transfer can disagree: payment-purpose choices, supporting documents, exchange rates or fees. Selecting the closest option or guessing the missing value may make the form look complete without resolving the underlying uncertainty.

**How I think.** The answer isn't an agent confidently making a high-stakes decision. It's a preflight check that tells the human which questions still need answers.

**My experiment.** Wire Preflight holds incomplete or conflicting synthetic instructions, compares declared purpose codes and models example fees using decimal arithmetic. It distinguishes confirmations supplied by a human from facts that the program can calculate. An intentionally mismatched example produces HOLD rather than guessing.

[![Wire Preflight fictional data: HOLD; receiver-expected code not among supplied sender options](assets/proof/wire-preflight.svg)](https://github.com/ninadpatankar/wire-preflight#quick-start)

**Observed result:** Synthetic purpose-code mismatch returned HOLD. Expected exit: 1.

After following the linked repository setup instructions, run:

```bash
python -m wirepreflight examples/blocked.json
```

[Source](https://github.com/ninadpatankar/wire-preflight) · [Fictional examples](https://github.com/ninadpatankar/wire-preflight#quick-start) · [Validation notes](https://github.com/ninadpatankar/wire-preflight/blob/main/docs/LOCAL-VALIDATION.md) · [Checked revision](https://github.com/ninadpatankar/wire-preflight/commit/9240e32c37e0f26a08d3dd354eccc7df4adfe321)

*Offline illustration only. No live banking, credentials, money movement or current classification guarantee; not financial advice.*

### 05. CurdCompare — Compare the whole experience

Suppose you're comparing two travel packages. The cheaper one leaves taxes, transfers or accessibility unanswered. Another is more expensive but tells you exactly what is included. Sorting a spreadsheet by headline price may rank the incomplete option first.

**How I think.** Completeness and non-negotiable requirements come before scoring. Cheap should never compensate for an essential safety or accessibility requirement that remains unknown.

**My experiment.** CurdCompare distinguishes firm, included, estimated and unknown line items; enforces explicitly declared mandatory categories and requirements; normalizes prices using supplied exchange rates; and ranks only comparable offers using transparent weights. In the fictional fixture, two complete offers receive scores, while the initially cheapest incomplete option remains unranked.

[![CurdCompare synthetic fixture: two comparable options, Example Meadow and Example Horizon; one held, Example Pebble](assets/proof/curdcompare.svg)](https://github.com/ninadpatankar/curdcompare#synthetic-example)

**Observed result:** Two fictional offers scored 95.31 and 85.25; one incomplete offer remained unranked. Expected exit: 0.

After following the linked repository setup instructions, run:

```bash
python -m curdcompare examples/synthetic.json
```

[Source](https://github.com/ninadpatankar/curdcompare) · [Synthetic example](https://github.com/ninadpatankar/curdcompare#synthetic-example) · [Ranking](https://github.com/ninadpatankar/curdcompare#ranking) · [Checked revision](https://github.com/ninadpatankar/curdcompare/commit/e139cbe6a34027d0dadb39c8d3e0136a8be31ea3) · [CI](https://github.com/ninadpatankar/curdcompare/actions/runs/51708831717)

*No real supplier verification, bookings or external data collection. Local report exit 0 is expected even when an individual quote is held.*

> **About the proof cards:** These are original visual excerpts reformatted from actual CLI executions at the linked source revisions, using public fictional fixtures. They are not screenshots of deployed products or customer outcomes. The examples and full reproducible instructions live in the repositories. A nonzero exit on the first four examples is intentional; CurdCompare produces a report with exit 0.

## From systems to agents

<img width="140" src="assets/ninad.webp" alt="Real portrait of Ninad Patankar">

| Chapter | What it taught me |
| :--- | :--- |
| 2006–2010 | Software foundations, applications and how real systems behave outside the classroom. |
| 2010–2020 | Cloud and data platforms, integrations, and reliable coordination across complex systems. |
| 2020 onward | Developer ecosystems, APIs and trustworthy governance automation. |
| Now | Original AI tools, protocols and evidence-first agent design. |

The common thread is finding a way to make a hard system a little more understandable. I'm still learning, still tinkering and still grateful when an experiment proves me wrong.

## Chai Lab — field notes

These are a few dated readbacks of work, not a live activity counter. The linked commits are the actual source revisions checked with local example commands; the attached repositories contain the development history and tests.

- **24–25 Dec 2026 —** [CurdLatch](https://github.com/ninadpatankar/curdlatch/commit/2e6ef5a77b5c7bfe46f578751a54d1de7e797d0f): replayed explicit task authorization and denied the unapproved simulated send.
- **24–25 Dec 2026 —** [WheyWitness](https://github.com/ninadpatankar/wheywitness/commit/6934656035c55e3fc7c3b11521afeca073167b56): reviewed the required-contract-failure path and gate output.
- **24–25 Dec 2026 —** [CurdCompare](https://github.com/ninadpatankar/curdcompare/commit/e139cbe6a34027d0dadb39c8d3e0136a8be31ea3): checked the difference between comparable and held quotations with explicit evidence.

What I'm exploring next: systems-level tools in Rust, MCP and A2A protocol boundaries, agent evaluation, and small repeatable engineering experiments. These are research directions, not released production products.

## How I like to build

![The builder's loop: identify a problem, prototype, collect evidence, release if qualified; failed checks loop back](assets/builders-loop.svg)

**The loop, in plain text:**

1. Find a real problem and define what success means.
2. Prototype the smallest useful version.
3. Collect repeatable evidence and independent checks.
4. Share only what qualifies; if a check fails, learn and revise.

My favorite question isn't *Can we build it?* It's *How would we know if we built it right?* I benchmark alternatives, pick a small honest scope, build with AI, check the resulting code and evidence, and share what survived. A failed test can be more interesting than a slick demo. I want these experiments to be useful and inspectable, not merely impressive.

## Let's compare notes

If you're thinking about AI agents, protocols, developer tools, trustworthy automation, or a wildly impractical experiment that might just work, I'd love to hear about it.

[GitHub](https://github.com/ninadpatankar) · [LinkedIn](https://www.linkedin.com/in/patankarninad) · [X](https://x.com/chaosandchaii) · [Email](mailto:patankar.ninad@gmail.com)

<sub>Built with curiosity, AI assistance and chai. Always a work in progress.</sub>

