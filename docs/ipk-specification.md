# Sylar — Intelligence Package (IPK) specification

> **Draft v0.2 · Proposed design.** Not an implemented API or security guarantee.

[← Project README](../README.md) · [Documentation index](README.md)

## 5. Intelligence Package standard (IPK)

### 5.1 Definition

An Intelligence Package (IPK; proposed optional archive extension `.ipk`) is an independently developed, versioned, and connectable intelligent application built around one or more specialized AI models. It exposes discoverable cognitive capabilities through standardized interfaces and may include tools, user interfaces, workflows, skills, and agentic behaviors.

The IPK distribution and discovery contract describes its callable capabilities and how to connect or run them. An IPK may contain weights or adapters, reference remote artifacts, or consist of a signed descriptor for a remotely hosted model-backed specialist API. A remote IPK need not distribute weights or expose proprietary model internals. Tools, workflows, skills, and UI may support an IPK, but a model-free package is not an IPK.

Package identifiers use reverse-domain names, for example `org.example.transit`. Capability IDs are globally namespaced by package ID, such as `org.example.transit.plan_journey`.

Package versions follow semantic versioning. The package specification version is independent of the package version and of its model version.

### 5.2 Package types

| Type | Contents | Example |
| --- | --- | --- |
| `model` | Independently trained weights, an adapter, or a hosted specialist binding | Repair diagnosis specialist |
| `remote` | Signed capability descriptor, schemas, endpoint and authentication metadata | Hosted transport predictor |
| `hybrid` | Model-backed application with supporting tools, workflows, skills, or UI | Transport assistant |

Types are packaging classifications, not permission categories; each IPK must be built around at least one specialized AI model. Tools, workflows, skills, and UI may be included as supporting components, including as executors of individual capabilities. Every exposed capability still has its own schema, effects, and authorization policy.

### 5.3 Package layout

```text
org.example.transit-1.0.0.ipk
├── manifest.json
├── integrity.json
├── signature.json
├── LICENSE
├── README.md
├── models/
│   ├── transit-specialist-q4.gguf
│   └── model-card.md
├── schemas/
│   ├── plan-journey.input.json
│   └── plan-journey.output.json
├── tools/
│   └── transport-api.json
├── workflows/
│   └── journey-plan.json
├── ui/
│   └── itinerary-card.json
└── evals/
    └── report.json
```

The archive layout above is an example for a local/hybrid package; remote-only packages can omit the models directory and use a signed descriptor plus schemas. Large model artifacts may be distributed separately through content-addressed references. Every remote artifact must have a pinned cryptographic digest, declared size, license, and an approved download origin. Remote artifacts are verified before becoming executable.

Archives must be inspected before extraction. Absolute paths, parent traversal, unsafe links, duplicate normalized paths, and excessive expansion ratios are rejected. Installations are staged and activated atomically only after verification.

### 5.4 Manifest example: Transit specialist

The following JSON is a proposed IPK manifest, not an existing industry standard. Example IDs, model files, URLs, and resource values are illustrative. SHA-256 digests are maintained in the signed integrity index rather than duplicated here.

