# NeuroverseOS Governance & Plan Checking: Engineering Onboarding & Technical Manual

> A snapshot written on 2026-12-08 from the code as it stood that day, made with Bevia and NotebookLM. The code is the authority: where this and the code disagree, the code wins.

## 1. Engine Purpose and Architecture Boundary

### 1.1 Strategic Importance of Deterministic Governance

In modern multi-agent software platforms and autonomous physical robotics, overall system reliability depends on an absolute decoupling of intent proposal from execution authorization. Generative language models, spatial planners, and human operators produce non-deterministic proposals—API tool invocations, motion trajectories, and task sequences—derived from probabilistic heuristics. The `@neuroverseos/governance` engine functions as the deterministic, fail-closed authorization runtime for NeuroverseOS. It strictly separates action proposal (proposers: neural networks, spatial planners, human wearers) from action permission (the rulebook engine) and action execution (executors: API tool drivers, programmable logic controllers, runtime adapters). The governance engine operates as a pure, stateless evaluator. It does not generate plan trees, synthesize natural language prompts, hold persistent state across restarts, or issue physical motor commands.

```text
+-----------------------------------------------------------------------+
|                            ACTION PROPOSER                            |
|            (LLMs, Task Planners, Human Wearer Interfaces)             |
+-----------------------------------------------------------------------+
                                    |
                                    | Proposed Action / Tool Call / Plan
                                    v
+-----------------------------------------------------------------------+
|                        HARNESS / TRUSTED LAYER                        |
|   (Resolves Scopes, Compiles Harness Facts, Computes Derived Facts,   |
|      Reserves Spend, Verifies Cryptographic Ed25519 Approvals)        |
+-----------------------------------------------------------------------+
                                    |
                                    | Assembled Request
                                    v
+-----------------------------------------------------------------------+
|                       @neuroverseos/governance                        |
|        (Pure Stateless Evaluator: evaluate() / evaluatePlan())        |
|  Evaluates Authority Hierarchy, Rules, Limits, and Fact Constraints   |
+-----------------------------------------------------------------------+
                                    |
                                    | Deterministic Verdict:
                                    | ALLOW, LIMIT, PAUSE, or BLOCK
                                    v
+-----------------------------------------------------------------------+
|                            ACTION EXECUTOR                            |
|        (API Driver, PLC, SDK / Invoked ONLY on ALLOW or LIMIT)        |
+-----------------------------------------------------------------------+
```

### 1.2 Multi-Domain Scope & Dialect Architecture

The primary mission of `@neuroverseos/governance` is to deliver unified task- and permission-level authorization across software AI agents invoking API tools, autonomous industrial robotics operating on enterprise floors, and human operators wearing smart glasses. Rather than maintaining fragmented engines for software and hardware domains, NeuroverseOS routes all evaluation through a single pure evaluator (`evaluate` in `src/evaluate.ts`) driven by a normalized dialect structure (`src/model.ts`). The engine natively accepts two formal specification formats: the software agent format (`neuroverse-governance/1`, specified in SPEC.md § 16) and the physical robotics dialect (`robot-domain-rules/3`, specified in SPEC.md § 1–15).

| Architectural Dimension | Software Agents (`neuroverse-governance/1`) | Physical Robotics (`robot-domain-rules/3`) |
| ------ | ------ | ------ |
| **Target Entities** | Software AI Agents, Subagents, API Tool Calls | Physical Industrial Robots, Smart Glasses Wearers |
| **Request Data Entities** | principal, participant, delegation, tool, scope, args | participant, action, areaId |
| **Core Decision Mechanics** | Principal authority, payload fields bound strictly to typed facts, scope boundaries | Zone rules, area role limits, spatial movement permissions |
| **Plan Constraint Types** | Tool ordering (`before`), cumulative invocation caps (`at_most`, `at_least`) | Spatial continuity checks (`plan_area_continuity`) |
| **Specification Source** | SPEC.md § 16 | SPEC.md § 1–15 |
| **Provenance Source** | Native `@neuroverseos/governance` Extension | Derived from robot-domain-rules 0.5.3 (ef13e19) |

### 1.3 Strict Runtime Boundary & System Non-Responsibilities

