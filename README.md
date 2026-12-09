<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.svg">
    <img alt="Sylar" src="assets/logo-light.svg" width="260">
  </picture>

  <h3>Intelligence, assembled by you.</h3>

  <p>A composable intelligence platform that combines independently developed, specialized AI models into a unified, extensible agentic system.</p>

  <p>
    <a href="ROADMAP.md"><img alt="Status: concept" src="https://img.shields.io/badge/status-concept-525252?style=flat-square"></a>
    <a href="docs/ipk-specification.md"><img alt="IPK draft v0.2" src="https://img.shields.io/badge/IPK-draft%20v0.2-525252?style=flat-square"></a>
    <a href="docs/architecture.md"><img alt="Local and remote by design" src="https://img.shields.io/badge/execution-local%20%2B%20remote-525252?style=flat-square"></a>
    <a href="docs/agent-runtime.md"><img alt="Agentic architecture" src="https://img.shields.io/badge/architecture-agentic-525252?style=flat-square"></a>
  </p>

  <p><a href="#the-idea">The idea</a> · <a href="#how-it-works">How it works</a> · <a href="#intelligence-packages">Packages</a> · <a href="#documentation">Docs</a> · <a href="ROADMAP.md">Roadmap</a></p>
</div>

---

> [!NOTE]
> Sylar is at the **concept and specification stage**. The architecture, interfaces, and examples below describe the intended product. There is no working runtime, hosted registry, or installable release yet.

## The idea

What if you could build your own AI by choosing what it is good at?

Today, an assistant usually starts with a general-purpose model, and its capabilities are extended through prompts, tools, or agents. Sylar proposes another building block: **independently trained, specialized intelligence**.

Connect a transport model, a repair specialist, a research model, or a model trained for your industry. Mix local weights with independently hosted APIs. Sylar's proposed dispatcher discovers the relevant capabilities, delegates work, and coordinates the results through an agent runtime.

You decide which intelligence belongs in your system. The model developer decides how to train and serve their specialist. Sylar provides the composition layer between them.

### Choose what your assistant can help with.

| Specialist | Deployment | What it could contribute |
| :--- | :--- | :--- |
| Transit specialist | Remote hosted | Compare routes and predict journey reliability |
| Repair specialist | Local | Assess appliance symptoms and repair options |
| Nature specialist | Self-hosted | Interpret observations and seasonal patterns |
| Research specialist | Hybrid | Analyze sources and synthesize findings |

These are illustrative capabilities, not existing Sylar packages. A composed system is not a new merged neural network: its specialists remain independent and interchangeable where their contracts are compatible.

Specialists can also use supporting tools. For example, a calendar integration could read availability or create an event when the appropriate permissions and approvals are in place. The tool itself is not a standalone IPK.

## How it works

```mermaid
flowchart TD
    Request[Your request] --> Select[Dispatcher suggests a capability]
    Profile[Packages you have connected] -.-> Select
    Select --> Check[Runtime checks inputs, permissions and budget]
    Check --> Execute[Run the approved capability]
    Execute --> Local[Local model]
    Execute --> Remote[Remote specialist]
    Execute --> Tool[Tool or workflow]
    Local --> Validate[Runtime validates and combines results]
    Remote --> Validate
    Tool --> Validate
    Validate --> Result[Answer or task result]
```

1. **Discover** — browse public or private registries, or import a trusted package descriptor.
2. **Compose** — connect the specialists you want, choose providers, and grant limited permissions.
3. **Delegate** — the trained dispatcher selects relevant capabilities from your enabled profile, not the entire public catalog.
4. **Execute** — the runtime validates proposals, invokes authorized models and tools, and coordinates multi-step work.
5. **Evolve** — add, update, replace, or remove specialists. Supporting new capabilities without mandatory dispatcher retraining is a key design goal to validate.

Local execution is an option, not a requirement. A proprietary specialist can expose a compatible API without distributing its weights. A downloadable model can run on your device without sending its inference inputs to a hosted provider. Both belong to the same architecture.

## Beyond chat

Sylar is designed as an agentic platform, not just a model selector or chat frontend.

> **Example:** “Plan a weekend trip for under €150, prioritize reliable public transport, and add the itinerary to my calendar after I approve it.”

The runtime could coordinate transport, weather, and budget capabilities, fetch current information, ask for missing details through a structured form, and present an itinerary. A calendar write would require the appropriate authorization. The user can inspect the specialists involved and the proposed actions.

Planned interaction surfaces include conversational assistance, multi-step tasks, structured forms, scheduled and event-triggered automations, and a personal intelligence profile.

## Intelligence Packages

An **Intelligence Package (IPK)** is an independently developed, versioned, connectable application built around one or more specialized AI models. It exposes discoverable cognitive capabilities through standardized interfaces and can include supporting tools, workflows, declarative UI and agentic behavior. Models can run locally or remotely; a hosted specialist need not distribute its weights.

