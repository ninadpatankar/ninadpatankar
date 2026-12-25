![Illustrated portrait of Ninad Patankar at his AI builder workbench, with a cup of chai](assets/chaos-and-chai-portrait.webp)

<div align="center">

[LinkedIn](https://www.linkedin.com/in/patankarninad) &nbsp;·&nbsp; [X @chaosandchaii](https://x.com/chaosandchaii) &nbsp;·&nbsp; [Say hello](mailto:patankar.ninad@gmail.com)

</div>

## Hey, I'm Ninad.

I have a habit of turning questions into little experiments. How does an AI agent know what it can do? What happens when two agents disagree? How do we tell whether something actually worked, rather than taking a convincing answer at face value?

I have spent nearly two decades around software, data systems and developer platforms. That experience made me particularly curious about the stuff beneath the interface: APIs, permissions, failure modes and the engineering that makes a product dependable. These days, I'm an AI enthusiast exploring those questions by building in public.

I'm also a lifelong learner, a detective-fiction fan, and a lover of chai and ridiculous cheese names. You'll probably notice that last bit in the project names. 🧀

## From systems to agents

| Chapter | The thread that connects it |
| --- | --- |
| **2006–2010 · Foundations** | Learning how real software behaves outside a classroom, from building applications to working with engineering teams. |
| **2010–2020 · Data and platforms** | Large-scale cloud and data platforms, integrations, and the problems that emerge when systems have to work together reliably. |
| **2020–now · Developer ecosystems** | APIs, developer experience, governance automation and making complex workflows easier to trust. |
| **Now · Building in public** | Turning what I've learned into original, small AI and developer-tool experiments. |

The through-line? I enjoy making hard systems a little more understandable and useful, and I am still learning something new every week.

## Five problems I couldn't stop thinking about

The first five experiments in my open workbench came out of everyday frustrations with how software and AI make decisions. Each has running code, synthetic examples and reproducible tests. Think of them as ideas I wanted to make tangible, not products I claim to have solved at scale.

### 01. [CurdLatch](https://github.com/ninadpatankar/curdlatch) — An agent for other agents

**The problem.** Imagine asking one AI assistant to research a subject, another to write a response, and a third to send it. They might be excellent individually, but who can authorize that final send? How can the second agent know which information it is allowed to inherit? If an approval applied to an earlier draft, does it still apply after the draft changes?

I don't think the answer is simply a smarter orchestrator. I think authority needs to be represented as explicitly as the task itself. Giving an agent the ability to perform one action shouldn't automatically give it permission to perform everything downstream.

**My approach.** CurdLatch is my small experiment with that idea. The local broker checks an agent's named capabilities, the declared data boundary, the exact action and the exact task approval before handing anything to a simulated adapter. It tracks the relationship between tasks and records metadata in a hash-chained SQLite ledger. The useful part is that you can examine why a task was allowed or refused.

The demo deliberately simulates a workflow where research and drafting complete but an unapproved send is denied. I want a system to be predictable in that failure case, not only impressive when everything succeeds.

**Try it:** [Runnable example](https://github.com/ninadpatankar/curdlatch#60-second-demo) · [Architecture](https://github.com/ninadpatankar/curdlatch#architecture) · [Verified CI](https://github.com/ninadpatankar/curdlatch/actions/runs/51676853148). Local simulation, not a live integration or production security boundary.

### 02. [WheyWitness](https://github.com/ninadpatankar/wheywitness) — A release decision you can actually inspect

**The problem.** A tool returns HTTP 200, an agent reports that its task succeeded, and a dashboard looks green. But the response may be missing a required field, have an unexpected type, or contain an error hidden inside the body. Now imagine the interface changes right before a release. A good demo yesterday doesn't prove today's contract is intact.

I like the idea of treating quality as a collection of explicit, reproducible statements rather than a single percentage. If one required condition is broken, a high overall pass rate should not be enough to get a release through.

**My approach.** WheyWitness takes a suite of synthetic HTTP or MCP response fixtures, evaluates precise assertions against them, and produces an exit code and an inspectable report. The checks are deterministic and the report minimizes raw response data. For example, an otherwise successful suite still blocks when one mandatory assertion fails; it doesn't ask a model whether the result looks good.

It's a small starting point for the kind of release evidence I enjoy working on. Ideally, it becomes easy to explain a failed gate to another engineer and reproduce it without an expensive external service.

**Try it:** [Example suite](https://github.com/ninadpatankar/wheywitness#example-suite) · [Reviewed CI](https://github.com/ninadpatankar/wheywitness/actions/runs/51677752421). Tests recorded fixtures; it does not prove a live endpoint or model is safe.

### 03. [CheddarSeal](https://github.com/ninadpatankar/cheddarseal) — Read the label before installing an agent skill

**The problem.** The agent ecosystem is becoming a world of skills, plugins and toolkits. A useful-looking skill may also ask for broader permissions, refer to a missing file, or contain instructions that make little sense for the task. It's hard to inspect every package manually before an experiment, and installation shouldn't be the first time you discover that something is wrong.

To me, the interesting distinction is between *what a skill declares* and *what it can actually do*. I don't want a tool to confuse the two or offer a false security guarantee.

**My approach.** CheddarSeal inspects a skill directory locally without running its code. It checks frontmatter, declared tools and permissions, local links, and a narrow set of suspicious instruction patterns. A policy can flag declarations outside the explicit allowlist. A versioned digest ties the evidence to the exact input that was scanned.

The clean and intentionally problematic examples make that distinction visible. If the analyzer reports nothing, that means it found nothing under those checks, not that the skill is safe. I would rather make the limitations explicit than rely on a magical risk score.

**Try it:** [Rules and examples](https://github.com/ninadpatankar/cheddarseal#checks) · [Reviewed CI](https://github.com/ninadpatankar/cheddarseal/actions/runs/51693336720). Static checks only, not a sandbox or runtime policy enforcer.

### 04. [Wire Preflight](https://github.com/ninadpatankar/wire-preflight) — Turn a confusing financial workflow into explicit questions

**The problem.** Sending money internationally can mean reconciling two different banks' instructions, selecting a payment purpose, checking supporting documents, and calculating the difference between the amount you send and the amount someone receives. If the expected code is missing or fees are unclear, picking the closest option or guessing the amount creates unnecessary risk.

I like systems that make unknowns obvious. This kind of workflow needs a preflight checklist that helps a human ask a better question, rather than an agent that confidently makes the decision.

**My approach.** Wire Preflight is a deliberately narrow offline illustration. It compares the receiving institution's stated purpose with the sender's available choices, holds inconsistent or incomplete cases, and models synthetic exchange-rate and fee scenarios using precise decimal arithmetic. It separates operator confirmations from what the program can actually verify.

The point is not to automate a real wire. It is to reduce ambiguity before a human speaks to a bank. That's an important design decision: no bank credentials, live account access, transfers, or current classification guarantees are involved.

**Try it:** [Fictional examples](https://github.com/ninadpatankar/wire-preflight#quick-start) · [Validation notes](https://github.com/ninadpatankar/wire-preflight/blob/main/docs/LOCAL-VALIDATION.md). Illustrative planning only, not banking or investment advice.

### 05. [CurdCompare](https://github.com/ninadpatankar/curdcompare) — Compare the whole experience, not just the headline price

**The problem.** Think of comparing two travel packages. One is cheaper, but leaves taxes, transfers or accessibility unanswered. Another costs more, but tells you precisely what's included. A spreadsheet of headline prices makes the first one look like the winner, even though you're not comparing the same thing.

My instinct is to separate completeness and non-negotiable requirements from scoring. An attractive price should not compensate for something essential that is missing, unsafe or simply unknown.

**My approach.** CurdCompare treats these decisions as structured evidence. It distinguishes firm, included, estimated and unknown line items; checks whether all mandatory categories and requirements are satisfied; normalizes currency using supplied rates; and ranks only comparable offers. It shows the reason behind each hold, including the evidence and any missing costs.

The synthetic demo lets you see a low-priced but incomplete offer fall out of the ranking, while the complete offers are compared using transparent weights. It's an experiment in making decision support more honest, not a claim that the software independently verifies a vendor.

**Try it:** [Walk through a fictional example](https://github.com/ninadpatankar/curdcompare#synthetic-example) · [Reviewed CI](https://github.com/ninadpatankar/curdcompare/actions/runs/51708831717). No scraping, external supplier contact or actual bookings.

## What I'm exploring next

- **Agent infrastructure in Rust:** permission-aware coordination, deterministic state transitions and portable command-line tools.
- **MCP and A2A:** understand the protocol boundaries, build small integrations, then deliberately break them to learn what fails.
- **Agent evaluation:** measure whether a workflow succeeded, respect the limits of evidence, and keep tests reproducible.

These are directions I'm exploring, not claims of production products or public deployments.

## How I like to build

![The builder's loop: problem, prototype, evidence, release; failed tests loop back](assets/builders-loop.svg)

I want the work to be useful, not just impressive on a demo. I benchmark alternatives, choose a small scope, build with AI, review the resulting code and evidence, and publish only what has earned it. The public projects start with Python and deliberately small dependencies; Rust is an active area of exploration for systems-level tools. You'll find the actual code, PRs, examples, and limitations in each repository.

## Let's compare notes

If you're wrestling with agent interoperability, evaluation, protocols, security boundaries or just a really fun developer-tool idea, I'd love to hear what you're building. I like conversations that start with **“what if?”** and end in something we can actually try.

[LinkedIn](https://www.linkedin.com/in/patankarninad) · [X](https://x.com/chaosandchaii) · [Email](mailto:patankar.ninad@gmail.com)

<sub>Built with curiosity, AI assistance, and chai. Always a work in progress.</sub>