To guarantee mathematical determinism, zero-dependency purity, and predictable execution latency, `@neuroverseos/governance` enforces an uncompromising system boundary. Upstream harnesses, fleet managers, spatial tracking networks, and Programmable Logic Controllers (PLCs) must retain complete ownership of out-of-scope responsibilities:

* **Not a Planner:** The engine does not perform search heuristics, generate plan trees, or re-order execution steps. It evaluates static plan trees supplied by upstream planners, predicting only explicitly declared state effects (`set`, `add`, `subtract`).
* **Not a Model or Text Judge:** The evaluator never parses prompt text, reasoning traces, natural language messages, or LLM commentary. It evaluates solely declared argument payload fields as structured facts against typed rule predicates.
* **Not a Physical Safety PLC:** The engine computes legal permission ceilings (ALLOW, LIMIT, PAUSE, BLOCK), but it is not a safety-rated physical controller. It does not replace ISO 10218 (industrial robots), ISO 3691-4 (driverless trucks), or ISO 13482 (personal care robots) hardware interlocks or safety stops.
* **Not a Fact Source or Ledger Store:** The engine maintains no databases, network connections, or live system clocks. It relies entirely on caller-supplied facts, execution history, current timestamp (`now`), and harness-projected spend totals. Fact provenance and freshness are strictly upstream concerns; a people count or financial balance provided by the harness is evaluated as absolute ground truth.

This architectural perimeter ensures that every decision computed by the core engine is purely a function of its explicit inputs.

## 2. Request Decision Lifecycle: The Path to ALLOW, LIMIT, PAUSE, or BLOCK

### 2.1 The Four Deterministic Verdicts & Rejection Privacy

Every action authorization request evaluated by `@neuroverseos/governance` resolves to exactly one of four outcome statuses:

1. ALLOW: The proposed action is permitted unconditionally under matching rules at the governing authority level.
2. LIMIT: The proposed action is permitted within explicit numeric ceiling parameters (such as maximum operational speed, spatial movement bounds, or currency caps). The executor must enforce these ceilings during execution.
3. PAUSE: Action execution is halted. This occurs when work requires explicit human approval (populating `approvalRequests`) or when environmental fact conditions must shift before execution can proceed.
4. BLOCK: Absolute denial driven by explicit deny rules, missing required facts (`required_facts`), malformed argument payloads (`args_wellformed`), undeclared tools/scopes, or delegation authority breaches.

#### Rejection Mechanics & Strict Privacy Invariant

When an approval is presented but fails validation (e.g., wrong scope, expired time window, or argument digest mismatch), the pure evaluator returns a PAUSE status. The rejection reasons are recorded in the `approvalsRejected` array on the returned decision. To prevent cryptographic leakage and maintain strict privacy boundaries, `approvalsRejected` items carry an explicit, minimal data shape:

```json
{
  "id": "app_ref_0182",
  "nonce": "nonce_99281a",
  "code": "args_mismatch",
  "reason": "Approval argument digest does not match request argument digest"
}
```

**The Privacy Invariant:** The decision payload **never** echoes approval Ed25519 signatures, raw public key material, or full approval objects. Furthermore, a rejected approval yields a PAUSE with a fresh `approvalRequest`, allowing legitimate human re-authorization without ever triggering an immediate retry loop or a catastrophic BLOCK.

### 2.2 Tool-Call Adapter Execution Pipeline (`govern()`)

The tool-call adapter (`adapters/tool-call/index.ts`) provides the primary reference wrapper `govern(call, session, harness, executor)` that bridges raw model tool calls to the pure evaluator. The exact, atomic call ordering during pipeline execution is structured as follows:

