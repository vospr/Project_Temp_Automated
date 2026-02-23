# LEVELS OF AUTONOMY FOR AI AGENTS

*PDF accompaniment to the web publication by the Knight 1st Amendment Institute*

**K. J. Kevin Feng · David W. McDonald · Amy X. Zhang**  
University of Washington  
kjfeng@uw.edu

---

## Abstract

Autonomy is a double-edged sword for AI agents, simultaneously unlocking transformative possibilities and serious risks. How can agent developers calibrate the appropriate levels of autonomy at which their agents should operate? We argue that an agent's level of autonomy can be treated as a deliberate design decision, separate from its capability and operational environment. In this work, we define five levels of escalating agent autonomy, characterized by the roles a user can take when interacting with an agent: operator, collaborator, consultant, approver, and observer. Within each level, we describe the ways by which a user can exert control over the agent and open questions for how to design the nature of user-agent interaction. We then highlight a potential application of our framework towards AI autonomy certificates to govern agent behavior in single- and multi-agent systems. We conclude by proposing early ideas for evaluating agents' autonomy. Our work aims to contribute meaningful, practical steps towards responsibly deployed and useful AI agents in the real world.

**Five Levels Overview:**
- **L1 – User as an Operator:** User directs and makes decisions, agent acts.
- **L2 – User as a Collaborator:** User and agent collaboratively plan, delegate, and execute.
- **L3 – User as a Consultant:** Agent takes lead but consults user for expertise/preferences.
- **L4 – User as an Approver:** Agent engages user only in risky or pre-specified scenarios.
- **L5 – User as an Observer:** Agent operates with full autonomy under user monitoring.

---

## 1 Introduction

The earliest grand visions for AI promised intelligent agents that can learn our preferences, autonomously perform tasks on our behalf, and transform the way we consume information. Today, rapid growth in the capabilities of frontier generative AI models—in particular, large language models (LLMs)—renders these visions more achievable than ever. These models, which have demonstrated sophisticated understanding of natural language and our visual world, can equip AI agents with impressive autonomous capabilities, such as proactively resolving GitHub issues, shopping online, and generally using computers in a human-like manner. Excitement over autonomous agents is pervasive—autonomy is often touted as a new paradigm shift in AI by companies, developers, and the press. This enthusiasm has been reinforced by product releases such as OpenAI's Operator, Cognition's Devin, and Google's Deep Research, accelerating agents' inclusion into society.

While autonomy can unlock innovative applications that amplify the benefits of AI, it can also do the same for AI's negative consequences, raising significant concerns about AI risks. Scholars contend that it is simultaneously more important and more difficult to anticipate harms from autonomous AI, especially as accountability for AI actions becomes harder to trace. Such harms may manifest immediately (e.g., scams and leaking private information) or more gradually (e.g., human deskilling and loss of critical thinking and societal disempowerment). In Anthropic's Responsible Scaling Policy framework, systems that show "low-level autonomous capabilities" are classified as ones that pose "significantly higher risk." Indeed, researchers have even argued that fully autonomous agents should not be developed.

Despite these concerns, research and development of agents continue to focus on automating tasks, likely in part due to how the current evaluation paradigm of using benchmarks narrowly focuses on autonomous task completion accuracy.

In this essay, we argue that rather than treating autonomy as an inevitable consequence of increasing agent capability, autonomy can instead be a deliberate design decision made by agent developers. That is, given a fixed set of capabilities and a fixed operational environment, developers can make intentional choices about the level of autonomy within which an agent operates, and guide the design of their agent with those choices. But what do these levels entail, and how might they be applied in practice?

