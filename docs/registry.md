# Sylar — Intelligence Registry

> **Draft v0.2 · Proposed design.** Not an implemented API or security guarantee.

[← Project README](../README.md) · [Documentation index](README.md)

## 12. Intelligence Registry, Store and developer ecosystem

### 12.1 Registry architecture

The Intelligence Registry is a first-class discovery and distribution layer, analogous to a package registry for software but oriented around callable intelligence. It is not an inference server by definition. Hosting, publishing, discovery, and execution are independent roles.

```mermaid
flowchart TD
    DEV[Independent model developers] --> PUB[Publish signed IPK descriptors]
    PUB --> R1[Public Registry]
    PUB --> R2[Private / Self-hosted Registry]
    R1 --> STORE[Intelligence Store / Discovery UI]
    R2 --> STORE
    STORE --> VERIFY[Verify and connect]
    VERIFY --> PROFILE[Personal Intelligence Profile]
    PROFILE --> INDEX[Enabled Capability Index]
    INDEX --> ROUTER[Trained Dispatcher]
    ROUTER --> BROKER[Policy-aware Execution Broker]
    BROKER --> LOCAL[Local specialists]
    BROKER --> REMOTE[Independent remote providers]
```

Three distinct registries/state layers must not be conflated:

| Layer | Responsibility |
| --- | --- |
| Distribution registry | Public or private signed publisher catalog, package versions, descriptors, optional artifact URLs, capabilities, compatibility, evidence and revocation metadata. |
| Personal intelligence profile | User-controlled list of explicitly connected package versions and provider bindings, permissions, preferences, credentials references and budgets. |
| Runtime capability index | Derived, searchable view of enabled, policy-eligible capabilities for the current user and task. It is the dispatcher's discovery source, not the unfiltered public catalog. |

The system supports a curated default registry, organization registries, self-hosted registries and direct signed manifest imports. Trust roots are configured separately. Namespaces are bound to verified publisher identities within a registry trust domain; namespace collisions across registries are disambiguated with registry identity and signing-key lineage. No untrusted registry can overwrite an existing binding merely by reusing a package ID. Public catalog discovery does not automatically authorize invocation, installation, or transfer of the user's query to a provider. Search should use cached metadata when possible.

The registry distributes signed metadata and optionally signed artifacts. Remote inference providers host their own APIs and models. Users inspect the publisher, competencies, execution location, supported languages, schemas, evaluation scope, revision behavior, model or service licenses, privacy terms, pricing and permissions before connecting.

### 12.2 Example registry entry

```json
{
  "registryVersion": "0.2.0",
  "registryId": "registry.example.org",
  "packageId": "org.example.repair-cloud",
  "version": "1.2.0",
  "publisherId": "org.example",
  "descriptorUrl": "https://registry.example.org/packages/repair-cloud/1.2.0/manifest.json",
  "signedReleaseMetadataUrl": "https://registry.example.org/packages/repair-cloud/1.2.0/release.json",
  "executionModes": ["remote"],
  "capabilitySummary": ["Appliance diagnosis", "Repair option assessment"],
  "status": "active",
  "evaluationStatus": "publisher-reported"
}
```

The signed release metadata must pin the descriptor and schema digests and sizes, and be validated against trusted registry metadata. The entry is illustrative, not a signed release. A searchable index is convenience metadata, not the security source of truth.

### 12.3 Personal intelligence profile example

```json
{
  "profileId": "my-everyday-assistant",
  "bindings": [
    {"registryId": "registry.example.org", "packageId": "org.example.repair-cloud", "version": "1.2.0", "providerId": "repair-eu", "enabled": true, "credentialRef": "vault:repair-service", "grantRef": "grant:repair-symptoms"},
    {"registryId": "registry.example.org", "packageId": "org.example.transit", "version": "1.0.0", "enabled": true, "grantRef": "grant:transport-read"}
  ],
  "policy": {"defaultRemoteAccess": "deny", "preferLocalForSensitiveData": true, "maxTaskCostMinor": 30, "currency": "EUR"}
}
```

Profiles allow users to compose several assistants for different purposes, switch providers, disable capabilities, export non-secret configuration and share a recipe without sharing credentials or personal data. Grant and credential references are resolved and validated by the runtime; importing a profile does not import authorization. The same dispatcher can serve different profiles and newly registered specialists without mandatory retraining.

### 12.4 Registry API and lifecycle

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/v1/packages?q=...` | Search public/authorized metadata with pagination. |
| GET | `/v1/packages/{id}/versions` | Discover releases and compatibility metadata. |
| GET | `/v1/packages/{id}/versions/{version}` | Retrieve signed release metadata and descriptor references. |
| GET | `/v1/revocations` | Retrieve signed revocation information; actual trust policy follows the chosen signed repository protocol. |
| POST | `/v1/publish` | Authenticated publisher submission; validation and review before listing. |
| POST | `/v1/reports` | Report security or quality problems. |

On connect, resolve and pin an exact release, verify signatures, validate schemas, inspect policy and price, obtain credentials through the secret broker, request scoped grants, optionally test with synthetic non-sensitive input, and activate the binding. Refresh signed metadata and health status separately from updating a package. Revocation prevents new invocation, including pinned versions; disable and revoke credentials where possible. A health check must not send personal context. Registry downtime should not disable already pinned and valid bindings while applicable freshness policy allows their use.

### 12.5 Developer ecosystem

A proposed developer CLI:

```bash
ipk init --type hybrid
ipk validate ./my-package
ipk test ./my-package
ipk build ./my-package --out dist/
ipk sign dist/org.example.transit-1.0.0.ipk
ipk publish dist/org.example.transit-1.0.0.ipk
```

These are planned command names, not an existing executable. The SDK should provide schema validation, a local test harness, mocked tool responses, permission-flow testing, and reproducible evaluation runners.

Package lifecycle states: `discovered`, `downloaded` (if artifacts exist), `verified`, `installed` or `connected`, `enabled`, `disabled`, `incompatible`, `quarantined`, and `removed`. Installation/connection and activation are separate operations. Updates must respect running task version pins and cannot silently expand permissions.

The store should distinguish publisher-provided metrics from independently verified results. Packages must identify their training data sources or disclose when they cannot, applicable licenses, base-model lineage, known failure modes, and evaluation scope. Public availability of a dataset does not by itself establish the right to train or commercially redistribute a derivative model.

For an initial developer ecosystem, use a curated static signed registry index with both hosted and local examples rather than building a full commercial marketplace. Add community publishing, moderation, discovery, and payments only after the package contract and runtime security model stabilize.
