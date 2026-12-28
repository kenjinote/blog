---
title: "The 'Human-Specific Engineering Skills' Required in the Era of AI Writing Code"
slug: "human-engineer-skills-ai-era"
date: "2026-09-12T12:00:00+09:00"
image: "img/eyecatch.jpg"
math: true
mermaid: true
categories: ["career", "ai", "software-engineering"]
tags: ["Generative AI", "DDD", "Architecture", "Future of Work"]
---

# [The 'Human-Specific Engineering Skills' Required in the Era of AI Writing Code](https://kenji.blog/en/p/human_engineer_skills/)

In recent years, the landscape of software engineering has changed dramatically with the rapid evolution of Generative AI and [Large Language Models](https://kenji.blog/en/p/large-language-models-llm-transformer-prompt-engineering/) (LLMs). GitHub Copilot and various AI coding assistants are now used on a daily basis, and the phenomenon where "AI instantly generates code if you give instructions in natural language" is no longer science fiction from the future, but today's reality.

In such an era, it is natural for many engineers to harbor anxiety that "my job might be taken away by AI." Indeed, "mere coding work (Typing Code)" such as creating boilerplate for routine CRUD applications, implementing simple algorithms, or calling APIs of well-known libraries is rapidly becoming commoditized.

However, the essence of software engineering is not about "typing code." It is about solving business challenges through technology and building scalable, maintainable systems. In this article, we will explore in profound and technical depth the "human-specific engineering skills" that become even more valuable in the era of AI writing code, looking at it from perspectives such as the technical limitations of LLMs, Domain-Driven Design (DDD), system architecture, and debugging [distributed systems](/en/p/cap-theorem-distributed-systems-tradeoff/).

---

## 1. Understanding the Structural Limitations of Large Language Models (LLMs)

To properly evaluate AI's capabilities and discern the areas where humans should demonstrate value, we must first understand the structural limitations of AI (especially LLMs) from mathematical and architectural standpoints.

### 1.1 Limits of Computational Complexity and Context in the [Transformer](https://kenji.blog/en/p/large-language-models-llm-transformer-prompt-engineering/) Architecture

The majority of current LLMs are based on the "Transformer" architecture introduced by Google in 2017. The core of the Transformer lies in its "Self-Attention Mechanism." The self-attention mechanism computes how closely each token in an input sequence is related to all other tokens.

This attention calculation formula is expressed as follows:

$$ \text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V $$

Here, $Q$ (Query), $K$ (Key), and $V$ (Value) are linear transformations of the input sequence, and $d_k$ is the dimensionality of the keys.
For standard dense self-attention, the $QK^T$ multiplication takes $O(N^2 \cdot d)$ arithmetic work. Materializing the full $N \times N$ attention-score matrix can require $O(N^2)$ memory. Memory use depends on the implementation; some algorithms avoid storing that full matrix.

$$ \text{Complexity} = O(N^2 \cdot d) $$

[FlashAttention](https://arxiv.org/abs/2205.14135) uses tiling to reduce data movement between GPU memory levels, while dense attention arithmetic remains quadratic in sequence length. Sparse attention can reduce work by restricting interactions. [Mamba](https://arxiv.org/abs/2312.00752) is a separate selective state-space architecture with linear scaling in sequence length in the implementation studied in its paper; comparisons depend on the task and resources.

Some long-context retrieval and question-answering tests find position-sensitive performance in some models: performance can be higher when relevant information is near the beginning or end and lower when it is in the middle ([Lost in the Middle study](https://aclanthology.org/2024.tacl-1.9/)). This does not mean that every model ignores middle content in every task.

### 1.2 Characteristics of Probabilistic Generative Models and "Hallucinations"

Autoregressive large language models estimate a probability distribution over the next token given the preceding context. The decoding method determines whether the highest-probability token is chosen or a token is sampled, so the most probable token is not always the output.

$$ P(w_t | w_{1:t-1}) = \text{softmax}(W \cdot h_t) $$

Models learn patterns and representations from training data, but this does not guarantee that every answer is true or grounded in reliable, current information. They can generate plausible-looking but false text or code, commonly called hallucination. Causes are not limited to word co-occurrence; data, context, decoding, and evaluation can also matter.
Examples include calling a nonexistent library function or passing incompatible types. Such output should be checked against documentation and tests; it is not an inevitable result of one single generation mechanism.

### 1.3 Lack of Real-World Grounding

AI does not automatically have access to physical constraints or business- and environment-specific facts. For example, the effect of payment latency on conversions or of a legacy database’s nightly batch job on transactions cannot be assessed reliably without trustworthy measurements and operational context.

Given these technical and structural limitations, we can see that while AI is an extremely excellent tool for "rapidly generating code within a clearly defined, narrow scope (functions, classes, modules)", the act of "designing a whole system from ambiguous requirements and aligning it with real-world constraints" remains a uniquely human domain.

---

## 2. Human-Specific Skill 1: Extracting "True Challenges" from Ambiguous Requirements

The greatest hurdle in software development is not writing the code itself.
Frederick Brooks, author of the software engineering classic "The Mythical Man-Month", stated:

> "The hardest single part of building a software system is deciding precisely what to build."

Non-technical stakeholders (management, sales departments, customers) are mostly unable to verbalize what they truly want. Every day, engineers receive extremely ambiguous and contradictory requests such as "I want you to make a system that increases sales using AI" or "I want a screen where everything is automated with just the push of a single button."

Even if you feed a prompt into an AI saying, "Write code for a system that increases sales", no usable system will come out. What is required of engineers is the following process:

1. **Deep diving into the domain**: Drawing out the "real business challenges" hidden behind the stakeholders' words through dialogue.
2. **Scoping requirements**: Weighing technical feasibility against cost (ROI) and deciding "what not to do."
3. **Formalizing specifications**: Translating ambiguous requirements into clear logical constraints (prompts or architecture blueprints) that AI can understand.

Communication with stakeholders and understanding their context remain important. AI tools can help summarize information and draft questions, but requirements still need to be validated and decisions made with accountable stakeholders.

## 3. Human-Specific Skill 2: Domain-Driven Design (DDD) and Modeling

Domain-Driven Design (DDD) is an approach to software modeling that can help when domain rules or team boundaries are complex. Clear boundaries can organize requirements for AI tools to implement, but they do not guarantee correct code.

### 3.1 Establishing a Ubiquitous Language

Different meanings of a term among stakeholders can lead to conflicting requirements, whether a person or an AI tool acts on them. For example, “user” might mean a prospect to marketing and a contracted account to customer support.

In DDD, a ubiquitous language is developed collaboratively within each bounded context. A single vocabulary across the entire system is not always appropriate when domain terms differ by context. Terms should be documented and used consistently in models, code, and instructions given to AI tools.

### 3.2 Designing Bounded Contexts

Representing a large system with one model can become difficult when domain rules differ. DDD separates models into bounded contexts with explicit boundaries. For example, “Product” may have different attributes and behavior in a catalog context than in an inventory-management context.

Clear boundaries and requirements can give an AI tool narrower, more relevant context, but they do not make generated code correct by themselves. Tests, design review, and validation against business requirements remain necessary.

```mermaid
flowchart TD
    A["Business Requirements / Stakeholder Requests"] --> B["Domain-Driven Design (Human's Role)"]
    B --> C["Defining Bounded Contexts"]
    B --> D["Establishing Ubiquitous Language"]
    C --> E["Prompting AI / Code Generation"]
    D --> E
    E --> F["Code Review / Validating Architecture"]
    F --> G["System Deployment and Monitoring"]
    
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#f9f,stroke:#333,stroke-width:2px
```

Limiting an AI task to a bounded context with clear requirements can be useful for some work. The approach should fit the system and team, and results still need review; it is not a universal rule for all software development.

---

Distributed-system design requires reasoning about interactions among partial failures, partitions, retries, and data consistency. AI tools can assist with analysis and implementation, but their results still need to be checked against system requirements.

### 4.1 The [CAP Theorem](https://kenji.blog/en/p/cap-theorem-distributed-systems/) and Judging Trade-offs

The CAP theorem does not mean that a system can always choose any two of three properties. In the Gilbert–Lynch formalization, during a network partition a service cannot guarantee both linearizable consistency and availability. Here, availability means that every request to a non-failing node receives a response. Partition tolerance describes operation when communication between node groups is delayed or lost.

- **Consistency**: read and write results are equivalent to one valid sequential execution (linearizability)
- **Availability**: requests to non-failing nodes receive responses during a partition
- **Partition tolerance**: the system has defined behavior despite partitioned, delayed, or lost communication between nodes

AI can help compare options and surface risks, but choosing acceptable risks requires explicit business criteria and an accountable owner. Tools should support that decision rather than replace review and accountability.

### 4.2 [Asynchronous](https://kenji.blog/en/p/event-driven-architecture-async/) Communication and Eventual [Consistency](https://kenji.blog/en/p/cap-theorem-distributed-systems-tradeoff/)

Distributed systems can use synchronous request-response communication such as REST or asynchronous events through message queues. A system does not have to switch to asynchronous communication just because it grows; the choice depends on latency, failure behavior, retries, ordering, and operational cost.
Asynchronous systems may need to handle eventual consistency across services. Patterns such as Saga and CQRS can help with particular problems, but add complexity and should be introduced when there is a clear need.

```mermaid
flowchart LR
    Client["Client"] --> API["API Gateway"]
    API --> Order["Order Service (Context)"]
    Order -. Asynchronous Event (Kafka) .-> Inventory["Inventory Service"]
    Order -. Asynchronous Event (Kafka) .-> Payment["Payment Service"]
    
    Inventory --> DB1["Inventory DB"]
    Payment --> DB2["Payment DB"]
    Order --> DB3["Order DB"]
```

This is a simplified example of event-driven decomposition. Delivery guarantees, duplicate handling, ordering, consistency between database writes and event publication, and compensating actions require separate design.

---

## 5. Human-Specific Skill 4: Debugging and Troubleshooting Complex Systems

As the volume of AI-generated code grows, teams may find it harder to understand and review every change, depending on their processes and system complexity. Incident investigation and recovery are part of engineering work: engineers help narrow down causes, assess impact, and choose a response.

### 5.1 Designing Observability

A request may cross multiple services in a microservices environment, so isolated logs may not be enough to explain delays or failures. Correlation identifiers and distributed traces help connect events across services.
Logs, metrics, and traces are often described as three common observability signals, not an exhaustive list. OpenTelemetry helps generate, collect, and export telemetry; other tools provide storage and visualization. Instrumentation should fit operational questions, privacy needs, and cost constraints.

### 5.2 Environment-Dependent Bugs and Chaos Engineering

Static analysis alone may not reveal these runtime problems; operational telemetry and reproducible or load tests are also important.

Chaos engineering defines measurable indicators of normal behavior, introduces controlled disruptions such as failures or latency, and compares observed behavior with a hypothesis to uncover weaknesses. Experiments should have monitoring and a contained blast radius ([principles](https://principlesofchaos.org/)).

With suitable tools and narrowly scoped permissions, an AI agent may help analyze telemetry or run constrained diagnostics. Production access should follow least privilege and require human approval and auditability.
Low-level knowledge and hypothesis-driven investigation can help in some incidents, but the expertise needed depends on the system and the type of failure.

---

## 6. The Value Function and Time Allocation of Engineers in the AI Era

An engineer’s value and time allocation in the AI era cannot be represented by one universal formula or fixed percentages. They vary with the role, work, tools, and organizational practices. What matters is combining domain knowledge, requirements work, design, implementation, and verification while remaining accountable for outcomes that AI tools help produce.

If routine coding takes less time, more time may become available for requirements, design, code review, security checks, and operations. There are no standard percentages for this shift; each organization and project needs to measure its own work.

## 7. Conclusion: Don't Resist Evolution, Ride the Wave

The effects of AI-generated code vary with the role, tools, and working practices. These tools may speed up some implementation tasks, but they do not remove the need to understand problems, clarify requirements, design systems, verify code, and operate systems safely. Use AI as an aid and measure its impact in each team and project instead of assuming a fixed productivity gain.

Domain knowledge, design, testing, review, and operations remain practical skills. Professional growth means combining them with new tools, checking the tools’ outputs, and taking responsibility for the results.