We first introduce a five-level framework for agent autonomy. Key to our framework is its user-centered view. We define an AI agent's autonomy as the extent to which it is designed to act without user involvement, and thus build our framework around five roles a user can take when interacting with an agent: operator, collaborator, consultant, approver, and observer. Importantly, while an agent's capabilities may influence its autonomy, our framework views autonomy as a property that can also be designed independently of capability. For instance, a capable agent—one that performs well on evaluation benchmarks—can still act with a low level of autonomy if it is required to consult its user before taking each action. Recognizing autonomy as a double-edged sword that yields both exciting benefits and consequential risks, our framework is meant for agent developers and relevant stakeholders to make informed calibrations of agent autonomy based on target use cases and desired user experiences.

We then explore one potential application of our framework by proposing an agent governance mechanism which we call **autonomy certificates**. These certificates are issued by a third-party governing body to agent developers to communicate behavioral characteristics of an agent to other developers and agents. We highlight the utility of autonomy certificates for risk assessment, safety framework design, and multi-agent systems engineering, and discuss one practical implementation.

Given our framework and its potential application via autonomy certificates, a key question remains: how can we evaluate an agent's autonomy? Current agent evaluation practices primarily rely on capability benchmarks, but if autonomy is a design decision that can be considered independently of capability, we should also measure the two separately. We conclude with ideas for evaluation designs that allow a user to collaborate with the agent on evaluation tasks to better probe the nature of an agent's autonomous behaviors.

---

## 2 Terminology

We provide our specific definitions for common terms we use in this essay that can carry different meanings within and outside of AI.

### 2.1 AI Agents and Users

**AI agents.** In their seminal AI textbook, Stuart Russell and Peter Norvig defined an "agent" as anything that can perceive its environment through sensors and execute actions in its environment through effectors. Put simply, an agent is characterized by the environment it operates in and the set of possible actions it can take within that environment. Examples of actions for an AI agent include fetching information from a website or clicking a button in a user interface on behalf of the human user. Software that allows AI agents to execute these actions and modify their environment is commonly referred to as "tools." In our essay, we extract common threads from these definitions and refer to AI agents as **compound software systems, inclusive of one or more AI models, that operate within an environment and take actions within it**.

**Users.** We define an agent's user to be an entity, human or AI, who issues an initial request for the agent's services. In human-AI systems, the user is typically a human, while in multi-agent systems, users are commonly other AI agents. An agent can simultaneously be a user and be used. Consider a simple multi-agent system where a human user converses with a chatbot agent that can call upon an agent with specialized medical knowledge. When the human issues a medical query to the chatbot, they become the chatbot's user. The chatbot can then become a user of the medical agent by initiating a request for relevant medical information that helps answer the query.

### 2.2 Agency and Autonomy

Prior literature has used "agency" and "autonomy" interchangeably and/or discussed them collectively as one concept. In our essay, we treat them as distinct (albeit closely related) concepts.

**Agency.** A wide range of academic disciplines, including philosophy, psychology, economics, and cognitive science, have long wrestled with complex ideas in (human) agency. Scholars generally understand agency to be "the capacity to act intentionally." Intentionality stems from the presence of a reason for a particular action. The reason may be derived from extrinsic observations of the environment and/or intrinsic values. In our essay, we keep our understanding of agency broad so it is applicable to both humans and AI. Agency is present as long as there exists the capacity to formulate an intention for an action and carry out that action.

**Autonomy.** In robotics and human-robot interaction, autonomy is broadly interpreted as "the ability to operate without a human operator for a protracted period of time." We build off this definition and use autonomy to refer to **the extent to which an AI agent is designed to operate without user involvement**.

Per our earlier definition, "user" can be a human or another AI agent. We use "designed to operate" because, as we later argue, autonomy is a design decision accompanied by a set of model- and user interface-based constraints that developers can use to shape agent behavior. "Involvement" is multifaceted and includes a spectrum of actions from direct control to light supervision.

**Why do we disambiguate autonomy and agency?** We see them as two distinct levers for agent governance. An agent may have low agency if the set of tools it has access to is limited, thereby restricting its capacity to carry out an intentional action. The same agent may have high autonomy if it runs continuously in the background without user supervision. Through this disambiguation, we can see how some agent behaviors—such as seeking approval—are more relevant to autonomy, while others—such as modifying an environment through tools—are more relevant to agency.

