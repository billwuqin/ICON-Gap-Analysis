---
title: "Gap Analysis of Observability, Control, and Intervention for Networked Autonomous Agents"
abbrev: "ICON Gap Analysis"
category: info

docname: draft-wnd-icon-gap-analysis-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
keyword:
  - autonomous networks
  - network operations agents
  - observability
  - intervention
  - control
  - agent governance

author:
  -
    fullname: Cheng Zhou
    organization: China Mobile
    email: zhouchengyjy@chinamobile.com
  -
    fullname: Danyang Chen
    organization: China Mobile
    email: chendanyang@chinamobile.com
  -
    fullname: Xiao Li
    organization: Huawei
    email: lixiao33@huawei.com
  -
    fullname: Justin Kintzele
    organization: J. DIESEL NY
    email: jkintzele@jdieselny.com
  -
    fullname: Hesham ElBakoury
    organization: Individual
    email: helbakoury@gmail.com

normative:

informative:

  OTel:
    title: "OpenTelemetry"
    target: "https://opentelemetry.io/"

  OTelGenAI:
    title: "OpenTelemetry Semantic Conventions for Generative AI"
    target: "https://github.com/open-telemetry/semantic-conventions-genai"

  AAIF-O-T:
    title: "Observability & Traceability Working Group Charter"
    target: "https://github.com/aaif/wg-observability-and-traceability/blob/main/charter/CHARTER.md"

  OWASP-AOS:
    title: "Agent Observability Standard"
    target: "https://aos.owasp.org/aos/"

  OWASP-ACS:
    title: "Agent Control Standard (ACS)"
    target: "https://genai.owasp.org/resource/agent-control-standard-acs/"

  A2H:
    title: "Agent-to-Human (A2H) Protocol Specification"
    author:
      - org: Twilio Labs / A2H Protocol Working Group
    date: 2026-02
    target: https://github.com/twilio-labs/Agent2Human

  CEDAR:
    title: "Cedar Policy Language Reference Guide"
    author:
      - org: Cedar Policy Authors
    date: 2026
    target: https://cedarpolicy.com

  OPA-REGO:
    title: "Open Policy Agent (OPA) Policy Language (Rego) Documentation"
    author:
      - org: Cloud Native Computing Foundation (CNCF)
    date: 2026
    target: https://openpolicyagent.org

  NVIDIA-OPENSHELL:
    title: "NVIDIA OpenShell: Open, Secure Runtime for AI Agents"
    author:
      - org: NVIDIA Corporation
    date: 2026-12
    target: https://docs.nvidia.com/openshell/

  Freehand:
    title: "Freehand: The Bitter Lesson Comes to Agent Harnesses"
    target: https://arxiv.org/abs/2612.02442
    date: December 2026
...

--- abstract

With the development of autonomous networks and networked service
operations, autonomous agents are increasingly involved in network
analysis, decision-making, configuration changes, and service assurance.
Such agents may invoke network management and control capabilities that
affect devices, network resources, configurations, services, and
customers. Their workflows can be long-running, non-deterministic, and
distributed across tools, domains, and delegated agents, so that static
input/output guardrails and post-hoc logs alone may not provide timely
runtime supervision.

Existing work, including agent observability frameworks, AI guardrails,
policy engines, drift and quality-gate mechanisms, identity and
authorization protocols, audit architectures, sandbox enforcement, and
agent intervention tools, provides important technical foundations.
However, these mechanisms do not yet provide a consistent supervisory
model for correlating agent execution with network state, authorization
decisions, operational constraints, intervention acceptance and effect,
partial execution, and recovery outcomes.

This document analyzes the gaps between existing approaches and the
observability, control, and intervention requirements for networked
autonomous agents. Network operations are used as a representative
demonstrating domain. The analysis identifies potential ICON
standardization considerations for the Agent Supervisory Plane, the
Agent Enforcement Plane, and their interfaces, while reusing existing
telemetry, identity, authorization, audit, agent communication, and
network-management mechanisms where applicable.

--- middle

# Introduction

With the development of autonomous networks, AI agents are increasingly
being applied to network analysis, decision-making, and operational
activities. A Network Operations Agent can analyze network conditions and
invoke network management or control capabilities to perform operations
such as fault handling, resource adjustment, performance analysis, and
network optimization. In heterogeneous, multi-vendor, and multi-domain
environments, these operations may be organized as long-running workflows
involving multiple tools, controllers, sub-agents, and human roles. The
ICON use cases illustrate both single-agent guardrail scenarios and
multi-agent interaction scenarios in which deviations can propagate across
delegated tasks and network changes.

Unlike general information processing, operations performed by a Network
Operations Agent may affect network resources, device configurations, and
network services. Some operations may have a significant impact on network
operation. In addition, successful completion of an API call or tool
invocation does not necessarily imply successful network convergence or
restoration of the intended service state. Therefore, recording only an
agent's inputs, outputs, and execution logs is insufficient to meet the
observability and governance requirements
{{?I-D.mcw-opsawg-icon-requirements}} of autonomous network operations.

The behavior of a networked autonomous agent needs to be observable so
that a Supervisory System can understand its operational status, relevant
context, operation events, authorization decisions, and results. Its
operations also need to be subject to appropriate control so that the
agent acts within defined permissions, resource limits, approval
requirements, and behavioral boundaries. When abnormal behavior,
unexpected deviations, or potential risks occur, the Supervisory System
needs to initiate intervention and obtain feedback that distinguishes
acceptance of a request, enforcement at an execution boundary, and the
resulting state of in-flight or already applied network operations.

Existing work has addressed different aspects of agent observability and governance, including OpenTelemetry-based observability, AI Guardrails, Agent Drift Analysis, intervention approaches, identity and access management, and auditability. These efforts provide useful technical foundations. However, the requirements {{?I-D.mcw-opsawg-icon-requirements}} for applying these approaches to Network Operations Agents need to be further clarified.

This document analyzes the gaps between existing approaches and the
requirements for supervising networked autonomous agents, with network
operations as a representative use-case domain. Based on this analysis, it
identifies potential areas for standardization within ICON, focusing on
the interactions between the Agent Supervisory Plane and Agent
Enforcement Plane and on the observability, control, intervention, and
recovery information exchanged across those planes.

# Conventions and Definitions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 {{!RFC2119}} {{!RFC8174}} when, and only when, they appear in all capitals.

This document uses the following terms as defined in the ICON Problem Statement {{?I-D.wnd-opsawg-icon-ps}} and does not redefine them:

- Autonomous Agent
- Observability
- Control
- Intervention
- Accountability
- Attribution
- Agent Drift

This document defines the following additional terms in the context of autonomous network operations:

- Network Operations Agent: An Autonomous Agent operating in network operations scenarios. It can analyze network conditions, make decisions, and invoke network management or control capabilities to perform relevant operations. Its operations may affect network resources, device configurations, or network services.