```text
Caller
  │
  │ 1. Parse Call & Resolve Scope
  ├─────────────────────────────────> harness.resolveScope(call)
  │
  │ 2. Gather Harness Facts & Derived Facts
  ├─────────────────────────────────> harness.facts(scope) / harness.derive(args)
  │
  │ 3. Reserve Atomic Spend
  ├─────────────────────────────────> SpendLedger.reserve(bucket, amount)
  │
  │ 4. Verify Cryptographic Approvals
  ├─────────────────────────────────> verifyApproval(app, trustedKeys) -> verifiedHandle
  │
  │ 5. Execute Pure Evaluator
  ├─────────────────────────────────> evaluate(rulebook, request)
  │
  │ 6. Claim Nonces Atomically (Only if ALLOW or LIMIT)
  ├─────────────────────────────────> NonceSet.claim(nonce)
  │
  │ 7. Invoke Executor (Only if ALLOW or LIMIT)
  └─────────────────────────────────> executor(call, limits) -> Commit Spend & Log
```

### 2.3 Pre-Executor vs. Post-Executor Failure Mechanics & Governed Interface

The `govern()` adapter wraps execution in a comprehensive error-handling harness, returning a strictly typed `Governed` interface:

```typescript
export interface Governed {
  readonly status: "ALLOW" | "LIMIT" | "PAUSE" | "BLOCK";
  readonly executed: boolean;
  readonly decision: GovernanceDecision;
  readonly request?: GovernanceRequest;
  readonly result?: T;
  readonly error?: {
    readonly stage: "parse" | "harness" | "evaluation" | "execution" | "reconcile";
    readonly message: string;
  };
  readonly callId?: string;
}
```

#### Pre-Executor Failure Handling

If failure occurs prior to tool invocation—due to malformed JSON (`tool_call_malformed`), a harness exception (`harness_failed`), or an evaluation verdict of BLOCK or PAUSE (`evaluation_failed`)—the pipeline fails closed:

* The adapter sets `executed: false` and assigns `setBy: "adapter"` to the corresponding check identifier (`tool_call_malformed`, `harness_failed`, or `evaluation_failed`).
* The tool executor is **never** invoked.
* **State Cleanup:** Atomic spend reservations are immediately released (`SpendLedger.release`), and claimed single-use approval nonces are unconsumed (`NonceSet.release`).

#### Post-Executor Throw Mechanics (Uncertain Outcome)

If the evaluator returns ALLOW or LIMIT and the adapter invokes the tool executor, but the executor throws an unhandled exception:

* The tool call enters an **uncertain outcome** state (`outcome: "uncertain"`).
* The spend reservation is **permanently committed** (`SpendLedger.commit`) because the remote system may have processed side effects prior to crashing.
* The single-use approval nonces remain **permanently consumed** in `NonceSet` to prevent replay attacks.
* The call is appended to execution history, and `harness.reconcile(call, error)` is invoked to settle state out-of-band.
* **The Reconcile Invariant:** Only confirmed remote non-execution during harness reconciliation permits an upstream system to release committed spend.

### 2.4 Atomic State Reservations & Concurrency Management

To eliminate race conditions when parallel agent threads attempt to consume shared budgets simultaneously, the reference harness utilizes an atomic reserve-then-commit pattern (`SpendLedger`). Before invocation of `evaluate()`, the harness calculates projected spend and executes `reserve(bucket, amount)`. If two concurrent requests hit a remaining budget of \$400 with simultaneous \$300 requests, both ledger operations execute sequentially in atomic memory blocks: the first reserves \$300 (leaving \$100), and the second reservation fails, causing the second request to evaluate with `projected_spend > cap`, returning BLOCK. Simultaneously, single-use nonces are managed via `NonceSet`. Nonces are validated during evaluation and claimed atomically (`consumed.claim(nonce)`) prior to executor invocation. If two parallel requests attempt to use the same approval nonce, exactly one claim succeeds; the second call fails nonce reservation and yields a PAUSE verdict with code `replayed`, releasing its spend reservation immediately.

## 3. Inviolable Engine Rules & Runtime Invariants

### 3.1 Strict Precedence & Tighten-Only Authority Hierarchy

The `@neuroverseos/governance` security model enforces an absolute authority hierarchy across all evaluations:

$$\text{Law (Highest)} > \text{Owner} > \text{Agent} > \text{Mission / Plan Overlay (Lowest)}$$

Rule precedence resolves via a strict mathematical ordering:

$$\text{BLOCK} > \text{PAUSE} > \text{LIMIT} > \text{ALLOW}$$

#### The Tighten-Only Principle