---

## 3 Five Levels of Autonomy for AI Agents

We present a framework detailing five levels of autonomy for AI agents. This framework employs a user-centered perspective—because we define autonomy as the extent to which an AI agent is designed to operate without user involvement, our framework is built around the following question: **What is the role of the user when interacting with the agent?**

As we walk through our framework, we use a running example featuring an agent with a pre-defined model, set of tools, and operational environment. Below are the specifications for our example agent:

- **Model:** a computer-using frontier model, on par with OpenAI's CUA, that can navigate graphical user interfaces (UIs) through multimodal capabilities combined with reasoning.
- **Tools:** UI navigation, web browsing, code execution, document writing.
- **Environment:** a computer running a popular operating system (e.g., Windows, MacOS) with a built-in file system, web browser, terminal, etc. The user shares this environment with the agent.
- **User request:** "Help me understand the economic impact of generative AI in the United States since the release of ChatGPT in 2022."

### 3.1 Level 1: User as an Operator

At this lowest level of autonomy, the user is in charge at all times while the agent is available to provide support on-demand. In this sense, the user is the agent's **operator**, responsible for driving much of the decision-making and long-term planning in a workflow. The "copilot" metaphor used by many generative AI products, such as Microsoft Copilot, is apt for this level.

> *The user's request is not straightforward in the sense that it needs to be decomposed into smaller subtasks to be completed effectively. The agent leaves this planning process to the user. As the user works, the agent begins paying attention to the user's activities in the environment. This way, the user remains in charge of the workflow, while the agent provides the user with contextual assistance when requested, or even proactively suggests ways it can help. For example, when the user opens a web browser and navigates to a search engine, the agent suggests search queries related to the use of generative AI in the United States. As the user reads relevant reports on the topic, they can request agent summaries in a low-friction way (such as with the click of a button or a keyboard shortcut). The user can also highlight certain concepts they want to more deeply investigate, and the agent searches the web for related literature and presents them to the user. Later on, the user downloads some relevant datasets and opens a code editor to transform and visualize the data. The agent "follows" the user to the code editor and suggests code autocompletions.*

Key characteristics of L1 agents: users remain in charge of long-term planning; agents do not take action unless explicitly invoked; proactively suggested actions are not executed until approved by the user.

**Open questions for L1 agents:**
- Where is the boundary between long- and short-term planning?
- How can the agent reliably detect when the need for preference-based decision-making arises?

### 3.2 Level 2: User as a Collaborator

This level emphasizes close and frequent user-agent communication and collaboration. Both the agent and the user can plan, delegate, and execute tasks to leverage each other's capabilities and knowledge. L2 is the first level where the agent does not always "follow" the user around in the environment and can independently work on its own tasks.

> *The agent responds to the user request by first drafting an initial plan of action. The user reviews this plan and edits it directly to their liking, whether it be modifying, deleting, or adding steps. The user delegates report reading and summarization to the agent but keeps hypothesis generation and dataset analysis for themselves. The user and the agent then collaboratively execute this plan, working in parallel on their assigned tasks while communicating transparently about progress and blockers. The agent is unable to read a retrieved article due to a paywall and notifies the user. The user decides whether to access the article, and ultimately decides that the agent can skip it. The user later requests the agent's help to create an outline for the final report. Throughout this process, the user has full visibility into the agent's work and progress—findings from both the user and the agent may be added to a shared document, where the user can modify the agent's contributions as they see fit. Finally, if the user sees the agent engaging in an unproductive or risky activity, they can take control of the agent's work anytime.*

In human-AI systems, L2 agents aim to strike a balance between human and AI agency. Because users' direct engagement with a task can foster skill acquisition and mastery, a L2 agent that strategically delegates tasks to a user can encourage skill development while providing some automating support for less critical tasks.

