# OpenDelegation

## Open Delegation and Provenance Infrastructure for Autonomous Systems

### Draft Proposal

---

# Vision

OpenDelegation is an open-source protocol and runtime initiative focused on secure delegation, execution provenance, and revocable authority for autonomous systems.

The project does not aim to replace existing:

* authentication systems
* workflow engines
* orchestration runtimes
* service meshes
* agent communication protocols

Instead, OpenDelegation provides a standardized delegation and provenance layer that composes proven distributed systems primitives into a coherent execution model for agentic and autonomous environments.

The primary goal is to make autonomous execution:

* attributable
* revocable
* auditable
* capability-bounded
* causally traceable

without reinventing mature infrastructure unnecessarily.

---

# Problem Statement

Current agent ecosystems largely optimize for:

* interoperability
* tool calling
* model orchestration
* transport protocols

However, autonomous execution introduces unresolved challenges around:

* delegated authority
* recursive execution
* provenance reconstruction
* cancellation propagation
* trust boundaries
* capability escalation
* revocation semantics

Most current systems cannot reliably answer:

* who initiated an action
* which permissions were delegated
* which agent caused a side effect
* how authority propagated
* whether delegated rights are still valid
* how cancellation should propagate
* how compromised authority should be revoked

OpenDelegation focuses on these problems directly.

---

# Core Principles

## 1. Delegation Is a First-Class Primitive

Execution and authority are treated separately.

An invocation alone does not imply unrestricted authority.

All delegated execution must carry:

* explicit capabilities
* temporal constraints
* execution budgets
* recursion limits
* revocation metadata
* provenance lineage

The model follows capability-security principles instead of implicit trust inheritance.

---

## 2. Provenance by Default

Every delegated action should remain reconstructable.

The system models execution as a causally linked delegation graph where:

* nodes represent executions
* edges represent authority propagation

All actions become attributable to:

* original initiators
* delegated actors
* inherited capabilities
* execution ancestry

---

## 3. Event-Sourced Execution

Execution history is represented as immutable events.

Examples:

* CapabilityGranted
* DelegationCreated
* ToolInvoked
* AgentEscalated
* MemoryWritten
* CapabilityRevoked
* ExecutionCancelled
* CompensationTriggered

This enables:

* replayability
* deterministic auditing
* forensic analysis
* temporal debugging
* distributed observability

---

## 4. Revocation Must Be Native

Delegated authority must remain revocable throughout execution.

OpenDelegation aims to support:

* cascading revocation
* subtree cancellation
* execution leases
* compensation workflows
* bounded authority propagation

Revocation is treated as part of execution semantics, not an afterthought.

---

## 5. Reuse Proven Infrastructure

OpenDelegation intentionally avoids reinventing mature systems.

The project should integrate existing proven technologies wherever possible.

Examples include:

* OAuth2 / OIDC
* SPIFFE/SPIRE
* OpenTelemetry
* OPA / Cedar
* Temporal
* Biscuit Tokens
* Macaroons
* Kafka / NATS

The project focuses on missing delegation semantics rather than replacing existing infrastructure.

---

# Architectural Direction

## Delegation Graph Model

OpenDelegation models execution as a signed delegation DAG (Directed Acyclic Graph).

Each node may represent:

* agent execution
* tool invocation
* memory mutation
* delegated task
* external side effect
* compensation action

Each edge represents:

* delegated authority
* trust propagation
* causal dependency
* cancellation propagation
* capability inheritance

This model naturally supports:

* branching execution
* parallel workflows
* partial rollback
* subtree cancellation
* causal provenance tracing

---

# Proposed Initial Scope (v0)

The initial project scope should remain intentionally narrow.

## Included

* capability delegation
* delegation graph semantics
* immutable provenance events
* subtree cancellation semantics
* revocation propagation
* execution lineage tracing
* OpenTelemetry compatibility
* reference token format
* policy evaluation hooks

## Excluded (initially)

* memory systems
* trust marketplaces
* reputation scoring
* semantic reasoning engines
* autonomous negotiation
* model hosting
* orchestration replacement
* vector databases
* agent marketplaces