```json
{
  "specVersion": "0.2.0",
  "id": "org.example.transit",
  "version": "1.0.0",
  "type": "hybrid",
  "name": "Transit Intelligence",
  "description": "Plans public transport journeys and estimates route reliability.",
  "publisher": { "id": "org.example", "name": "Example Labs" },
  "license": "Apache-2.0",
  "runtime": { "platform": ">=0.2.0 <1.0.0" },
  "models": [
    {
      "id": "transit-specialist",
      "kind": "language-model",
      "format": "gguf",
      "artifact": "models/transit-specialist-q4.gguf",
      "engine": "llama.cpp",
      "parameterCount": 1000000000,
      "quantization": "Q4_K_M",
      "license": "Apache-2.0",
      "modelCard": "models/model-card.md",
      "resources": {
        "estimatedPeakRamMiB": 1800,
        "contextTokens": 4096,
        "accelerators": ["cpu", "metal", "cuda"]
      }
    }
  ],
  "capabilities": [
    {
      "id": "plan_journey",
      "description": "Compare public transport routes by duration, cost, transfers and reliability.",
      "examples": [
        "Find the most reliable train route to the airport.",
        "Compare bus and metro options for tomorrow morning."
      ],
      "limitations": ["Live transport data is required for current departures.", "Reliability estimates are not guarantees."],
      "languages": ["en", "sv"],
      "inputSchema": "schemas/plan-journey.input.json",
      "outputSchema": "schemas/plan-journey.output.json",
      "executor": { "kind": "workflow", "ref": "workflows/journey-plan.json" },
      "effect": "read",
      "permissions": ["transport.read"],
      "outputTrust": "untrusted"
    },
    {
      "id": "assess_routes",
      "visibility": "internal",
      "description": "Assess structured route alternatives using historical reliability signals.",
      "executor": { "kind": "model", "ref": "transit-specialist" },
      "inputSchema": { "type": "object", "required": ["routes"], "properties": { "routes": { "type": "array", "items": { "type": "object" }, "maxItems": 20 } }, "additionalProperties": false },
      "outputSchema": { "type": "object", "required": ["summary"], "properties": { "summary": { "type": "string" } }, "additionalProperties": false },
      "effect": "compute",
      "permissions": []
    },
    {
      "id": "fetch_routes",
      "visibility": "internal",
      "description": "Fetch public transport alternatives from an approved provider.",
      "executor": { "kind": "tool", "ref": "tools/transport-api.json" },
      "inputSchema": "schemas/plan-journey.input.json",
      "outputSchema": { "type": "object", "required": ["routes"], "properties": { "routes": { "type": "array", "items": { "type": "object" }, "maxItems": 20 } }, "additionalProperties": false },
      "effect": "read",
      "permissions": ["transport.read"]
    }
  ],
  "permissions": {
    "required": [
      {
        "id": "transport.read",
        "kind": "network",
        "origins": ["https://transport.example.org"],
        "methods": ["GET"],
        "purpose": "Retrieve schedules and disruption data.",
        "dataClasses": ["journey.origin", "journey.destination", "journey.departureTime"]
      }
    ],
    "optional": []
  },
  "evaluation": { "report": "evals/report.json" }
}
```

The `visibility` field defaults to `public`. Internal capabilities are not presented to the general dispatcher; they can be referenced by authorized workflows in the same package. Internal visibility does not bypass permission checks.

A package's `effect` declaration is a publisher claim. The runtime verifies effective actions against the executor's actual permission requirements, including transitive dependencies.

### 5.5 Input and output contracts

The platform adopts a restricted profile of JSON Schema Draft 2020-12 for structured invocation contracts. Remote schema references are disabled; all references resolve to verified package-local resources. Schemas describe syntax and structure, not the truth of generated content.

`schemas/plan-journey.input.json`:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "additionalProperties": false,
  "required": ["origin", "destination", "departureTime"],
  "properties": {
    "origin": { "type": "string", "minLength": 1, "maxLength": 256 },
    "destination": { "type": "string", "minLength": 1, "maxLength": 256 },
    "departureTime": { "type": "string", "format": "date-time" },
    "priority": { "enum": ["fastest", "cheapest", "most_reliable"], "default": "most_reliable" }
  }
}
```

`schemas/plan-journey.output.json` (minimal MVP contract):

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "additionalProperties": false,
  "required": ["routes", "summary", "dataAsOf"],
  "properties": {
    "routes": { "type": "array", "items": { "type": "object" }, "maxItems": 20 },
    "summary": { "type": "string", "maxLength": 8000 },
    "dataAsOf": { "type": "string", "format": "date-time" }
  }
}
```

The MVP route object is intentionally underspecified; production contracts should require individual route IDs, durations, currencies, sources, and the basis of reliability estimates. `dataAsOf` is supplied by the runtime from verified retrieval metadata, not invented by a model. Date-time format validation must be explicitly enabled in the validator.

### 5.6 Adapter-based package example

A package can also publish a LoRA adapter instead of a complete model. The adapter must reference an exact, verified base model and cannot silently substitute a different checkpoint.