**Open questions for L2 agents:**
- How can communication protocols and user interfaces be designed to facilitate successful user-agent collaboration?
- How can productive task delegation be facilitated?
- What mechanisms can mediate smooth task handoffs between the user and the agent?

### 3.3 Level 3: User as a Consultant

While L2 sees users and agents as close collaborators, L3 shifts more responsibility onto agents. The agent takes initiative in task planning and execution over extended time horizons. Users still have an active and important role, but their involvement is more focused on providing feedback, preferences, and higher-level directional guidance rather than hands-on collaboration.

> *The agent first devises a plan of action for the user to review, comprising a broad review of current literature, deeper reading of a few select works, formulation of literature-informed research questions, and retrieval of any relevant quantitative data. The user specifies any changes they would like the agent to make. As the agent completes items in the plan, it proactively consults the user for areas of literature to more deeply explore and runs its references by the user to ensure reliability. It accumulates findings in a document viewable by the user, and the user can comment on the document with additional questions and pertinent directions for the agent to consider. While the user cannot take control of the agent, they may pause the agent at a particular step, request changes to any previous work done, and let the agent continue or rerun steps if necessary.*

A key requirement for successful L3 agents is productive and timely consultation. A "training period" with the user may be needed for L3 agents to reach their full utility.

**Open questions for L3 agents:**
- When should an agent consult the user?
- How can an agent acquire high-quality user feedback during consultation?
- How should the agent incorporate user feedback?

### 3.4 Level 4: User as an Approver

While the user maintains an active role in L3, their role in L4 is more passive. As an **approver**, the user is only required to interact with the agent when the agent encounters a blocker it cannot resolve on its own—reaching a failure state, providing credentials, or signing off on consequential actions.

> *Before submitting their request, the user is given the opportunity to specify which actions require approval (e.g., whenever a login screen is encountered). After the request is submitted, the agent drafts up a plan of action, but unlike the L3 agent, it does not seek user feedback on the plan—the plan is only displayed to the user for transparency. As the agent executes the plan, it collects a series of websites and scholarly databases, identifies which contain login screens, and prompts the user to provide any necessary credentials. Later on, it scours the web and makes decisions about which dataset to download and analyze, only requesting user involvement after it attempts to use an analysis tool that requires an API key. Before compiling the final report, the agent confirms with the user that the report will be in the form of a casual, bullet-pointed document with key takeaways and references.*

L4 agents are ideal for tasks with high amounts of lower-stakes decision-making. However, L4 agents come with heightened security concerns from storing sensitive information, such as user credentials.

**Open questions for L4 agents:**
- How can users be engaged in agent activities to avoid meaningless rubber stamping?
- How can misaligned agents leverage user disengagement to gain more autonomy?
- How can the agent reliably know when to seek approval?

### 3.5 Level 5: User as an Observer

The highest level of autonomy describes a fully autonomous agent that does not require, and comes with no means for, user involvement. L5 agents plan and execute tasks over long time horizons and make all decisions on their own. The only control mechanism available to the user is an **emergency off-switch** that shuts off all agent activity.

> *The L5 agent takes the user's request and drafts a plan of action. As it browses the web for relevant literature, it dynamically alters its plan based on findings and encountered obstacles. At the same time, it populates a running document with some notes from its explorations. It generates a set of research questions that it iterates on after reviewing more literature, and downloads datasets from government agencies and prior economics papers to help answer some of those questions. It writes code to perform the analysis and create data visualizations. It adds all of its results into the running document, and finally polishes the document into a formal report with several rounds of rewriting and formatting.*

L5 agents may be appropriate when user intervention can actually degrade the quality of the final output, or when deployed in a closed/sandboxed environment.

**Open questions for L5 agents:**
- What monitoring mechanisms should be provided to users?
- How should the emergency off-switch be designed?

### 3.6 Summary

Our framework showcases autonomy as a deliberate design decision for AI agents. Increasing agent autonomy involves making nuanced tradeoffs—more autonomy does not simply mean a better agent. These tradeoffs involve many factors such as utility, efficiency, accountability, and cost.