The project should avoid becoming a generalized “AI operating system.”

---

# Recommended Technical Stack

The proposal intentionally favors technologies with strong distributed systems properties.

## Core Runtime

### Rust

Recommended for:

* core runtime
* capability validation
* graph execution engine
* cryptographic verification
* policy enforcement
* event streaming infrastructure

Reasons:

* memory safety
* strong concurrency model
* predictable performance
* low-level systems control
* growing distributed systems ecosystem

Rust is particularly well-suited for:

* secure execution runtimes
* event-driven systems
* cryptographic infrastructure
* high-concurrency orchestration layers

---

## SDKs and Integrations

### TypeScript

Recommended for:

* SDKs
* web integrations
* orchestration adapters
* developer tooling
* browser-compatible clients

Reasons:

* large ecosystem
* strong adoption in AI tooling
* excellent interoperability
* accessibility for contributors

Likely important for:

* A2A integrations
* MCP integrations
* Temporal adapters
* observability tooling

---

## Policy Layer

### Rego / Cedar

Rather than inventing another policy language:

* leverage Open Policy Agent (Rego)
* support Cedar compatibility

This avoids introducing unnecessary policy DSL fragmentation.

---

## Storage Layer

OpenDelegation should remain storage-agnostic initially.

Recommended patterns:

* append-only event stores
* graph databases
* streaming-first architectures

Potential integrations:

* PostgreSQL
* Kafka
* NATS
* Redpanda
* Neo4j
* FoundationDB

---

## Isolation Layer

Execution isolation should rely on proven sandboxing approaches:

* WASM
* Firecracker
* gVisor
* container isolation

rather than custom execution sandboxes.

---

# Example Delegation Flow

```text id="jxb9l0"
User
  ↓
Planner Agent
  ↓ delegates scoped capability
Research Agent
  ↓ delegates limited search capability
Search Tool
```

Delegated capabilities may contain:

* expiration time
* recursion depth
* token budget
* tool restrictions
* revocation conditions
* execution scope

All delegation edges become auditable graph events.

---

# Example Delegation Token

```json id="m08w1m"
{
  "issuer": "planner-agent",
  "subject": "research-agent",
  "capabilities": [
    "search.read",
    "report.write"
  ],
  "max_depth": 1,
  "expires_at": "2026-06-01T00:00:00Z",
  "budget": {
    "tokens": 20000,
    "cost_usd": 2
  },
  "revocable": true,
  "parent": "delegation-id"
}
```

The token model should preferably extend existing capability systems such as:

* Biscuit
* Macaroons
* OAuth2 Token Exchange

rather than introducing incompatible cryptographic formats.

---

# Contribution Philosophy

OpenDelegation is intended to be:

* open
* protocol-oriented
* implementation-agnostic
* ecosystem-friendly
* contribution-driven

The project should encourage collaboration from:

* distributed systems engineers
* security researchers
* infrastructure developers
* workflow/runtime maintainers
* policy engine contributors
* observability specialists

The goal is not to centralize the ecosystem around a proprietary runtime, but to define reusable delegation semantics that multiple runtimes and orchestration systems can adopt.

---

# Long-Term Vision

OpenDelegation aims to help autonomous systems evolve from:

* implicit trust
* opaque execution
* unbounded delegation
* weak provenance

toward:

* explicit authority propagation
* revocable execution
* auditable causal graphs
* bounded capabilities
* trust-aware orchestration

The long-term opportunity is not another agent framework.

It is standardized authority management for autonomous execution systems.

---

# Proposed Initial Deliverables

## Phase 1

* delegation graph specification
* event model
* capability token schema
* OpenTelemetry mapping
* reference Rust implementation

## Phase 2

* TypeScript SDK
* Temporal integration
* OPA/Cedar adapters
* revocation propagation engine

## Phase 3

* ecosystem integrations
* A2A compatibility layer
* visualization tooling
* execution replay tooling
* provenance explorer

---

# Guiding Principle

OpenDelegation should not attempt to own the entire autonomous systems stack.

Its responsibility is narrower and more fundamental:

> defining secure, auditable, revocable delegation semantics for autonomous execution systems.