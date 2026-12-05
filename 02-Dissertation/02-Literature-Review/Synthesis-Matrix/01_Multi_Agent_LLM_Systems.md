# 01: LLM-Based Multi-Agent Systems

**Relevance:** This is the overall architecture of the project. Five role-specialised agents (Campaign, Lead & Identity, Recommendation, Offer, Guardrail) pass messages and state to each other.

---

## 1. Key ideas

- **LLM agent:** an LLM that can plan, keep memory and call tools (APIs, databases, other models) in a loop.
- **ReAct pattern:** the agent interleaves *thoughts → actions (tool calls) → observations* in one loop. Most agent frameworks build on it.
- **Multi-agent system (MAS):** several agents with distinct **roles** coordinate through **communication protocols**, such as sequential pipelines, hierarchical orchestrator/worker setups, debate, or shared blackboard/state.
- **Design dimensions** (from the surveys): agent *profile/role*, *memory* (short-term conversation, long-term profile), *planning*, *tool use*, *communication topology*, *coordination mechanism*.
- **Why multi-agent instead of one big prompt:** separation of concerns, independent testability (each agent can be evaluated with its own metric), deterministic components such as the bandit and guardrails can sit beside LLM components, and failures are easier to locate.

## 2. Core sources

### Surveys
| Source | Notes | Status |
|---|---|---|
| Tran, K.-T. et al. (2025) *Multi-Agent Collaboration Mechanisms: A Survey of LLMs*. arXiv:2501.06322. https://arxiv.org/abs/2501.06322 | Framework for collaboration: actors, types (cooperation/competition), structures, strategies, coordination protocols. **Best general starting point.** | ✅ |
| Yan, B. et al. (2025) *Beyond Self-Talk: A Communication-Centric Survey of LLM-Based Multi-Agent Systems*. arXiv:2502.14321. https://arxiv.org/abs/2502.14321 | Organises the field around communication between agents. Useful for justifying the message/state design between agents. | ✅ |
| Aratchige, R.M. & Ilmini, W.M.K.S. (2025) *LLMs Working in Harmony: A Survey on the Technological Aspects of Building Effective LLM-Based Multi Agent Systems*. arXiv:2504.01963. https://arxiv.org/abs/2504.01963 | Engineering view: Architecture, Memory, Planning, Frameworks. The authors appear to be Sri Lankan, which is a useful local citation. | ✅ |
| Chen, S. et al. (2024) *A Survey on LLM-based Multi-Agent System: Recent Advances and New Frontiers in Application*. arXiv:2412.17481. https://arxiv.org/abs/2412.17481 | Application-oriented: task solving, simulation, evaluation of generative agents. | ✅ |

### Foundational agent papers
| Source | Notes | Status |
|---|---|---|
| Yao, S. et al. (2023) *ReAct: Synergizing Reasoning and Acting in Language Models*. ICLR 2023. arXiv:2210.03629 | Reason + act loop, the basis for tool-using agents. | ✅ |
| Park, J.S. et al. (2023) *Generative Agents: Interactive Simulacra of Human Behavior*. UIST 2023. arXiv:2304.03442 | Memory stream, reflection, planning. Relevant to agent memory and to LLM-simulated customers (file 07). | ✅ |
| Wu, Q. et al. (2023) *AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation*. arXiv:2308.08155 | Conversation-based multi-agent framework (Microsoft). | ⚠️ verify ID |
| Hong, S. et al. (2023) *MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework*. ICLR 2024. arXiv:2308.00352 | Role-based agents following SOPs. Close analogue to "each agent has a business role". | ⚠️ verify ID |

### Frameworks (implementation choice)
| Framework | Paradigm | Strength for this project |
|---|---|---|
| **LangGraph** (LangChain) | Explicit **graph / state machine**; nodes = agents, edges = conditional routing; checkpointing | Deterministic control flow (Guardrail must run before sending), loops (guardrail → rewrite), human-in-the-loop, persistent state per customer. **Recommended (already in the plan).** |
| **AutoGen** (Microsoft) | Agents converse with each other | Good for open-ended collaboration. Harder to guarantee ordering. |
| **CrewAI** | Role/task lists ("crew") | Fast prototyping. Less fine control. |

Comparisons: DataCamp, *CrewAI vs LangGraph vs AutoGen*. https://www.datacamp.com/tutorial/crewai-vs-langgraph-vs-autogen ; JetBrains, *Agent framework comparison*. https://www.jetbrains.com/pages/ai-agents/building/agent-framework-comparison/ (developer blogs, so cite only as practitioner opinion).

### Multi-agent systems in e-commerce / marketing (closest prior work)
| Source | Notes | Status |
|---|---|---|
| Quan, Y., Li, X. & Chen, Y. (2025) *CRMAgent: A Multi-Agent LLM System for E-Commerce CRM Message Template Generation*. arXiv:2507.08325 (GenAI for E-commerce workshop / NeurIPS 2025 listing) | Four agents (Content, Retrieval, Template, Evaluate) rewrite CRM marketing messages. **Directly related to Agent 1**, but message generation only, with no identity, bandit or guardrails. | ✅ |
| Flores et al. (2025) *Towards Reliable Multi-Agent Systems for Marketing Applications via Reflection, Memory, and Planning* (RAMP, Adobe). arXiv:2508.11120 | Multi-agent audience curation. Planning + memory gave a +28-point accuracy gain. Supports the argument for memory and reflection. | ✅ |
| Vichare et al. (2026) *Pixie: A Context-Aware Multi-Agent Multi-Modal LLM Architecture for Digital Marketing*. arXiv:2611.10016 | Orchestrator + specialised agents for marketing. Evaluation is mostly human assessment. | ✅ (snippet only) |
| *The Future is Agentic: Definitions, Perspectives, and Open Challenges of Multi-Agent Recommender Systems* (2025). arXiv:2507.02097 | Multi-agent recommender systems. Defines user-simulator action spaces {Click, Pass, Purchase}. | ✅ |

## 3. How it applies to this project

- Model the pipeline as a **LangGraph state graph**: `Campaign → Lead/Identity → Recommendation → Offer → Guardrail → (send | rewrite loop)`, with the **customer profile as shared state**.
- Mix **LLM agents** (Campaign, the reply-writing part of Offer, and the intent part of Lead) with **non-LLM tools** (record linkage, pgvector search, the bandit, rule checks). This is a *hybrid neuro-symbolic agent* design, and you can argue it is safer than an all-LLM design.
- Use the survey taxonomy (role, memory, planning, communication) to describe your architecture formally in the methodology chapter.

## 4. Gaps / notes for the literature review

- Most MAS papers evaluate on coding, QA or games. Very few evaluate on **business KPIs (conversion, margin)**.
- E-commerce MAS work (CRMAgent, RAMP, Pixie) covers **one stage** of the funnel. None covers campaign → identity → recommendation → offer → guardrail end to end. **This is your gap (see file 10).**
