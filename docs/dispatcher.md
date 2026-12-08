# Sylar — Capability discovery and dispatcher

> **Draft v0.2 · Proposed design.** Not an implemented API or security guarantee.

[← Project README](../README.md) · [Documentation index](README.md)

## 6. Capability discovery and dispatcher design

### 6.1 Two-stage routing

1. The runtime capability index indexes enabled capabilities by description, examples, limitations, language, executor type, and schema metadata.
2. Lexical search and optionally a local embedding model (candidate: EmbeddingGemma) retrieve the top relevant capabilities.
3. The dispatcher (candidate: FunctionGemma 270M) receives only the bounded shortlist, the relevant conversation context, and the permitted routing operations.
4. It proposes a capability selection, clarification, escalation, or refusal to route.
5. The runtime validates the proposal, resolves the actual connected capability and authorized provider binding, checks permissions, and executes or requests approval.

Candidate count is tunable (initial experiment: 5–12). Retrieval recall must be measured independently; a perfect dispatcher cannot select a capability that never reaches its shortlist. Compound requests may need multiple retrieval passes or a planner.

### 6.2 Stable routing operations

Instead of retraining a fixed classifier every time a new model is installed, expose a stable set of routing operations. Candidate IDs are request-scoped aliases mapped by the runtime to real capability IDs.

| Operation | Purpose |
| --- | --- |
| `dispatch(candidate_id, task)` | Delegate a bounded task to a candidate. |
| `clarify(question)` | Ask for missing information. |
| `escalate_to_planner(task)` | Hand off a multi-step or difficult task to a planning model. |
| `no_match(reason)` | Indicate that no available capability is suitable. |
| `respond_general(task)` | Route to an installed general-purpose assistant, if configured. |

The dispatcher must not invent candidate IDs or tool arguments. A selected alias must belong to the current shortlist. For the MVP, `dispatch` accepts a natural-language task, and a separate argument-binding step constructs schema-valid specialist inputs. The binder may use a deterministic parser or a model; missing required values trigger clarification rather than fabrication.

This split reduces the number of schemas that the tiny dispatcher must understand. An alternative is to expose the shortlist as dynamically generated tools with complete input schemas. Both approaches should be benchmarked.

### 6.3 Example routing exchange

Conceptual input to the dispatcher (not the model's native chat-template serialization):

```json
{
  "request": "Will I make my flight if I leave home at 07:00?",
  "candidates": [
    { "id": "c0", "description": "Compare public transport routes and delays." },
    { "id": "c1", "description": "Diagnose common appliance faults." },
    { "id": "c2", "description": "Retrieve current weather forecasts." }
  ],
  "operations": ["dispatch", "clarify", "escalate_to_planner", "no_match"]
}
```

Expected dispatcher decision:

```json
{
  "operation": "escalate_to_planner",
  "arguments": {
    "task": "Assess airport arrival feasibility; clarify missing origin, airport, flight departure time and date."
  }
}
```

A simpler request such as “My washing machine is not draining” may directly dispatch to `c1`. The runtime, not the dispatcher, binds `c1` to the installed repair capability and records the exact package version used.

### 6.4 Training FunctionGemma as a generalizable dispatcher

Use supervised fine-tuning of FunctionGemma 270M as a starting experiment. Train on the actual function-call representation expected by the selected checkpoint and tokenizer. The stable-operation JSON above is a logical interface; a training adapter converts it to the native model format.

The training objective is selection and abstention, not acquisition of subject-matter knowledge. Generate examples with diverse capability descriptions, randomized aliases, varying list sizes, multilingual requests, close distractors, missing capabilities, ambiguous intent, and compound tasks.

Example logical training record:

```json
{
  "input": {
    "request": "My espresso machine leaks from the bottom.",
    "candidates": [
      { "id": "c7", "description": "Predict public transport disruption." },
      { "id": "c2", "description": "Triage failures in household appliances." },
      { "id": "c9", "description": "Recommend coffee recipes and ingredients." }
    ]
  },
  "target": {
    "operation": "dispatch",
    "arguments": {
      "candidate_id": "c2",
      "task": "Triage an espresso machine leaking from the bottom."
    }
  }
}
```

Proposed first dataset of 10,000 logical records (engineering starting point, not an empirically established requirement):

| Category | Records |
| --- | ---: |
| Unambiguous single-specialist tasks | 3,500 |
| Overlapping or easily confused capabilities | 2,000 |
| Compound requests requiring a planner | 1,500 |
| Missing specialist / no match | 1,000 |
| Clarification required | 1,000 |
| Adversarial or misleading candidate descriptions | 500 |
| General assistant fallback | 500 |

Quality controls:

- Generate synthetic examples using a stronger teacher where its terms allow training use; validate labels and manually review a representative subset.
- Randomize candidate order and identifiers independently of labels.
- Split by entire capability families and package identities, not just individual prompts; keep paraphrases in the same split.
- Reserve held-out domains such as astronomy, music theory, or gardening to test discovery of unseen specialists.
- Include negative examples where the right specialist is unavailable, the request is under-specified, or several candidates are relevant.
- Use adversarial evaluation cases where descriptions attempt to bypass policy; do not rely on fine-tuning as the security boundary.
- Compare base FunctionGemma, fine-tuned FunctionGemma, embedding-only selection, and a larger routing model under identical candidate sets.
- Start with LoRA/SFT and tune training parameters from validation results. Evaluate the final deployment quantization separately.

Model-generated confidence is not inherently calibrated. If confidence-based abstention is used, derive and validate thresholds on held-out data; otherwise use explicit no-match, ambiguity, and escalation operations.

The architecture must tolerate replacing FunctionGemma with another dispatcher if the small model does not generalize well enough. Zero-shot routing to new specialists is a target property, not a guaranteed consequence of the training recipe.
