# Sylar — Roadmap

> Proposed milestones; no implementation milestone is claimed as complete.

[← Project README](README.md)

## Milestones

### Phase 0 — Prove dynamic routing

**Deliverables:** a local CLI, registry with synthetic capability manifests, base and fine-tuned dispatcher, a held-out-domain benchmark, and a comparison with embedding-only routing.

**Exit criterion:** demonstrate measurable improvement over the simpler baseline and successful routing to unseen capabilities without mandatory retraining. If fine-tuning does not improve the relevant metrics, use the simpler or stronger router instead.

### Phase 1 — Composable intelligence runtime

**Deliverables:** IPK v0.2 validator, signed curated registry, personal profiles, package connect/install/remove lifecycle, local and remote inference adapters, constrained execution broker, persistent task state, and a basic desktop chat.

Ship three contrasting specialists, for example transport, repair, and weather; at least one local and one independently hosted API. At least one must contain genuinely independently trained weights or an adapter; a collection of prompts alone does not demonstrate the core concept. A weather data tool can initially support a model-backed specialist with verified current data; a tool-only package is not an IPK.

**Exit criterion:** a user connects a previously unknown local or remote package, sees its permissions and capabilities, invokes it automatically through chat, and can disable or remove it. No router retraining is required for the demonstrated installation.

### Phase 2 — Bounded agent execution

**Deliverables:** declarative workflows, dependency graphs, optional planning model, parallel and sequential execution, approvals, cancellation, and read-only scheduled automations.

**Exit criterion:** complete a multi-domain task with reproducible traces; verify that an attempted unauthorized write fails and an authorized calendar write succeeds only after appropriate approval.

### Phase 3 — Registry and developer ecosystem

**Deliverables:** SDK, package CLI, curated registry, evaluation reports, publisher verification, revocation, versioned updates, and declarative UI rendering.

**Exit criterion:** an independent developer builds and publishes a compatible package or hosted API descriptor that works on a clean installation without changing the platform or retraining the dispatcher.

### Phase 4 — Scale and hardening

**Deliverables:** broader device support, shared base-model adapters, improved scheduler, multi-provider routing, remote cost reconciliation, expanded automation, marketplace moderation, and independent security review.

**Exit criterion:** establish a supported-device matrix, benchmark realistic workloads, close high-severity security findings, and verify recovery from package and tool failures. High-risk financial actions remain disabled until a separate security and compliance review is complete.