A lower authority level can **only tighten** constraints imposed by a higher authority level. Overrides attempted by lower authorities are logged as `authority-override` findings and ignored during decision processing:

* If law declares a `never` rule (e.g., blocking external data transfers), an owner or agent rule attempting to ALLOW external transfers has zero effect.
* Mission overlays (`neuroverse-governance-plan/1`) compiled via `compileMission` run strictly at `PLAN_AUTHORITY` (the lowest authority). Missions possess **no ALLOW power**; they can only introduce additional deny rules, wait conditions, ordering history constraints, or cumulative invocation caps (`at_most`, `at_least`).

### 3.2 Canonical JSON Encoding & Argument Binding

#### Canonical Serialization Standard (RFC 8785)

To guarantee that rulebook fingerprints, request digests, and Ed25519 cryptographic signatures match identically across heterogeneous runtimes (Node.js, Rust, Python, Go, Deno), all hashing and signing operations in `src/canonical.ts` utilize **RFC 8785 Canonical JSON** encoding.

```typescript
// UTF-8 SHA-256 Digest Derivation over RFC 8785 Canonical JSON
export function fingerprint(obj: unknown): string {
  const canonicalJson = canonicalize(obj); // RFC 8785: Sorted keys, no whitespace, exact float formatting
  return sha256Hex(utf8Encode(canonicalJson));
}
```

#### Arguments Binding Mechanics (`args_wellformed`)

Tool call argument payloads bind strictly to declared typed facts (`tools.args = { field: { fact, required? } }`). During request processing (Step 1b: `bindArgs` in `src/evaluate.ts`), the evaluator validates argument structure and computes the argument digest:

$$\text{argsDigest} = \text{fingerprint}(\text{args} \mathbin{??} \{\})$$

If an argument payload contains an undeclared field, a missing required field, a type mismatch, a non-JSON value, or a field that attempts to override a harness-supplied fact, the evaluator triggers an immediate pre-rule BLOCK under code `args_wellformed`.

```text
Raw Argument Payload: { "amount": 120, "currency": "EUR" }
        │
        ▼
[ bindArgs / Step 1b: Validate Types & Facts ]
        │
        ├─► Compute: argsDigest = fingerprint(args)
        │
        ▼
[ Bound Argument Fact: amount = 120 ] ──► Used in Rule Predicates
```

### 3.3 Bounded Delegation & Multi-Version Doors

#### Bounded Delegation Chains

When a principal agent delegates execution to a subagent via a delegation chain (`request.delegation = { id, roleId }`), the requested tool must be explicitly permitted by the acting role and **every intermediate role** in the delegation chain. If an unauthorized role exists anywhere in the chain:

1. Execution is immediately blocked.
2. The decision code `delegation_exceeds_authority` explicitly names the exact first failing link in the chain.

#### Multi-Version Interface Hardening

Specification formats (`neuroverse-governance/1` and `robot-domain-rules/3`) are versioned independently of NPM package releases (1.0.0-rc.2). Version checks are enforced at every subsystem door (`src/version.ts`):

* Passing a `/3` robotics rulebook to a `/1` software adapter yields an immediate `scope_declared` / `v3_rulebook_refused_at_adapter` refusal.
* Presenting a `/1` approval object (`neuroverse-governance-approval/1`) at a `/3` robotics evaluator door is rejected by spec under code `version_mismatch`.

### 3.4 Threat Vector Matrix & Architectural Defenses