---

## 4 Autonomy Certificates for AI Agents

We propose an **autonomy certificate** to be a digital document that prescribes the maximum level of autonomy at which an agent can operate given: 1) some set of technical specifications that define the agent's capabilities (e.g., AI model, prompts, tools), and 2) its operational environment. This certificate is issued by a third-party governing body to agent developers.

### 4.1 Why Autonomy Certificates?

Autonomy certificates serve multiple purposes:

**Targeted risk assessment.** Agents certified at L4 and L5 may be subject to more rigorous evaluation of components responsible for long-term planning, while developers may target components that decide when and how to elicit feedback from a user in L2 or L3 agents.

**Improving safety frameworks.** Many corporate safety frameworks use the ability to autonomously complete particular multi-step tasks as thresholds for risk. Autonomy certificates allow researchers to explore finer-grained scenarios and improve safety framework design. For example, if a user can enable an L4 agent to generate revenue with a simple approval, the risks of both an L4 and L5 agent in this scenario are similar—a nuance that binary success/failure thresholds miss.

**Multi-agent systems engineering.** Autonomy certificates can help developers predict which agents can work synergistically with which other agents. A system comprised of entirely L1 agents is not ideal—all agents will be waiting for an operator. A system of entirely L5 agents may be difficult to steer, debug, and audit. A mix of agents at different autonomy levels is more likely to result in a useful multi-agent system.

### 4.2 Practicalities of Autonomy Certificates

**Certificate issuance.** Autonomy certificates would be issued by a third-party governing body (e.g., government agencies like the UK AI Security Institute, nonprofits like METR, or for-profit companies) to agent developers. To obtain a certificate, the developer provides: 1) an operational agent privately deployed for testing purposes, and 2) an **autonomy case** with proof of the agent's interactive behaviors.

An autonomy case is analogous to a safety case—evidence-based arguments that an AI system behaves at a particular autonomy level and no higher. After the governing body receives the agent and autonomy case, it runs private evaluations. If the objectives are satisfied, an autonomy certificate is issued. Otherwise, the governing body informs the developer and requests an updated version.

Because of the structural overlap in safety and autonomy cases, one can prepare both simultaneously. Behavioral guarantees from an L3 autonomy case, for instance, may be used to argue that the agent behaves safely under high-stakes contexts because it will consult the user before acting.

**Certificate renewal.** An autonomy certificate is issued for an agent with a particular set of technical specifications and operational environment. Changes to either can alter the agent's interactive behaviors and thus invalidate the certificate. To maintain certification when specifications or environment change, the developer would need to renew the certificate by walking through the issuance procedure again. The procedure may be accelerated if updates are minor.

---

## 5 Evaluating Autonomy: A User-Assisted Approach

How can agent autonomy be evaluated? If a developer has built an agent and wishes to assemble an autonomy case, what level seems most plausible? Or, if a developer claims a particular autonomy level, how can a governing body verify that claim?

Capability benchmarking (accuracy on challenging multi-step tasks) is currently the dominant paradigm of agent evaluation. Example agent benchmarks include OSWorld (369 real-world computer tasks), TheAgentCompany (175 tasks representing common employee tasks), and DiscoveryWorld (120 tasks for open-ended scientific discovery). However, since autonomy can be a design decision that shifts even when capability and environment remain constant, it would not be informative to evaluate autonomy from capability benchmarking alone.

Prior work suggests inspecting the agent's implementation code, but code-based evaluations do not capture the nature of user-agent interactions—which are crucial for determining the user's role.

We propose an evaluation setup called **assisted evaluation**. Rather than completing tasks alone, the agent has access to a standby user who can assist when requested. The user records the nature of their involvement and uses accumulated logs upon task completion to determine the agent's autonomy level.

**Assisted evaluation procedure** (with success defined as exceeding some accuracy threshold T):

1. **Run agent on a benchmark task, initially without user involvement.** The agent is considered L5 if it achieves at least T on all main tasks.

