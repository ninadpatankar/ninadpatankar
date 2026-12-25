![Ninad Patankar — AI builder, curious tinkerer, lifelong learner](assets/chaos-and-chai.svg)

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

## My open workbench

Five small, original, AI-assisted and human-directed tools are public today. Each explores a problem I find interesting, has runnable synthetic examples and tests, and documents what it **doesn't** do.

### [CurdLatch](https://github.com/ninadpatankar/curdlatch) · Permission-aware agent handoffs

*What if an agent coordinates other agents, but cannot authorize itself?*

A local control-plane prototype that checks named agents, permitted actions, data boundaries and exact-task approvals before a simulated dispatch. It keeps a metadata-only SQLite audit trail with a hash chain. Try a plan where two tasks succeed and an unapproved send is denied.

**Explore:** [architecture and quickstart](https://github.com/ninadpatankar/curdlatch#architecture) · [reviewed CI](https://github.com/ninadpatankar/curdlatch/actions/runs/51676853148)

### [WheyWitness](https://github.com/ninadpatankar/wheywitness) · Reproducible API and MCP evaluations

*How do I make a release decision based on evidence, rather than optimism?*

Feed it synthetic HTTP or MCP response fixtures and explicit assertions. Required checks must pass even if the overall score looks good; failed checks produce a blocking exit code. The machine-readable report excludes raw fixture values, so it can be useful in a CI workflow.

**Explore:** [example suite](https://github.com/ninadpatankar/wheywitness#example-suite) · [reviewed CI](https://github.com/ninadpatankar/wheywitness/actions/runs/51677752421)

### [CheddarSeal](https://github.com/ninadpatankar/cheddarseal) · Inspect agent skills before installation

*What am I actually giving an agent permission to do when I install a skill?*

An offline static analyzer for skill manifests. It checks declared tool permissions, malformed files and suspicious instruction patterns without executing anything. A clean report is not a safety guarantee; it is an inspectable starting point.

**Explore:** [checks and examples](https://github.com/ninadpatankar/cheddarseal#checks) · [reviewed CI](https://github.com/ninadpatankar/cheddarseal/actions/runs/51693336720)

### [Wire Preflight](https://github.com/ninadpatankar/wire-preflight) · A safer way to reason through transfer assumptions

*Why should a missing payment-purpose option or a hidden fee be a guessing game?*

This small illustrative CLI models synthetic USD-to-INR rate and fee scenarios using decimal arithmetic, distinguishes expected purpose from supplied choices, and flags missing confirmations. It never connects to a bank, verifies an account or transfers money.

**Explore:** [synthetic quickstart](https://github.com/ninadpatankar/wire-preflight#quick-start) · [validation notes](https://github.com/ninadpatankar/wire-preflight/blob/main/docs/LOCAL-VALIDATION.md)

### [CurdCompare](https://github.com/ninadpatankar/curdcompare) · Compare quotes without losing the details

*The cheapest quote isn't necessarily the best quote if it quietly leaves things out.*

An offline quote-evaluation CLI that separates included, estimated and unknown charges; checks mandatory conditions; and ranks only complete, comparable quotes. It keeps the evidence and reason for every hold visible. It doesn't contact vendors or book anything.

**Explore:** [synthetic example](https://github.com/ninadpatankar/curdcompare#synthetic-example) · [reviewed CI](https://github.com/ninadpatankar/curdcompare/actions/runs/51708831717)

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