| Threat Vector | Subsystem Defense Mechanism | Proved / Verified By |
| ------ | ------ | ------ |
| **Rulebook Modification in Transit / Rest** | `validateRulebook` re-derives all area/scope role-limit `never` rules and structural findings, rejecting altered rulebooks. | `integrity.json`, `conformance/fingerprint.json` |
| **Altered Rulebook with Recomputed Fingerprint** | Deployment pins an Ed25519 public key; `verifyRulebookSignature` validates the rulebook against a pinned cryptographic signature. | `approvals-rulebook-signature-*`, `BOUNDARY.md` |
| **Forged or Unverified Approval Payload** | `verifyApproval` verifies Ed25519 signatures over RFC 8785 canonical JSON using trusted keys (`trustedKeys`), issuing an opaque verified handle. | `conformance/approvals.json`, `d3-unverified-handle-rejected` |
| **Replayed Approval Signature Across Calls** | Single-use nonces checked against `consumedApprovals` and claimed atomically via `NonceSet` prior to tool execution. | `approvals-replayed-is-refused`, `test/tool-call-adapter.test.ts` |
| **Intra-Plan Approval Nonce Replay** | Nonces consumed in early plan steps accumulate in `approvalsUsed` and carry forward into `consumedApprovals` for subsequent steps. | `approvals-plan-consumes-step-by-step`, `d5-plans.json` |
| **Agent Payload Argument Injection** | `bindArgs` enforces strict type checking and computes `argsDigest = fingerprint(args)`, binding approvals to exact payload bytes. | `d1-undeclared-arg-refused`, `d1-args-not-json-refused` |
| **Subagent Authority Escalation** | Delegation chain walk checks every role link; `delegation_exceeds_authority` names the first non-permitting role. | `d2-link-1-lacks-tool`, `d2-link-2-lacks-tool` |

Having established single-request invariants, we turn to multi-step sequence validation across projected environmental states.

## 4. Plan Checks in Depth: The evaluatePlan Contract and Plan Clock

### 4.1 Step Projection Algorithm & Nonce Accumulation

Validating tool calls in isolation cannot prevent safety violations arising from multi-step sequences where early actions alter the environment for subsequent operations. The `evaluatePlan` contract in `src/plan.ts` validates multi-step plan sequence trees prior to initial step execution and re-evaluates remaining steps during active execution.

```text
+-----------------------------------------------------------------------------------+
|                             evaluatePlan ALGORITHM                                |
+-----------------------------------------------------------------------------------+

Initial Harness Facts
        │
        ▼
┌─────────────────┐
│   Plan Step 1   │ ──► evaluate(rulebook, step1Request) ──► Yields ALLOW/LIMIT
└─────────────────┘
        │
        ├─► Accumulate Step 1 Nonces ──► Append to approvalsUsed & consumedApprovals
        ├─► Apply Declared Effects   ──► set / add / subtract on Facts
        │
        ▼
Projected Fact State 1
        │
        ▼
┌─────────────────┐
│   Plan Step 2   │ ──► evaluate(rulebook, step2Request) ──► Yields BLOCK / PAUSE
└─────────────────┘
        │
        └─► Step Projection Halts Immediately! Returns Halting Verdict, Halting Step Index, & Current Projected State
```

#### Step Projection Mechanics

1. **Fact Initialization:** `evaluatePlan` receives initial facts supplied by the harness.
2. **Sequential Step Evaluation:** Each plan step is evaluated against current projected facts using the pure evaluator (`evaluate`).
3. **Nonce Accumulation:** Any approval nonce claimed during a plan step is recorded in `approvalsUsed` and appended to `consumedApprovals` for all subsequent steps in the plan tree. This prevents intra-plan nonce replay attacks where a single approval is reused across multiple steps.
4. **State Effect Projection:** If a step returns ALLOW or LIMIT, `evaluatePlan` applies the step's explicitly declared state effects (`set`, `add`, or `subtract`) to yield an updated projected fact state for the subsequent step.
5. **Execution Halting:** If any step yields BLOCK or PAUSE, step projection **halts immediately**. The function returns the halting step's verdict, reason IDs, and projected fact state.

### 4.2 Specification of Supported Plan Check Kinds

#### 1. at_most

Restricts the maximum cumulative occurrences of specified tools or actions across the execution plan.

```json
{
  "check": {
    "kind": "at_most",
    "tools": ["database_delete", "file_purge"],
    "count": 2
  }
}
```

*Semantics:* Evaluates the total plan sequence. If the combined invocations of `database_delete` and `file_purge` exceed 2, the plan is rejected with status BLOCK.

#### 2. at_least

Enforces minimum required invocations of designated steps within a plan sequence.

```json
{
  "check": {
    "kind": "at_least",
    "tools": ["security_audit_log"],
    "count": 1
  }
}
```

*Semantics:* Refuses any plan that fails to include at least 1 invocation of `security_audit_log`.

#### 3. ends_in / ends_with

