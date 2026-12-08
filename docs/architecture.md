# Sylar — Architecture

> **Draft v0.2 · Proposed design.** Not an implemented API or security guarantee.

[← Project README](../README.md) · [Documentation index](README.md)

## 1. Executive summary

Sylar is an AI application and agent runtime that lets each user assemble a personal intelligence system by connecting independently developed and trained specialists, tools, skills, and workflows. Specialists may run on the user's device, on a self-hosted server, on a third-party API, or in a hybrid configuration. Local inference is an option, not a product requirement.

Unlike a conventional assistant built around a single general-purpose LLM, the platform treats intelligence as a discoverable, versioned, permission-scoped component. A small trained dispatcher (initial candidate: FunctionGemma 270M) chooses capabilities based on their contracts rather than their deployment location. A deterministic runtime resolves an authorized provider, invokes the capability, manages task state, and coordinates results. The dispatcher itself can run locally or through a trusted remote deployment.

Third-party developers publish **Intelligence Packages (IPKs)** to one or more Intelligence Registries. A package may ship weights, reference downloadable artifacts, or consist solely of a signed descriptor for a remotely hosted specialist API. Users subscribe to, install, or connect the packages they need. New capabilities become available without mandatory dispatcher retraining. A personal intelligence profile records the user's chosen capabilities, provider bindings, permissions, quality and cost preferences.

The platform supports conversational interaction, agent tasks, scheduled automation, structured questionnaires and forms, and integrations with external applications. A composed assistant is a system of models, not a newly merged neural network or a single new set of weights. It can combine local and remote intelligence within one task under explicit data-transfer, budget and authorization policies.

The product hypothesis is that users can compose a useful assistant from independent intelligence providers with better control, specialization, and/or cost than a fixed general-purpose model. This must be tested against strong general-purpose and simpler routing baselines.

## 2. Goals and non-goals

### 2.1 Goals

- Provide a single interface for chat, agent tasks, structured forms, and automation.
- Support user-controlled local, self-hosted, managed, and hybrid control planes and independently deployed specialists.
- Support independently trained small language models, classifiers, regressors, embedding models, and multimodal specialists.
- Discover and use newly installed capabilities from their declarations, without mandatory dispatcher retraining.
- Allow one request to involve multiple models and tools, including sequential and parallel execution.
- Support verifiable, structured results, human approval, and auditable actions.
- Offer an open package and invocation contract, interoperable registries, and user-specific intelligence profiles.
- Support resource-constrained devices through on-demand model loading, caching, and configurable execution budgets.
- Make local and remote inference first-class options; authorize data transfers, providers and costs explicitly.

### 2.2 Non-goals

- Replacing frontier models across all tasks.
- Treating a 270M-parameter model as a general-purpose autonomous planner.
- Guaranteeing correctness simply because a model is specialized or fine-tuned.
- Building a new operating system kernel or training a new foundation model from scratch.
- Permitting packages to execute arbitrary host code by default.
- Storing frequently changing facts exclusively in model weights.
- Claiming that routing, agent runtimes, or model marketplaces are individually novel. The proposed differentiation is their integration around independently trained, installable intelligence.

## 3. Product experience

The platform exposes five primary surfaces:

| Surface | Purpose |
| --- | --- |
| Assistant | Text and optionally voice conversations with automatic specialist selection. |
| Tasks | Long-running, multi-step agent jobs with progress, intermediate results, approvals, and cancellation. |
| Automations | User-authorized scheduled and event-triggered workflows, with explicit execution limits. |
| Intelligence Store | Discover, inspect, connect, install, update, disable, and remove Intelligence Packages. |
| My Intelligence | Compose a personal assistant by selecting providers, policies, capabilities and budgets. |

A request can begin as a conversation and become a durable task. A task may generate a report, interact with external applications, or propose a recurring automation. The interface should display which specialists and tools were involved, their results, and any pending approval.

### Example

> Plan a weekend trip within a total budget of EUR 150, prioritizing reliable public transport and good weather. Add the selected itinerary to my calendar after I approve it.