- Supervisory System: A logical system responsible for governing the runtime behavior of Network Operations Agents, corresponding to the Agent Supervisory Plane together with Human Oversight roles as defined in the ICON architecture. It receives runtime observability data from the Agent Enforcement Plane (where the agent runtime, mediating gateways, and tool interfaces reside) and issues dynamic policy constraints or runtime intervention commands based on automated policies or human operator decisions.

- Observability Information: Information generated or collected during the operation of a Network Operations Agent and provided to the Supervisory System. It may include agent status, operational context, operation events, execution progress, anomaly information, and operation results.

# Gap Analysis of the Current Approaches

Existing approaches provide technical foundations for agent observability, behavior control, intervention, identity management,
and auditability. However, their applicability to Network Operations Agents needs to be considered in the context of network
operations, where agent operations may affect network resources, device configurations, and network services.

This section analyzes the gaps between these approaches and the requirements for supervising Network Operations Agents in
autonomous networks.

## Telemetry & Audit Traceability

### Gap in OpenTelemetry for Agent Observability

OpenTelemetry provides vendor-neutral mechanisms for collecting, correlating, and exporting telemetry data-including traces,
metrics, and logs-across distributed components. Within this framework, the OpenTelemetry GenAI semantic conventions {{OTelGenAI}}
define common names and structure for the spans, metrics, and events that describe model, agent, and tool operations. They cover
model calls, token usage, agent invocation, planning, transfers between agents, tool execution, retrieval, memory, and evaluation
results, as well as calls over MCP and A2A. Prompts, model outputs, and tool arguments and results are captured only when a user
opts in. These conventions currently have Development status and can change.

For Network Operations Agents, OpenTelemetry provides a foundational transport and instrumentation layer for capturing runtime
execution. However, several aspects remain insufficient to support the supervision of network operations:

- Missing Network Operational Context: General-purpose telemetry mechanisms do not define the foundational network operational
  context required by a Supervisory System. In particular, telemetry associated with an agent activity needs to consistently
  identify the operation type, the target network resource or device, and the relevant network topology context. Without these
  semantics, a Supervisory System cannot readily determine the operational significance of raw telemetry events.

- Lack of Causal Binding to Network State: Generic context propagation does not establish the causal binding between an initiating
  agent and resulting network-state changes. A Supervisory System requires unambiguous correlation between the identity of the
  Network Operations Agent, the specific operation invoked, and the immediate execution status or abnormal conditions reported by
  the infrastructure.

- Passive Collection Without Runtime Control: Telemetry collection is inherently passive and does not provide mechanisms for
  evaluating observed behavior against operational boundaries or triggering runtime control.


Therefore, further clarification is needed on how network-oriented observability attributes and causal correlations are represented
for Network Operations Agents. Such clarification should build on OpenTelemetry instrumentation and semantic conventions rather than
redefine general-purpose telemetry collection.

### Gap in AAIF for Agent Observability

Building on the OpenTelemetry GenAI semantic conventions, the Agentic AI Foundation (AAIF) Working Group on Observability and
Traceability standardizes agent-level trace models, session and turn correlation, execution-trajectory contracts, and post-hoc
audit-evidence schemas. While these specifications close several generic agent-modeling gaps left by base OpenTelemetry and
improve portability across heterogeneous agent frameworks, they remain insufficient for supervising network operations:

- Lack of Domain-Specific Risk Semantics: The AAIF specifications target general agent workflows and lack the domain-specific
  risk semantics required by a Supervisory System. Beyond identifying a tool call, supervision of network operations requires
  mapping agent operations to the specific configuration change applied, the blast radius of the operation, and the relevant
  operational intent across multi-domain network operations. Without such mapping, a Supervisory System cannot reliably
  translate agent trajectories into network operational risk.

- Absence of Active Supervision Signaling: While AAIF defines audit-evidence schemas for post-hoc accountability, it does not
  define active supervision-signaling mechanisms. Exposing cross-boundary interactions in trace logs is insufficient when a
  Supervisory System must enforce safe operational boundaries in real time through explicit intervention actions such as pause,
  escalate, roll back, or terminate.

- Lack of Multi-Supervisor Coordination: The AAIF framework does not address coordination and conflict resolution among multiple
  Supervisory Systems. In multi-domain network operations, multiple supervisory entities may evaluate the same agent activity
  simultaneously, and the framework does not specify how their policies or control requests are reconciled.

- Incomplete Network Change-Lifecycle Correlation: The AAIF trace and audit model is not tailored to the full lifecycle of network
  operational changes. A consistent schema is needed to correlate agent execution trajectories with target network configuration
  diffs, pre- and post-change operational state, and service-level validation outcomes.

Therefore, further clarification is needed on the network-oriented observability, lifecycle correlation, and supervision-signaling
requirements for Network Operations Agents. Such clarification should extend AAIF trace and audit schemas where applicable rather
than redefine the general-purpose agent trace model.

### Gap in the AUDIT Architecture Approach

The AUDIT architecture {{?I-D.kuehlewind-audit-architecture}} addresses agent delegation and interaction traceability. It provides
a basis for recording and verifying relevant interactions, including information related
to identity, delegation, and authorization.

For Network Operations Agents, such capabilities can support interaction traceability and
provide information useful for auditing and accountability. However, the relationship
between the AUDIT architecture and the runtime supervision requirements of autonomous
network operations needs further clarification:

- Limited Runtime Operational State: Interaction records and traceability information do
  not necessarily provide all the runtime information required by a Supervisory System. The
  Supervisory System may also need to understand the current operational status of an agent,
  the progress of its operations, and the associated network context.

- Traceability Is Not Runtime Policy Enforcement: The relationship between AUDIT-related
  identity, delegation, and authorization information and the control of network operations
  needs to be clarified. Such information may support verification of an operation, but
  establishing and applying operation permissions and behavior boundaries is a related
  runtime control consideration.

- Audit Records Do Not Provide Intervention Channels: The relationship between
  AUDIT-related traceability and runtime intervention needs further consideration.
  Recording agent interactions can support subsequent verification and accountability,
  while initiating and executing intervention requires corresponding runtime interaction
  mechanisms. These are related but distinct requirements.

- Weak Correlation with Network Operation Results: The association between interaction
  records and network operation results may need to be clarified. For network operations,
  the Supervisory System may need to correlate an agent interaction with the corresponding
  operation status, execution result, and any subsequent handling.

These considerations should be addressed without assuming that AUDIT is intended to provide
runtime control or intervention functions outside its defined scope.

Therefore, further clarification is needed on how AUDIT-related traceability information
can complement the observability, control, and intervention requirements of Network
Operations Agents, and how relevant information can be associated with network operation
context and results.

### Summary of Existing Mechanisms and Remaining ICON Supervisory Gaps