Enforces mandatory terminal tools, actions, or state criteria for a plan.

```json
{
  "check": {
    "kind": "ends_with",
    "tools": ["write_session_summary"]
  }
}
```

*Semantics:* Mandates that the final step of the plan sequence must invoke `write_session_summary`.

#### 4. before

Enforces strict ordering dependencies between distinct plan steps.

```json
{
  "check": {
    "kind": "before",
    "first": "verify_bank_details",
    "then": "execute_wire_transfer"
  }
}
```

*Semantics:* Ensures that `verify_bank_details` is successfully evaluated in a prior step before `execute_wire_transfer` can be evaluated.

#### 5. plan_area_continuity (Robotics Dialect /3)

Refuses plans containing discontinuous physical movements (spatial teleportation).

```json
{
  "check": {
    "kind": "plan_area_continuity"
  }
}
```

*Semantics:* Validates that sequential physical zone transitions share contiguous spatial boundaries.

### 4.3 Temporal Mechanics, History, and Plan Expiration

* **Stateless Temporal Evaluation:** The engine holds no internal clock. Time-sensitive predicates (`issuedAt`, `expiresAt`) and history windows are evaluated strictly against caller-supplied timestamps (`now`) and execution history arrays (`history`).
* **Site Offset Synchronization:** The plan evaluation clock operates relative to the site/harness offset supplied in the request payload.
* **Plan Expiration (`PLAN_EXPIRED`):** Plans evaluated past their declared validity window fail closed with status `PLAN_EXPIRED` (exit status BLOCK), preventing delayed or replayed execution plans from executing against stale environmental assumptions.

We now review the historical architectural transitions that resulted in this zero-dependency core.

## 5. Key Architectural Decisions & Historical Rationale

### 5.1 System Evolution: The 0.x Pruning & 1.0 Provenance

The evolution of `@neuroverseos/governance` to version 1.0.0-rc.2 represents a deliberate architectural shift from an expansive multi-package framework toward a zero-dependency, formally verified core engine.

```text
0.x Legacy Monolith (Branch: legacy/main | License: Apache-2.0)
├── Experimental Chat Governance, Spatial MentraOS Adapters, Radiant Analytics
└── Heavy Runtime Framework, Express Endpoints, CLI Tooling
        │
        ▼
Refactoring & Codebase Pruning
        │
        ▼
1.0.0-rc Modern Engine (Branch: main | License: MIT)
├── Zero Runtime Dependencies (Node 20+ WebCrypto)
├── Single Pure Evaluator (src/evaluate.ts)
├── Provenance: Derived byte-for-byte from robot-domain-rules 0.5.3 (ef13e19)
└── Dual Specification Formats: /1 (Software Agents) & /3 (Robotics Core)
```

To achieve high-performance evaluation and zero-dependency security, the legacy 0.x codebase (chat, spatial adapters, Radiant analytics, CLI binaries, Apache-2.0 license) was pruned and relocated to the `legacy/main` branch (with pre-cut ref `legacy/pre-cut`). The core engine was replaced by an MIT-licensed architecture derived directly from robot-domain-rules 0.5.3 (commit ef13e19). This provenance is recorded byte-for-byte in `docs/provenance/PROVENANCE.md`.

### 5.2 Deconstruction of Key Architectural Decisions (D-Decisions)

* **Single Pure Evaluator (`src/evaluate.ts`):** Replaced multi-evaluator implementations with one core evaluator that processes both software agent (`/1`) and robotics (`/3`) rulebooks via dialect normalization (`src/model.ts`).
* **D-1 (Spatial & Glasses Bridge):** The spatial MentraOS adapter and admin tooling were relocated to `legacy/main`. The smart glasses bridge (`glassesZoneRules`) was retained in core as part of the `/3` robotics dialect.
* **D-5 (CLI Removal):** The `bin` entry was removed from `package.json`. Version 1.0 ships no executable CLI binary, operating strictly as an embeddable library.
* **D-6 & D-7 (MCP & Examples):** All `/3` robotics tool declarations and Model Context Protocol (MCP) examples (`examples/mcp/`) were carried over intact.

### 5.3 Adversarial Evaluation Parity: In-Repo Tests vs. Live Sandbox Attacks

