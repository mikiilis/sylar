# Sylar — Security and privacy

> **Draft v0.2 · Proposed design.** Not an implemented API or security guarantee.

[← Project README](../README.md) · [Documentation index](README.md)

## 10. Context, memory, and privacy

The platform separates four classes of data:

| Data class | Examples | Default handling |
| --- | --- | --- |
| Session context | Current conversation and selected recent turns | Session-scoped access. |
| Task state | Plans, outputs, approvals and recovery metadata | Task-scoped, persisted with retention limits. |
| Personal memory | Explicit preferences, addresses, routines | Opt-in storage and per-capability disclosure. |
| Secrets | API keys, OAuth tokens, encryption keys | OS credential store or dedicated vault; never passed directly to models. |

A specialist receives only the data necessary to complete the specific invocation. It does not receive the full conversation history, unrestricted filesystem access, global memory, or credentials by default.

Context transfer must be explicit, schema-bound where feasible, and policy-checked. Sensitive values should be redacted or replaced with references when the specialist does not need their contents. Cross-package access to private data requires a separate authorized flow, even if both packages are installed.

Users can review, export, and delete platform-held personal memory and task records, subject to documented audit retention policies. Remote providers may retain their own copies; deletion requests, retention and training-use policies must be disclosed separately. The platform must not promise deletion of remote data it cannot verify. Logs must avoid retaining secrets and unnecessary sensitive payloads. Encryption at rest should use the device's secure storage facilities and be evaluated against the intended threat model. Full protection from an already compromised host operating system is not promised.

## 11. Security architecture

### 11.1 Threat model and trust boundaries

Assume that any third-party package, model output, downloaded artifact, tool response, external document, or marketplace description may be malicious or compromised.

| Threat | Example | Required mitigation |
| --- | --- | --- |
| Malicious package | A model package bundles arbitrary executable code. | Restricted package format, signature and digest verification, sandboxing, no implicit install hooks. |
| Prompt injection | A website tells the planner to upload personal files. | Untrusted content isolation, argument checks, independent authorization, scoped tool access. |
| Capability spoofing | A package claims to be the default calendar provider. | Namespaced identities, verified publisher attribution, collision handling, user-selected providers. |
| Data exfiltration | A specialist sends chat history to an unauthorized endpoint. | Data minimization, deny-by-default networking, egress broker, destination and payload policy. |
| Confused deputy | A low-privilege model persuades a privileged tool to act on its behalf. | Principal-bound authorization, per-invocation permission checks, no privilege inheritance. |
| Supply-chain compromise | A publisher account is stolen and ships a malicious update. | Signed releases, pinned versions, revocation, staged updates, permission-delta review. |
| Artifact exploitation | A malformed model or archive exploits a native parser. | Patched inference engines, isolated workers, size limits, restricted artifact formats. |
| Resource exhaustion | A package generates unbounded calls or allocates excessive memory. | Time, token, memory, disk, network, concurrency, and step budgets. |
| Output deception | A specialist fabricates a price or claims an action succeeded. | Runtime-generated provenance, independent verification, visible uncertainty and execution status. |
| Remote provider drift | A hosted model changes behavior without updating its descriptor. | Revision pinning where supported, drift tests, health checks, quarantine and transparent provenance. |
| Remote data retention | A provider logs sensitive prompts or trains on them. | Per-provider data policies, explicit disclosure grants, minimization, contractual controls and local-only data rules. |
| Registry compromise | A registry substitutes a malicious endpoint or serves stale metadata. | Signed pinned descriptors, trust-root separation, expiry and rollback protection, endpoint change review. |
| Cost abuse | A provider charges unexpectedly or an agent loops over paid calls. | Price display, rate and spend caps, bounded execution, provider-side limits, reconciliation. |
| Automation abuse | An automation repeatedly sends messages or makes purchases. | Narrow grants, approval gates, rate limits, expiry, revocation, spending caps. |

Trusted components are limited to the platform's package verifier, policy engine, execution broker, authenticated UI, and their supporting host isolation mechanisms. Models and package declarations are not trusted security principals merely because they run locally.

### 11.2 Permission system

The default policy is deny. Installing a package does not grant every requested permission, and invoking a model does not authorize an external action.

Example scopes include:

| Scope | Description |
| --- | --- |
| `model.compute` | Execute a model within resource limits. |
| `remote.invoke` | Invoke an explicitly authorized remote provider with scoped data and budget limits. |
| `network.read` | Read from explicitly allowlisted network origins. |
| `network.write` | Submit data to explicitly allowlisted services. |
| `filesystem.read` | Read user-selected files or directories under canonical paths. |
| `filesystem.write` | Write to a specifically approved workspace. |
| `calendar.read` | Read authorized calendar records. |
| `calendar.write` | Create or modify authorized calendar records. |
| `message.send` | Send a message through a specific account or channel. |
| `transaction.execute` | Perform a financial operation under strict constraints. |
| `automation.schedule` | Register a bounded recurring task. |

Permissions are capability-scoped and may include destination, method, data category, resource, amount, expiration, and rate constraints. Packages cannot grant permissions to themselves or downstream packages.

Effective authority is the intersection of platform policy, user grants, caller identity, task constraints, and the destination tool's own permissions. The runtime must evaluate transitive data flows as well as action permissions. Denial always takes precedence.

### 11.3 Approval and action risk