The system discovers transport, weather, budget, and calendar capabilities. It retrieves current data, produces alternatives, evaluates costs and reliability, presents an itinerary, and waits for approval before writing to the calendar. No purchase or booking is implied by permission to create a calendar event.

## 4. System architecture

```mermaid
flowchart TD
    UI[Chat / Voice / Tasks / Forms / Automations] --> API[Platform Control API]
    API --> RT[Agent Runtime / Task Engine]
    RT --> RET[Capability Retrieval]
    RET --> REG[Capability Registry]
    RET --> DISP[Trained Dispatcher]
    DISP --> RT
    RT --> PLAN[Optional Planning Model]
    RT --> POL[Policy and Approval Engine]
    POL --> EX[Execution Broker]
    EX --> INF[Local Model Runtime]
    EX --> REM[Remote Invocation Adapter]
    REM --> RSP[Third-party / Self-hosted Specialist APIs]
    EX --> TOOL[Sandboxed Tool Runtime]
    EX --> WF[Workflow Interpreter]
    INF --> SPEC[Specialist Models and Adapters]
    TOOL --> EXT[External APIs / Local Applications]
    WF --> RT
    RT --> RES[Result Validation and Synthesis]
    RES --> API
    RT --> STATE[Task State / Memory / Audit]
    STORE[Public / Private Intelligence Registries] --> INST[Package Manager / Verification]
    PROFILE[Personal Intelligence Profile] --> REG
    INST --> PROFILE
    INST --> REG
    INST --> INF
    INST --> REM
```

The runtime, rather than a model, is the authoritative control plane. Models produce proposals and structured outputs; they cannot directly execute privileged operations.

### 4.1 Component responsibilities

| Component | Responsibility |
| --- | --- |
| Capability registry | Index connected, enabled, compatible capabilities, provider bindings, schemas, versions, and permission requirements. |
| Capability retrieval | Retrieve a bounded set of relevant candidates using lexical search and optionally local embeddings. |
| Dispatcher | Select a candidate capability, decline, request clarification, or escalate to a planner. |
| Planner | Produce a bounded task graph for complex requests; optional and potentially larger than the dispatcher. |
| Agent runtime | Maintain task state, resolve dependencies, enforce budgets, recover from failures, and coordinate results. |
| Policy engine | Decide whether an invocation is permitted, denied, or requires confirmation. |
| Execution broker | Validate arguments and invoke models, workflows, and sandboxed tools through approved adapters. |
| Model runtime | Load, unload, cache, and execute local models under memory and compute limits. |
| Remote invocation adapter | Resolve pinned remote providers, authenticate, validate requests/results, enforce egress, latency and cost budgets. |
| Personal intelligence profile | User-selected packages, bindings, trust rules, consent, priorities, and budgets. |
| Package manager | Resolve dependencies, verify artifacts, install, update, roll back, and uninstall packages. |
| Result synthesizer | Assemble validated specialist outputs into an answer, optionally using a general-purpose LLM. |
| State and audit storage | Persist task events, approvals, provenance, preferences, and resumable execution state. |

### 4.2 Architectural boundaries

- The dispatcher is not the security authority, a scheduler, or a full reasoning engine.
- A package cannot invoke another package directly by default; it submits a typed invocation proposal to the runtime.
- The planner cannot expand permissions or override execution limits.
- All external effects pass through the execution broker and policy engine.
- Tool results and package-supplied descriptions are untrusted input, not privileged instructions.
- The platform is an application-level runtime, not a neural-network mixture-of-experts architecture: its specialists can use unrelated architectures and weights.

## 9. Local and remote execution management

### 9.1 Inference abstraction

The runtime exposes an internal inference adapter interface for loading artifacts, structured generation, embeddings, prediction, cancellation, and resource reporting. Candidate implementations include llama.cpp for supported GGUF language models, ONNX Runtime for supported classifiers or regression models, and platform-specific acceleration where available.

Do not assume that every model architecture, quantization, or LoRA adapter is supported by every engine. The compatibility matrix is discovered and tested per adapter and release. A package that cannot execute on the current device remains disabled with an actionable diagnostic.