```json
{
  "specVersion": "0.2.0",
  "id": "org.example.repair",
  "version": "1.0.0",
  "type": "model",
  "name": "Repair Specialist",
  "description": "Triage common household appliance failures using repair-case patterns.",
  "publisher": { "id": "org.example", "name": "Example Labs" },
  "license": "Apache-2.0",
  "runtime": { "platform": ">=0.2.0 <1.0.0" },
  "dependencies": [
    { "id": "org.example.base-gemma", "version": "1.0.0" }
  ],
  "models": [
    {
      "id": "repair-adapter",
      "kind": "lora-adapter",
      "format": "gguf",
      "artifact": "models/repair-lora.gguf",
      "baseModel": { "packageId": "org.example.base-gemma", "packageVersion": "1.0.0", "modelId": "base" },
      "engine": "llama.cpp",
      "license": "Apache-2.0"
    }
  ],
  "capabilities": [
    {
      "id": "diagnose",
      "description": "Suggest possible appliance faults and safe non-invasive checks.",
      "limitations": ["Does not certify electrical safety or authorize hazardous repairs."],
      "executor": { "kind": "model", "ref": "repair-adapter" },
      "effect": "compute",
      "permissions": [],
      "inputSchema": {
        "type": "object",
        "required": ["symptoms"],
        "properties": { "symptoms": { "type": "string", "maxLength": 4000 } },
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "required": ["possibleCauses", "safeChecks"],
        "properties": {
          "possibleCauses": { "type": "array", "items": { "type": "string" }, "maxItems": 10 },
          "safeChecks": { "type": "array", "items": { "type": "string" }, "maxItems": 10 }
        },
        "additionalProperties": false
      }
    }
  ],
  "permissions": { "required": [], "optional": [] }
}
```

Adapter compatibility must be validated against the base model digest, architecture, tokenizer, adapter format, and inference engine. The base model's own license remains applicable; the example adapter license does not override it.

### 5.7 Workflow example

`workflows/journey-plan.json` uses a proposed declarative workflow DSL. References are resolved by the runtime, not evaluated as arbitrary JavaScript. Steps must form an acyclic graph in v0.1.

```json
{
  "version": "0.1.0",
  "id": "journey-plan",
  "limits": { "maxSteps": 4, "timeoutMs": 60000 },
  "steps": [
    {
      "id": "fetch",
      "invoke": "org.example.transit.fetch_routes",
      "arguments": { "$ref": "input" }
    },
    {
      "id": "assess",
      "dependsOn": ["fetch"],
      "invoke": "org.example.transit.assess_routes",
      "arguments": { "routes": { "$ref": "steps.fetch.output.routes" } }
    }
  ],
  "output": {
    "routes": { "$ref": "steps.fetch.output.routes" },
    "summary": { "$ref": "steps.assess.output.summary" },
    "dataAsOf": { "$ref": "steps.fetch.metadata.retrievedAt" }
  }
}
```

A workflow can only reference declared capabilities. Its effective permission set is the union of reachable operations, evaluated at install time and checked again at invocation time. Cross-package calls require explicit dependencies and authorization. The runtime rejects cycles, unresolved references, unauthorized data transfer, and unbounded execution.

### 5.8 Tool and UI declarations

For the MVP, prefer declarative tools over arbitrary executable plugins. An HTTP tool descriptor binds an input schema to a fixed endpoint and method. The runtime performs the network request through its policy-controlled proxy.

`tools/transport-api.json`:

```json
{
  "kind": "http",
  "method": "GET",
  "url": "https://transport.example.org/routes",
  "query": {
    "from": { "$ref": "input.origin" },
    "to": { "$ref": "input.destination" },
    "departure": { "$ref": "input.departureTime" }
  },
  "response": { "maxBytes": 1048576, "timeoutMs": 10000, "contentType": "application/json" },
  "permission": "transport.read"
}
```

The runtime validates and encodes arguments, rejects unauthorized redirects, and validates response size and schema. Authentication secrets, if needed, are injected by a broker and never included in the model prompt.

`ui/itinerary-card.json`:

```json
{
  "version": "0.1.0",
  "component": "ResultCard",
  "title": "Journey options",
  "fields": [
    { "component": "Text", "value": { "$ref": "output.summary" } },
    { "component": "DataList", "value": { "$ref": "output.routes" } }
  ]
}
```