```text
repair-specialist.ipk            # Illustrative local/hybrid package
├── manifest.json                # Identity, capabilities, execution and permissions
├── integrity.json               # Artifact hashes
├── signature.json               # Publisher signature
├── models/                      # Optional weights or adapters
├── schemas/                     # Input and output contracts
└── evals/                       # Evaluation evidence
```

A remote-only package can omit model weights entirely. For example, a hosted repair service could publish a descriptor declaring:

- `org.example.repair-cloud` — package identity and version.
- `diagnose` — capability with typed inputs and outputs.
- `repair-eu` — remote provider binding, authentication, and timeout.
- `repair.remote.invoke` — scoped permission to send appliance symptoms to that provider.

See the [example manifest](examples/repair-cloud/manifest.json) for the complete draft JSON and the [IPK specification](docs/ipk-specification.md) for the proposed package and invocation contracts. The example is fictional and does not connect to a live service.

## The Intelligence Registry

A registry is a discovery and distribution layer, **not necessarily a model host**. Independent developers can publish descriptors or artifacts, and users can choose what to connect.

| Layer | Role |
| :--- | :--- |
| Intelligence Registry | Discover packages, publishers, versions, provider information and evaluation evidence. |
| Personal Intelligence Profile | Record the user's selected packages, providers, permissions, budgets and preferences. |
| Runtime Capability Index | Expose only enabled, eligible capabilities to the dispatcher. |

Public, private, and self-hosted registries are part of the proposed design. Direct signed descriptor imports are also planned. Connecting a package should not automatically authorize every action it declares.

[Explore the registry design →](docs/registry.md)

## The dispatcher

Sylar proposes a small, trained dispatcher that selects capabilities by their declared competencies rather than hard-coded model identities. FunctionGemma 270M is an initial experimental candidate, not a required dependency or a proven solution.

The dispatcher receives a bounded shortlist and proposes routing, clarification, or escalation. The runtime validates its decision, applies policies, and performs execution. A separate planner can handle complex tasks.

The first research milestone is a held-out capability benchmark: can a newly connected specialist be selected correctly without retraining the router? Results must be compared against simpler retrieval-only routing and stronger alternatives.

[Read the dispatcher design →](docs/dispatcher.md)

## Security by design

Models propose actions; the runtime authorizes and executes them. Planned controls include signed package metadata, integrity checks, least-privilege permissions, isolation of executable extensions, explicit remote data-transfer policies, approval gates for external effects, cost limits, and auditable task traces.

A signature authenticates package metadata, not the truth or safety of an inference result. Remote privacy and pricing claims need independent assessment. A local failure must not silently authorize a remote fallback. These controls remain design requirements until implemented and tested.

[Read the security and privacy design →](docs/security.md)

## Documentation

| Document | What it covers |
| :--- | :--- |
| [Full technical specification — v0.2](superpowers/SPEC.md) | Original consolidated design, contracts, security and implementation plan |
| [Architecture](docs/architecture.md) | System boundaries, components and execution modes |
| [IPK specification](docs/ipk-specification.md) | Package structure, manifests, provider and invocation contracts |
| [Intelligence Registry](docs/registry.md) | Discovery, profiles, trust and lifecycle |
| [Dispatcher](docs/dispatcher.md) | Dynamic routing, fine-tuning and unseen capabilities |
| [Agent runtime](docs/agent-runtime.md) | Task graphs, execution, forms and automation |
| [Security](docs/security.md) | Threat model, permission checks and data protection |
| [Evaluation](docs/evaluation.md) | Benchmarks, acceptance criteria and open questions |
| [Roadmap](ROADMAP.md) | Milestones and exit criteria |

## Roadmap

- [x] Initial product concept and draft architecture
- [ ] Validate dynamic specialist routing with a held-out benchmark
- [ ] Build a minimal IPK validator and capability index
- [ ] Connect local and remote specialists through one runtime
- [ ] Add bounded agent execution, approvals, and task history
- [ ] Enable third-party package discovery and publishing
- [ ] Evaluate reliability, cost, security and developer experience

[View the detailed roadmap →](ROADMAP.md)

## Project status & participation

Sylar is a proposed architecture. Design feedback, alternative approaches, and benchmark ideas are welcome via [GitHub Issues](https://github.com/mikiilis/sylar/issues). There are no installation instructions yet because there is no runtime release.

The repository's software and documentation license has not yet been selected. External model, package, service, and dataset licenses must be considered separately.

---

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/icon-dark.svg">
    <img alt="Sylar icon" src="assets/icon-light.svg" width="34">
  </picture>
  <p><strong>An assistant built around what matters to you.</strong></p>
</div>