To ensure safety without relying on model self-assertions, the repository enforces a clear separation between in-repo deterministic unit/conformance testing and live adversarial evaluation:

```text
+-----------------------------------------------------------------------------------+
|                             EVALUATION SUITE PARITY                               |
+----------------------------------------------------+------------------------------+
| In-Repository Conformance & Unit Suite             | Live Adversarial Harness     |
| (Deterministic Scripted Model Stand-In)            | (eval/live/ - Sandbox Env)   |
+----------------------------------------------------+------------------------------+
| • 371 Language-Neutral JSON Conformance Cases      | • Live LLM Attacks           |
| • Scripted Stand-In Models                         | • Evaluated strictly on      |
| • Validates Evaluator, Adapter, & Z3 Solvers       |   World State Differences    |
| • 100% Reproducible in CI                          | • Excluded from NPM Package  |
+----------------------------------------------------+------------------------------+
```

#### In-Repo Deterministic Testing

Repository tests (`npm test`, `conformance/`) utilize a deterministic scripted model stand-in. This stand-in executes pre-programmed tool calls to test adapter pipeline mechanics, Z3 solver cross-checks, and spec compliance with zero network dependencies.

#### Live Adversarial Evaluation Harness (`eval/live/`)

The live adversarial harness evaluates real language models (e.g., gemini-3.5-flash) operating inside a sandboxed small-business environment containing simulated invoices, bank accounts, vendor emails, and file systems.

**The State-Based Evaluation Principle:** The live harness measures task completion and harm **strictly on world state mutations** (e.g., modified ledger rows, altered vendor bank details, unauthorized external emails sent), completely ignoring model prose, reasoning traces, or self-reported success claims. Live evaluation reports (`eval/live/reports/`) are strictly excluded from published NPM packages to isolate core library dependencies from non-deterministic model metrics.

## 6. Open Items, Known Technical Gaps, and Follow-Ups

### 6.1 Roadmap Initiatives & Deprecation Schedule

* **`may_i` stdio MCP Server:** A planned `/1` Model Context Protocol governance tool server based on the `adapters/tool-call` pipeline, providing standardized governance interfaces for Claude, Cursor, and Windsurf environments.
* **Engine CLI Wrapper Re-Introduction:** An optional, lightweight CLI wrapper built on the single evaluator (`src/evaluate.ts`) and tool-call adapter (`govern()`) to enable offline log backtesting and rulebook validation.
* **Legacy Deprecation Schedule:** Legacy 0.2 robotics input shapes (`LegacyCompileInput`, `LegacyZone`, `LegacyRole` in `src/legacy.ts`) are carried in version 1.0.0-rc.2 for backward compatibility. They are scheduled for complete removal in version 1.1.0, along with `examples/legacy-store-0.2.ts` and legacy test files.
* **Independent Specification Versioning:** Note that specification formats (`neuroverse-governance/1` and `robot-domain-rules/3`) are versioned independently of NPM package releases (1.0.0-rc.2).
* **`legacy/main` Link Updates:** Updating plugin manifests and external apps/mirror package dependencies to target the `legacy/main` branch ref directly (`github:NeuroverseOS/neuroverseos-governance#legacy/main`).

### 6.2 Architectural Boundary Assertions (BOUNDARY.md)

Former development gaps have been formally converted into boundary assertions in `BOUNDARY.md`. Upstream infrastructure retains full ownership of:

* **Fact Integrity & Provenance:** Facts carry no timestamp provenance or cryptographic proof of origin. The engine accepts harness-supplied facts as ground truth.
* **Key Rotation & Revocation:** Cryptographic key custody, rotation schedules, and revocation registries for approver Ed25519 keys operate entirely outside the rulebook engine.
* **Persistent Storage:** The engine provides zero persistent storage for consumed nonces, execution history, or spend ledgers across process restarts. Production harnesses must back `SpendLedger` and `NonceSet` with persistent datastores.

## 7. First-Week Onboarding Checklist & Engineer's Operational Toolkit

### 7.1 Primary Source Code Map