IPK UI declarations use an allowlisted component catalog. They cannot inject arbitrary HTML or scripts, access credentials, or render their own trusted permission prompts. Any actionable UI component must invoke a validated runtime operation and follow the same approval policy as a chat request.

### 5.9 Remote package example: hosted specialist

The following descriptor represents a provider-hosted specialist whose model weights are not distributed. The publisher signs the manifest and its schemas; this authenticates the declaration, not the behavior of the running remote model. All URLs and values are illustrative.

```json
{
  "specVersion": "0.2.0",
  "id": "org.example.repair-cloud",
  "version": "1.2.0",
  "type": "remote",
  "name": "Repair Intelligence API",
  "description": "Diagnose common household appliance faults and estimate repair options.",
  "publisher": {"id": "org.example", "name": "Example Labs"},
  "license": "Apache-2.0",
  "runtime": {"platform": ">=0.2.0 <1.0.0"},
  "providers": [
    {
      "id": "repair-eu",
      "kind": "remote",
      "protocol": "ipk-invoke/0.2",
      "baseUrl": "https://repair.example.org",
      "invokePath": "/v1/invoke",
      "auth": {"kind": "oauth2", "audience": "https://repair.example.org", "scopes": ["repair:invoke"]},
      "serviceRevision": "repair-2026-11",
      "region": "EU",
      "timeoutMs": 15000,
      "dataPolicy": {"policyUrl": "https://repair.example.org/privacy", "retentionDays": 0, "trainingUse": false, "verification": "publisher-declared"},
      "pricing": {"currency": "EUR", "unit": "invocation", "amountMinor": 2, "verification": "publisher-declared"}
    }
  ],
  "capabilities": [
    {
      "id": "diagnose",
      "description": "Identify likely appliance faults from symptoms and suggest safe next steps.",
      "examples": ["My washing machine will not drain."],
      "limitations": ["Not a substitute for inspection by a qualified technician."],
      "languages": ["en"],
      "inputSchema": {"type": "object", "required": ["symptoms"], "properties": {"symptoms": {"type": "string", "maxLength": 2000}}, "additionalProperties": false},
      "outputSchema": {"type": "object", "required": ["assessment"], "properties": {"assessment": {"type": "string", "maxLength": 8000}}, "additionalProperties": false},
      "executor": {"kind": "remote", "ref": "repair-eu"},
      "effect": "compute",
      "permissions": ["repair.remote.invoke"],
      "outputTrust": "untrusted"
    }
  ],
  "permissions": {"required": [{"id": "repair.remote.invoke", "kind": "network", "origins": ["https://repair.example.org"], "methods": ["POST"], "purpose": "Send appliance symptoms for remote inference.", "dataClasses": ["appliance.symptoms"]}], "optional": []}
}
```

The manifest license applies to the descriptor and does not grant rights to the remote model weights or service. Service terms, privacy policy, availability, rate limits and price are separate. A provider's retention and training-use declarations are claims, not enforceable technical guarantees. The user may reject providers whose policy cannot be verified to their satisfaction.

A hybrid package can expose multiple bindings for the same capability: e.g., a local quantized model for routine requests and a remote specialist for more complex cases. The runtime must check semantic compatibility and policy before selecting a binding; a local failure does not grant permission to transfer data remotely.

### 5.10 Structured questionnaires and agent input

Packages may declare bounded, schema-backed forms for tasks requiring missing parameters. The UI renderer supports approved field types (text, number, date, select, checkbox), field validation, sensitivity classification, and a preview of data to be shared. The runtime stores submitted values in task state and validates them before resuming the agent. Package-supplied scripts and arbitrary HTML are not allowed in the MVP. A form submission authorizes only the explicitly described data and operation; it does not implicitly authorize payment, external writes, or unrelated remote calls.

## 8. Platform API and remote invocation protocol

The interface below is a proposed TypeScript contract for the control plane. It is not a library API currently available for installation.