### 9.2 Scheduling and memory

For local execution, the dispatcher may remain resident while specialists are loaded on demand. Remote specialists are invoked on demand without loading their weights locally. The model manager maintains an LRU cache subject to measured memory pressure and configurable limits.

- Estimate peak memory including weights, KV cache, runtime buffers, active adapters, and concurrent tasks.
- Reserve memory for the dispatcher and operating system.
- Share compatible base-model weights where the engine supports safe adapter isolation.
- Serialize or queue large jobs on constrained devices.
- Limit generation tokens, context length, concurrency, and wall-clock runtime.
- Report model load failures and OOM conditions; fall back only to a compatible, authorized capability.
- Record cold-start and warm-start latency separately.

Remote execution is a first-class option but never an implicit fallback. The broker selects among eligible bindings using user preference, quality evidence, cost, latency, data sensitivity, availability and residency requirements. Reserve estimated cost before invoking, apply per-task and per-period caps, record actual reported usage, and stop on unexpected price increases. Third-party billing enforcement ultimately depends on provider-side limits. A change of trust domain must satisfy the data-transfer policy.

### 9.3 Model quality and live information

Specialists should be trained for stable domain skills: extracting structure, classifying observations, applying domain-specific reasoning, or selecting validated actions. Facts that change over time should be retrieved from trusted sources at execution time.

For example, a transport specialist should consume live timetable data and historical reliability estimates. A calibrated statistical forecasting model may outperform an LLM on delay prediction; the platform supports both and need not represent every specialist as a language model.

## 14. Proposed implementation stack

| Layer | Candidate technology |
| --- | --- |
| Desktop shell | Tauri with a minimal Rust host and narrow IPC. |
| User interface | React and TypeScript. |
| Agent orchestration | TypeScript task engine with typed state transitions. |
| Trusted broker and sandbox | Rust host components plus platform-specific process isolation. |
| Local LLM inference | llama.cpp or another compatible adapter. |
| Remote inference | HTTPS JSON invocation broker; protocol adapters for compatible external services. |
| Registry | Signed static index initially, then authenticated HTTP registry with search and publishing. |
| Dispatcher | FunctionGemma 270M, subject to evaluation. |
| Capability retrieval | Lexical search and optional EmbeddingGemma or equivalent local embeddings. |
| Structured validation | JSON Schema validator with a restricted supported dialect. |
| Task, registry and memory storage | SQLite; sensitive secrets in the OS credential store. |
| Fine-tuning | Python, Hugging Face Transformers/TRL, LoRA; optional compatible acceleration tools. |
| Package trust | Ed25519 signatures, SHA-256 digests, established signed repository metadata. |
| Testing | Unit, integration, adversarial, replay, and end-to-end evaluation suites. |

TypeScript is a good starting point for the orchestration layer and UI, particularly for a frontend-oriented team. Privileged execution, credential access, and isolation should live behind a narrow trusted interface rather than in a permissive frontend or model-controlled JavaScript environment.

The stack is a proposed implementation choice, not a requirement of the IPK standard. Backend adapters and inference engines must remain replaceable.

## 18. Definition of the product

Sylar is an agent runtime in which intelligence is a connectable, versioned, permission-scoped component, independent of hosting location. Its defining capability is the user-directed assembly of a personal intelligence system from independently trained specialists, local or remote, alongside tools and workflows. A registry is the discovery and distribution layer; a personal profile is the composition layer; a trained dispatcher and policy-aware runtime are the execution layer.

The critical success criterion is that a previously unknown local or remote Intelligence Package can extend the assistant's useful behavior without requiring modifications to the central model, while preserving user control and measurable task quality. This remains a hypothesis until validated through the routing, end-to-end, and security evaluations defined above.

---

**Draft limitations:** This is a proposed design, not an implemented or audited platform. IPK, its manifests, workflows, APIs, CLI, package identifiers, schemas, resource estimates, and benchmark targets are illustrative v0.2 proposals. The examples describe contracts and execution semantics rather than complete runnable packages. Actual model capabilities, licenses, engine compatibility, and security guarantees must be verified during implementation.
