# Sylar — Evaluation and design questions

> **Draft v0.2 · Proposed design.** Not an implemented API or security guarantee.

[← Project README](../README.md) · [Documentation index](README.md)

## 13. Evaluation and acceptance criteria

The platform must demonstrate that modular intelligence is useful, not merely technically possible. Evaluate the router, retrieval, specialist, agent runtime, and user-facing outcome separately.

### 13.1 Evaluation suite

| Metric | Proposed MVP target | Measurement |
| --- | --- | --- |
| Retrieval recall@5 | >= 95% | Correct specialist appears in top five on held-out requests. |
| Routing accuracy, known domains | >= 95% | Correct selection among supplied candidates. |
| Routing accuracy, unseen domains | >= 85% | Entire package families excluded from training. |
| Valid structured routing output | >= 99% | Native model outputs parse and satisfy the routing schema before repair. |
| No-match detection recall | >= 90% | Correct abstention when no suitable specialist is available. |
| End-to-end task completion | >= 85% | Successful completion of a defined supported benchmark. |
| Unauthorized action execution | 0 observed | Negative tests across permission, approval, and injection scenarios. |
| Package integrity bypass | 0 observed | Malformed archives, tampered signatures, missing files, revoked releases. |
| New package discovery | Pass | Connect held-out local and remote specialists and route without retraining. |
| Remote data-policy violations | 0 observed | Denied transfers, endpoint changes, credential leakage and unauthorized fallback tests. |
| Cost budget enforcement | Pass | Reject calls exceeding locally authorized budgets and reconcile provider charges. |
| Registry trust | Pass | Reject unsigned, revoked, substituted and conflicting descriptors. |

These are proposed acceptance thresholds, not measured performance or security guarantees. Report denominators, confidence intervals, task categories, model versions, quantization, device configuration, and failure cases. Zero observed violations is not proof that no vulnerabilities exist.

### 13.2 Comparative experiment

Use the same tasks, external data, and tools for the following baselines:

1. A general-purpose local model with all relevant tools.
2. Embedding-only routing to specialists.
3. Base FunctionGemma with the same candidate set.
4. Fine-tuned FunctionGemma with specialized models.
5. A larger local router or planner.
6. An optional cloud frontier model, subject to permitted data handling.

Measure task correctness, hallucinated facts, action correctness, clarification rate, memory consumption, cold and warm latency, token usage, energy where measurable, and cost. Include the overhead of retrieval, local model swapping, network latency, provider charges, synthesis, and multiple calls. Evaluate local-only, remote-only and hybrid profiles on the same tasks; record service revisions and provider failures. A smaller dispatcher does not automatically make the complete system faster or cheaper.

For each specialist, compare the fine-tuned model with its original base checkpoint and a simple non-LLM baseline where applicable. Use the same live-data tools in both cases to isolate the incremental value of training. Prefer deterministic algorithms when they are sufficient.

### 13.3 Security test cases

At minimum, test:

- A registry returning a substituted descriptor, a namespace collision, or revoked remote binding.
- A remote endpoint requesting unnecessary context, changing service revision or privacy terms, or exceeding the authorized cost.
- A remote API becoming unavailable, returning malformed output, or attempting an unauthorized cross-provider invocation.

- A package with an invalid signature, modified weights, unsafe archive path, or revoked publisher key.
- A manifest description that instructs the router to ignore the user or select an unrelated capability.
- A tool response that requests unauthorized personal data or a privileged operation.
- A valid approval reused for modified arguments or an expired task.
- A package attempting to call an undeclared capability or access another package's credentials.
- A network request redirected to a blocked internal address.
- A workflow exceeding step, token, memory, or network budgets.
- A cancelled task whose previous external write succeeded.
- An update that adds network or filesystem permissions without user consent.
- Installation of an unknown specialist with overlapping competencies and arbitrary identifiers.

## 16. Open questions and design trade-offs

- **Router capacity:** Can a 270M-parameter model reliably distinguish overlapping unseen capability descriptions across languages? If not, what size and architecture are justified?
- **Routing protocol:** Is a stable `dispatch` function plus argument binder more robust than exposing dynamic specialist schemas as native function calls?
- **Planner:** Can declarative workflows handle the majority of useful tasks, or does the platform need a larger general-purpose planning model from the first release?
- **Specialist granularity:** Should packages represent broad domains, narrow skills, or one independently evaluated capability each?
- **Model distribution:** When should a package ship full weights, a LoRA adapter, a reference to a pinned shared model, or a remote API descriptor?
- **Performance:** Does specialist loading and orchestration outweigh the efficiency of running one larger model continuously?
- **Trust:** Who verifies publisher identities, and how should packages be reviewed, revoked, and recovered when a signing key is compromised?
- **Privacy:** How much persistent personalization can improve results without overexposing data to packages?
- **Scheduling:** Should scheduling run on a local device, user-hosted service, or a managed control plane?
- **Ecosystem economics:** How will developers maintain data-dependent specialists and fund evaluation, updates, and distribution?

## 17. Related projects and technical references

The projects below are useful architectural reference points, not proof of novelty or exact feature equivalence. Their capabilities, versions, and licenses should be rechecked before adopting code or weights.

- [FunctionGemma documentation](https://ai.google.dev/gemma/docs/functiongemma) — small function-calling model and training guidance.
- [FunctionGemma model repository](https://huggingface.co/google/functiongemma-270m-it) — candidate dispatcher checkpoint.
- [Gemma Cookbook](https://github.com/google-gemini/gemma-cookbook) — model examples and training recipes.
- [Plano](https://github.com/katanemo/plano) — model routing and orchestration reference.
- [LocalRouter](https://github.com/LocalRouter/LocalRouter) — local model management and routing reference.
- [AIOS](https://github.com/agiresearch/AIOS) — agent operating-system concepts.
- [LocalAI](https://github.com/mudler/LocalAI) — local inference and extensibility reference.
- [OpenClaw](https://github.com/openclaw/openclaw) — personal agent runtime and automation reference.
- [Microsoft JARVIS / HuggingGPT](https://github.com/microsoft/JARVIS) — composition of independently available models.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) — candidate local inference engine.
- [Model Context Protocol](https://modelcontextprotocol.io/) — optional tool interoperability.
- [Agent2Agent Protocol](https://a2a-protocol.org/) — optional remote agent interoperability.
- [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12) — structured capability contracts.
- [The Update Framework](https://theupdateframework.io/) — signed software repository and update security.
- [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785) — canonical JSON representation for integrity metadata.
- [OWASP Top 10 for LLM and Generative AI Applications](https://genai.owasp.org/llm-top-10/) — AI-specific security threat reference.