```ts
type Effect = 'compute' | 'read' | 'write' | 'destructive' | 'financial';
type JsonValue = null | boolean | number | string | JsonValue[] |
  { [key: string]: JsonValue };

type CapabilityRef = {
  packageId: string;
  packageVersion: string;
  capabilityId: string;
};

type InvocationRequest = {
  taskId: string;
  stepId: string;
  capability: CapabilityRef;
  arguments: Record<string, JsonValue>;
  idempotencyKey?: string;
};

type InvocationResult = {
  status: 'ok' | 'error' | 'approval_required' | 'outcome_unknown';
  output?: JsonValue;
  error?: { code: string; message: string; retryable: boolean };
  provenance: {
    capability: CapabilityRef;
    artifactDigest?: string;
    startedAt: string;
    completedAt?: string;
    sources?: Array<{ uri: string; retrievedAt: string }>;
  };
};

interface IntelligenceRuntime {
  discover(query: string, limit?: number): Promise<CapabilityRef[]>;
  invoke(request: InvocationRequest): Promise<InvocationResult>;
  startTask(goal: string): Promise<{ taskId: string }>;
  cancelTask(taskId: string): Promise<void>;
}
```

The authenticated caller identity, effective permissions, and approval state are derived from runtime-controlled context, never trusted from an invocation payload. The runtime generates provenance and timing metadata. Package outputs cannot impersonate trusted runtime metadata.

Suggested control-plane HTTP endpoints (optional; desktop IPC may be preferable):

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/v1/packages` | List installed package versions and status. |
| POST | `/v1/packages/install` | Start verified package installation. |
| GET | `/v1/capabilities` | List enabled and visible capabilities. |
| POST | `/v1/tasks` | Submit a goal and create a task. |
| GET | `/v1/tasks/{id}` | Retrieve task state and validated results. |
| GET | `/v1/tasks/{id}/events` | Subscribe to task events using SSE. |
| POST | `/v1/tasks/{id}/cancel` | Request cancellation. |
| POST | `/v1/approvals/{id}/decision` | Submit an authenticated approval or denial. |
| POST | `/v1/automations` | Create an automation pending authorization. |

For a desktop-local deployment, bind HTTP to loopback by default and require authentication even for local callers. Protect against browser-origin attacks and DNS rebinding; enforce explicit origin and host allowlists, CSRF defenses where cookie authentication is used, and request size/rate limits. Do not expose an unauthenticated inference or privileged execution API to the LAN. A desktop app should prefer narrow, authenticated IPC if it does not need HTTP interoperability.

### 8.1 Remote provider invocation contract

The initial native provider protocol is a versioned HTTPS JSON API. The platform may also support adapters for OpenAI-compatible inference endpoints, MCP tools, and A2A-compatible agent services. These adapters translate into IPK capability contracts; protocol compatibility alone does not establish trust or authorize data sharing.

Example request to the provider's declared `/v1/invoke` endpoint (the broker attaches a scoped credential in the HTTP Authorization header):

```json
{
  "protocolVersion": "0.2",
  "invocationId": "inv_01",
  "capabilityId": "org.example.repair-cloud.diagnose",
  "packageVersion": "1.2.0",
  "requestedServiceRevision": "repair-2026-11",
  "arguments": {"symptoms": "Washing machine does not drain."},
  "limits": {"timeoutMs": 15000, "maxOutputBytes": 16000, "maxCostMinor": 2, "currency": "EUR"}
}
```

Example response:

```json
{
  "invocationId": "inv_01",
  "status": "ok",
  "serviceRevision": "repair-2026-11",
  "output": {"assessment": "A blocked drain filter is one possible cause. Check the manual before inspecting it."},
  "usage": {"currency": "EUR", "costMinor": 2},
  "requestId": "provider_req_42"
}
```

The broker verifies the response schema, invocation identity and declared compatibility. Service-revision and cost metadata are provider-reported unless independently attested or reconciled. Providers that cannot pin a revision must declare a mutable service; reproducibility-sensitive profiles may exclude them. The runtime records its own timing and policy decisions. The remote response is untrusted content, including any proposed follow-up invocation.

Support deadlines, cancellation where supported, bounded retries, rate limits, health checks, and normalized errors. For state-changing calls, require idempotency and outcome reconciliation; do not blindly retry a timed-out operation. Remote agents cannot inherit the platform's credentials or directly execute other packages. A provider-side write requires a separately declared effect and authorization; remote compute permissions alone are insufficient. Remote platform deployments additionally require authenticated tenant isolation and scoped service identities.
