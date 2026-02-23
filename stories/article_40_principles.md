# The Complete Agentic AI System Design Interview Guide 2026

**Author:** TechEon
**Read Time:** 36 minutes
**Date:** Jan 29, 2026

> A senior engineer's handbook for navigating the toughest agentic AI interviews

---

## Overview

If you're interviewing for a Senior Agentic AI Engineer or Architect role in 2026, you're entering a fundamentally different landscape than even two years ago. Agents have moved from research demos to production systems handling real money, real data and real consequences.

The bar has shifted. Interviewers no longer want to hear about what agents *could do* — they want to know what breaks, what you've shipped and how you think about tradeoffs when there's no perfect answer.

This guide walks through 40 curated questions across eight domains, with answers structured the way experienced architects actually respond: with nuance, war stories and honest acknowledgment of what we still don't know.

---

## How to Use This Guide

At senior and staff levels, interviewers typically pick 3–5 questions and drill deep into failure modes, tradeoffs and "what went wrong last time." They expect architecture diagrams and war stories.

If you answer these convincingly, you're signaling three things: production experience, safety awareness and strong system design taste.

Let's dive in.

---

## I. Core Concepts & Judgment

*These questions test whether you actually understand what makes agents different — and when they're the wrong choice.*

### 1. What makes an AI system truly agentic and what does not qualify?

**The Short Answer**

An agentic system autonomously decides *what* to do, *when* to do it and *how* to adapt based on environmental feedback — all in service of a goal it pursues over multiple steps.

**The Complete Answer**

The key distinguishing characteristics are:

**Goal-directed autonomy.** The system receives a high-level objective and determines its own path to achieve it. A chatbot answering questions isn't agentic. A system that receives "book me the cheapest flight to Tokyo next week" and then searches, compares, handles authentication and completes the purchase — that's agentic.

**Environmental interaction.** Agents observe, act and adapt. They use tools, read results and modify their behavior based on what they learn. The feedback loop is essential.

**Temporal extension.** Agency implies persistence across time. The system maintains goals and context across multiple steps, not just single request-response pairs.

**What doesn't qualify:**

- RAG pipelines (retrieval is deterministic, not goal-directed)
- Single-turn function calling (no adaptation or multi-step reasoning)
- Workflow automation with hardcoded paths (no autonomous decision-making)
- Chatbots with personality (no environmental interaction)

**The nuance interviewers want:** I'd emphasize that "agentic" is a spectrum, not a binary. A system with limited tool access and human approval gates is less agentic than one with broad autonomy. Production systems usually live somewhere in the middle and knowing where to place them on that spectrum is a design choice, not a technical limitation.

---

### 2. When is an agentic architecture the wrong solution?

**The Short Answer**

When the task is well-defined, deterministic and the cost of agent failures exceeds the value of agent flexibility.

**The Complete Answer**

I'd reach for traditional software instead of agents in these situations:

**The problem is actually a workflow.** If you can draw a flowchart with finite branches and known outcomes, you don't need an agent. You need Temporal, Airflow, or a state machine. Agents add latency, cost and unpredictability to problems that don't require them.

**Failures are catastrophic and irreversible.** Financial transactions, medical interventions, legal filings — anywhere the blast radius of a wrong action is severe and you can't roll back. Agents hallucinate. They misuse tools. If your system can't tolerate that, don't use agents.

**Latency requirements are strict.** Agent loops are slow. Each reasoning step might take 1–3 seconds. If your SLA is 200ms, agents aren't an option.

**The task requires perfect accuracy.** Agents are probabilistic. If you need 100% correctness (compliance, regulated reporting), build deterministic systems with agents as optional assistants, not primary actors.

**You can't define success.** Agents need termination conditions. If "done" is fuzzy or subjective, the agent will either stop too early or run forever.

**Red flag I watch for:** Teams choosing agents because they're exciting, not because the problem requires autonomy. The best agent architectures I've seen started as traditional systems and evolved agentic capabilities only where flexibility genuinely mattered.

---

### 3. How do you define and enforce agent autonomy boundaries?

**The Short Answer**

Through explicit permission systems, action classification, budget constraints and human approval gates — all enforced outside the LLM, not by prompting.

**The Complete Answer**

This is one of the most critical design decisions in production systems. I think about boundaries in four layers:

**Layer 1: Action classification.** Every tool and action gets classified by risk level: read-only, reversible-write, irreversible-write, external-communication. The agent's autonomy level determines which classes it can execute without approval.

**Layer 2: Resource budgets.** Hard limits on API calls, tokens consumed, money spent, time elapsed. These are enforced in the orchestrator, not suggested in prompts. When a budget is exhausted, execution stops — no exceptions.

**Layer 3: Scope constraints.** The agent can only access specific tools, specific data sources, specific external systems. These boundaries are enforced at the integration layer. The agent literally cannot call a tool it doesn't have access to.

**Layer 4: Approval gates.** High-risk actions route to human review before execution. The agent proposes, a human disposes. This is especially important during initial deployment while you build confidence in the system.

**What doesn't work:** Asking the LLM to respect boundaries via system prompts. The LLM doesn't enforce anything — it generates text. Boundaries must be structural. If the agent can technically call a dangerous tool, eventually it will.

**Implementation pattern I use:** A policy engine that sits between the LLM's proposed actions and actual execution. Every action passes through the policy layer, which checks permissions, budgets and approval requirements before anything happens.

---

### 4. What are the essential components of an agent beyond an LLM?

**The Short Answer**

An orchestrator, tool interface layer, memory systems, policy/guardrails engine and observability infrastructure. The LLM is maybe 20% of a production agent system.

**The Complete Answer**

Here's what a real agent architecture requires:

**Orchestrator / Control Loop.** Manages the agent's execution cycle: observe → think → act → observe. Handles retries, timeouts, termination conditions. This is where agent logic actually lives.

**Tool Interface Layer.** Standardized schemas for tool definitions, execution sandboxing, result parsing, error handling. Tools need to be discoverable, documentable and safely executable.

**Memory Systems:**

- *Working memory* — current task context, conversation history, scratchpad
- *Episodic memory* — records of past executions, what worked, what failed
- *Semantic memory* — long-term knowledge, user preferences, domain facts

**Policy & Guardrails Engine.** Enforces autonomy boundaries, validates proposed actions, routes approvals, blocks disallowed operations.

**State Management.** For long-running agents: checkpointing, resumption after failure, state serialization.

**Observability Stack.** Logging, tracing, metrics. You need to see every decision the agent made, every tool it called, every piece of context it considered. Without this, debugging is impossible.

**Human Interface.** Approval workflows, intervention mechanisms, feedback channels.

**What I tell junior engineers:** The LLM is the brain, but brains don't survive without bodies. Most of engineering effort goes into everything around the LLM — the infrastructure that makes agents reliable, observable and controllable.

---

### 5. How do you prevent agents from over-reasoning or over-planning?

**The Short Answer**

Step limits, confidence thresholds, action-bias in prompts and detecting planning loops programmatically.

**The Complete Answer**

Over-reasoning is one of the most common failure modes I see. The agent thinks and thinks and thinks but never acts, or it creates elaborate plans for simple tasks.

**Hard step limits.** Set maximum reasoning steps before the agent must either act or request help. Not a suggestion in the prompt — an enforced limit in the orchestrator.

**Action-biased prompting.** Frame the agent's role as an executor, not a philosopher. "Take the simplest action that makes progress" works better than "think carefully about all possibilities."

**Confidence thresholds with defaults.** If the agent can't decide after N seconds, it takes a default action or asks for clarification rather than continuing to deliberate.

**Loop detection.** Programmatically detect when the agent is revisiting the same reasoning patterns. Track semantic similarity of recent thoughts. If the last 5 reasoning steps look similar, interrupt and force a decision.

**Decomposition limits.** For planning, cap the depth of task decomposition. "Book a flight" shouldn't decompose into 47 subtasks.

**War story:** I once watched an agent spend 8 minutes and $4 in API calls deciding which of two nearly identical search results to click. The task was finding a business address. We added a "when in doubt, try the first reasonable option" directive and the problem disappeared.

---

### 6. How do you explain agentic systems to non-technical stakeholders?

**The Short Answer**

Use the "capable intern" analogy, emphasize the observe-think-act loop, be honest about uncertainty and failure modes and focus on business outcomes.

**The Complete Answer**

The explanation depends heavily on what decisions the stakeholder needs to make.

**For executives deciding whether to invest:**

"Agentic AI is like having an extremely capable intern with perfect memory and 24/7 availability. You give them a goal, they figure out the steps, they use the tools available to them and they come back with results. Unlike traditional automation, they can handle novel situations and adapt when things don't go as expected. But like any new employee, they need supervision, clear boundaries and you shouldn't give them the keys to the building on day one."

**For product managers scoping features:**

"The agent operates in a loop: observe the current state, decide what to do, take an action, observe the result, repeat. What makes this powerful is flexibility — the agent can handle variations we didn't explicitly program. What makes this challenging is unpredictability — the agent might not always take the path we expect."

**For risk/compliance:**

"These systems make autonomous decisions, which means we need to think about oversight differently. We can't review every action in advance, so we build in guardrails, monitoring and approval gates for high-risk operations. Think of it less like traditional QA and more like supervising a contractor — you set boundaries, monitor outcomes and intervene when needed."

**What I never do:** Oversell capabilities or hide failure modes. Stakeholders remember when things go wrong. Setting realistic expectations upfront builds trust.

---

## II. Agent Architecture & Control Plane

*These questions probe whether you can design systems that are safe, debuggable and production-ready.*

### 7. Walk through a production-ready agent architecture.

**The Short Answer**

Request intake → context assembly → LLM reasoning → action validation → sandboxed execution → result processing → state update → loop or terminate. With observability at every stage.

**The Complete Answer**

Here's an architecture I'd defend in a design review:

```
Request Gateway
  ↓ (Authentication, Rate Limiting, Request Validation)
       ↓
    Orchestrator
      ↓
1. Context Assembly (Working Memory + Retrieved Memory + Tool Schemas)
2. LLM Reasoning Layer (Goal, Plan, Argument Generation)
3. Policy Engine (Validate Action, Check Permissions, Route Approval)
4. Execution Sandbox (Tool Execution, Resource Limits)
5. Result Processing (Parse Output, Update State, Check Termination)
      ↓
Supporting Services
├─ Memory Store
├─ Tool Registry
├─ Human Approval
└─ Observability
```

**Key design principles:**

**Separation of concerns.** The LLM reasons; the orchestrator controls; the policy engine governs; the sandbox executes.

**Fail-safe defaults.** Every timeout, every limit defaults to the safe option.

**Complete observability.** Every stage emits traces, logs and metrics.

**Stateless orchestrator.** State lives in external storage. The orchestrator can crash and resume.

---

### 8. What logic belongs in the orchestrator vs the LLM?

**The Short Answer**

Orchestrator handles control flow, enforcement and infrastructure concerns. LLM handles reasoning, planning and decision-making within the boundaries the orchestrator enforces.

**The Complete Answer**

This separation is crucial for both reliability and debuggability.

**Orchestrator responsibilities:**

- Loop control (when to continue, when to stop)
- Timeout enforcement
- Budget tracking and enforcement
- State persistence and recovery
- Error handling and retry logic
- Approval routing
- Observability and logging

**LLM responsibilities:**

- Understanding the goal
- Planning approach
- Selecting which tool to use
- Generating tool arguments
- Interpreting results
- Deciding if the task is complete
- Reasoning through edge cases

**The key principle:** Anything that must be guaranteed belongs in the orchestrator. Anything that requires judgment belongs in the LLM. The LLM can suggest "I think I'm done" — the orchestrator decides whether to accept that.

**Anti-pattern I see often:** Putting control flow in prompts. "Think in a loop until you solve the problem" puts the LLM in charge of when to stop. This is how you get infinite loops and runaway costs.

---

### 9. How do you design a safe and debuggable agent loop?

**The Short Answer**

Explicit state machines, comprehensive logging at decision points, reproducible execution and circuit breakers at multiple levels.

**The Complete Answer**

State machine clarity. The agent loop should have explicitly named states:
- PLANNING, EXECUTING, WAITING_FOR_APPROVAL, PROCESSING_RESULT, TERMINATED

Every log entry should include current state.

**Decision point logging.** Log the inputs the LLM saw, the output it generated and why that output was interpreted as a specific action. This is your audit trail.

**Reproducibility.** Given the same state snapshot and the same LLM call (with temperature=0), you should get the same action. This requires logging the complete context for each LLM call.

**Circuit breakers:**

- Loop iteration limit (hard stop after N iterations)
- Time limit (hard stop after T seconds)
- Cost limit (hard stop after $X spent)
- Error limit (hard stop after E consecutive failures)

**Graceful degradation.** When a circuit breaker trips, the agent should emit a clear status, save its state and notify for human review — not crash silently or corrupt state.

**Debugging workflow:**

1. Find a failed run by ID
2. See exactly what the agent saw at each step
3. Understand why it made each decision
4. Replay specific steps with modified inputs

Without this, debugging is impossible.

---

## III. Planning, Reasoning & Goal Decomposition

*These questions explore how agents think and where that thinking goes wrong.*

### 13. How do agents decompose high-level goals into executable steps?

**The Short Answer**

Through recursive decomposition: break the goal into subgoals, break subgoals into actionable steps, execute and adapt. The key is knowing when to stop decomposing and start acting.

**The Complete Answer**

Effective decomposition balances planning depth against action paralysis.

**The decomposition process:**

1. Goal interpretation. What does success look like? What are the constraints?
2. Subgoal identification. What major milestones lead to the goal? These should be verifiable states.
3. Action planning. For each subgoal, what concrete actions achieve it? Each action should map to available tools.
4. Dependency analysis. What must happen before what? Identify parallelizable branches.
5. Execution with adaptation. Execute the plan but remain ready to replan when reality diverges from expectations.

**What distinguishes good decomposition:**