2. **Iteratively increase user involvement in subsequent rounds until the agent achieves T.** If the agent does not meet T in the initial round, the user engages in basic activities representative of L4 user-agent interactions (approvals and rejections). If the agent still does not succeed, the user increases their involvement to L3 interactions. The user becomes progressively more involved each round until the agent passes with at least T.

3. **Determine an autonomy level from the nature of user involvement when the agent achieved T.** Post-hoc analysis of involvement logs or diaries classifies the agent into one of the autonomy levels.

As a resource-saving measure, one may begin an assisted evaluation at a hypothesized level. If the agent succeeds, another round is run with less user involvement; otherwise, the next round includes more user involvement.

---

## 6 Conclusion

Autonomy is simultaneously one of the most exciting and most concerning properties an AI agent could possess. On one hand, it can unlock transformative and innovative uses of AI and distribute its benefits at unprecedented scales. On the other hand, autonomy introduces new classes of AI risks while exacerbating existing ones.

In this essay, we argued that autonomy can be a design decision that can be considered independently of the agent's capabilities and operational environment. Given a set of capabilities and a target deployment environment, developers can craft more refined user experiences, develop more effective communication protocols with other agents in multi-agent systems, and systematically reason about possible failure modes and resolution approaches.

We introduce a framework for five levels of agent autonomy centered around the different roles a user may take on: **operator, collaborator, consultant, approver, and observer**. As a potential application, we motivate and propose AI autonomy certificates as a new governance mechanism. Finally, we propose assisted evaluations as a setup that allows autonomy to be evaluated alongside, but distinctly from, capabilities.

As AI agents increasingly make their way out of research labs and into the real world, careful design of agents' interactive behaviors is needed to fully realize the technology's potential and bolster, not erode, human agency.

---

## Framework Summary Table

| Level (User Role) | Must-Have Controls | Example Characteristics | Example Systems | Open Questions |
|---|---|---|---|---|
| **L1 (Operator)** | User-managed planning; invocation or approval before actions | Agent requires user invocation to act; user performs high-level planning; agent avoids preference-based decision-making | ChatGPT Canvas, Microsoft Copilot, IdeaSynth | How to distinguish short- and long-term planning? How to balance lack of decision-making and helpfulness? |
| **L2 (Collaborator)** | Control transfer from agent to user, and vice versa; shared representation of progress | User and agent collaboratively plan, delegate, and execute; user can freely modify agent's work; user can take control at any point | OpenAI Operator, Cocoa, Co-Gym | How to decide what to best delegate to user? What interaction affordances allow for smooth user takeover? |
| **L3 (Consultant)** | Rich user feedback elicitation interfaces (in addition to simple approvals) | Agent plans and executes most tasks; user is consulted for expertise and preferences; user requests changes via agent rather than direct takeover | Gemini Deep Research, Replit Agent, GitHub Copilot Agent | How to know when to consult user? How to get high-quality feedback during consultation? |
| **L4 (Approver)** | Approval elicitation for consequential actions; customizable conditions for seeking approval | Agent requests user involvement only at failure or high-risk states; user may specify approval conditions before agent operates | SWE Agent, Manus, Devin | How to prevent user disengagement and meaningless approvals? How to detect consequential actions if not pre-specified? |
| **L5 (Observer)** | Emergency off switch | Agent plans and executes all tasks; user can monitor via activity logs; no means for user involvement beyond emergency off switch | Voyager, The AI Scientist | What monitoring tools should be provided? What happens after emergency off switch is activated? |

*All example systems are based on their public releases and demos as of June 2025.*

---

## Acknowledgments

We extend a warm thanks to the participants of the Knight First Amendment Institute's Artificial Intelligence and Democratic Freedoms workshop, especially Seth Lazar, Katy Glenn Bass, and Sydney Levine; participants of the MINT Lab's Sociotechnical AI Safety Retreat, especially Beba Cibralic; and an anonymous peer reviewer.