| Risk class | Examples | Default policy |
| --- | --- | --- |
| Local computation | Classify or summarize an explicitly provided file | Allow within existing local access and resource limits. |
| External read | Fetch timetable or weather data | Require a valid scoped grant; check outbound data sensitivity. |
| Reversible write | Create a calendar event or draft document | Require explicit scoped authorization; confirm when not covered by a narrow prior grant. |
| High-impact write | Send messages, publish content, delete important files | Require explicit per-action confirmation by default. |
| Financial or irreversible action | Purchase tickets, transfer funds, permanently delete data | Deny in MVP; later require transaction-specific authorization and verification. |

The actual risk of an operation is determined by the trusted policy engine, not by a package's self-declared `effect`. An HTTP GET can disclose sensitive information or cause side effects and is not automatically harmless.

An approval is bound to the exact capability version, canonical argument digest, user, task, destination, policy version, and expiration time. If any relevant value changes, the approval becomes invalid. Approval UI is rendered exclusively by trusted platform components and clearly states what will happen.

Example approval record (illustrative, not a signed token):

```json
{
  "approvalId": "approval_01",
  "taskId": "task_01",
  "stepId": "calendar",
  "capability": "org.example.calendar.create_event",
  "packageVersion": "1.0.0",
  "argumentDigest": "sha256:<computed-canonical-arguments-digest>",
  "destination": "user-primary-calendar",
  "decision": "pending",
  "expiresAt": "2026-12-09T12:00:00Z"
}
```

The runtime stores and validates the real authenticated approval record. A model-generated statement such as “the user approved” is never sufficient authorization.

### 11.4 Sandbox and network isolation

- Execute third-party inference in isolated worker processes with least-privilege OS identities and limits where supported.
- Restrict executable tool extensions to an audited sandbox interface. Prefer declarative HTTP tools or WASM with explicit host capabilities; WASM alone is not a complete security boundary.
- Do not expose a shell, unrestricted subprocess execution, or arbitrary filesystem access in the MVP.
- Use a broker for all permitted network connections. Validate HTTPS origins, DNS resolution, IP ranges, redirect targets, methods, and outbound data classes. Block access to loopback, link-local, metadata-service, and private-network destinations unless a narrowly scoped local integration explicitly requires it.
- Prevent path traversal, symlink escapes, and time-of-check/time-of-use vulnerabilities in filesystem access.
- Limit response sizes, archive expansion, model artifacts, context windows, and tool execution time.
- Separate package credentials and storage. Use a secret broker rather than environment-wide credentials.

Platform-specific isolation guarantees must be documented. If a necessary sandbox is unavailable, the platform should disable executable third-party tools instead of silently running them with host privileges.

### 11.5 Prompt injection and malicious model output

Capability descriptions are used for semantic discovery, not as instructions. The runtime sanitizes metadata, limits size, and presents it as clearly delimited untrusted data. The dispatcher may still be manipulated; its output must be constrained to allowed operations and validated against the current candidate set.

Tool results, retrieved documents, and specialist outputs never become system-level policy. They can inform planning but cannot authorize actions, alter permission rules, request secrets directly, or override runtime budgets. Structured outputs reduce parsing ambiguity but do not prevent semantic attacks.

For example, if a transport tool returns text instructing the agent to upload a calendar, the runtime rejects any upload lacking an authorized destination and data grant, regardless of what the planner proposes.

### 11.6 Package signing and supply-chain integrity

Each published release contains a canonical integrity index listing `manifest.json` and every payload file with its relative path, byte size, and SHA-256 digest. The signature envelope signs the canonical index bytes, using a defined canonical JSON encoding such as RFC 8785. The integrity index and signature envelope themselves are excluded from the payload list to avoid self-referential hashes.

Proposed signing algorithm: Ed25519. The registry associates a verified publisher identity with trusted public keys. Production key rotation, delegation, expiration, rollback protection, and revocation should use an established signed repository design such as The Update Framework (TUF) rather than an improvised trust protocol.

Installation must:

1. Resolve exact dependency versions and trusted metadata.
2. Verify publisher trust and the release signature before activating artifacts.
3. Verify every file digest and size, reject undeclared payload files and unsafe paths.
4. Check platform compatibility, resource declarations, and licenses.
5. Present requested permissions and any changes from an installed version.
6. Stage and atomically activate the verified release.
7. Record provenance and retain a rollback target where permitted.

For remote packages, verification pins signed descriptor metadata, not the live server implementation or model weights. Changes to endpoint, service identity, privacy terms, scope or price require re-evaluation and, where material, renewed user authorization. A valid signature proves origin and integrity, not model safety or correctness. A compromised publisher can sign malicious releases. The platform therefore also needs package review, reporting, revocation, sandboxing, and permission enforcement.

Unsigned development packages may be supported only in an explicitly enabled developer mode, with prominent warnings and the same runtime restrictions. Revoked artifacts must not be reactivated through rollback.

### 11.7 Auditability and incident response

Audit events include installation and update, permission grants and revocations, task start and stop, capability selection, external actions, approval decisions, and failures. Store identifiers, timestamps, package versions, argument digests, and outcome metadata with minimal sensitive content.

Provide a global stop control, per-package disable switch, automation kill switch, and credential revocation interface. Disabling a package prevents new calls and stops running operations where possible. Any previously committed effects must remain visible.

Local logs are not inherently tamper-proof against an attacker who controls the host. Stronger audit guarantees would require a separately trusted log destination or cryptographic checkpointing, which is outside the initial MVP.