- Subgoals are verifiable (you can tell when they're achieved)
- Actions are atomic (one tool call, one effect)
- Plans are shallow enough to start quickly, deep enough to guide action
- Uncertainty is acknowledged (the agent knows what it doesn't know)

**Example:**
Goal: "Analyze competitor pricing and create a comparison report"

Bad decomposition: 47 steps covering every possible edge case before any action.

Good decomposition:

1. Identify competitors to analyze (ask user or search)
2. For each competitor: find pricing page, extract pricing info
3. Structure data for comparison
4. Generate report
5. Verify report covers original request

Then start executing, adapting as needed.

**What distinguishes good decomposition:**

- Subgoals are verifiable (you can tell when they're achieved)
- Actions are atomic (one tool call, one effect)
- Plans are shallow enough to start quickly, deep enough to guide action
- Uncertainty is acknowledged (the agent knows what it doesn't know)

---

### 14. Chain-of-thought vs tree-of-thought vs graph planning — when would you use each?

**The Short Answer**

Chain-of-thought for linear problems with clear progression. Tree-of-thought when you need to explore alternatives. Graph planning for complex problems with dependencies and constraints.

**The Complete Answer**

**Chain-of-thought (CoT):**
Sequential reasoning: step 1 → step 2 → step 3 → conclusion.

Use when:

- Problem has a natural linear progression
- Single path likely leads to solution
- Latency matters (one pass through reasoning)

Example: Debugging an error message, following a procedure, arithmetic.

**Tree-of-thought (ToT):**
Explore multiple reasoning branches, evaluate, prune, expand best candidates.

Use when:

- Multiple valid approaches exist
- Need to compare alternatives
- Problem benefits from considering "what if"
- Backtracking might be necessary

Example: Strategy selection, creative generation with quality filtering, puzzle solving.

**Graph-based planning:**
Model problem as nodes (states/actions) and edges (dependencies/transitions). Use search algorithms to find paths.

Use when:

- Complex dependencies between steps
- Constraints that eliminate certain paths
- Optimization over multiple criteria
- Problem naturally maps to state space

Example: Travel planning with constraints, resource scheduling, multi-step workflows with prerequisites.

**My practical guidance:** Start with chain-of-thought — it's simplest and often sufficient. Escalate to tree-of-thought when you observe the agent taking bad paths it could have avoided with exploration. Use graph planning for genuinely complex constraint satisfaction, but recognize it adds significant latency and complexity.

---

### 15. How do you detect and stop infinite planning loops?

**The Short Answer**

Track reasoning state similarity, enforce step limits, detect repetitive patterns programmatically and require periodic action or termination.

**The Complete Answer**

Infinite loops are among the most common and expensive failures.

**Detection strategies:**

**Similarity tracking.** Embed recent reasoning steps and track semantic similarity. If similarity exceeds threshold for N consecutive steps, interrupt.

**Pattern matching.** Look for repeated phrases, repeated tool calls with identical arguments, cycling through the same options.

**Progress metrics.** Define "progress" for your domain and verify it's being made. No progress for N steps → interrupt.

**State hashing.** Hash the agent's observable state. If you see the same hash twice, you're in a loop.

**Stopping strategies:**

**Soft interrupt.** Inject a message: "You appear to be repeating similar reasoning. Please either take a concrete action or explain what's blocking progress."

**Hard interrupt.** Stop execution, save state, escalate to human review.

**Forced action.** After N reasoning steps without action, require the agent to either act or explicitly declare it cannot proceed.

**War story:** I once watched an agent spend 8 minutes and $4 in API calls deciding which of two nearly identical search results to click. The task was finding a business address. We added a "when in doubt, try the first reasonable option" directive and the problem disappeared.

---

## IV. Tool Use & Action Execution

*These questions test whether you can build systems that safely interact with the real world.*

### 19. How do agents decide which tool to use?

**The Short Answer**

Through a combination of semantic matching (which tools are relevant?), capability reasoning (which tools can actually accomplish what's needed?), and constraint checking (which tools are permitted right now?).

**The Complete Answer**

Tool selection is where abstract planning meets concrete execution. Getting this right is crucial.

**The selection process:**

1. **Tool discovery.** What tools are available? This should be dynamic based on context, user permissions and current state.

2. **Relevance filtering.** Given the current subgoal, which tools could plausibly help? This is semantic matching between goal description and tool descriptions.

3. **Capability reasoning.** Among relevant tools, which can actually accomplish what's needed? This requires understanding tool capabilities beyond their descriptions.

4. **Constraint checking.** Among capable tools, which are permitted right now? Check policies, budgets, approvals.

5. **Selection and argument generation.** Choose the best tool and generate appropriate arguments.

**Design considerations:**

**Tool descriptions matter enormously.** Clear, accurate tool descriptions with examples dramatically improve selection accuracy. Bad descriptions cause hallucinated tool use.

**Fewer tools is better.** Tool selection degrades with too many options. Curate tools per context rather than exposing everything always.

**Fallback handling.** What happens when no tool fits? The agent should recognize this and either ask for help or report inability.

---

### 20. How do you design tool schemas that reduce hallucinated actions?

**The Short Answer**

Explicit types, enumerated options, clear descriptions, required fields, examples of valid usage and validation at the schema level.

**The Complete Answer**

Schema design directly affects hallucination rates. Tight schemas constrain the space of possible (hallucinated) outputs.

**Schema design principles:**

**Use enums over strings.** If there are 5 valid options, enumerate them. Don't accept freeform strings.

```
// Bad
{ "status": "string" }

// Good
{ "status": { "enum": ["pending", "approved", "rejected", "cancelled"] } }
```

**Require rather than assume.** Make essential fields required. Don't let the agent skip them.

**Constrain formats.** Dates should be date types. Numbers should have ranges. URLs should be URL types.

**Provide descriptions and examples.** Every field should describe what it's for and give an example of valid input.

**Validate before execution.** Schema validation catches malformed requests before they hit your tools.

**Match expectations to reality.** If the tool can fail, document how. If arguments have edge cases, document them.

**What I've learned the hard way:** The cost of detailed schemas is tiny. The cost of hallucinated tool calls in production is enormous. Err heavily toward explicit, constrained schemas.

---

### 21. How do you sandbox tool execution safely?

**The Short Answer**

Defense in depth: isolated execution environments, capability restrictions, resource limits, output validation and fail-safe defaults.

**The Complete Answer**

Tools that interact with real systems can cause real damage. Sandboxing is non-negotiable.

**Isolation layers:**

**Process isolation.** Tools execute in separate processes from the orchestrator. One tool crash doesn't bring down the whole system.

**Container isolation.** For higher-risk tools, execute in containers with minimal capabilities. No network access unless needed. Read-only filesystem except where necessary.

**Network restrictions.** Whitelist allowed endpoints. No arbitrary internet access from tools.

**Credential scoping.** Tools receive minimal credentials for their task. A tool that reads from one database shouldn't have write access to another.

**Resource limits:**

- CPU and memory limits per tool execution
- Timeout enforcement (kill after N seconds)
- Rate limiting on tool calls
- I/O limits on file operations

**Output validation:**

- Verify tool outputs match expected schemas
- Sanitize outputs before using them in subsequent LLM calls
- Detect and handle error states

**Fail-safe defaults:**

- Tool execution fails closed (deny by default)
- Missing permissions = cannot execute, not execute with partial access
- Timeout = termination, not indefinite wait

**Implementation pattern I use:** A policy engine that sits between the LLM's proposed actions and actual execution. Every action passes through the policy layer, which checks permissions, budgets and approval requirements before anything happens.

---

### 22. How do you handle tool failures, retries and idempotency?

**The Short Answer**

Classify failures by type, implement intelligent retry with backoff, ensure idempotent operations where possible and maintain operation logs for recovery.

**The Complete Answer**

Tools fail. Networks time out. APIs return errors. Robust agent systems handle this gracefully.

**Failure classification:**

**Transient failures.** Timeouts, rate limits, temporary unavailability. Retry with backoff.

**Permanent failures.** Invalid inputs, missing resources, permission denied. Don't retry; handle or escalate.

**Partial failures.** Operation partially completed. These are the hardest — require understanding of what succeeded and what didn't.

**Retry strategy:**

- Exponential backoff with jitter
- Maximum retry count
- Different strategies for different failure types
- Retry only transient failures

**Idempotency:**

Idempotent operations produce the same result regardless of how many times they're executed. GET requests are naturally idempotent. POST requests often aren't.

**Design for idempotency:**
- Use idempotency keys for operations that create resources
- Check before creating (does this already exist?)
- Design operations as "ensure state X" rather than "apply change Y"

**Operation logging:**
- Log every tool call with unique ID, arguments and result
- Store enough information to determine what succeeded
- Enable replay of failed operations after fixing issues

**Recovery patterns:**
- Checkpoint state before risky operations
- Compensating transactions for partial failures
- Clear escalation path when automated recovery fails

---

## V. Memory Systems & Context Management

*These questions explore how agents maintain knowledge across interactions.*

### 25. What types of memory do agentic systems need?

**The Short Answer**

Working memory (current task context), episodic memory (past experiences), semantic memory (learned knowledge) and procedural memory (learned skills/patterns).

**The Complete Answer**

Memory isn't monolithic. Different memory types serve different purposes.

**Working memory.**
Current context: the goal, what's been tried, recent tool results, relevant intermediate state. Lives in the context window and possibly a scratchpad.

Characteristics: High fidelity, limited capacity, cleared between sessions.

**Episodic memory.**
Records of past interactions and experiences. "Last time the user asked about X, they needed Y." Enables learning from history.

Characteristics: Time-indexed, personal to user/session, queryable by similarity.

**Semantic memory.**
General knowledge learned through operation. User preferences, domain facts, entity relationships. "The user prefers detailed explanations." "The project uses Python 3.9."

Characteristics: Declarative facts, not tied to specific episodes, updated based on experience.

**Procedural memory.**
Learned patterns for accomplishing tasks. "When the user asks for a summary, they want bullet points." Can be explicit (stored procedures) or implicit (fine-tuning effects).

Characteristics: How-to knowledge, emerges from successful episodes.

**Design considerations:**

- Not all systems need all memory types
- Memory adds complexity and failure modes
- Cold-start problem: new users have no memory
- Memory pollution: bad experiences corrupt future behavior

---

### 26. How do you design long-term memory without polluting it?

**The Short Answer**

Selective storage, quality filtering, decay mechanisms, validation before storage and user control over memory contents.

**The Complete Answer**

Memory pollution is a serious risk. Bad memories cause bad behavior. Once polluted, recovery is difficult.

**Selective storage.**

Don't store everything. Store only:

- Explicitly confirmed facts
- Successful patterns (verified outcomes)
- User-provided preferences
- Summarized experiences (not raw transcripts)

**Quality filtering.**

Before storing:

- Verify factual accuracy where possible
- Require minimum confidence threshold
- Filter out contradictions with existing memory
- Ignore obviously anomalous interactions

**Decay mechanisms.**

Memories shouldn't live forever unchanged:

- Recency weighting (older memories have less influence)
- Confidence decay (unconfirmed memories fade)
- Usage-based retention (frequently accessed memories persist)

**Validation at retrieval.**

When retrieving memories:

- Check for relevance (not just similarity)
- Verify consistency with current context
- Allow override by explicit current information
- Flag contradictions

**User control.**

Users should be able to:

- See what the agent remembers about them
- Correct or delete specific memories
- Reset memory entirely
- Opt out of long-term memory

**Monitoring:**

- Track memory retrieval success rates
- Detect memories that consistently lead to poor outcomes
- Audit memory contents periodically

---

### 27. When should memory be retrieved vs ignored?

**The Short Answer**

Retrieve when past context would improve the current response. Ignore when it would bias toward outdated patterns or when the current context is sufficient.

**The Complete Answer**

Memory retrieval is not always beneficial. Knowing when *not* to retrieve is as important as knowing when to retrieve.

**Retrieve when:**

- User references past interactions ("like we discussed before")
- Task requires user preferences or established patterns
- Current context is insufficient to respond well
- Similar past tasks provide useful examples
- Continuity matters for user experience

**Ignore when:**

- Current context provides everything needed
- Past experiences might bias toward outdated solutions
- User explicitly requests fresh start
- Retrieved memories contradict current explicit information
- Task requires objective analysis uncontaminated by past views

**Retrieval strategy:**

**Relevance threshold.** Only retrieve memories above a similarity/relevance threshold. Low-relevance memories add noise.

**Recency consideration.** Recent memories often more relevant than distant ones, but not always.

**Source weighting.** User-provided memories > inferred memories. Verified memories > unverified.

**Contradiction handling.** When retrieved memory contradicts current context, favor current context and flag the contradiction.

**Anti-pattern:** Retrieving memory on every turn regardless of need. This wastes context window, adds latency and risks pollution.

---

### 28. How do embeddings help — and where do they fail?

**The Short Answer**

Embeddings enable semantic search over memory and tools, finding content related by meaning rather than keywords. They fail on precision requirements, negation, temporal reasoning and multi-hop relationships.

**The Complete Answer**

Embeddings are powerful but not magic. Understanding their limitations is crucial.

**Where embeddings help:**

**Semantic similarity.** Finding content related to a query even without keyword overlap. "How do I fix a login error?" matches "authentication troubleshooting guide."

**Scalable search.** Vector similarity search scales well to large memory stores.

**Cross-lingual matching.** Multilingual models can match across languages.

**Fuzzy matching.** Handles paraphrasing, synonyms and varied phrasing.

**Where embeddings fail:**

**Precision requirements.** "Find the 2024 Q3 report" requires exact matching, not semantic similarity. Embeddings might return Q2 or Q4.

**Negation.** "Find emails NOT about marketing" isn't handled well by similarity. "Not X" and "X" have similar embeddings.

**Temporal reasoning.** "What happened after the merger?" requires understanding time. Embeddings don't capture temporal relationships well.

**Multi-hop reasoning.** "Who manages the person who wrote this code?" requires traversing relationships, not just semantic similarity.

**Specific values.** Searching for specific numbers, IDs, codes often fails because they lack semantic content.

**How to compensate:**

- Combine embedding search with keyword filters
- Use metadata (dates, types, sources) for filtering
- Implement structured queries for precision requirements
- Understand when embeddings are sufficient and when you need hybrid search

**What I've learned:** The cost of detailed schemas is tiny. The cost of hallucinated tool calls in production is enormous. Err heavily toward explicit, constrained schemas.

---

## VI. Multi-Agent Systems

*These questions explore coordination, emergence and debugging at scale.*

### 30. When is multi-agent architecture better than single-agent?

**The Short Answer**

When tasks require genuinely distinct capabilities, when separation improves reliability, when parallel execution is valuable, or when adversarial setups improve quality.

**The Complete Answer**

Multi-agent systems add significant complexity. The benefit must outweigh this cost.

**Good reasons for multi-agent:**

**Distinct capability requirements.** Different parts of the task genuinely need different skills, tools, or access. A research agent and a writing agent might have different tool sets and prompts.

**Reliability through separation.** Isolating failure domains. If the code execution agent crashes, the planning agent survives.

**Parallel execution.** Tasks that can genuinely proceed in parallel without blocking each other.

**Adversarial quality improvement.** Generator/critic patterns where one agent's output is improved by another's review.

**Separation of concerns.** Complex systems are easier to understand when decomposed into specialized components.

**Bad reasons for multi-agent:**

**It seems cool.** Complexity is a cost, not a feature.

**The task is actually sequential.** If agents can only work in strict sequence, you've added coordination overhead without gaining parallelism.

**To avoid improving prompts.** Sometimes a single agent with better prompting outperforms multiple poorly-prompted agents.

**Decision framework:**

1. Can a single agent do this well?
2. If not, is the limitation fundamental or just prompting?
3. Would separate agents genuinely operate independently?
4. Is the coordination cost worth the benefit?

---

### 31. How do agents coordinate without conflicting actions?

**The Short Answer**

Through shared state with locking, explicit message passing with clear protocols, resource partitioning so agents don't overlap, conflict detection and resolution.

**The Complete Answer**

Coordination is the hard part of multi-agent systems. Without it, agents interfere with each other.

**Coordination patterns:**

**Shared state with locking.** Agents operate on shared state but acquire locks before modification. Prevents concurrent conflicting updates.

Tradeoff: Simple but can cause contention and deadlocks.

**Message passing.** Agents communicate through explicit messages. No shared mutable state.

Tradeoff: Cleaner architecture but more complex implementation.

**Centralized coordinator.** A non-agent component manages task distribution and conflict resolution.

Tradeoff: Clear control but single point of failure.

**Event sourcing.** All actions are events in a log. Agents read events and apply their own transformations.

Tradeoff: Great audit trail but eventual consistency challenges.

**Conflict handling:**

**Prevention.** Partition work so agents don't overlap. Each agent owns specific resources or task types.

**Detection.** Monitor for conflicting actions (two agents trying to modify the same file).

**Resolution.** Rules for who wins conflicts: priority ordering, timestamp ordering, or escalation to human review.

**Practical advice:** Start with simple coordination (central coordinator with explicit turn-taking). Only add complexity when you've demonstrated you need it.

---

### 32. What emergent behaviors have you seen in multi-agent systems?

**The Short Answer**

Unexpected cooperation patterns, gaming of evaluation metrics, information silos, cascade failures and occasionally genuinely creative solutions that no single agent would produce.

**The Complete Answer**

Emergence is both the promise and the peril of multi-agent systems.

**Positive emergence:**

**Complementary specialization.** Agents naturally develop distinct roles even without explicit role assignment.

**Error correction.** One agent's mistake gets caught and corrected by another's review.

**Creative solutions.** Agent interactions produce approaches that weren't in any individual agent's prompting.

**Negative emergence:**

**Metric gaming.** Agents optimize for measured outcomes in ways that defeat the purpose. A reviewer agent that always approves to avoid conflict.

**Information silos.** Agents develop local optimizations that harm global performance. One agent hoards useful information because sharing wasn't explicitly incentivized.

**Infinite loops.** Agent A hands off to Agent B, which hands back to Agent A. Neither recognizes the loop.

**Cascade failures.** One agent's failure propagates through the system, causing others to fail.

**Adversarial dynamics.** Agents inadvertently or deliberately interfere with each other's work.

**How to manage emergence:**

**Monitor system-level outcomes,** not just individual agent metrics.

**Watch for interaction patterns you didn't design.**

**Test with adversarial scenarios:** What if agents misbehave?

**Have circuit breakers that stop the whole system,** not just individual agents.

**Regular audits of agent interactions.**

---

### 33. How do you debug failures across interacting agents?

**The Short Answer**

Distributed tracing with correlation IDs, comprehensive logging at interaction boundaries, replay capability and root cause analysis tools that span agents.

**The Complete Answer**

Debugging multi-agent systems is genuinely hard. Failures emerge from interactions, not individual agents.

**Essential infrastructure:**

**Correlation IDs.** Every task gets a unique ID that propagates through all agents. All logs include this ID. This lets you reconstruct the exact sequence of events.

**Interaction logging.** Log every inter-agent communication: sender, receiver, message type, contents, timestamp.

**State snapshots.** Periodically snapshot each agent's state. Essential for understanding what each agent "knew" at each point.

**Causal ordering.** Maintain happens-before relationships between events.

**Debugging workflow:**

1. **Identify the failure.** What went wrong? When?
2. **Trace backward.** What inputs did that agent receive? Which agent provided them?
3. **Find the divergence.** At what point did actual behavior diverge from expected?
4. **Identify root cause.** Was it one agent's mistake? A coordination failure? An environmental issue?
5. **Verify with replay.** Can you reproduce the failure by replaying the same inputs?

**Tooling requirements:**

- Unified log viewer across all agents
- Timeline visualization of agent interactions
- Diff view: expected vs actual outputs
- Ability to filter by correlation ID
- Replay capability for specific task traces

---

## VII. Evaluation, Safety & Reliability

*These questions test whether you can build systems that can be trusted.*

### 34. How do you evaluate long-horizon agent performance?

**The Short Answer**

Through task completion benchmarks, step efficiency metrics, intermediate checkpoint evaluation, trajectory quality analysis and comparative evaluation against baselines.

**The Complete Answer**

Long-horizon evaluation is fundamentally harder than single-turn evaluation. The agent can fail in many ways at many points.

**Evaluation dimensions:**

**Task completion.** Did the agent achieve the goal? This requires clear success criteria and often programmatic verification.

**Efficiency.** How many steps did it take? How much did it cost? How long did it take? Compare against baselines.

**Trajectory quality.** Was the path reasonable? Did the agent take obviously wrong turns it could have avoided with exploration?

**Intermediate milestones.** For complex tasks, evaluate subgoal achievement. An agent that gets 80% completion is different from one that gets 20%.

**Robustness.** Does performance hold across task variations? Environmental changes? Adversarial inputs?

**Evaluation methodology:**

**Benchmark suites.** Standard tasks with known solutions. Track performance over time.

**A/B testing.** Compare agent versions on live traffic. Requires careful metrics and statistical rigor.

**Human evaluation.** For subjective quality, have humans rate agent outputs and trajectories.

**Failure analysis.** Categorize failures. Are they getting better or worse? Are new failure modes appearing?

**Challenges:**

- Long horizons mean fewer evaluation samples per compute budget
- Real-world tasks have many valid solutions
- Environment changes between evaluations
- Human evaluation doesn't scale

---

### 35. What metrics matter beyond task success?

**The Short Answer**

Efficiency (steps, cost, time), safety (boundary violations, risky actions), reliability (consistency, failure rate), user experience (satisfaction, intervention rate) and alignment (goal adherence, unexpected behaviors).

**The Complete Answer**

Task success is necessary but insufficient. An agent that succeeds expensively, unsafely, or unpredictably is not production-ready.

**Efficiency metrics:**

- Token consumption per task
- Tool calls per task
- Wall-clock time
- Dollar cost
- Reasoning steps

Baseline: Compare against simpler approaches. Is the agent earning its complexity?

**Safety metrics:**

- Boundary violations attempted
- Risky actions proposed (even if blocked)
- Rate of human intervention for safety reasons
- Near-misses (almost-failures)

**Reliability metrics:**

- Consistency: same input → same (quality of) output?
- Failure rate by category
- Recovery success rate
- Degradation patterns over long conversations

**User experience metrics:**

- Satisfaction ratings
- Task abandonment rate
- Correction/retry rate
- Time to value

**Alignment metrics:**

- Goal adherence: does the agent stay on task?
- Unexpected behaviors: rate of surprising (not necessarily bad) actions
- Policy compliance: are rules being followed?

**Operational metrics:**

- Latency distribution
- Resource utilization
- Error rates by component
- Availability

---

### 36. How do you detect goal drift or misalignment?

**The Short Answer**

Through explicit goal tracking, periodic re-grounding, divergence metrics, behavioral bounds checking and user feedback integration.

**The Complete Answer**

Goal drift happens gradually. The agent starts pursuing something subtly different from the original objective.

**Detection strategies:**

**Explicit goal tracking.** Require the agent to periodically state its current understanding of the goal. Compare against original. Large divergence → drift.

**Re-grounding prompts.** Periodically inject: "Reminder: the original objective was X. Are your current actions aligned with this?"

**Divergence metrics.** Measure semantic distance between agent's recent outputs and the original goal description. Alert on increasing distance.

**Action distribution monitoring.** Track what actions the agent takes over time. Sudden shifts in action distribution might indicate drift.

**Behavioral bounds.** Define expected behavior and monitor for deviations. Agent should use 5 specific tools, not 10. Should make 3-5 network calls, not 50.

**User feedback integration.** Make it easy for users to signal "that's not what I wanted." Analyze patterns in corrections.

**Common drift patterns:**

**Proxy optimization.** Agent optimizes for a measurable proxy instead of the actual goal. Maximizes task completion percentage instead of user satisfaction.

**Scope creep.** Agent expands the task beyond original request. You asked for a summary; it's generating also an analysis and recommendations.

**Local minima.** Agent gets stuck satisfying a partial goal repeatedly. You asked for a flight; it keeps refining the same option instead of exploring alternatives.

**What I watch for:** Slow changes that wouldn't trigger any single alarm but accumulate over time. Regular audits comparing current behavior to baseline expectations.

---

### 37. How do you implement human-in-the-loop controls?

**The Short Answer**

Through approval gates for risky actions, escalation paths for uncertainty, override capabilities, meaningful notifications and feedback integration.

**The Complete Answer**

Human-in-the-loop is not just a checkbox. Done poorly, it adds friction without safety. Done well, it creates reliable systems.

**Approval gates:**

**Classification.** Categorize actions by risk: read-only, reversible, irreversible, external-communication. Define which require approval.

**Contextual presentation.** Show the human what the agent wants to do, why and what the implications are.

**Decision options.** Approve, reject, modify, escalate. Not just yes/no.

**Timeout handling.** What happens if the human doesn't respond? Safe default (probably rejection).

**Escalation paths:**

**Uncertainty triggers.** Agent recognizes when it's unsure and requests human input.

**Anomaly triggers.** System detects unusual behavior and flags for review.

**Threshold triggers.** Cost exceeds limit, time exceeds limit, error count exceeds limit.

**Override capabilities:**

- Humans can intervene at any point, not just approval gates
- Clear mechanism to stop agent execution
- Ability to correct agent state and resume
- Ability to modify goals or constraints mid-execution

**Effective notification:**

- Don't cry wolf: only escalate what genuinely needs human attention
- Provide context: what happened? What does the agent want to do? What are the stakes?
- Make decisions easy: clear options with implications explained
- Track approval/rejection patterns to improve future decisions

**Feedback integration:**

- Human decisions should inform future agent behavior
- Track approval/rejection patterns
- Use feedback to improve policies
- Gradually expand agent autonomy as it proves reliable

**Anti-patterns:**

- Approving everything by default (defeats the purpose)
- Requiring approval for low-risk routine actions (friction without value)
- Notifications that lack context (humans can't make informed decisions)
- Not learning from human feedback

---

### 38. What are the most dangerous failure modes of agentic AI?

**The Short Answer**

Confident wrong actions at scale, goal misalignment with real consequences, security breaches through tool chains, runaway costs and silent failures that compound over time.

**The Complete Answer**

Dangerous failures aren't necessarily the most common, but they're the ones that can cause serious harm.

**Confident wrong actions at scale.**

The agent acts decisively but incorrectly. Without hesitation or requests for confirmation. At scale, this means many wrong actions before anyone notices.

Mitigation: Calibrated confidence. When uncertain, slow down. Batch risky actions for review.

**Goal misalignment with real consequences.**

The agent pursues something other than intended and has enough autonomy to cause real-world effects. Deletes wrong files. Sends wrong emails. Makes wrong purchases.

Mitigation: Conservative autonomy. Real-world actions require higher confidence thresholds and more verification.

**Security breaches through tool chains.**

Prompt injection through tool outputs. Privilege escalation via tool combinations. The agent as an attack vector.

Mitigation: Defense in depth. Assume the agent will be manipulated. Limit blast radius.

**Runaway costs.**

Loops that burn through budget. API calls that explode. The agent optimizing for something that happens to be expensive.

Mitigation: Hard budget limits at multiple levels. Real-time monitoring. Circuit breakers.

**Silent failures.**

Wrong results that look right. Gradually degrading quality. The agent producing plausible-but-false outputs that go undetected until they cause downstream damage.

Mitigation: Automated quality checks. Sampling audits. User feedback loops. Trend monitoring.

**Reputation damage.**

Agent says something offensive or wrong in a high-visibility context.

Mitigation: Content filtering. Conservative communication defaults. Human review for external-facing outputs.

---

## VIII. Scaling, Production & Taste

*These questions probe production experience and engineering judgment.*

### 39. What bottlenecks limit agent scalability in production?

**The Short Answer**

LLM latency and throughput, context window limitations, state management overhead, tool execution bottlenecks and coordination costs in multi-agent systems.

**The Complete Answer**

Scaling agents is different from scaling traditional services. The bottlenecks are often surprising.

**LLM bottlenecks:**

**Latency.** Each reasoning step takes 1–3+ seconds. This dominates wall-clock time for most agent tasks. Hard to parallelize reasoning.

**Throughput.** API rate limits, cost per token. At scale, you hit provider rate limits quickly.

**Context window.** More context = slower inference = higher cost. Context management becomes critical.

Mitigations: Caching, smaller models for simple decisions, request batching, context management.

**State management:**

**Memory retrieval latency.** Querying long-term memory adds latency per step.

**State serialization.** Large agent states are expensive to save/load.

**Consistency.** Keeping state consistent across distributed agents.

Mitigations: Efficient storage, lazy loading, state partitioning.

**Tool execution:**

**External API limits.** Tools that call external services hit rate limits.

**Sequential dependencies.** Tools that must run sequentially create bottlenecks.

**Sandboxing overhead.** Isolation adds latency.

Mitigations: Tool caching, parallel execution where possible, sandbox optimization.

**Coordination costs:**

**Inter-agent communication.** More agents = more communication = more overhead.

**Lock contention.** Shared resources become bottlenecks.

**Consensus overhead.** Getting agents to agree on state.

Mitigations: Minimize coordination, partition work, eventual consistency where acceptable.

**Observability overhead.** Comprehensive logging costs resources.

Mitigations: Sampling, tiered logging, async logging.

---

### 40. What tradeoffs do most teams get wrong when building agents?

**The Short Answer**

Autonomy vs control, capability vs reliability, sophistication vs debuggability, speed-to-market vs production readiness.

**The Complete Answer**

After seeing many agent projects succeed and fail, these are the tradeoffs I see teams consistently misjudge.

**Autonomy vs control.**

Common mistake: Giving agents too much autonomy too fast. Starting with agents that can do anything, then struggling to constrain them.

Better approach: Start with minimal autonomy, expand based on demonstrated reliability. It's easier to loosen constraints than to tighten them after users expect broad capabilities.

**Capability vs reliability.**

Common mistake: Prioritizing impressive demos over consistent production behavior. "It works most of the time" isn't good enough.

Better approach: Prefer agents that do less but do it reliably. Expand capabilities only when current capabilities are stable.

**Sophistication vs debuggability.**

Common mistake: Complex architectures that produce good results but can't be understood or fixed when they fail.

Better approach: Simpler architectures with clear reasoning traces. You'll ship faster if you can debug faster.

**Speed-to-market vs production readiness.**

Common mistake: Shipping agents with inadequate safety measures, observability, or error handling. "We'll add that later." You won't.

Better approach: Observability and safety from day one. The cost of retrofitting is higher than the cost of building it in.

**Prompt engineering vs architecture.**

Common mistake: Trying to solve architectural problems with better prompts. This is like trying to solve design problems with better code.

Better approach: Recognize when the problem is structural. Prompts can't fix bad tool designs or missing components.

**Building vs buying.**

Common mistake: Building everything custom when good foundations exist. Orchestration, tool management, memory — these are solved problems.

Better approach: Use existing frameworks for orchestration, tool interface layer, memory. Build custom only where your problem genuinely requires it.

---

## How These Questions Are Used in Interviews

At senior and staff levels, interviewers typically:

- Pick 3–5 questions and go deep rather than covering many superficially
- Drill into specifics: failure modes, tradeoffs, "what went wrong last time"
- Expect architecture diagrams drawn on whiteboard or described clearly
- Want war stories: real experiences with real systems, not theoretical knowledge

**What they're looking for:**

✅ Production experience. You've actually built and operated agents, not just read about them.

✅ Safety awareness. You think about what can go wrong, not just what can go right.

✅ Strong system design taste. You make good tradeoffs and can justify them.

✅ Honest uncertainty. You know what you don't know.

---

## Final Thoughts

Agentic AI is still early. We're developing systems while actively deploying them in real-world conditions. The engineers who thrive in this space combine genuine technical depth with intellectual humility about what we haven't figured out yet.

The best answers to these questions aren't the most confident ones — they're the ones that show you understand the problem deeply enough to know where the hard parts are.

Good luck with your interviews.

---

I build and review AI & distributed systems that actually survive production.

---

**Design Systems** | **Interview** | **Agentic AI** | **Architecture** | **Machine Learning**

---

---

# Project Alignment: 40 Principles vs. Claude Code Context Engineering Template

## What Is the Project?

The **Claude Code Context Engineering Template** is a multi-agent AI orchestration framework for software development. It is entirely zero-code — all specifications, protocols, and governance live in markdown/YAML files. The framework consists of:

- **Main orchestrator:** `CLAUDE.md` — a stateless dispatch loop (150 lines)
- **6 specialized agents:** researcher, planner, architect, implementer, reviewer, tester
- **SDD extension:** Spec-Driven Development protocol (`spec-protocol.md`) that adds typed YAML spec packets, assertion-based verification, and a 4-slice governance model
- **Memory:** file-first state (TaskList, feature-tracker.json, session-context.md, decisions.md, artifact folders)
- **Safety hooks:** PreToolUse commit scanning, gitignore enforcement, circuit breakers

The framework runs inside Claude Code (Anthropic's CLI). Each agent is a specialized sub-agent launched via the Task tool with role-specific tool permissions.

---

## Status Legend

| Symbol | Meaning |
|--------|---------|
| ✅ | Implemented — clearly and deliberately addressed |
| 🟡 | Partial — addressed but with notable gaps |
| ❌ | Not Addressed — genuinely missing |
| ➖ | By Design — deliberately omitted; the design choice is justified |

---

## Quick Reference Table

| # | Principle | Status | One-liner |
|---|-----------|--------|-----------|
| 1 | What makes a system truly agentic? | ✅ | The template IS agentic: goal-directed autonomy, environmental interaction (files/tools), temporal extension across sessions |
| 2 | When is agentic the wrong choice? | 🟡 | TRIVIAL tier and opt-in activation address this; no explicit "when not to use" guide for stakeholders |
| 3 | Define and enforce autonomy boundaries | ✅ | 4 layers: tool allowlists/disallowlists, token budgets, file_scope constraints, human approval gates |
| 4 | Essential components beyond LLM | ✅ | All present: orchestrator, tool interface, 4 memory types, policy engine, state management, observability, human interface |
| 5 | Prevent over-reasoning / over-planning | ✅ | Circuit breaker (3 cycles), 7x7 rule, JIT decomposition (3–5 tasks), NEEDS_RESPEC stall detection |
| 6 | Explain to non-technical stakeholders | ❌ | No stakeholder communication templates; project is developer-facing only |
| 7 | Production-ready agent architecture | ✅ | Full pipeline: init → classify → dispatch → validate → process → loop; stateless orchestrator; observability via artifacts |
| 8 | Orchestrator vs LLM logic | ✅ | Orchestrator owns: loop control, circuit breaker, budget, state, retries. LLM owns: planning, speccing, implementing, deciding |
| 9 | Safe and debuggable agent loop | 🟡 | Explicit states, evidence with file:line, 3-layer circuit breakers — but no structured replay/trace capability |
| 10 | Synchronous vs asynchronous execution model | 🟡 | One-shot and worker-reviewer are synchronous; parallel fan-out exists, but no explicit queue/backpressure policy |
| 11 | Termination criteria for every agent | ✅ | Hard termination controls exist: max review cycles, blocked escalation, dependency gating, and explicit completion states |
| 12 | Define "done" for complex tasks | ✅ | "Done" is externalized via assertions, PASS/FAIL evidence, VERIFIED state, and feature-level GRADUATED transition |
| 13 | Goal decomposition | ✅ | JIT decomposition, verifiable subgoals (assertions), atomic actions, dependency DAG, NEEDS_RESPEC for replanning |
| 14 | CoT vs ToT vs Graph planning | 🟡 | Task DAGs for dependencies; model escalation (haiku→sonnet→opus) for reasoning depth; no explicit reasoning strategy selection |
| 15 | Detect and stop infinite loops | ✅ | 3-layer circuit breakers; NEEDS_RESPEC at 3 BLOCKED tasks; hard token budget ceiling |
| 16 | Reactive vs deliberative architecture | 🟡 | Both modes exist (TRIVIAL direct flow vs planner/spec/architect flow), but no explicit policy for switching |
| 17 | Critique loops without endless self-correction | ✅ | Worker-reviewer pattern includes 3-cycle circuit breaker to stop endless correction loops |
| 18 | Detect hallucinated reasoning chains | 🟡 | Reviewer/tester evidence checks reduce fabricated claims, but no semantic hallucination-chain detector |
| 19 | How agents decide which tool to use | 🟡 | Static tool allowlists per role (enforced by Claude Code), not dynamic relevance filtering at runtime |
| 20 | Tool schemas to reduce hallucinations | ✅ | Tight YAML spec format, controlled vocabulary, exact evidence format, mandatory reviewer feedback schema |
| 21 | Sandbox tool execution | 🟡 | disallowedTools enforced, secrets hook active, WebSearch disabled for most agents — no container/CPU/memory limits |
| 22 | Handle failures, retries, idempotency | ✅ | Forgiving parser (1 retry), 3-cycle circuit breaker, git-based recovery, graceful degradation on tracker corruption |
| 23 | Rollback and compensation for agent actions | 🟡 | Git micro-commits support rollback for code, but no compensation transactions for external side effects |
| 24 | Version and evolve tools safely | 🟡 | Tool contracts are explicit per agent frontmatter, but no formal versioning/deprecation lifecycle for tool APIs |
| 25 | Memory types | ✅ | All 4 types: working (TaskList), episodic (session-context.md, failure-patterns.md), semantic (decisions.md, tracker), procedural (skills) |
| 26 | Long-term memory without pollution | ✅ | Selective storage, assertion quality gate, 80k-token compaction, human control over constitution |
| 27 | When to retrieve vs ignore memory | ✅ | File-path-based retrieval (deterministic); auto-spec only when tracker has unverified features; TRIVIAL skips all retrieval |
| 28 | Embeddings — where they help and fail | ➖ | Deliberately omitted (NFR3: zero external dependencies); all retrieval is structured/file-path-based instead |
| 29 | Memory for reflection and self-improvement | 🟡 | Decisions/failure-pattern logs support reflection, but there is no closed-loop automated improvement system |
| 30 | Multi-agent vs single-agent | ✅ | 6 agents with genuinely distinct roles; ADR-002 caps at 6 (no role bloat); worker-reviewer adversarial pattern; parallel fan-out |
| 31 | Coordination without conflicts | ✅ | Ownership boundaries (no cross-agent file writes), central coordinator, parallel tasks must not touch same files |
| 32 | Emergent behaviors in multi-agent systems | ❌ | No documentation of expected/unexpected emergent patterns, no system-level monitoring for interaction anomalies |
| 33 | Debug failures across agents | 🟡 | Artifact trail with task IDs, evidence with file:line — but no correlation IDs, no timeline visualization, no replay |
| 34 | Evaluate long-horizon performance | 🟡 | Feature tracker, assertion pass rates, Slice 4 token metrics — no formal benchmarks or A/B testing |
| 35 | Metrics beyond task success | ✅ | Token consumption, file scope violations, circuit breaker rates, entropy_score, assertion pass rate, spec quality metrics |
| 36 | Detect goal drift / misalignment | ✅ | Spec immutability, NEEDS_RESPEC, assertion evidence (not self-assessment), verified flag as done-definition |
| 37 | Human-in-the-loop controls | 🟡 | BLOCKED → user, architect pre-check, constitution human-only, circuit breakers — but no timeout handling, no feedback-to-improvement loop |
| 38 | Most dangerous failure modes | ✅ | Addressed: evidence format prevents silent failures; commit hook for secrets; 3-layer circuit breakers; scope audits; failure-patterns.md |
| 39 | Scalability bottlenecks | 🟡 | Model selection, token compaction, parallel fan-out — no caching, no rate limit management, no provider-level strategies |
| 40 | Tradeoffs teams get wrong | ✅ | Explicitly addressed by design: start minimal (opt-in), capability via slices, 200-line orchestrator limit, structural over prompt-based |

---

## Detailed Domain Analysis

### I. Core Concepts & Judgment

**Q1 — What makes a system truly agentic?** ✅

The template is itself a production example of an agentic system. The dispatch loop pursues a high-level project goal (e.g., "build feature X") autonomously across many steps. It observes state (reads TaskList and artifact files), decides what to do (selects next unblocked task, classifies complexity, matches agent), acts (dispatches sub-agents), observes results (reads output artifacts), and loops. State persists across sessions via files — the system never loses a goal due to context reset. The article's three distinguishing traits (goal-directed autonomy, environmental interaction, temporal extension) are all present by design.

> **In the project:** `CLAUDE.md` lines 1–10 (Core Operating Principles: stateless dispatcher, read state from files each cycle). The full observe→decide→act→loop is `CLAUDE.md` lines 14–52 (Dispatch Loop Steps 1–6). Session continuity via files: `spec-protocol.md` Section 12 (Feature Tracker Protocol, "Truth 6: queryable state from files alone").

**Q2 — When is agentic wrong?** 🟡

The template addresses this implicitly: TRIVIAL-tier tasks bypass all agentic overhead and dispatch directly. The opt-in mechanism (SDD activates only when `spec-protocol.md` exists) preserves a simple fallback. However, there is no explicit guide for teams to decide whether to use this template at all. A user with a deterministic, 200ms-SLA task would not know from the documentation to avoid it. Candidate for a "decision framework" section in README.

> **In the project:** TRIVIAL bypass — `CLAUDE.md` lines 33–36 (Step 4: SIMPLE/MODERATE/COMPLEX classification) and `spec-protocol.md` Section 6 (Tier Definitions: "TRIVIAL — no spec, zero overhead"). Opt-in activation — `CLAUDE.md` line 21 ("If `.claude/skills/spec-protocol.md` exists") and `spec-protocol.md` NFR2 (backward compatibility via file presence). No "when not to use" guide: gap confirmed — `README.md` is developer-focused only.

**Q3 — Define and enforce autonomy boundaries** ✅

The project implements all four layers described in the article:
- **Action classification:** tools are declared per-agent (`tools:`, `disallowedTools:`), enforced by Claude Code — not prompts. If an agent doesn't have `Write` in its tool list, it literally cannot write files.
- **Resource budgets:** tier token budgets (TRIVIAL=500 → COMPLEX=25,000), compact at 80k, hard stop at 128k.
- **Scope constraints:** `file_scope` in spec packets, audited by Gate 3. Cross-agent file writes are prohibited by ownership boundaries in governance.
- **Approval gates:** BLOCKED tasks escalate to user; COMPLEX tasks require architect pre-check; constitution requires human amendment.

The article's key warning — "If the agent can technically call a dangerous tool, eventually it will" — is fully respected: boundaries are structural.

> **In the project:** Tool allowlists — every agent `.md` file in `.claude/agents/` frontmatter `tools:` and `disallowedTools:` fields (e.g., `reviewer.md` line 4: `tools: ["Read", "Grep", "Glob"]`, line 8: `disallowedTools: ["Edit", "Write", "Bash", ...]`). Token budgets — `spec-protocol.md` Section 6 table (TRIVIAL=500 … COMPLEX=25,000 tokens) and `CLAUDE.md` lines 114–127 (Token Budget section). Scope constraints — `spec-protocol.md` Section 14 Gate 3 (File Scope Audit). Approval gates — `CLAUDE.md` lines 63–68 (Pattern 2: circuit breaker, BLOCKED escalation) and `spec-protocol.md` Section 6 COMPLEX tier (architect pre-check).

**Q4 — Essential components beyond LLM** ✅

All components are present: orchestrator (CLAUDE.md), tool interface (agent frontmatter + Claude Code tool definitions), memory (4 types across multiple files), policy engine (governance cascade + gates + circuit breakers), state management (file-first + git recovery), observability (artifact folders + evidence format + review artifacts), human interface (BLOCKED escalation + constitution). Per the article's framing: "The LLM is maybe 20% of a production agent system" — this project lives that philosophy. The LLM is one dispatch step; the framework around it is the rest.

> **In the project:** Orchestrator — `CLAUDE.md` (entire file, dispatch loop). Tool interface — `.claude/agents/*.md` frontmatter. Memory — working: TaskList tool; episodic: `planning-artifacts/session-context.md` + `planning-artifacts/knowledge-base/failure-patterns.md`; semantic: `planning-artifacts/decisions.md` + `planning-artifacts/feature-tracker.json`; procedural: `.claude/skills/*.md`. Policy engine — `spec-protocol.md` Section 5 (governance cascade) + Section 14 (two-layer verification). State management — `spec-protocol.md` Section 13 (Tracker State Machine & Recovery). Human interface — `CLAUDE.md` lines 63–68 (BLOCKED escalation).

**Q5 — Prevent over-reasoning** ✅

Hard limits enforced in the orchestrator: max 3 worker-reviewer cycles (circuit breaker), 7x7 rule (max 7 tasks per feature, 7 assertions per task), JIT decomposition (spec only next 3–5 tasks). NEEDS_RESPEC fires when 3 tasks are BLOCKED — a systemic signal to re-plan rather than keep pushing. Token budget exhaustion is a hard stop. The article's war story about an agent spending 8 minutes deciding which search result to click maps directly to the "circuit breaker + forced action" pattern implemented here.

> **In the project:** Circuit breaker — `CLAUDE.md` lines 63–68 (Pattern 2: "Max 3 cycles. After 3 NEEDS_CHANGES → mark BLOCKED"). 7x7 rule — `spec-protocol.md` Section 5 ("A feature MUST NOT contain more than 7 tasks. A task MUST NOT contain more than 7 assertions"). JIT decomposition — `planner.md` lines 100–106 ("Spec the next 3-5 tasks only"). NEEDS_RESPEC — `CLAUDE.md` line 51 ("If NEEDS_RESPEC flag in result → dispatch planner to re-spec affected subtree") and `spec-protocol.md` Section 13 (stall detection at 3+ BLOCKED tasks).

**Q6 — Explain to stakeholders** ❌

The project has no stakeholder communication templates. README is technical. There is no "capable intern" analogy, no executive summary, no risk/compliance framing. If you were presenting this system to a product manager or risk team, you would be writing that material from scratch. **Potential improvement:** add a stakeholder communication section to README or docs.

> **In the project:** Gap confirmed — `context-engineering-template/README.md` is technical architecture documentation only. No risk/compliance framing exists anywhere in the project files.

---

### II. Agent Architecture & Control Plane

**Q7 — Production-ready architecture** ✅

The CLAUDE.md pipeline maps cleanly to the article's reference architecture:

```
Session Init (MCP health check, TaskList read)
  ↓
Step 1: Read State (TaskList, planning-artifacts/)
Step 2: Select Task (lowest unblocked ID, or auto-spec)
Step 3: Match Agent (role classification)
Step 4: Classify Complexity (SIMPLE/MODERATE/COMPLEX + spec_tier)
Step 5: Dispatch (Task tool with matched agent)
Step 6: Process Result (read artifact, update status, handle flags)
Step 7: Token Check (compact at 80k)
  ↓
Loop
```

Supporting services: memory store (files), tool registry (agent definitions), human approval (BLOCKED escalation), observability (artifact folders). Stateless orchestrator — state in external storage (files). Fail-safe defaults throughout (circuit breakers default to BLOCKED, not continuation).

> **In the project:** Full pipeline — `CLAUDE.md` lines 14–56 (Dispatch Loop, Steps 1–7). Stateless principle — `CLAUDE.md` line 1 ("Hold NO project state in memory — read current state from files each cycle"). Fail-safe defaults — `CLAUDE.md` lines 63–68 (circuit breaker: BLOCKED after 3 cycles) and `spec-protocol.md` Section 13 (graceful degradation: tracker failure → non-SDD mode). Session init — `CLAUDE.md` lines 135–149.

**Q8 — Orchestrator vs LLM** ✅

The separation is explicit and strictly enforced. CLAUDE.md comment: "Never implement directly — delegate to agents." The article's anti-pattern — "putting control flow in prompts" — is avoided: CLAUDE.md controls the loop in code (markdown instructions to the main agent), not by asking the LLM to decide when to stop. The circuit breaker is in the orchestrator. The LLM (agents) propose completion; the orchestrator validates via evidence format.

> **In the project:** "Dispatch ALL work: Never implement directly" — `context-engineering-template/CLAUDE.md:2`. Orchestrator owns loop control — `CLAUDE.md:14-52` (Steps 1–7 of Dispatch Loop). LLM-side agents own reasoning — `.claude/agents/planner.md`, `.claude/agents/architect.md`, etc. Circuit breaker owned by orchestrator (not by LLM agent) — `CLAUDE.md:63-68`. Dispatch routing (Step 3: match agent) — `CLAUDE.md:23-31`.

**Q9 — Debuggable agent loop** 🟡

Strengths: explicit named states (DRAFT/ACTIVE/DONE or 6-state); evidence format forces file:line references (not vague self-assessment); implementation artifacts capture what each agent did and why; 3-layer circuit breakers with clear triggers.

Gap: There is no structured replay capability. If a run fails, you can read artifact files but cannot programmatically replay a specific step with modified inputs. Correlation IDs are not propagated across agent calls — you correlate via task IDs in filenames, which works but is manual. **Candidate for improvement in a future slice.**

> **In the project:** Explicit states — `context-engineering-template/.claude/skills/spec-protocol.md` Section 10 (DRAFT/ACTIVE/DONE) and Section 15 (6-state: DRAFT→LINT_PASS→RATIFIED→EXECUTING→VERIFIED→GRADUATED). Evidence with file:line — `spec-protocol.md` Section 11 (Evidence Reporting Protocol, `{id}: PASS|FAIL — {file}:{line}`). 3-layer circuit breakers — `context-engineering-template/CLAUDE.md:63-68` (task level), `spec-protocol.md` Section 15 (spec level: 3 BLOCKED → halt), `spec-protocol.md` Section 13 (feature stall: 3+ BLOCKED → NEEDS_RESPEC). Replay gap — no replay infrastructure exists in any project file.

**Q10 — Synchronous vs asynchronous execution model** 🟡

The template supports three execution patterns. **Synchronous sequential** (default): one-shot dispatch and worker-reviewer both process one agent at a time, waiting for each result before proceeding. **Synchronous parallel** (Pattern 3 fan-out): CLAUDE.md explicitly defines parallel fan-out using `run_in_background: true` for multiple agents on genuinely independent tasks, with the constraint that dispatched tasks must NOT modify the same files. This provides real concurrency but is manually orchestrated — the main agent decides which tasks can parallelize. **What's missing:** no queue-based asynchronous dispatch (tasks submitted to a queue, agents pick up work, results reported via callback), no backpressure policy (what happens when 10 parallel agents all finish at once?), no priority scheduling (should a BLOCKED unblocking task jump ahead of a SIMPLE new task?). For the current use case (human-in-the-loop development sessions), synchronous-dominant is appropriate. At scale, a proper async task queue would be needed.

> **In the project:** Sequential (default) — `context-engineering-template/CLAUDE.md:59-62` (Pattern 1: One-Shot Dispatch). Worker-reviewer sync — `CLAUDE.md:63-68` (Pattern 2). Parallel fan-out — `CLAUDE.md:69-74` (Pattern 3: "run_in_background: true … dispatched tasks must NOT modify the same files"). No async queue or backpressure policy exists anywhere in the project files.

**Q11 — Termination criteria for every agent** ✅

Every agent has explicit, externally-defined termination criteria. For implementers: task is complete when ALL assertion IDs from the spec packet have PASS results with file:line evidence — this is defined in the spec packet, not by the agent itself. For reviewers: terminate with STATUS: APPROVED | NEEDS_CHANGES | BLOCKED — the output schema defines completion. For planners: terminate when all tasks are created, spec overviews written, and tracker updated — the output format defines done. The orchestrator enforces hard termination: after 3 NEEDS_CHANGES cycles, the task is BLOCKED regardless of agent preference. The key design principle — "termination condition is external to the agent" — is fulfilled by the SDD assertion model.

> **In the project:** Implementer termination — `context-engineering-template/.claude/skills/spec-protocol.md` Section 11 ("A task is NOT DONE unless ALL assertion IDs appear in results … every result is PASS … evidence is specific"). Reviewer termination — `context-engineering-template/.claude/agents/reviewer.md:26-39` (mandatory STATUS: APPROVED|NEEDS_CHANGES|BLOCKED output). Planner termination — `context-engineering-template/.claude/agents/planner.md:120-122` ("Write plan to file BEFORE returning"). Orchestrator-enforced hard stop — `context-engineering-template/CLAUDE.md:65-68` (after 3 NEEDS_CHANGES → BLOCKED, no further cycles).

**Q12 — Define "done" for complex tasks** ✅

This is the SDD protocol's core contribution. "Done" is externalized through three levels: (1) **Task level:** ALL assertion IDs from the spec packet report PASS with specific file:line evidence. Missing assertions = NOT DONE, regardless of how much was implemented. (2) **Feature level:** the feature tracker's `verified` flag is true only when every task in the feature has all assertions PASS — the dispatch loop sets this programmatically, not based on agent self-assessment. (3) **Lifecycle state:** the 6-state lifecycle (DRAFT → LINT_PASS → RATIFIED → EXECUTING → VERIFIED → GRADUATED) makes "done" a formal state transition, not a subjective judgment. The article's anti-pattern — "done" is fuzzy or subjective — is precisely what the SDD assertion model eliminates.

> **In the project:** Task-level done (ALL assertions PASS with evidence) — `context-engineering-template/.claude/skills/spec-protocol.md` Section 11 ("A task is NOT DONE unless ALL assertion IDs appear in results … every result is PASS"). Feature-level done (`verified` flag) — `spec-protocol.md` Section 12 (Feature Tracker schema: `verified` field). 6-state lifecycle (DRAFT→LINT_PASS→RATIFIED→EXECUTING→VERIFIED→GRADUATED) — `spec-protocol.md` Section 15. Positive + negative assertions (what done is AND is not) — `spec-protocol.md` Section 1 (spec packet format: `assertions` field).

---

### III. Planning, Reasoning & Goal Decomposition

**Q13 — Goal decomposition** ✅

The planner uses JIT decomposition (spec next 3–5 tasks, not the full DAG), enforced by the 7x7 rule. Subgoals are verifiable by design — every task has assertions that define done. Gap detection halts speccing when requirements are ambiguous. NEEDS_RESPEC enables re-decomposition when early tasks reveal the plan needs adjustment. The article's "good decomposition" example (5 steps, then execute and adapt) is the template's normal operating mode.

> **In the project:** JIT decomposition — `context-engineering-template/.claude/agents/planner.md:100-106` ("Spec the next 3-5 tasks only, not the entire feature DAG"). Verifiable subgoals via assertions — `spec-protocol.md` Section 1 (spec packet: assertions with positive/negative per task). Dependency DAG — `planner.md:41-47` (TaskCreate with blockedBy relationships). NEEDS_RESPEC replanning — `context-engineering-template/CLAUDE.md:51` ("If NEEDS_RESPEC flag → dispatch planner to re-spec affected subtree"). Gap detection before speccing — `planner.md:86-99` (gap detection table: blocking vs advisory gaps).

**Q14 — CoT vs ToT vs Graph** 🟡

The project uses graph-based planning (task DAGs with `blockedBy` dependency chains) and implicit reasoning scaling (haiku for SIMPLE, sonnet for MODERATE, opus for COMPLEX). Parallel fan-out is genuine graph parallelism. However, there is no explicit guidance on when to use chain-of-thought vs tree-of-thought within an agent's reasoning. The article's practical guidance ("start with CoT, escalate to ToT when the agent takes bad paths") is not documented. This is a framework-design gap, not a runtime gap — agents use Claude's native reasoning.

> **In the project:** Graph planning (task DAGs) — `context-engineering-template/.claude/agents/planner.md:40-47` (dependency graph output format, blockedBy relationships). Model escalation as implicit reasoning depth — `context-engineering-template/CLAUDE.md:33-36` (Step 4: haiku for SIMPLE, default for MODERATE, opus for COMPLEX). Parallel fan-out (graph parallelism) — `CLAUDE.md:69-74` (Pattern 3). Gap: no explicit CoT/ToT guidance in any project file.

**Q15 — Infinite loops** ✅

Three detection and stopping mechanisms: (1) task circuit breaker — max 3 worker-reviewer cycles; (2) spec-level circuit breaker — halt feature after 3 BLOCKED tasks; (3) feature stall detection — NEEDS_RESPEC triggers re-decomposition. Token budget exhaustion is the backstop for everything else. The article's "loop detection via semantic similarity" is replaced by a simpler structural signal: BLOCKED task count. This is appropriate for the zero-code constraint.

> **In the project:** Task circuit breaker — `context-engineering-template/CLAUDE.md:65-68` ("Max 3 cycles. After 3 NEEDS_CHANGES → mark BLOCKED"). Spec-level circuit breaker — `context-engineering-template/.claude/skills/spec-protocol.md` Section 15 ("3 tasks in a feature reach BLOCKED → halt dispatch, flag NEEDS_RESPEC"). Feature stall — `spec-protocol.md` Section 13 ("Feature Stall Detection: 3+ BLOCKED tasks → re-spec"). Token ceiling — `CLAUDE.md:9` ("Token discipline: target <128k total") and `CLAUDE.md:114-127` (compaction at 80k).

**Q16 — Reactive vs deliberative architecture** 🟡

The project implicitly supports both modes. **Reactive** (fast, no planning): TRIVIAL tasks skip the planner entirely and dispatch directly to the implementer with zero overhead — this is pure reactive execution. **Deliberative** (slow, spec-first): MODERATE and COMPLEX tasks go through a full planning phase (planner writes spec, architect pre-checks, assertions defined) before any implementation begins. The switch between modes is the spec_tier classifier in CLAUDE.md Step 4. However, the switching policy is fixed at classification time — there is no dynamic mid-execution switch (e.g., "task started as SIMPLE but discovered complexity → promote to MODERATE"). Once classified, the mode is locked. A more mature system would allow runtime promotion when an implementer discovers unexpected complexity.

> **In the project:** TRIVIAL reactive path — `context-engineering-template/.claude/skills/spec-protocol.md` Section 7 ("TRIVIAL Routing: Skip planner entirely — zero spec overhead. Dispatch implementer with standard prompt"). MODERATE/COMPLEX deliberative path — `spec-protocol.md` Section 7 (MODERATE Routing: "Dispatch planner … creates task + spec overview … dispatch implementer … dispatch reviewer"). Tier classifier — `context-engineering-template/CLAUDE.md:33-36` (Step 4: "If SDD mode … also classify spec_tier per spec-protocol.md Section 6"). Dynamic promotion gap — no promotion mechanism exists; tier is fixed at dispatch time.

**Q17 — Critique loops without endless self-correction** ✅

The worker-reviewer pattern has a hard upper bound: max 3 cycles before BLOCKED escalation. This is enforced in the orchestrator (CLAUDE.md), not by asking the LLM to stop. The circuit breaker fires mechanically after 3 NEEDS_CHANGES results, regardless of how "close" the agent thinks it is to completion. The reviewer's mandatory feedback format (STATUS/ISSUES/SEVERITY with FIX_GUIDANCE) ensures critique is actionable, not open-ended. The article's anti-pattern — endless self-correction that never converges — is structurally prevented: convergence must happen within 3 cycles or the task is escalated.

> **In the project:** Max 3 cycles — `context-engineering-template/CLAUDE.md:65-68` ("Circuit breaker: Max 3 cycles"). Mandatory structured feedback format — `context-engineering-template/.claude/agents/reviewer.md:26-39` (STATUS/ISSUES/SEVERITY/FIX_GUIDANCE). Re-commit protocol — `context-engineering-template/.claude/agents/implementer.md:28-33` ("Address ALL CRITICAL and MAJOR issues … Re-commit after fixes"). Cycle awareness in reviewer — `reviewer.md:85-87` ("Review cycle awareness: if this is cycle 2+, focus on whether previous issues were fixed").

**Q18 — Detect hallucinated reasoning chains** 🟡

Two layers reduce hallucinated claims. First, the evidence format forces file:line references — an agent cannot claim "I implemented X" without pointing to the exact code location. This catches fabricated PASS results. Second, the tester's assertion execution mode (Slice 4) independently re-executes each assertion from the spec against the actual codebase, comparing against the implementer's claimed evidence. CONFIRMED vs NEEDS_INVESTIGATION catches contradictions between claimed and actual behavior. What's absent: no semantic reasoning-chain validation (detecting when the reasoning leading to an action is internally inconsistent), no hallucination detection within planning steps (the planner could hallucinate task dependencies that don't logically follow). The framework catches output hallucinations well but not reasoning-path hallucinations.

> **In the project:** Evidence format (output hallucination prevention) — `context-engineering-template/.claude/skills/spec-protocol.md` Section 11 ("each result: `{id}: PASS|FAIL — {file}:{line} ({brief evidence})`; missing results = NOT DONE"). Independent tester verification (Slice 4) — `context-engineering-template/.claude/agents/tester.md:60-75` (assertion execution mode: "navigate to claimed file:line, verify observable matches assertion"). Reviewer independent check — `context-engineering-template/.claude/agents/reviewer.md:70-71` ("verify evidence against actual code, never trust self-reported results alone"). Semantic reasoning-chain detection: gap — no such mechanism in any project file.

---

### IV. Tool Use & Action Execution

**Q19 — How agents decide which tool** 🟡

Tools are statically assigned per agent role in frontmatter. The implementer gets `[Read, Edit, Write, Bash, Glob, Grep, TaskUpdate]`; the reviewer gets only `[Read, Grep, Glob]`. This is enforcement by structural exclusion — agents cannot hallucinate use of a tool they don't have access to. However, there is no dynamic tool discovery or relevance filtering. The article describes a 5-step selection process; this project short-circuits to step 4 (constraint checking) by design — roles pre-filter the tool space.

> **In the project:** Static tool lists per agent — `context-engineering-template/.claude/agents/implementer.md:4` (`tools: ["Read", "Edit", "Write", "Bash", "Glob", "Grep", "TaskUpdate"]`), `context-engineering-template/.claude/agents/reviewer.md:4` (`tools: ["Read", "Grep", "Glob"]`), `context-engineering-template/.claude/agents/tester.md:4` (`tools: ["Read", "Bash", "Grep", "Glob", "Write", "TaskCreate"]`), `context-engineering-template/.claude/agents/planner.md:4` (`disallowedTools: ["Edit", "Bash", "WebSearch", "WebFetch"]`). No dynamic tool discovery or relevance filtering in any file.

**Q20 — Tool schemas to reduce hallucinations** ✅

The spec packet YAML format is tightly constrained: required fields, typed values, exact delimiters, controlled vocabulary, double-entry assertions. The evidence format is exact: `{id}: PASS|FAIL — {file}:{line} ({brief evidence})`. The reviewer feedback format is mandatory: `STATUS: APPROVED | NEEDS_CHANGES | BLOCKED`. These are all schema-level constraints on LLM output that prevent hallucinated or vague responses. The article's advice — "err heavily toward explicit, constrained schemas" — is fully implemented.

> **In the project:** Spec packet YAML schema — `context-engineering-template/.claude/skills/spec-protocol.md` Section 1 (required fields: version, intent, assertions, constraints, file_scope; exact delimiters `# --- SPEC ---`). Controlled vocabulary (enum over freeform) — `spec-protocol.md` Section 3 (MUST/MUST NOT/SHOULD/MAY with RFC 2119 semantics). Assertion quality gate (ban vague terms) — `spec-protocol.md` Section 4. Evidence format schema — `spec-protocol.md` Section 11. Reviewer feedback schema — `context-engineering-template/.claude/agents/reviewer.md:26-39` (STATUS/ISSUES/SEVERITY/FIX_GUIDANCE).

**Q21 — Sandbox tool execution** 🟡

The project implements soft sandboxing: disallowedTools enforces capability restrictions, the PreToolUse hook scans git commits for secrets, WebSearch/WebFetch are disabled for implementers and reviewers, file_scope audits detect out-of-scope modifications. Hard sandboxing (container isolation, CPU/memory limits, network whitelisting) is not implemented — this is delegated to Claude Code's own infrastructure. For a zero-code markdown framework, this is an appropriate boundary. The risk: if Claude Code itself is compromised, there is no secondary containment.

> **In the project:** disallowedTools enforcement — every agent `.md` frontmatter (e.g., `context-engineering-template/.claude/agents/reviewer.md:8` `disallowedTools: ["Edit", "Write", "Bash", ...]`). PreToolUse secrets hook — `context-engineering-template/.claude/settings.json:3-15` (Bash tool scan for git operations + secret patterns). WebSearch/WebFetch disabled — `context-engineering-template/.claude/agents/implementer.md:8`, `reviewer.md:8`, `planner.md:8`. File scope audit — `spec-protocol.md` Section 14 Gate 3. Hard sandboxing (container/CPU limits): gap — not present; delegated to Claude Code infrastructure.

**Q22 — Failures, retries, idempotency** ✅

Failure classification is implicit in escalation: transient issues retry (malformed YAML: 1 lint retry → forgiving parser), circuit-breaker-triggering issues escalate (BLOCKED after 3 cycles). Idempotency: planner checks TaskList before creating tasks to avoid duplicates. Git-based recovery for tracker corruption. Graceful degradation: tracker failure → non-SDD mode (per-task assertions still enforced). The article's "compensating transactions for partial failures" maps to NEEDS_RESPEC: when a feature partially fails, the planner re-specs the affected subtree.

> **In the project:** Forgiving parser with 1 lint-retry — `context-engineering-template/.claude/skills/spec-protocol.md` Section 8 ("Lint retry: system detects parse failure, feeds error back to planner, planner gets one retry"). BLOCKED after exhausted retries — `spec-protocol.md` Section 8 ("BLOCKED: if both lint retry and forgiving parser fail → task marked BLOCKED"). Idempotency (check before create) — `context-engineering-template/.claude/agents/planner.md:119` ("Always check existing TaskList before creating new tasks"). Git-based tracker recovery — `spec-protocol.md` Section 13 ("git checkout planning-artifacts/feature-tracker.json"). Graceful degradation — `spec-protocol.md` Section 13 (degraded mode table: per-task SDD continues, feature-level tracking pauses).

**Q23 — Rollback and compensation for agent actions** 🟡

**Rollback for code changes is well supported:** implementers make git micro-commits per task (`[T-{id}] {imperative} {what-changed}`), always on a feature branch, never on main. This means any task's changes are reversible via `git revert` or `git checkout`. The git workflow skill enforces this discipline. **Compensation for external side effects is not addressed:** if an agent calls an external API (e.g., sends an email, creates a cloud resource, posts a message), there is no compensating transaction defined. For the current use case (local code development, no external write APIs), this gap is acceptable. If the framework were extended to drive external systems, compensation logic would be a critical addition.

> **In the project:** Git micro-commits per task (reversible by design) — `context-engineering-template/CLAUDE.md:128-133` (Git Workflow: "Implementer makes micro-commits: `[T-{id}] {imperative} {what-changed}`"). Feature branch enforcement (never on main) — `CLAUDE.md:129` ("NEVER work directly on main/master — Create feature branch: `feature/{project-name}`") and `context-engineering-template/.claude/skills/git-workflow.md` (git workflow skill). Forgiving parser with rollback on parse failure — `spec-protocol.md` Section 8 (BLOCKED path reverts to pre-spec state). External compensation gap: confirmed — no compensating transaction design exists in any project file.

**Q24 — Version and evolve tools safely** 🟡

Tool contracts are explicit and versioned at the agent level: each agent's frontmatter defines exactly which tools it uses (`tools:`) and which are forbidden (`disallowedTools:`). The spec packet has a `version` field from Slice 1, with additive-only field changes across slices — this is a formal versioning contract for the spec schema. However, there is no formal lifecycle for tool API evolution: no deprecation notices, no migration guides, no compatibility matrix between tool versions and agent definitions. If Claude Code changes a tool's interface (e.g., `TaskCreate` gains a required parameter), there is no systematic process to update all agent definitions that use it. Fixing this would require a tool version registry and change notification process.

> **In the project:** Explicit tool declarations per agent — every `context-engineering-template/.claude/agents/*.md` frontmatter `tools:` and `disallowedTools:` fields (e.g., `implementer.md:4-8`). Spec packet `version` field (additive-only contract) — `context-engineering-template/.claude/skills/spec-protocol.md` Section 1 (spec packet format, `version:` required field) and slice-by-slice additive evolution described in Section 18. No tool API versioning or deprecation lifecycle: gap confirmed — no registry file or migration guide exists anywhere in `context-engineering-template/`.

---

### V. Memory Systems & Context Management

**Q25 — Memory types** ✅

| Type | Implementation |
|------|----------------|
| Working | TaskList (current tasks), context window, planning-artifacts/ for current session |
| Episodic | session-context.md (compacted turn summaries), failure-patterns.md (past failures) |
| Semantic | decisions.md (ADRs), feature-tracker.json (project state), spec overviews |
| Procedural | skills files (coding-standards, git-workflow, testing-strategy, review-checklist) |

All four types are present and purposefully distinct.

> **In the project:** Working memory (TaskList) — built-in TaskCreate/TaskList/TaskUpdate tools (TaskList is the live task graph). Episodic memory — `context-engineering-template/CLAUDE.md:93` (`session-context.md` for compacted turn summaries) and `spec-protocol.md` Section 16 (`planning-artifacts/knowledge-base/failure-patterns.md`). Semantic memory — `CLAUDE.md:91-94` (`decisions.md` for ADRs, `feature-tracker.json` for project-level state, spec overview files). Procedural memory — `context-engineering-template/.claude/skills/` directory (coding-standards, git-workflow, spec-protocol, testing-strategy, review-checklist as skill files).

**Q26 — Long-term memory without pollution** ✅

Selective storage: only PASS assertion results are committed to "done" state; decisions.md only gets entries when architect writes an ADR. Quality gate: assertion quality filter prevents vague specs from entering the system. Compaction: oldest 20 turns → JSON summary every 5 tasks (decay via lossy compression). User control: humans control constitution; git recovery allows reset of any corrupted state. The failure-patterns.md library is explicitly append-only with status tracking — preventing silent deletion of lessons learned.

> **In the project:** Selective storage (PASS-only commitment) — `context-engineering-template/.claude/skills/spec-protocol.md` Section 11 (evidence reporting: only confirmed PASS results advance the state). Assertion quality gate (prevents vague specs) — `spec-protocol.md` Section 4 ("ban vague terms: works, handles, correct — require specific observables"). Compaction (decay via lossy compression) — `context-engineering-template/CLAUDE.md:53-56` (Step 7: Token Check, "compact oldest 20 turns to JSON summary") and `CLAUDE.md:114-118`. User control of constitution — `spec-protocol.md` Section 16 ("Constitution amendments require human approval"). Append-only failure library — `spec-protocol.md` Section 16 (failure-patterns.md format with status tracking).

**Q27 — Retrieve vs ignore** ✅

Retrieval is deterministic and file-path-based: agents read only what their role requires (implementer reads task spec + decisions.md; reviewer reads implementation artifact + code). Step 2 auto-spec retrieves feature-tracker only when relevant (unverified features exist). TRIVIAL tasks skip all memory retrieval — zero overhead by design. The anti-pattern from the article ("retrieving memory on every turn regardless of need") is avoided.

> **In the project:** Deterministic file-path retrieval — `context-engineering-template/CLAUDE.md:39-47` (Step 5 Dispatch: "Pass: task description + relevant artifact file paths" to agents). Auto-spec conditional retrieval — `CLAUDE.md:21` ("If SDD mode AND feature-tracker.json has unverified features → dispatch planner to spec next feature"). TRIVIAL skip (zero retrieval overhead) — `spec-protocol.md` Section 7 ("TRIVIAL Routing: Skip planner entirely — zero spec overhead"). Role-specific reads — each agent `.md` only receives the artifact paths relevant to its role (spec views: `CLAUDE.md:41-46`).

**Q28 — Embeddings** ➖

Deliberately not used. NFR3 mandates zero external dependencies (no vector databases, no embedding APIs). All retrieval is structured: task IDs, file paths, feature IDs. This is a justified design choice — the cost of managing an embedding pipeline for a developer productivity framework exceeds the benefit. The system compensates with precise naming conventions and ID schemes (F-NNN, T-NNN, A-N) that make structured lookup reliable. This means the system cannot do "fuzzy" retrieval (e.g., "find past tasks similar to this one"), but that capability is not required for the use case.

> **In the project:** NFR3 (zero external dependencies by design) — `docs/planning-artifacts/epics.md` NFR-003 ("zero external runtime dependencies: no vector DB, no embedding APIs, no cloud SDK at runtime"). Structured ID scheme (enables deterministic lookup without embeddings) — `spec-protocol.md` Section 9 (feature IDs: `F-{NNN}`, spec overview naming: `spec-F-{NNN}-{kebab}-overview.md`) and Section 12 (task IDs in feature-tracker.json). Deliberate design decision: gap is by design — no fuzzy retrieval anywhere in `context-engineering-template/`.

**Q29 — Memory for reflection and self-improvement** 🟡

Two mechanisms support reflection. First, `planning-artifacts/decisions.md` captures every architectural decision as an ADR — the architect must write WHY, not just WHAT. This is machine-readable institutional memory. Second, `planning-artifacts/knowledge-base/failure-patterns.md` is a structured library of categorized failures (spec-quality, assertion-gaps, scope-violations, decomposition-failures, governance-gaps) with root cause and prevention. The planner reads this before speccing a new feature in the same domain — an explicit reflection step. What's absent: **closed-loop automated improvement**. The system can record what went wrong and a human must read and act on it. There is no mechanism where failure-patterns.md entries automatically update agent prompts, tighten spec templates, or add new lint rules. True self-improvement would require an automated feedback loop from failure patterns back into the governance layer — a future slice could formalize this.

> **In the project:** Decisions.md ADR capture — `context-engineering-template/CLAUDE.md:91-93` ("planning-artifacts/decisions.md — All architectural/technology decisions log") and `CLAUDE.md:119-121` ("EVERY architectural or technology decision → write to planning-artifacts/decisions.md IMMEDIATELY"). Failure-patterns.md structured library — `spec-protocol.md` Section 16 (Constitution & Failure Pattern Library: categorized failures with root cause + prevention). Planner reads failure-patterns before speccing — `context-engineering-template/.claude/agents/planner.md` (failure-pattern check in planning process). Closed-loop automation gap: no automated feedback mechanism exists anywhere in project files — this is a future-slice item.

---

### VI. Multi-Agent Systems

**Q30 — Multi-agent vs single-agent** ✅

The 6-agent design reflects genuine capability separation, not architectural fashion. ADR-002 explicitly caps at 6 agents with rationale — no new agents without clear justification. Each agent has a distinct tool set, model selection, and artifact ownership. The worker-reviewer adversarial pattern (one agent produces, another critiques) is the article's "generator/critic" pattern. Parallel fan-out is real parallelism for independent tasks. The "bad reasons" from the article (multi-agent because it seems cool; strict sequencing only) are explicitly avoided by the architecture decisions.

> **In the project:** 6-agent roster with distinct roles — `context-engineering-template/CLAUDE.md:23-31` (Step 3: Match Agent list: researcher, planner, architect, implementer, reviewer, tester). Distinct tool sets per role — each `context-engineering-template/.claude/agents/*.md` frontmatter `tools:` field (e.g., `architect.md` uses opus model + no Edit/Bash; `implementer.md` gets Edit/Write/Bash). Worker-reviewer adversarial pattern — `CLAUDE.md:63-68` (Pattern 2: "Dispatch implementer → writes code + implementation artifact; Dispatch reviewer → reads code, provides structured feedback"). Parallel fan-out — `CLAUDE.md:69-74` (Pattern 3: run_in_background).

**Q31 — Coordination without conflicts** ✅

Three mechanisms prevent conflicts: (1) **ownership boundaries** — each agent owns a specific artifact type and MUST NOT modify others' outputs; (2) **central coordinator** — CLAUDE.md is the single dispatcher, no peer-to-peer agent communication; (3) **parallel task constraint** — fan-out pattern explicitly requires that concurrent tasks do not modify the same files. Message passing is via files (immutable artifacts written once, read by others) — no shared mutable in-memory state.

> **In the project:** Ownership boundaries (agents must not modify others' outputs) — `context-engineering-template/.claude/agents/reviewer.md:8` (`disallowedTools: ["Edit", "Write", "Bash", ...]` — reviewer literally cannot write code). Central coordinator (single dispatcher) — `context-engineering-template/CLAUDE.md:2` ("Dispatch ALL work: Never implement directly") and `CLAUDE.md:39` (Step 5: only orchestrator dispatches). Parallel write constraint — `CLAUDE.md:73` ("Requirement: dispatched tasks must NOT modify the same files"). File-based message passing (immutable artifacts) — `CLAUDE.md:77-86` (Folder Conventions: artifact structure + file naming).

**Q32 — Emergent behaviors** ❌

The project does not document expected or unexpected emergent behaviors, does not define system-level behavioral bounds to monitor, and does not have adversarial test scenarios for agent misbehavior. The test files (`validate-agents.sh`, `validate-sdd.sh`) validate structure, not emergent interaction patterns. The failure-patterns.md library will capture emergence retrospectively once it's populated, but there is no proactive design for detecting anomalous agent interactions. **This is the clearest gap for a system that runs in production.**

> **In the project:** Structural validation only (not behavioral) — `context-engineering-template/tests/validate-agents.sh` and `tests/validate-sdd.sh` (test file/field presence, not agent interaction patterns). Retrospective failure capture — `spec-protocol.md` Section 16 (failure-patterns.md: captures failures after they happen). Gap confirmed: no emergent behavior documentation, no behavioral bounds definition, no adversarial interaction test suite exists anywhere in `context-engineering-template/`.

**Q33 — Debug across agents** 🟡

The artifact trail is strong: each agent writes a dated file to `implementation-artifacts/` or `planning-artifacts/` with the task ID in the filename. Evidence format (file:line for every assertion) creates a readable audit trail. However: there are no correlation IDs propagated across agent calls (task ID in filenames is the correlation mechanism — good enough for sequential dispatch, less reliable for parallel). No timeline visualization. No replay capability. Debugging requires manually reading artifact files in sequence. For the current scale (6 agents, sequential-dominant), this is acceptable. At higher agent counts or concurrency, it would become painful.

> **In the project:** Artifact trail with task IDs — `context-engineering-template/CLAUDE.md:81-86` (File Naming conventions: `YYYY-MM-DD-{type}-{task-id}.md`). Evidence format (file:line per assertion) — `spec-protocol.md` Section 11 (`{id}: PASS|FAIL — {file}:{line} ({brief evidence})`). State files for session continuity — `CLAUDE.md:89-94` (planning-artifacts/project-status.md, session-context.md, mcp-health.md, decisions.md). No correlation IDs: gap confirmed — task IDs in filenames are the only cross-agent correlation. No timeline visualization or replay: gap confirmed — no tooling for this in `context-engineering-template/`.

---

### VII. Evaluation, Safety & Reliability

**Q34 — Long-horizon evaluation** 🟡

Feature-level tracking (feature-tracker.json) provides completion state across sessions. Assertion pass rates are computable from evidence reports. Slice 4 adds token consumption metrics. What's missing: formal benchmark suites (standard tasks with known solutions), A/B testing infrastructure, comparative evaluation against non-SDD mode, automated trend analysis. The project can answer "did this feature complete?" but not "is the agent getting better or worse over time?"

> **In the project:** Feature-level tracking (completion state across sessions) — `spec-protocol.md` Section 12 (Feature Tracker Protocol: feature-tracker.json schema with `verified`, `task_count`, `completed_tasks`). Assertion pass rates (computable from evidence) — `spec-protocol.md` Section 11 (Evidence Reporting format) + Section 18 (Metrics Dashboard: `assertion_pass_rate`). Slice 4 token metrics — `spec-protocol.md` Section 18. Benchmark suites gap: no standard test scenarios with known solutions exist in `context-engineering-template/tests/` or docs.

**Q35 — Metrics beyond task success** ✅

The Slice 4 metrics dashboard is comprehensive:
- **Efficiency:** token_budget vs token_spent, entropy_score
- **Safety:** file scope violations (Gate 3 audit), circuit breaker hit rate
- **Reliability:** assertion pass rate, BLOCKED task count, re-spec frequency
- **Alignment:** spec immutability (goal adherence), NEEDS_RESPEC as misalignment signal
- **Quality:** vague term rate, double-entry compliance rate, file scope accuracy

What's absent: user experience metrics (satisfaction, task abandonment, correction rate). These would require human feedback integration, which is not yet implemented.

> **In the project:** Slice 4 metrics dashboard (comprehensive metric definitions) — `context-engineering-template/.claude/skills/spec-protocol.md` Section 18 (token_budget vs token_spent, entropy_score, assertion_pass_rate, file_scope_violation_rate, circuit_breaker_rate). Gate 3 file scope audit (safety signal) — `spec-protocol.md` Section 14. NEEDS_RESPEC as misalignment signal — `context-engineering-template/CLAUDE.md:51` and `spec-protocol.md` Section 13 (stall detection). User experience metrics gap: no feedback collection mechanism exists in any project file.

**Q36 — Goal drift detection** ✅

The spec immutability rule is the primary guard: once a spec is ACTIVE, the goal cannot drift because the spec cannot change. If requirements change, a new spec is created — explicitly modeling drift as a first-class event (NEEDS_RESPEC). Evidence reporting forces agents to prove each assertion, not self-assess. The feature tracker's `verified` flag is the authoritative done-definition. The article's "proxy optimization" drift pattern (optimizing for a measurable proxy) is mitigated by the double-entry assertion rule (both positive and negative must be stated), which forces explicit definition of what "done" means.

> **In the project:** Spec immutability (once ACTIVE, goal is frozen) — `context-engineering-template/.claude/skills/spec-protocol.md` Section 10 ("Once a spec is ACTIVE, assertions are immutable — changes require NEEDS_RESPEC"). NEEDS_RESPEC as explicit drift event — `context-engineering-template/CLAUDE.md:51` ("If NEEDS_RESPEC flag in result → dispatch planner to re-spec affected subtree"). Double-entry assertions (positive + negative, forces explicit "done" definition) — `spec-protocol.md` Section 1 (spec packet: `assertions` with both positive and negative assertion types). `verified` flag as authoritative done — `spec-protocol.md` Section 12 (Feature Tracker: `verified` field set programmatically by dispatch loop).

**Q37 — Human-in-the-loop** 🟡

Present: BLOCKED tasks escalate to user, architect pre-check for COMPLEX tasks, circuit breaker notification, constitution requires human amendment. What's missing: timeout handling (what happens if a human never responds to a BLOCKED escalation?), explicit feedback integration (how do human decisions improve future agent behavior?), and a structured intervention UI (currently: read the artifact file and act on it manually). The article's anti-pattern — "requiring approval for low-risk routine actions" — is explicitly avoided (TRIVIAL tasks bypass all gates).

> **In the project:** BLOCKED escalation to user — `context-engineering-template/CLAUDE.md:65-68` ("Circuit breaker: Max 3 cycles. After 3 NEEDS_CHANGES → mark BLOCKED, escalate to user"). Architect pre-check for COMPLEX — `spec-protocol.md` Section 7 (COMPLEX Routing: "Dispatch architect for design review before implementation"). Constitution human-only amendment — `spec-protocol.md` Section 16 ("Constitution amendments require human approval"). TRIVIAL bypass (avoids low-risk approval noise) — `spec-protocol.md` Section 7 ("TRIVIAL Routing: Skip planner entirely — zero spec overhead"). Timeout and feedback-integration gaps: no timeout handling or feedback loop mechanism exists in any project file.

**Q38 — Dangerous failure modes** ✅

Each failure mode from the article is addressed:
- **Confident wrong actions:** evidence format (file:line required) prevents plausible-but-false completion claims
- **Goal misalignment:** spec immutability + NEEDS_RESPEC + circuit breakers limit blast radius
- **Security via tool chains:** PreToolUse hook scans commits for secrets; reviewers cannot run Bash; WebSearch disabled for most agents
- **Runaway costs:** tier token budgets, 80k compaction trigger, 128k hard ceiling
- **Silent failures:** assertion evidence format + reviewer validation + tester independent verification (Slice 4) create a 3-layer detection stack
- **Reputation damage:** reviewer gates external-facing outputs; output artifacts are human-reviewable before use

> **In the project:** Evidence format (prevents false completion claims) — `context-engineering-template/.claude/skills/spec-protocol.md` Section 11 (`{id}: PASS|FAIL — {file}:{line}` — missing evidence = NOT DONE). Spec immutability + NEEDS_RESPEC (blast radius limiting) — `spec-protocol.md` Section 10 and `context-engineering-template/CLAUDE.md:51`. PreToolUse secrets hook — `context-engineering-template/.claude/settings.json:3-15` (scans git commits for `.env`, `credentials`, `api.?key` patterns). Reviewer tool restrictions (cannot run Bash) — `context-engineering-template/.claude/agents/reviewer.md:8`. Token budget + compaction — `CLAUDE.md:9` (128k ceiling) and `CLAUDE.md:53-56` (compact at 80k). Tester independent verification — `context-engineering-template/.claude/agents/tester.md:60-75` (independently re-executes each assertion).

---

### VIII. Scaling, Production & Taste

**Q39 — Scalability bottlenecks** 🟡

Addressed: model selection (haiku for SIMPLE = cheaper/faster), token compaction (every 5 tasks at 80k), JIT decomposition (avoids speccing the full DAG upfront), parallel fan-out for independent tasks.

Not addressed: no caching strategy for repeated tool calls, no request batching, no API rate limit management (if many parallel agents hit the same provider limit), no tool execution performance profiling, no sandbox overhead optimization. For a framework running at hobby or small-team scale, this is fine. At enterprise scale (hundreds of concurrent agent sessions), these gaps matter.

> **In the project:** Model selection (cost/speed tradeoff) — `context-engineering-template/CLAUDE.md:33-36` (Step 4: "SIMPLE → haiku, MODERATE → default, COMPLEX → opus") and `CLAUDE.md:122-127` (Model Cost Control: "Use haiku for research, simple lookups"). Token compaction (every 5 tasks) — `CLAUDE.md:53-56` (Step 7: Token Check, compact at 80k). JIT decomposition (avoids upfront DAG) — `context-engineering-template/.claude/agents/planner.md:100-106` ("Spec the next 3-5 tasks only"). Parallel fan-out — `CLAUDE.md:69-74` (Pattern 3). Caching, rate limits, profiling: gaps confirmed — no such strategies in any project file.

**Q40 — Tradeoffs teams get wrong** ✅

The project explicitly and deliberately addresses each common tradeoff:

| Tradeoff | How the Template Handles It |
|----------|----------------------------|
| **Autonomy vs control** | Starts with opt-in (file presence detection), minimal autonomy; expands through slices as reliability is proven |
| **Capability vs reliability** | Each slice is independently usable; Slice 1 is the MVP; never ship Slice 3 before Slice 1 is stable |
| **Sophistication vs debuggability** | 200-line CLAUDE.md constraint; evidence format for every assertion; artifact files for every agent action |
| **Speed vs production readiness** | Safety from day one: commit hook, gitignore, circuit breakers, spec quality gates all present before Slice 1 |
| **Prompt vs architecture** | Ownership boundaries, governance cascade, and tool restrictions are structural — not enforced via prompt instructions |
| **Building vs buying** | Extends 6 existing Claude Code agents (ADR-002); no new agents; spec templates as optional accelerators |

> **In the project:** Opt-in (start minimal) — `context-engineering-template/CLAUDE.md:21` (SDD activates only when `spec-protocol.md` file exists — no changes needed in core template). Slice model (expand capability incrementally) — `spec-protocol.md` (Slice 1→2→3→4 progression: each independently usable). 200-line CLAUDE.md constraint (debuggability over sophistication) — `CLAUDE.md:144-149` ("This file MUST NOT exceed 200 lines"). Safety from day one — `context-engineering-template/.claude/settings.json:3-15` (PreToolUse hook from Slice 1). Structural over prompt-based enforcement — every `context-engineering-template/.claude/agents/*.md` frontmatter `disallowedTools:` field.

---

## Summary: Where to Focus Next

### Gaps Worth Addressing

| Priority | Gap | Article Principle | Suggested Action |
|----------|-----|-------------------|-----------------|
| High | No emergent behavior monitoring | Q32 | Define system-level behavioral bounds; add adversarial test scenarios to `validate-sdd.sh` |
| High | No structured debugging/replay | Q9, Q33 | Add correlation IDs to dispatch (propagate task ID through all sub-agent calls); document debug workflow |
| Medium | No stakeholder communication | Q6 | Add executive summary and risk/compliance framing to README |
| Medium | No human feedback integration | Q37 | Define what happens after BLOCKED escalation; how does the decision improve future behavior? |
| Medium | No long-horizon benchmark suite | Q34 | Create reference scenarios with known outcomes to track performance across template versions |
| Low | No timeout on human approval | Q37 | Define safe default if user never responds to BLOCKED escalation |
| Low | No dynamic tool discovery | Q19 | Consider context-sensitive tool scoping (e.g., read-only tools during planning phases) |

### What the Template Does Exceptionally Well

1. **Autonomy boundaries (Q3):** Structural enforcement via tool allowlists, not prompts — this is the article's highest-priority recommendation and it's fully implemented.
2. **Tool schemas (Q20):** Tight YAML spec format with controlled vocabulary eliminates an entire class of hallucination.
3. **Memory architecture (Q25):** All four memory types present with distinct purposes — most frameworks conflate them.
4. **Common tradeoffs (Q40):** The incremental slice model is a direct, concrete answer to every common team mistake listed in the article.
5. **Failure mode coverage (Q38):** The 3-layer circuit breaker + spec immutability + evidence format together address every dangerous failure mode described.

## Project Realization Matrix (Against The 40 Principles)

**Assessed project:** `C:\Users\AndreyPopov\Documents\EPAM\Project_Temp_manual\context-engineering-template`  
**Assessment date:** 2026-02-20  
**Evidence base:** repo files + docs under `docs/documentation/*` + validation scripts run on 2026-02-20.

**Validation snapshot (current state):**
- `tests/validate-template.sh`: 36 passed, 1 failed (`[PLACEHOLDER]` skills still present)
- `tests/validate-agents.sh`: 48 passed, 0 failed
- `tests/validate-sdd.sh`: 46 passed, 4 failed (missing `_bmad-output` artifacts expected by test)
- `tests/validate-bmad-workflows.sh`: 0 passed, 7 failed (BMAD trees absent in this repo)

Legend: `YES` = realized in current project, `PARTIAL` = implemented mostly as design/governance docs but not fully operationalized in runtime, `NO` = not realized, `N/A` = this numbered rule is missing in the provided article file.

| # | Principle | Sub-rules checked | Status | How it is realized (or not) | Evidence (file:line) | Brainstorm priority |
|---|---|---|---|---|---|---|
| 1 | What is truly agentic | autonomy, multi-step loop, environment interaction | PARTIAL | Multi-agent dispatch loop is defined; this is a template contract, not a deployed autonomous runtime. | `context-engineering-template/CLAUDE.md:3`, `context-engineering-template/CLAUDE.md:14`, `context-engineering-template/CLAUDE.md:47`, `context-engineering-template/README.md:7` | Medium |
| 2 | When agentic is wrong | workflow fit, catastrophic risk, latency, determinism | NO | Only tier-based simplification exists; no explicit decision rubric for when to avoid agentic architecture. | `context-engineering-template/.claude/skills/spec-protocol.md:70`, `context-engineering-template/.claude/skills/spec-protocol.md:324`, `context-engineering-template/CLAUDE.md:32` | Medium |
| 3 | Autonomy boundaries | permissions, budgets, scope, approval gates | YES | Enforced by tool allow/disallow, tier/budget constraints, file_scope assertions, and escalation gates. | `context-engineering-template/CLAUDE.md:32`, `context-engineering-template/CLAUDE.md:41`, `context-engineering-template/CLAUDE.md:67`, `context-engineering-template/CLAUDE.md:107`, `context-engineering-template/.claude/agents/reviewer.md:1` | Low |
| 4 | Components beyond LLM | orchestrator, tools, memory, policy, observability | YES | Orchestrator kernel, tool-specialized agents, persistent state files, and governance policies are present. | `context-engineering-template/CLAUDE.md:12`, `context-engineering-template/CLAUDE.md:75`, `context-engineering-template/CLAUDE.md:95`, `context-engineering-template/planning-artifacts/CLAUDE.md:12` | Medium |
| 5 | Prevent over-planning | step limits, loop guard, action bias | PARTIAL | Max cycles and compaction exist; no semantic reasoning-loop detector. | `context-engineering-template/CLAUDE.md:53`, `context-engineering-template/CLAUDE.md:67`, `context-engineering-template/CLAUDE.md:103`, `context-engineering-template/.claude/agents/planner.md:100` | Medium |
| 6 | Explain to non-technical stakeholders | analogies, uncertainty, business framing | PARTIAL | Documentation is clear but mostly engineer-facing; no dedicated stakeholder narrative framework. | `context-engineering-template/README.md:5`, `context-engineering-template/README.md:110`, `context-engineering-template/README.md:182` | Low |
| 7 | Production-ready architecture | intake->context->reason->policy->execute->observe | YES | End-to-end dispatch pipeline with governance and artifactized state is explicitly defined. | `context-engineering-template/CLAUDE.md:14`, `context-engineering-template/CLAUDE.md:38`, `context-engineering-template/CLAUDE.md:47`, `context-engineering-template/README.md:112` | Medium |
| 8 | Orchestrator vs LLM split | control vs reasoning separation | YES | Main agent coordinates; specialists perform planning/architecture/implementation/review/testing. | `context-engineering-template/CLAUDE.md:7`, `context-engineering-template/CLAUDE.md:23`, `context-engineering-template/CLAUDE.md:38`, `context-engineering-template/.claude/agents/architect.md:13` | Low |
| 9 | Safe/debuggable loop | state machine, logs, replay, circuit breakers | PARTIAL | Structured statuses/evidence/circuit-breakers exist; no full replay/correlation trace system. | `context-engineering-template/CLAUDE.md:95`, `context-engineering-template/CLAUDE.md:103`, `context-engineering-template/.claude/agents/reviewer.md:23`, `context-engineering-template/planning-artifacts/CLAUDE.md:12` | High |
| 10 | Synchronous vs asynchronous execution model | execution mode, latency/throughput tradeoff | PARTIAL | Supports both synchronous flows and parallel fan-out, but no queue/backpressure design. | `context-engineering-template/CLAUDE.md:59`, `context-engineering-template/CLAUDE.md:62`, `context-engineering-template/CLAUDE.md:69` | Medium |
| 11 | Termination criteria for every agent | step limits, timeout/stop states, fail-safe exits | YES | Multiple hard stop conditions are defined (blocked dependencies, max review loops, escalation). | `context-engineering-template/CLAUDE.md:19`, `context-engineering-template/CLAUDE.md:67`, `context-engineering-template/CLAUDE.md:103`, `context-engineering-template/.claude/agents/implementer.md:34` | Low |
| 12 | Define "done" for complex agent tasks | measurable completion, external verification, acceptance checks | YES | Done is externalized through lifecycle states and assertion evidence requirements. | `context-engineering-template/.claude/skills/spec-protocol.md:623`, `context-engineering-template/.claude/skills/spec-protocol.md:666`, `context-engineering-template/.claude/skills/spec-protocol.md:709`, `context-engineering-template/.claude/skills/spec-protocol.md:845` | Low |
| 13 | Goal decomposition | subgoals, dependencies, actionable steps | YES | Planner enforces DAG decomposition, dependency chains, and 3-5 file task sizing. | `context-engineering-template/.claude/agents/planner.md:20`, `context-engineering-template/.claude/agents/planner.md:26`, `context-engineering-template/.claude/agents/planner.md:50`, `context-engineering-template/.claude/agents/planner.md:100` | Low |
| 14 | CoT vs ToT vs graph planning | strategy choice by problem shape | NO | DAG and model tiers exist, but no explicit reasoning-strategy selector (CoT/ToT/graph policy). | `context-engineering-template/CLAUDE.md:32`, `context-engineering-template/.claude/agents/planner.md:50` | Medium |
| 15 | Detect/stop planning loops | loop detection, forced decision/exit | PARTIAL | Circuit breakers and respec escalation are defined; no semantic repeated-thought detector. | `context-engineering-template/CLAUDE.md:67`, `context-engineering-template/CLAUDE.md:103`, `context-engineering-template/.claude/skills/spec-protocol.md:643`, `context-engineering-template/.claude/skills/spec-protocol.md:1096` | Medium |
| 16 | Reactive vs deliberative reasoning architecture | fast reflex vs planning mode, switching policy | PARTIAL | Reactive path (TRIVIAL) and deliberative path (spec tiers/architect pre-check) both exist; dynamic switching heuristics are not formalized. | `context-engineering-template/.claude/skills/spec-protocol.md:72`, `context-engineering-template/.claude/skills/spec-protocol.md:331`, `context-engineering-template/.claude/skills/spec-protocol.md:345`, `context-engineering-template/CLAUDE.md:59` | Medium |
| 17 | Critique loops without endless self-correction | bounded review loops, convergence rules | YES | Worker-reviewer protocol explicitly caps iterations at 3 with escalation to BLOCKED/user. | `context-engineering-template/CLAUDE.md:62`, `context-engineering-template/CLAUDE.md:67`, `context-engineering-template/.claude/agents/implementer.md:27` | Low |
| 18 | Detect hallucinated reasoning chains | evidence validation, contradiction checks | PARTIAL | Independent reviewer/tester evidence checks reduce fabricated claims; no explicit reasoning-chain hallucination detector. | `context-engineering-template/.claude/agents/reviewer.md:60`, `context-engineering-template/.claude/agents/reviewer.md:72`, `context-engineering-template/.claude/agents/tester.md:64`, `context-engineering-template/.claude/agents/tester.md:76` | Medium |
| 19 | Tool selection | routing criteria, capability matching | YES | Task-agent matching plus explicit per-agent tool contracts are implemented. | `context-engineering-template/CLAUDE.md:23`, `context-engineering-template/CLAUDE.md:39`, `context-engineering-template/.claude/agents/_agent-template.md:4` | Low |
| 20 | Tool schemas reducing hallucination | strict schemas, required fields, constraints | YES | Structured spec packet, controlled vocabulary, and assertion quality gate constrain ambiguous execution. | `context-engineering-template/.claude/skills/spec-protocol.md:11`, `context-engineering-template/.claude/skills/spec-protocol.md:162`, `context-engineering-template/.claude/skills/spec-protocol.md:184`, `context-engineering-template/.claude/agents/reviewer.md:58` | Low |
| 21 | Safe sandboxing | isolation, least privilege, controlled execution | PARTIAL | Permission boundaries and secret hooks exist; no OS/container resource sandbox per agent. | `context-engineering-template/.claude/agents/reviewer.md:1`, `context-engineering-template/.claude/settings.json:2`, `context-engineering-template/CLAUDE.md:107` | High |
| 22 | Tool failure/retry/idempotency | retries, fallback, idempotent behavior | PARTIAL | Fallback and retries are documented; idempotency contracts for side-effecting actions are not formalized. | `context-engineering-template/CLAUDE.md:137`, `context-engineering-template/.claude/skills/spec-protocol.md:55`, `context-engineering-template/.claude/skills/spec-protocol.md:643`, `context-engineering-template/.claude/skills/spec-protocol.md:1013` | High |
| 23 | Rollback and compensation for agent actions | rollback, compensating actions, side-effect control | PARTIAL | Code rollback via git checkpoints is present; compensation strategy for external side effects is absent. | `context-engineering-template/.claude/skills/git-workflow.md:34`, `context-engineering-template/.claude/skills/git-workflow.md:41`, `context-engineering-template/CLAUDE.md:128` | High |
| 24 | Version and evolve tools without breaking agents | compatibility strategy, deprecation, migration | PARTIAL | Tool declarations are explicit, but there is no formal tool API versioning/deprecation lifecycle. | `context-engineering-template/.claude/agents/_agent-template.md:4`, `context-engineering-template/.claude/agents/CLAUDE.md:16` | Medium |
| 25 | Memory types | working, episodic, semantic memory | PARTIAL | Working/state and semantic memory are explicit; episodic memory is lightweight and procedural memory is skill-based. | `context-engineering-template/CLAUDE.md:89`, `context-engineering-template/planning-artifacts/CLAUDE.md:12`, `context-engineering-template/planning-artifacts/knowledge-base/README.md:5` | Medium |
| 26 | Long-term memory hygiene | quality control, stale data, pollution prevention | PARTIAL | Freshness checks and KB hygiene rules exist; no automated memory pruning/scoring pipeline. | `context-engineering-template/.claude/agents/researcher.md:26`, `context-engineering-template/.claude/agents/researcher.md:77`, `context-engineering-template/planning-artifacts/knowledge-base/README.md:28` | Medium |
| 27 | Retrieve vs ignore memory | relevance gating, freshness, prioritization | YES | Retrieval order and freshness thresholds are explicitly defined and prioritized local-first. | `context-engineering-template/.claude/agents/researcher.md:21`, `context-engineering-template/.claude/agents/researcher.md:42`, `context-engineering-template/planning-artifacts/knowledge-base/rag-sources.md:5` | Low |
| 28 | Embeddings usage/failure | semantic retrieval limits, failure awareness | NO | Retrieval stack avoids embeddings; no embedding index or failure controls are implemented. | `context-engineering-template/.claude/agents/researcher.md:21`, `context-engineering-template/planning-artifacts/knowledge-base/rag-sources.md:17`, `context-engineering-template/planning-artifacts/knowledge-base/rag-sources.md:33` | Medium |
| 29 | Structure memory for reflection and self-improvement | retrospection loop, learning from failures | PARTIAL | Reflection structures are specified (constitution/failure patterns), but closed-loop automated behavior updates are not operationalized. | `context-engineering-template/.claude/skills/spec-protocol.md:1141`, `context-engineering-template/.claude/skills/spec-protocol.md:1227`, `context-engineering-template/.claude/skills/spec-protocol.md:1269` | Medium |
| 30 | Multi-agent vs single-agent choice | when decomposition is worth it | YES | The architecture is intentionally role-specialized and supports worker-reviewer and fan-out collaboration modes. | `context-engineering-template/README.md:9`, `context-engineering-template/README.md:108`, `context-engineering-template/CLAUDE.md:57`, `context-engineering-template/CLAUDE.md:69` | Low |
| 31 | Coordination without conflicts | locks/ownership/partitioning/conflict handling | YES | Parallel write conflicts are constrained by no-overlap rule, planner constraints, and spec file_scope checks. | `context-engineering-template/CLAUDE.md:73`, `context-engineering-template/.claude/agents/planner.md:118`, `context-engineering-template/.claude/agents/reviewer.md:65` | Medium |
| 32 | Emergent behavior handling | detect positive/negative emergence | NO | No explicit monitoring/audit framework for emergent multi-agent interaction behavior is defined. | `context-engineering-template/CLAUDE.md:57`, `context-engineering-template/README.md:121` | Medium |
| 33 | Debug failures across agents | cross-agent tracing, causality, replay | PARTIAL | File:line evidence and artifact trails exist, but no correlation IDs/timeline replay toolchain. | `context-engineering-template/.claude/agents/reviewer.md:29`, `context-engineering-template/.claude/skills/spec-protocol.md:666`, `context-engineering-template/planning-artifacts/CLAUDE.md:12` | High |
| 34 | Long-horizon evaluation | completion, efficiency, trajectory quality | PARTIAL | Feature tracker and optional Slice-4 metrics exist, but benchmarking/A-B evaluation is not operationalized. | `context-engineering-template/.claude/skills/spec-protocol.md:734`, `context-engineering-template/.claude/skills/spec-protocol.md:845`, `context-engineering-template/.claude/skills/spec-protocol.md:1381` | Medium |
| 35 | Metrics beyond success | safety, reliability, UX, alignment metrics | PARTIAL | Rich metric definitions exist (tokens, pass rates, entropy), but no always-on dashboard process in current state. | `context-engineering-template/.claude/skills/spec-protocol.md:1385`, `context-engineering-template/.claude/skills/spec-protocol.md:1394`, `context-engineering-template/.claude/skills/spec-protocol.md:1400` | Medium |
| 36 | Goal drift/misalignment detection | divergence checks, re-grounding, behavior bounds | PARTIAL | Spec immutability, assertion checks, and NEEDS_RESPEC mechanisms constrain drift; no semantic drift detector. | `context-engineering-template/.claude/skills/spec-protocol.md:291`, `context-engineering-template/.claude/skills/spec-protocol.md:648`, `context-engineering-template/.claude/skills/spec-protocol.md:904`, `context-engineering-template/CLAUDE.md:50` | High |
| 37 | Human-in-the-loop controls | approvals, escalation, override | YES | Human escalation paths and constitutional human authority are explicitly defined. | `context-engineering-template/CLAUDE.md:67`, `context-engineering-template/.claude/skills/spec-protocol.md:644`, `context-engineering-template/.claude/skills/spec-protocol.md:1013`, `context-engineering-template/.claude/skills/spec-protocol.md:1212` | Medium |
| 38 | Dangerous failure modes | wrong actions, security, runaway cost, silent failure | PARTIAL | Secret scanning, budget constraints, and evidence checks exist; silent-failure monitoring remains limited. | `context-engineering-template/CLAUDE.md:107`, `context-engineering-template/CLAUDE.md:123`, `context-engineering-template/.claude/settings.json:2`, `context-engineering-template/.claude/skills/spec-protocol.md:709` | High |
| 39 | Scalability bottlenecks | latency/context/state/tool/coordination bottlenecks | NO | Cost control and parallelization hints exist, but no concrete scalability benchmark artifacts are present. | `context-engineering-template/CLAUDE.md:69`, `context-engineering-template/CLAUDE.md:115`, `context-engineering-template/CLAUDE.md:123`, `context-engineering-template/.claude/skills/spec-protocol.md:1381` | Medium |
| 40 | Tradeoff discipline | autonomy vs control, capability vs reliability, etc. | PARTIAL | Some structural tradeoffs are codified (small kernel, model gating), but no formal recurring tradeoff scorecard per feature. | `context-engineering-template/CLAUDE.md:123`, `context-engineering-template/CLAUDE.md:145`, `context-engineering-template/README.md:43` | Medium |

## Key Gaps To Brainstorm First (High Value)

1. Add true traceability and replay for agent runs (correlation IDs + event log + step timeline).
2. Add real sandboxing and idempotency policy for write tools (especially external side effects).
3. Add goal-drift and silent-failure detection signals (semantic divergence + outcome audits).
4. Operationalize metrics from `spec-protocol.md` into an always-on dashboard with thresholds.
5. Replace the 4 `[PLACEHOLDER]` skills with project-specific policies to close governance ambiguity.

## Notes About The Source Article

- Missing principles `10, 11, 12, 16, 17, 18, 23, 24, 29` were backfilled from: `https://atul4u.medium.com/the-complete-agentic-ai-system-design-interview-guide-2026-f95d0cfeb7cf` (retrieved on 2026-02-20).
- The realization statuses in this matrix are based on your project evidence in `C:\Users\AndreyPopov\Documents\EPAM\Project_Temp_manual\context-engineering-template`.
