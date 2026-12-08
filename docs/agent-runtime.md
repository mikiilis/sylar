# Sylar — Agent runtime and orchestration

> **Draft v0.2 · Proposed design.** Not an implemented API or security guarantee.

[← Project README](../README.md) · [Documentation index](README.md)

## 7. Agent runtime and orchestration

### 7.1 Execution model

Every user request has a correlation ID. A request may be handled synchronously or converted into a persistent task. A task records its goal, initiating principal, policy snapshot, execution budget, package versions, plan, step outputs, and approvals.

The runtime supports:

- **Direct execution:** one specialist capability and an optional synthesis step.
- **Sequential execution:** later steps consume validated outputs from previous steps.
- **Parallel execution:** independent steps execute concurrently within resource limits.
- **Conditional execution:** the runtime evaluates a restricted predicate over validated results.
- **Human-in-the-loop execution:** the task pauses at an approval or clarification boundary.
- **Scheduled execution:** a user-approved trigger starts a bounded task under a specific permission grant.

Free-form recursive delegation and arbitrary code evaluation are out of scope for the initial version. Replanning is permitted only within a bounded iteration count, and any newly proposed operation undergoes policy evaluation.

### 7.2 Task lifecycle

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Planning
    Planning --> Running
    Planning --> WaitingForInput
    Running --> WaitingForInput
    Running --> WaitingForApproval
    WaitingForInput --> Planning: user responds
    WaitingForApproval --> Running: valid approval
    WaitingForApproval --> Failed: denied or expired
    Running --> Planning: bounded replan
    Running --> Completed
    Running --> Failed
    Running --> Cancelled
    Queued --> Cancelled
    Planning --> Cancelled
    WaitingForInput --> Cancelled
    WaitingForApproval --> Cancelled
    Completed --> [*]
    Failed --> [*]
    Cancelled --> [*]
```

Each transition is persisted in an append-only event stream within the task store. Read-only steps may be retried with bounded exponential backoff. Write operations require idempotency keys where supported by the destination. If an external write may have succeeded but its acknowledgment was lost, mark it as `outcome_unknown` and reconcile before retrying. Do not silently repeat potentially irreversible actions.

Cancellation prevents new steps and interrupts supported running operations. It does not imply that previously committed external effects have been undone.

### 7.3 Example plan: weekend trip

This example assumes the user's exact departure location and dates have already been collected. It uses hypothetical package IDs; they are not shipped integrations.

```json
{
  "taskId": "task_01",
  "goal": "Find a weekend trip within EUR 150 and create a calendar event after approval.",
  "budget": {
    "maxSteps": 12,
    "maxReplans": 2,
    "maxRuntimeMs": 180000,
    "maxModelTokens": 16000,
    "maxExternalRequests": 20,
    "maxPaidInferenceCostEUR": 0,
    "maxTransactionCostEUR": 0
  },
  "steps": [
    {
      "id": "transport",
      "capability": "org.example.transit.plan_journey",
      "dependsOn": []
    },
    {
      "id": "weather",
      "capability": "org.example.weather.forecast",
      "dependsOn": []
    },
    {
      "id": "budget",
      "capability": "org.example.budget.compare_options",
      "dependsOn": ["transport", "weather"]
    },
    {
      "id": "calendar",
      "capability": "org.example.calendar.create_event",
      "dependsOn": ["budget"],
      "requiresApproval": true
    }
  ]
}
```

The planner's output is only a proposal. Before execution, the runtime must bind concrete arguments, pin package versions, check schemas, detect dependencies and cycles, compute effective permissions, and ensure the plan is within budget. The calendar write remains blocked until its exact arguments are approved.

The EUR 150 limit is a planning constraint, not permission to spend money. The task has a transaction budget of zero, so actual ticket purchases or reservations involving payments are prohibited.

### 7.4 Scheduled and event-triggered automation

Automations run under their own narrowly scoped grants, separate from interactive chat sessions. Each automation has a trigger, task template, permitted capabilities, expiry or review policy, execution limits, and notification settings.

```json
{
  "id": "weekday-commute",
  "enabled": true,
  "trigger": {
    "type": "cron",
    "expression": "30 7 * * 1-5",
    "timezone": "Europe/Stockholm",
    "missedRunPolicy": "skip"
  },
  "task": {
    "capability": "org.example.transit.plan_journey",
    "arguments": {
      "origin": "Home station",
      "destination": "Work station",
      "departureTime": { "$ref": "trigger.scheduledAt" },
      "priority": "most_reliable"
    }
  },
  "grant": {
    "allowedCapabilities": ["org.example.transit.plan_journey"],
    "allowedEffects": ["read", "compute"],
    "maxRunsPerDay": 1,
    "expiresAfterDays": 90
  },
  "delivery": { "type": "local_notification" }
}
```

The scheduler must define daylight-saving behavior, persist run IDs to avoid duplicate execution, and respect device sleep, offline status, revocation, and expiry. The local-first MVP does not promise execution while the device is powered off. Automation templates cannot grant themselves broader authority.