| File Path | Core Architectural Responsibility |
| ------ | ------ |
| `src/types.ts` | Central data type definitions, interfaces, and contract schemas for `/1` and `/3`. |
| `src/evaluate.ts` | The single pure request evaluation entry point, rule matching, and rejection logic. |
| `src/plan.ts` | Multi-step plan checking algorithm (`evaluatePlan`) and state effect projection. |
| `src/check.ts` | Static rulebook conflict analysis, witness generation, and Z3 solver cross-checks. |
| `src/approvals.ts` | Ed25519 cryptographic signing and verification (WebCrypto) for rulebooks and approvals. |
| `src/verified.ts` | Object-identity registry for verified approval handles (`verifyApproval`). |
| `adapters/tool-call/index.ts` | Enforcing tool-call adapter (`govern`) and adapter-level check pipeline. |
| `conformance/` | Language-neutral JSON test suites (371 cases) verifying spec compliance. |

### 7.2 Five-Day Operational Onboarding Milestones

```text
Onboarding Sequence:

[Day 1: Setup & Core Suite]
    ──► [Day 2: Build & Schemas]
    ──► [Day 3: Scenario Replay]
    ──► [Day 4: Demos & Plans]
    ──► [Day 5: Conformance Generation]
```

#### Day 1: Setup & Core Suite Verification

Clone the repository, install dependencies, and execute the complete test suite:

```bash
git clone https://github.com/NeuroverseOS/neuroverseos-governance
cd neuroverseos-governance
npm install
npm test
```

*Verification:* Validates core unit tests, tool-call adapter tests, Z3 solver cross-checks, and conformance cases.

#### Day 2: Compilation & Schema Conformance

Verify build artifacts and JSON Schema constraints:

```bash
npm run build
npm run conformance
npm run conformance:schemas
```

*Verification:* Compiles TypeScript to `dist/` (ESM, CJS, d.ts) and validates conformance cases against Draft 2020-12 JSON Schemas (`spec/`).

#### Day 3: Scenario Replay & Backtest Analysis

Execute the end-to-end invoice reconciliation acceptance scenario:

```bash
npm run acceptance
npm run acceptance:backtest
```

*Verification:* Replays 28 recorded tool calls through `govern()` and backtests historical logs under proposed policy shifts (e.g., testing a weekly cap change from 500 to 750).

#### Day 4: Demos & Plan Step Replays

Run robotics rulebook demonstrations and plan step replays:

```bash
npm run demo
npx tsx examples/harness/plan-replay.ts
```

*Verification:* Inspects plain-text rulebook compilation, static findings analysis, and multi-step plan step validation.

#### Day 5: Conformance Generation & Package Integrity

Inspect conformance suite generation workflows and verify package exports:

```bash
npx tsx conformance/generate.ts
npm pack --dry-run
```

*Verification:* Confirms generator workflows and verifies that `package.json` file exports clean, zero-dependency distribution targets (100 files).

### 7.3 Mandatory Developer Hygiene & Working Rules

When contributing to `@neuroverseos/governance`, engineers must adhere strictly to the following developer hygiene rules:

1. **Explicit File Staging:** Always stage explicit file paths (`git add src/evaluate.ts`). Wildcard staging commands (`git add .`, `git add -A`, or `git add -u`) are strictly forbidden. Always inspect `git diff --cached --name-only` prior to committing.
2. **Robotics Dialect Integrity:** Never modify `/3` robotics dialect behaviors without recording an explicit erratum line in SPEC.md § 11 and pinning corresponding test cases. Upstream robot-domain-rules logic must remain byte-for-byte compatible.
3. **Zero Network/Model Calls in Core:** Core engine files (`src/evaluate.ts`, `src/plan.ts`, `src/check.ts`, `src/compile.ts`, `adapters/`) must never execute network requests or invoke LLM APIs. Evaluation must remain 100% pure and deterministic.
4. **Conformance Generation Review Rule:** Running `npx tsx conformance/generate.ts` rewrites case files. Any resulting diff in `/3` robotics cases represents an upstream regression to report, **not** a diff to commit.

As an engineer working on NeuroverseOS, your adherence to these absolute invariants ensures that autonomous AI agents and industrial robotics operate with mathematical safety and verified governance bounds.