| Category & Mechanism (Section) | What It Already Provides (ICON Reuses)  | Remaining Supervisory Gap for Network Operations |
|---|---|---|
|OpenTelemetry (OTel) (Sec. 3.1.1)|Vendor-neutral trace/metric/log transport and GenAI conventions for model, agent, tool, retrieval, memory, evaluation, MCP, and A2A telemetry|Passive collection only; lacks network operational context (target device, topology, operation type) and causal binding between agent actions and network state changes|
|AAIF Observability (Sec. 3.1.2)|Standardized agent trace models, session/turn correlation, trajectory contracts, and post-hoc audit schemas|Lacks network blast-radius semantics, pre/post configuration-diff correlation, real-time active supervision signals, and multi-supervisor conflict resolution|
|AUDIT Architecture (Sec. 3.1.3)|Cryptographic interaction traceability, identity linkage, and multi-hop delegation audit records|Post-hoc traceability only; lacks real-time operational state, runtime policy enforcement, active intervention channels, and network outcome correlation|
{: #tab-observability-summary title="Summary of Existing Mechanisms, Reused Capabilities, and Remaining ICON Gaps"}

## Guardrails, Drift & Quality Gates

### Gap in AI Guardrails

AI Guardrails are mature, boundary-level control mechanisms that operate alongside an agent pipeline to enforce policy constraints
without modifying the underlying large language model. Deployed at defined transition points - specifically LLM input (prompt filtering),
LLM output (response validation), and tool-invocation boundaries (access control) - guardrails intercept malformed inputs, policy
violations, or anomalous outputs before they affect network resources, device configurations, or network services. In production
environments, AI Guardrails are typically realized through hybrid combinations of deterministic rule-based filters, secondary LLM
safety classifiers, structured policy-specification frameworks (e.g., NeMo Guardrails), and prompt-engineering constraints.

For Network Operations Agents, guardrails provide a baseline for checking individual operations. However, several gaps remain when
general-purpose guardrail mechanisms are applied to network operations:

- Lack of Network-Oriented Policy Semantics: General-purpose guardrails do not define how operation constraints should be expressed
  in network operations scenarios. Different operations involve distinct targets, network resources, and potential impacts, meaning
  applicable constraints depend on the operation type and network context rather than only on raw agent inputs or outputs.

- Insufficient Evaluation of Operation Sequences: Checking individual operations against predefined rules is insufficient to evaluate
  the cumulative network impact of a sequence of operations. A series of individually permitted actions may produce an unexpected or
  unsafe state when executed together within a specific network context.

- Inconsistent Exposure of Guardrail Outcomes: Guardrails typically operate inside an agent framework or execution environment without
  exposing their check results to an external Supervisory System in a standardized manner. The Supervisory System needs consistent
  telemetry indicating whether a check was evaluated and whether the operation was allowed, rejected, or escalated.

- Limited Support for Runtime Intervention: Guardrail checks are primarily designed for static or pre-action validation. They do not
  provide the mechanisms required for active runtime intervention - such as pausing, rolling back, or terminating an execution - when
  abnormal behavior or escalating risk is detected mid-workflow.

- Uncontrolled Externalized Agent State: While internal model weights and transient inference context remain outside supervisory scope,
  Network Operations Agents frequently read from and write to persistent or shared memory stores (such as external vector databases or
  cross-session context repositories). General-purpose guardrails rarely enforce policy boundaries or emit state-modification events on
  these externalized stores, leaving workflows vulnerable to corrupted or poisoned context propagating across tasks and collaborating
  agents.

Therefore, further clarification is needed on how guardrail mechanisms apply to Network Operations Agents, including the expression of
network-oriented operation constraints, evaluation of multi-step sequences and externalized memory boundaries, and standardized reporting
of guardrail outcomes to the Supervisory System. Existing guardrail and policy engines should be reused where applicable; ICON-specific
work should focus on the network context, supervisory events, and enforcement interfaces needed around them.

### Gap in In-Band Guardrail Servers (Agent Control)

In-band guardrail servers-such as Agent Control - centralize policy management while enforcing checks inside the agent's execution flow.
By wrapping model invocations or tool calls through an SDK decorator, these systems intercept inputs and outputs in line, evaluate them
against pluggable rule evaluators (for example, prompt-injection detection, personally identifiable information (PII) filtering, or
schema validation), and log evaluation decisions on the server.

For Network Operations Agents, in-band guardrail servers provide a lightweight mechanism for inspecting agent payloads before a wrapped
tool call executes. However, several gaps remain when relying on in-band guardrail servers for network operational supervision:

- No Out-of-Band Preemption: Because enforcement relies on SDK decorators executing synchronously inside the agent's own call path, an
  external Supervisory System cannot preempt, pause, or terminate an unresponsive, deadlocked, or non-cooperative agent-nor can it
  enforce boundaries on unwrapped execution paths.

- Payload Inspection vs. Network Blast Radius: Pluggable evaluators focus primarily on lexical, structural, or safety content checks
  on model inputs and outputs rather than evaluating stateful multi-step trajectories, target device topology, or cumulative network
  blast radius.

- No Standardized Intervention Receipts: While the guardrail server logs inline allow, deny, or steer verdicts for wrapped calls, it
  does not define domain-agnostic supervisory state transitions distinguishing request acknowledgment from applied infrastructure effect,
  partial execution, or rollback readiness.

- Inline Synchronous Coupling: In-band decorators assume synchronous call-time evaluation within a single agent process, lacking
  standardized interfaces for asynchronous human-in-the-loop escalation holds or policy reconciliation across multiple independent
  Supervisory Systems.

Therefore, further clarification is needed on how out-of-band supervisory control, network-semantic risk evaluation, and standardized
intervention receipts complement in-band guardrail servers for Network Operations Agents. Existing guardrail servers such as Agent
Control should be reused for inline payload and tool-call validation where applicable; ICON-specific work should focus on the
out-of-band supervisory interfaces, enforcement seams, and outcome-verification records around them.

### Gap in Agent Drift Analysis

Agent Drift Detection addresses the gradual degradation of an autonomous agent's performance, decision-making quality, and behavioral
alignment over time in production environments. Depending on the affected subsystem, drift manifests across four primary dimensions:
goal drift (deviation in task-execution quality from expected objectives), context drift (deterioration in the relevance or accuracy
of working context and memory), reasoning drift (decline in planning, tool selection, and decision-making capability), and collaboration
drift (degraded reliability in interactions with external tools, APIs, or peer agents). In existing agent frameworks, these forms of
drift are typically detected using statistical task evaluations, retrieval quality metrics, LLM-as-a-judge scoring, and interaction
success rates, and are remediated through offline model fine-tuning, prompt optimization, context refresh, or memory management.

For Network Operations Agents, changes in behavior may affect the reliability and predictability of network operations. For example,
an agent may begin to invoke operations in an unexpected manner, exhibit different decision patterns, or behave inconsistently with
its expected operational characteristics. Existing approaches to Agent Drift Analysis can provide a basis for identifying behavioral
deviations. However, several gaps remain when applying them to network operations:

- Lack of Mapping Between Drift and Network Operational Impact: A detected behavioral deviation does not necessarily indicate a direct
  impact on network operation. The significance of a deviation depends on the operations performed by the agent, the network resources
  involved, and the potential consequences for network stability and service delivery. The relationship between detected drift and
  network operational impact therefore needs to be explicitly modeled.

- Absence of Supervisory Escalation and Intervention Linkage: Identifying behavioral drift does not by itself define how the Supervisory
  System should respond. Further clarification is needed on how detected deviations are signaled to the Supervisory System and bound to
  the relevant agent activities and operational context so that timely control or runtime intervention-rather than solely offline
  retraining or prompt tuning-can be triggered.

- Unstandardized Drift Observability Semantics: The specific observability information required to support drift supervision needs to
  be defined. A Supervisory System requires standardized attributes describing detected behavioral deviations, their confidence or
  severity indicators, and their correlation with the agent's execution trajectory and target network operations.


Therefore, further clarification is needed on the observability information and interaction requirements associated with Agent Drift
Detection in network operations scenarios, particularly the association between behavioral deviations, network operational context,
and subsequent supervisory actions.

### Gap in Quality Gates

Quality Gates, adapted from CI/CD practices in DevOps, are stage-transition checkpoints that define pre-conditions, risk checks,
approval points, and exit criteria to evaluate whether an agent's accumulated work product meets defined standards before permitting
progression to the next execution stage (allowing, blocking, or conditionally gating advancement). Unlike AI Guardrails - which filter
inputs, outputs, or tool calls at discrete pipeline boundaries - Quality Gates assess end-of-stage readiness across two complementary
dimensions: performance evaluation (measuring goal progress, resource efficiency, and behavioral drift to guide throttling or policy
adjustments) and failure and safety evaluation (detecting invariant violations, policy breaches, or cascading faults that require
execution holds or human-in-the-loop escalation with a complete plan and risk assessment). In current agent ecosystems, Quality Gates
are not standardized as a dedicated primitive, but are typically implemented using framework-specific routing and hook mechanisms
such as conditional graph edges (e.g., in LangGraph) or pre-/post-tool execution callbacks (e.g., in Google ADK).

For Network Operations Agents, Quality Gates provide a valuable mechanism to constrain unsafe or high-risk changes before execution.
However, several aspects remain insufficient to support the supervision of network operations:

- Pre-Execution Focus Without Continuous Runtime Supervision: Existing Quality Gate concepts are typically workflow-bound and
  pre-execution oriented. They generally evaluate a planned action before it runs, but they do not provide continuous runtime
  supervision while an agent executes a multi-step network operation; an agent may deviate from the approved plan after passing
  a gate.

- Lack of Standardized Supervision and Control Interfaces: Quality Gates generally do not define standardized, interoperable
  control points through which a Supervisory System can inject dynamic policy updates or interrupt an ongoing operation. They
  are commonly embedded in the workflow definition rather than exposed as reusable supervision interfaces.

- Unstandardized Correlation of Verdicts and Execution State: The association between Quality Gate verdicts and agent execution
  state is not standardized. A Supervisory System needs to correlate gate outcomes with agent checkpoints, ongoing reasoning,
   and network state evolution in a vendor-neutral way.

- Reliance on Static Risk Rules Over Dynamic Context: Quality Gate frameworks often rely on static or precomputed risk rules
  and do not natively support the continuous, context-aware evaluation of agent trajectories against dynamic network operational
  policies.

Therefore, further clarification is needed on the network-oriented Quality Gates and stage-transition requirements for Network
Operations Agents. Such clarification should build on existing Quality Gate risk concepts rather than redefine safety evaluation
from scratch.

### Summary of Existing Mechanisms and Remaining ICON Supervisory Gaps

| Category & Mechanism (Section) | What It Already Provides (ICON Reuses)  | Remaining Supervisory Gap for Network Operations |
|---|---|---|
|AI Guardrails (Sec. 3.2.1)|Boundary filtering on LLM inputs, outputs, and discrete tool invocations (e.g., NeMo Guardrails)|Lacks network-specific policy semantics, cumulative multi-step sequence evaluation, externalized memory boundary tracking, and standardized supervisory reporting|
|In-Band Guardrail Servers (Sec. 3.2.2)|Centralized inline payload/schema validation and logging via SDK decorators (e.g., Agent Control)|Coupled synchronously inside the agent process; cannot preempt unresponsive/non-cooperative agents, evaluate network blast radius, or issue intervention receipts|
|Agent Drift Analysis (Sec. 3.2.3)|Statistical detection of goal, context, reasoning, and collaboration drift over time|Does not map behavioral drift to network operational impact, standardize drift telemetry attributes, or link deviations to immediate runtime intervention|
|Quality Gates (Sec. 3.2.4)|Stage-transition pre-conditions and risk/readiness checks (e.g., LangGraph edges, ADK callbacks)|Workflow-bound and pre-execution focused; lacks continuous mid-execution supervision, vendor-neutral external control interfaces, and dynamic policy updates|
{: #tab-guardrail-summary title="Summary of Existing Mechanisms, Reused Capabilities, and Remaining ICON Gaps"}

## Identity, Policy & Human Consent

### Gap in the Existing Identity and Access Management Approaches

Agent Identity and Authorization Mechanisms address the limitations of traditional Identity and Access Management (IAM) models-
which assume static human users or deterministic software processes - by governing dynamic, autonomous agents at the identity,
runtime-isolation, and policy-decision layers. In current deployments, these mechanisms combine runtime sandbox isolation,
least-privilege workload identities and short-lived credentials (such as WIMSE {{?I-D.ietf-wimse-arch}}, OAuth 2.0 {{?RFC6749}}
scopes, and narrow-scope JWTs), and external Policy Decision Points (PDPs) that dynamically adjust permissions based on real-time
behavioral trust scores. Rather than embedding custom access control inside the agent framework, emerging architectures decouple
policy evaluation into an external authorization layer that returns explicit outcomes-including allow, deny, or deferral ("held
for human decision") for high-impact actions-enabling a supervision plane to pause execution for human-in-the-loop approval and
record the end-to-end approval chain.

For Network Operations Agents, identity and authorization information is essential to determining whether an agent is permitted
to perform a particular network operation. However, existing identity and access management approaches do not necessarily define
all the information associations required for supervising individual network operations:

- Missing Explicit Binding Between Agent Identity and Individual Operations: The relationship between agent identity and
  individual network operations needs to be made explicit. The Supervisory System must be able to identify which specific
  agent instance initiated a particular operation, especially when multiple agents or external execution components are
  involved.

- Incomplete Authorization Context and Granular Decision Traceability: Existing identity and policy systems typically treat access
  decisions as binary verdicts (permit or deny) at the point of execution, without natively conveying intermediate states -
  such as holding a high-risk network operation pending explicit human-in-the-loop approval-or preserving the ordered record of
  individual policy checks evaluated (including whether each check was attempted, its result, and any human approval outcome)
  so the Supervisory System can trace a network change back to its exact authorization chain.

- Unstandardized Representation of Delegated Authority: Delegated operations introduce additional complexity. When an agent
  invokes another agent or an external capability to perform an operation, the relationship between the initiating agent, the
  delegated entity, and the authorization scope under which the operation is performed must be represented consistently.

- Cross-Domain Identity and Policy Model Heterogeneity: Different identity and authorization models may be used across agent
  frameworks and network management domains. Further clarification is needed on the information and interaction requirements
  that allow the Supervisory System to interpret and correlate identity and authorization records across heterogeneous
  environments.

Therefore, further clarification is needed on how identity and authorization information can be associated with network
operations and made available to the Supervisory System, while reusing existing identity and access management mechanisms
where applicable.

### Gap in External Policy Decision Points (Cedar and Rego)

Operational and safety policies can be authored in declarative policy languages such as Rego (evaluated by Open Policy Agent, OPA) or
Cedar {{CEDAR}}. Within the ICON architecture, the Policy Control Component is policy-language agnostic and does not mandate a specific evaluation
engine. Instead, engines such as Cedar and OPA {{OPA-REGO}} act as pluggable, external Policy Decision Points (PDPs) that fulfill discrete
policy-evaluation functions consumed by ICON's supervisory and enforcement planes-including pre-action authorization checks, deterministic
guardrail validation, least-privilege access evaluation, rule precedence resolution, and structured decision logging.

For Network Operations Agents, external PDPs provide a mature foundation for evaluating individual policy rules. However, several gaps
remain when relying on them for continuous network operational supervision:

- Point-in-Time Verdicts vs. Continuous Runtime Intervention: External PDPs evaluate individual tool calls or proposed actions at discrete
  interception points, returning stateless decisions (permit, deny, or deferral). They do not provide out-of-band supervisory control
  interfaces to continuously monitor an ongoing multi-step workflow or pause, throttle, redirect, or terminate an active agent when
  network state degrades mid-execution.

- Static Guardrail Checks vs. Cumulative Trajectory Risk: While PDPs enforce deterministic bounds on individual operations (such as
  command filtering or maintenance-window checks), they do not natively track stateful execution trajectories or evaluate cumulative
  blast radius across a sequence of individually permitted operations that collectively violate network invariants.

- Unstandardized Network Context and Delegated Authority Inputs: Although engines such as Cedar and OPA evaluate Principal, Action,
  Resource, and Context attributes, they do not standardize the input schema for network operational context-such as topology scope,
  blast radius, or multi-hop human-to-agent delegation chains-required for consistent policy evaluation across heterogeneous
  implementations.

- Single-Engine Precedence vs. Multi-Supervisor Conflict Resolution: Built-in evaluation semantics (such as Cedar's
  forbid-overrides-permit model or custom Rego rules) resolve rule conflicts within a single policy store, but they do not address
  policy reconciliation or precedence across multiple independent Supervisory Systems governing shared or multi-domain network
  infrastructure.

- Engine-Specific Logs vs. Receipt-vs-Effect Confirmation: OPA Decision Logs and Cedar evaluation traces capture which policy rules
  were evaluated in engine-specific formats, without binding those records to a vendor-neutral ICON supervisory record or confirming
  whether the authorized network action actually completed, partially applied, failed, or degraded service-level indicators.

Therefore, further clarification is needed on the standardized network context inputs, deferral and runtime intervention interfaces,
multi-supervisor conflict resolution, and outcome-bound audit records required around external PDPs for Network Operations Agents.
Existing policy languages and evaluation engines such as Rego and Cedar should be reused where applicable; ICON-specific work should
focus on the interoperable supervisory seams and enforcement interfaces around them.

### Gap in Agent-to-Human (A2H) Protocol and Human Escalation Mechanism

The Agent-to-Human (A2H) protocol {{A2H}} provides a channel-agnostic human communication and consent interface, supporting
structured intents such as INFORM, COLLECT, AUTHORIZE, ESCALATE and SEND_RESULT, together with message lifecycle
tracking and cryptographically signed approval flows. Human Escalation Mechanism (HEM) enables agent-initiated human
escalation. Together they support human-in-the-loop approval for network operations agents.

For Network Operations Agents, A2H provides a useful transport mechanism for delivering human-in-the-loop approval prompts and
capturing signed operator consent, while HEM enables agent-initiated escalation to route safety-critical or undecidable operational
issues to human reviewers. However, several gaps remain when relying on A2H/HEM for network operational supervision:

- Agent-Initiated vs. Supervisor-Initiated Control: A2H and associated escalation flows are designed to be invoked voluntarily by the
 agent when it chooses to seek human input or escalate a decision. They do not provide an inbound control interface for an external
 Supervisory System to preemptively pause, constrain, redirect, or terminate an unresponsive, drifting, or policy-violating agent, especially
 in cases where the agent itself does not recognize a safety violation.

- No Independent Enforcement Plane: A2H returns signed approval or rejection responses back to the calling agent, assuming the
  agent runtime will honor the human decision. It does not enforce execution holds on an independent, out-of-band enforcement
  plane capable of blocking unauthorized tool invocations or network configuration changes if the agent disregards or bypasses
  the response.

- No Receipt-vs-Effect Confirmation: A2H tracks the lifecycle of human communication intents (such as whether a prompt was
  delivered or answered) rather than the execution state of underlying network operations. It does not verify whether a subsequent
  network action completed, partially applied, failed, or degraded service-level indicators, nor does it support domain-agnostic
  intervention receipts distinguishing request acknowledgment from applied infrastructure effect.

- Missing Network Risk Context: A2H defines generic payload schemas for human prompts and consent verification, without
  standardizing the network-specific risk context-such as target devices, configuration diffs, topology blast radius, or
  rollback readiness-required for an operator or Supervisory System to make informed approval decisions during live network
  operations.

Therefore, further clarification is needed on how human-approval  and escalation channels integrate with an out-of-band Supervisory System,
enforcement plane, and network operational context for Network Operations Agents. Existing human-interaction protocols such
as A2H should be reused for multi-channel human notification and consent delivery where applicable; ICON-specific work should
focus on the supervisory control, out-of-band enforcement, and outcome-verification interfaces around them.

### Summary of Existing Mechanisms and Remaining ICON Supervisory Gaps

| Category & Mechanism (Section) | What It Already Provides (ICON Reuses)  | Remaining Supervisory Gap for Network Operations |
|---|---|---|
|IAM & Workload Identity (Sec. 3.3.1)|Least-privilege workload identities, short-lived tokens, and delegated scopes (WIMSE, OAuth 2.0, JWT)|Lacks per-operation agent instance binding, ordered per-check decision traceability, standardized multi-hop delegation chains, and cross-domain policy correlation|
|External Policy Engines (PDPs) (Sec. 3.3.2)|Expressive declarative policy authoring and stateless allow/deny/defer verdicts (Cedar, OPA/Rego)|Point-in-time evaluation only; lacks cumulative trajectory blast-radius tracking, standardized network context inputs, multi-supervisor precedence, and effect confirmation|
|Agent-to-Human (A2H) (Sec. 3.3.3)|Channel-agnostic operator notifications and cryptographically signed human consent (JWS/WebAuthn)|Agent-initiated outbound tool only; lacks inbound supervisor preemption, out-of-band enforcement holds, network risk context schemas, and effect verification|
{: #tab-policy-summary title="Summary of Existing Mechanisms, Reused Capabilities, and Remaining ICON Gaps"}

## Runtime Isolation & Intervention

### Gap in Sandbox Runtime Enforcement (NVIDIA OpenShell)

Sandbox runtime environments-such as NVIDIA OpenShell {{NVIDIA-OPENSHELL}} - operate as OS- and network-level Policy Enforcement Points (PEPs) for
individual agent workloads within an enforcement plane. By isolating the agent inside a network-severed sandbox and enforcing
Linux Landlock filesystem rules, seccomp syscall filters, and L7 HTTP proxy rules outside the agent's process space, sandbox
runtimes provide non-bypassable containment and emit host- and proxy-level boundary telemetry (process executions, filesystem
access, and proxy allow/deny logs).

For Network Operations Agents, sandbox runtimes provide a strong local enforcement boundary for containing untrusted or compromised
workloads. However, several gaps remain when relying on host-level sandboxes for network operational supervision:

- Missing Network-Semantic Awareness: Sandbox policies operate at the OS and transport/HTTP layer (syscalls, file paths, domains,
  and URLs) rather than understanding network-management semantics. A proxy rule can permit an HTTP POST to a controller API endpoint
  without distinguishing a read-only telemetry query from a high-impact BGP policy change or evaluating target device blast radius.

- No Cross-Agent or Multi-Domain Coordination: Host-level sandboxes enforce local containment per workload instance. They do not
  coordinate policies, cumulative risk budgets, or conflict resolution across multi-agent workflows or multiple Supervisory Systems
  spanning heterogeneous network domains.

- No Standardized Intervention Receipts: While a sandbox supervisor can halt a local container or block proxy egress, it does not
  expose an interoperable supervisory control interface with domain-agnostic intervention states-distinguishing request acknowledgment
  from applied effect, partial execution, or the need for transactional network rollback.

- Unstandardized Audit and Telemetry Bindings: Sandbox logs capture low-level OS and proxy events in runtime-specific formats rather
  than binding each boundary decision to a vendor-neutral ICON supervisory record linking the agent instance, delegated authority
  chain, trajectory step, and post-change network state verification.

Therefore, further clarification is needed on how sandbox-level PEPs integrate with network-aware policy evaluation, cross-domain
supervisory control, and standardized observability bindings for Network Operations Agents. Existing sandbox runtimes such as NVIDIA
OpenShell should be reused as local containment and enforcement mechanisms where applicable; ICON-specific work should focus on the
supervisory semantics, control interfaces, and audit correlations around them.

### Gap in Self-Managed Agent Harnesses (Freehand)

Self-managed agent harness designs-such as Freehand {{Freehand}}-grant capable autonomous agents direct control over their own shell
environment, persistent memory, and execution transcript rather than confining them to static, pre-programmed orchestration graphs.
While this autonomy improves adaptability in complex operational tasks, it introduces critical governance gaps when applied to
Network Operations Agents:

- **Collapse of Working Memory and Operational Record:** Because the supervised agent can compact, summarize, or edit its own transcript,
  working memory and the operational record collapse into the same mutable artifact. An external Supervisory System or post-incident
  auditor cannot distinguish routine context compaction from suppressed telemetry or altered evidence, making independent boundary
  capture mandatory.

- **Bypass of In-Process Guardrails via Direct Shell and Memory Access:** When an agent can dynamically compose shell commands or modify
  persistent memory stores outside predefined tool wrappers, inline SDK guardrails cannot reliably bound blast radius or enforce separation
  of duties. Enforcement must occur out-of-band at mediating gateways, sandboxes, and network interfaces.

- **Ambiguous Intervention States Across Heterogeneous Domains:** Bare intervention labels such as "pause" or "stop" lack consistent
  operational meaning across data center, mobile, and operational technology (OT) environments. Without separating domain-agnostic
  supervisory state transitions (request receipt versus applied effect, including partial, failed, superseded, or unknown outcomes)
  from domain-specific actuation payloads, a Supervisory System cannot determine whether in-flight network operations remain active or
  require compensating rollback.

Therefore, further clarification is needed on how out-of-band boundary capture, external enforcement planes, and domain-agnostic intervention
semantics govern self-managed agent harnesses in network operations. ICON should build on external boundary enforcement and standardized
supervisory protocols rather than relying on the agent harness to self-report or self-police.

### Gap in the Existing Intervention Approaches

Agent Runtime Intervention provides structured mechanisms to pause, redirect, roll back, or terminate an autonomous agent's
execution when it encounters infinite reasoning loops, behavioral drift, operational deadlocks, or policy boundary violations.
Unlike brute-force infrastructure overrides - such as process termination or credential revocation, which destroy execution
state and can leave network configurations partially applied - runtime intervention aims to support graceful task suspension,
state-aware recovery, and mid-workflow command or human-in-the-loop (HITL) guidance injection. In current practice, intervention
is realized through three primary approaches: repurposed infrastructure-level controls (process kills or account suspension),
framework-specific interaction primitives (such as native checkpointing and pause/resume hooks in LangGraph or iteration limits
in CrewAI), and emerging external kill-switch toolkits (such as the Microsoft Agent Control Toolkit), which remain largely
bound to single-vendor or single-framework ecosystems.

For Network Operations Agents, intervention needs to take account of the potential impact of operations on network resources,
device configurations, and network services. Existing intervention approaches provide useful mechanisms, but several aspects
require further clarification:

- Lack of Standardized Supervision-to-Agent Intervention Interfaces: A consistent interaction mechanism between the Supervisory
  System and a Network Operations Agent for initiating intervention is not necessarily defined. Intervention mechanisms are
  often embedded within individual agent frameworks or execution environments, meaning the information and interaction semantics
  needed for an external Supervisory System to initiate intervention and obtain feedback differ across implementations.

- Insufficient Network-Specific Intervention Semantics: Intervention requirements extend beyond simply stopping an agent.
  Depending on the operational situation, it may be necessary to suspend ongoing operations, prevent subsequent operations,
  or apply other graded control actions. The types and semantics of intervention applicable to network operations need further
  clarification.


- Ambiguity in In-Flight Network Operation Status: Interrupting an agent does not necessarily indicate the status of operations
  that have already been initiated. An operation may have completed, been partially applied, or been interrupted while in progress.
  The Supervisory System needs sufficient information to understand the status of relevant operations and their potential impact
  on network state.

- Asynchronous Feedback and Multi-Component Enforcement Guarantees: Feedback on intervention execution needs to accommodate
  asynchronous, bounded-latency operation rather than assuming synchronous real-time control. The Supervisory System must be
  able to distinguish acknowledging receipt of an intervention request from confirming whether and how it took effect given
  the agent's current execution context-including completed, partial, failed, superseded, or unknown outcomes. Furthermore,
  because an agent's workflow may span heterogeneous execution components (such as orchestration frameworks, sandboxes, tool
  interfaces, and delegated sub-agents) with different lifecycles, intervention feedback must clarify the target, execution
  scope, and enforcement guarantees established by the response so the supervisor knows whether downstream operations remain
  active.

- Unclear Coordination with Network State Recovery: Simply interrupting an agent may not be sufficient when its previous
  operations have already affected network state. In such cases, an appropriate network recovery action may be required.
  The relationship between agent intervention and existing network management or control mechanisms for recovery therefore
  needs to be considered.

Therefore, further clarification is needed on the intervention types, interaction semantics, execution status, and feedback
requirements for Network Operations Agents, including coordination with relevant network recovery capabilities where necessary.

### Summary of Existing Mechanisms and Remaining ICON Supervisory Gaps

| Category & Mechanism (Section) | What It Already Provides (ICON Reuses)  | Remaining Supervisory Gap for Network Operations |
|---|---|---|
|Sandbox Runtimes (Sec. 3.4.1)|Non-bypassable OS/network containment via syscalls, filesystem rules, and L7 proxies (NVIDIA OpenShell)|Operates at OS/HTTP layer without network-management semantics, multi-agent/domain coordination, standardized intervention receipts, or ICON audit bindings|
|Self-Managed Agent Harnesses (Sec. 3.4.2)|Direct agent management of shell execution, persistent state, and conversation history (Freehand)|Mutable transcripts blur memory and audit logs; direct shell access evades inline SDK checks; bare pause/stop verbs lack cross-domain state clarity|
|Existing Intervention Tools (Sec. 3.4.3)|Process termination, credential revocation, or framework-specific pause/checkpoint hooks (LangGraph, CrewAI)|Framework-locked; lacks vendor-neutral supervision interfaces, network-graded actions, in-flight operation status, scoped outcome guarantees, and network rollback coordination|
{: #tab-intervention-summary title="Summary of Existing Mechanisms, Reused Capabilities, and Remaining ICON Gaps"}

# Standardization Considerations

Based on the gap analysis in Section 3, ICON should standardize the information models and interaction semantics exchanged across the boundary between the Agent Supervisory Plane (operated by the Supervisory System) and the Agent Enforcement Plane (comprising agent runtimes, mediating gateways, sandboxes, and tool interfaces).
Consistent with the scope of ICON, standardization efforts should reuse existing telemetry transports (e.g., OpenTelemetry), agent trace schemas (e.g., AAIF), policy languages (e.g., Cedar and Rego), identity and authorization protocols (e.g., OAuth 2.0, WIMSE, and NACM), human consent channels (e.g., A2H), and network management interfaces rather than redefining general-purpose capabilities.

## Observability for Network Operations Agents

ICON should clarify the network-specific observability information and correlation bindings required by a Supervisory System to
evaluate runtime agent behavior without exposing proprietary model weights or full internal reasoning traces.

Building on OpenTelemetry and AAIF trace schemas, ICON should standardize:

- Agent status: Runtime lifecycle state of the Network Operations Agent instance, active sub-agent delegations, and boundary
  health across orchestrators, sandboxes, and mediating gateways.

- Operational context: Network-specific context accompanying agent activity, including operational intent, target network devices
  or services, topology scope, estimated blast radius, and provenance of externalized shared memory reads or writes.

- Operation events: Independent, out-of-band boundary capture of invoked management or control operations—including operation type,
  parameter bindings, configuration diffs, and authorization chain—so self-managed agent harnesses cannot suppress records via
  transcript compaction.

- Execution progress: Granular lifecycle state of multi-step workflows and in-flight network changes, paired with authoritative
  time-domain alignment and telemetry loss or backpressure indicators.

- Anomaly information: Standardized telemetry attributes for Agent Drift (across goal, context, reasoning, and collaboration dimensions)
  and policy near-misses, including severity, confidence, and affected network resources.

- Operation results: Infrastructure-level outcomes distinguishing API/tool invocation success from pre- and post-change network state,
  service-level convergence, and partial device failures.

ICON should also mandate uniform correlation identifiers linking agent identity, delegation chains, trajectory steps, configuration diffs,
and network alarms so the Supervisory System can trace forward from agent intent to network impact and backward from infrastructure faults
to responsible actions.

## Control for Network Operations Agents

ICON should clarify how a Supervisory System constrains Network Operations Agents within network-aware permissions and behavioral boundaries
across both pre-action gates and continuous multi-step execution. Reusing external Policy Decision Points (PDPs), sandboxes, and IAM
protocols, ICON should standardize:

- Definition of operation permissions and behavior boundaries: Domain-specific policy context schemas conveying target topology, blast radius,
  rate/concurrency limits, temporal validity, and multi-hop human-to-agent delegation scopes so policy checks evaluate network impact rather
  than raw payload syntax alone.

- Application of control policies: Out-of-band enforcement semantics at mediating gateways and sandboxes—supporting not only allow and deny
  verdicts, but also asynchronous deferral holds for human-in-the-loop approval (e.g., via A2H) and continuous trajectory evaluation across
  sequences of individually permitted steps.

- Feedback on control outcomes: Vendor-neutral decision records reporting whether each policy check and human approval step was evaluated,
  permitted, rejected, or held, along with ordered rule provenance.

- Association with operational context: Explicit binding between policy verdicts, dynamic boundary adaptations, active agent instances,
  and the specific network state or configuration change under evaluation.

ICON should also address precedence and conflict resolution when multiple independent Supervisory Systems evaluate concurrent operations over
shared network infrastructure.

## Intervention for Network Operations Agents

ICON should clarify how a Supervisory System initiates and verifies runtime intervention when a Network Operations Agent exhibits behavioral
drift, violates trajectory invariants, or threatens network stability.

Distinct from preventive control, runtime intervention governs active, mid-workflow remediation across heterogeneous execution components:

- Intervention conditions: Standardized triggers linking detected Agent Drift, cumulative blast-radius breaches, degraded network state,
  or operator escalation to timely supervisory preemption.

- Intervention operations: Graded, domain-agnostic supervisory primitives beyond brute-force process termination—including workflow pause,
  step-level cancellation, dynamic scope narrowing, context or intent refinement, and graceful termination—paired with domain-specific
  actuation payloads.

- Intervention instructions: Unambiguous instruction semantics identifying target agent instances, enforcement boundaries (orchestrator,
  sandbox, or tool gateway), scope of preemption, and validity constraints.

- Intervention execution: Out-of-band delivery and processing rules ensuring non-cooperative, deadlocked, or self-managed agent harnesses
  cannot ignore or bypass supervisory holds.

- Intervention feedback: A receipt-vs-effect state machine distinguishing command acknowledgment (receipt) from applied enforcement
  outcome (effect), explicitly reporting completed, partial, failed, superseded, or unknown states for in-flight network operations.

Where intervention halts partially applied network changes, ICON should specify how intervention receipts expose rollback readiness and
remaining state to coordinate compensating recovery through existing network management or control planes.

## Interaction and Coordination Between the Supervisory System and Agents

ICON should clarify the bidirectional interaction patterns, roles, and guarantees across the Agent Supervisory Plane and Agent Enforcement
Plane to coordinate observability, control, and intervention.

- Observability information reporting: Out-of-band telemetry export from enforcement boundaries and agent runtimes to the Supervisory System,
  including resilience mechanisms for buffering, ordering, and gap detection under backpressure.

- Control interaction: Decoupled policy-evaluation and dynamic boundary-update exchanges allowing the Supervisory System to push updated
  constraints, revocation signals, or human approval outcomes to enforcement points mid-workflow.

- Intervention interaction: Asynchronous, bounded-latency control channels enabling the Supervisory System to preempt active workflows and
  track multi-component enforcement receipts without relying on synchronous in-process callbacks.

- Information association: Shared, immutable correlation identifiers binding observability events, policy verdicts, human consent records,
  intervention instructions, and network state outcomes into a single verifiable lifecycle graph.

- Feedback and status updates: Structured state-transition reporting so the Supervisory System maintains accurate awareness of both agent
  execution state and underlying network convergence across federated or multi-supervisor domains.

Through these considerations, ICON provides an interoperable supervisory foundation that pairs existing agent ecosystems with deterministic
network governance.

# Security Considerations

Interactions across the Agent Supervisory Plane and Agent Enforcement Plane exchange sensitive identity assertions, delegation chains,
network topology context, policy constraints, intervention commands, and operational outcomes.

- Mutual Authentication and Scoped Authorization: Mutual authentication and fine-grained authorization must ensure that only authorized
  Supervisory Systems can issue policy updates or intervention instructions, with permissions strictly scoped by domain, target resource,
  and separation of duties. Compromised or non-cooperative agents must not be able to forge supervisory verdicts, bypass out-of-band
  enforcement points, or escalate privileges across multi-hop delegations.

- Channel and Message Protection: All control, intervention, and observability channels must guarantee confidentiality, integrity,
  authenticity, and replay protection—particularly for asynchronous intervention commands and human approval tokens—reusing existing
  secure transport and message-signing mechanisms (e.g., TLS, JWS, and WIMSE workload identities).

- Tamper-Evident Auditability and Data Minimization: Because self-managed agent harnesses may compact or alter internal transcripts,
  tamper-evident, append-only audit records must be captured at independent enforcement boundaries. These records must bind agent
  identity, delegation provenance, evaluated policies, intervention receipts, and network outcomes while applying data minimization
  and redaction to sensitive payload fields.

ICON should reuse existing IETF security, identity, and audit protocols where applicable and focus on securing the supervisory control,
intervention, and boundary-capture interfaces specific to Network Operations Agents.

# IANA Considerations

This document has no IANA actions.

--- back

# Summary of Requirements-to-Gap Mapping

The following table summarizes how the requirement groups in
{{?I-D.mcw-opsawg-icon-requirements}} relate to the gaps analyzed in this document.
Requirements are grouped by operational theme rather than listed one by one; the normative
requirement text remains in the requirements document.

| Requirements from ICON Req -05 | Corresponding Gaps Analyzed in This Document |
|---|---|
| Execution evidence, delegation context, and network-outcome correlation: OBS-1 to OBS-5, OBS-10, and OBS-13 | General agent traces and tool logs do not consistently bind reasoning, delegation, context provenance, configuration diffs, affected resources, and service outcomes. Successful tool or API execution is not equivalent to network-state convergence or SLA recovery. Correlation identifiers and reuse of existing network telemetry, alarm, topology, and configuration-state mechanisms remain to be clarified. See OpenTelemetry and AAIF gaps. |
| Evidence protection, privacy, and accountability: OBS-6 to OBS-9 | Audit and delegation records support post-hoc attribution but do not by themselves provide runtime policy enforcement or intervention. ICON still needs tamper-evident action records, data minimization and redaction, and reverse correlation from network events or alarms to the responsible agent action, while reusing dedicated audit frameworks where applicable. See AUDIT gap. |
| Timing, telemetry resilience, metrics, and verification: OBS-11, OBS-12, OBS-14, OBS-18, and OBS-19 | Existing agent observability tools do not fully define network-oriented health and outcome metrics, telemetry backpressure and loss detection, authoritative time-domain association, or operator-verifiable acceptance criteria. Existing time synchronization, network telemetry, benchmarking, and BPM-related work should be reused rather than replaced. These items are cross-cutting rather than tied to a single surveyed tool category. |
| Drift, quality gates, and externalized memory: OBS-15 to OBS-17 | Drift detection is not consistently mapped to network impact, supervisory escalation, or runtime intervention. Quality gates remain largely workflow-bound and pre-execution oriented, while externalized or shared agent memory writes lack standardized state-change events, policy checks, and rollback correlation. See AI Guardrails, Agent Drift Analysis, and Quality Gates gaps. |
| Risk control, action validity, and intent alignment: CTL-1 to CTL-5 and CTL-15 | Inline guardrails and PDPs mainly evaluate discrete payloads or actions. Remaining gaps include network-specific risk and blast-radius semantics, cumulative multi-step impact, rate and concurrency control, temporal and context validity, cancellation semantics for queued/executing/completed work, and continuous validation against network intent. See Guardrails, In-Band Guardrail Servers, External PDP, and Intervention gaps. |
| Identity, authorization, approval, and escalation: CTL-6 to CTL-11 and INT-3 | Existing IAM, OAuth/WIMSE, NACM, PDP, and human-interaction mechanisms can be reused, but ICON needs per-action agent binding, separation of duties, fine-grained network permissions, held-approval state, progressive authorization and revocation, delegation boundaries, ordered decision records, and preservation of runtime context during escalation. See IAM, External PDP, and A2H gaps. |
| Policy precedence, concurrency, resilience, and federation: CTL-12 to CTL-14 and CTL-16 to CTL-20 | A single policy engine or agent runtime does not resolve cross-domain supervisor precedence, shared-resource conflicts, change attribution, degraded control-plane behavior, management-plane recovery, dynamic boundary adaptation, or federated authority. Local domains retain execution authority, while cross-domain supervision requires mediated policy, conflict, transaction, and recovery semantics. See External PDP, Sandbox, and Intervention gaps. |
| Runtime interruption, rollback, recovery, and correction: INT-1, INT-2, and INT-4 | Framework-specific pause, cancel, kill-switch, and compensation mechanisms lack a common supervisory interface and receipts distinguishing command acceptance, enforcement, in-flight network-operation state, partial completion, rollback or compensation result, and post-action verification. Correction also requires standardized ways to refine intent, add constraints, update context, or modify pending actions. See Intervention and Sandbox Runtime Enforcement gaps. |
{: #tab-req-gap-summary title="Summary of ICON Requirements and Corresponding Gaps"}


# Acknowledgments
{:numbered="false"}

TODO acknowledge.
