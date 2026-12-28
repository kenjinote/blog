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

The true nature of an LLM is a "probabilistic generative model" that predicts the token with the highest probability of appearing next, based on the input context (prompt) and the generation results so far.

$$ P(w_t | w_{1:t-1}) = \text{softmax}(W \cdot h_t) $$

The model merely learns "statistical co-occurrence relationships of words" from vast amounts of training data, and does not understand the "Semantics" of the generated code or the "real-world implications of the execution results." This is what causes "hallucinations."
Bugs such as calling imaginary library functions that do not exist, or passing variables with subtly mismatched types, are simply the result of the LLM generating a "grammatically plausible (high probability) sequence of tokens."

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

This "high-level human-to-human communication and negotiation" is a highly personalized and valuable skill that AI can never replace.

---

## 3. Human-Specific Skill 2: Domain-Driven Design (DDD) and Modeling

After eliciting requirements, the most powerful weapon for translating them into software structure is "Domain-Driven Design" (DDD). As AI increasingly generates local code automatically, the DDD concept of where to draw the "boundaries" of the overall system becomes vitally important.

### 3.1 Establishing a Ubiquitous Language

In system development, if the "meaning of words" differs between the business side and the development side, AI will generate code in the wrong context. For example, the word "user" might refer to a "lead (prospective customer)" for the marketing department, but to an "already-contracted account" for customer support.
Human engineers must establish a unified "Ubiquitous Language" across the entire project, and enforce this language all the way down to class names, method names in code, and prompts to the AI.

### 3.2 Designing Bounded Contexts

Attempting to represent a massive system with a single model will invariably fail. In DDD, a system is divided into meaningful boundaries (Bounded Contexts).
For example, in an e-commerce site, the concept of a "Product" has completely different attributes and behaviors it should possess in the catalog (display) context versus the inventory (management) context.

Only when a human architect draws the correct context boundaries and assigns implementations to AI with independent prompts and specifications for each context, can the AI generate "code based on correct domain knowledge."

The following diagram illustrates the DDD approach and the division of roles in the AI era.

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

Rather than instructing AI to "build the entire system", humans will delegate implementation to AI strictly within the "context boundaries" they have defined. This will become the fundamental paradigm of software development going forward.

---

## 4. Human-Specific Skill 3: [Distributed System](https://kenji.blog/en/p/cap-theorem-distributed-systems/) Architecture Design and Scaling

Distributed-system design requires reasoning about interactions among partial failures, partitions, retries, and data consistency. AI tools can assist with analysis and implementation, but their results still need to be checked against system requirements.

### 4.1 The [CAP Theorem](https://kenji.blog/en/p/cap-theorem-distributed-systems/) and Judging Trade-offs

The CAP theorem does not mean that a system can always choose any two of three properties. In the Gilbert–Lynch formalization, during a network partition a service cannot guarantee both linearizable consistency and availability. Here, availability means that every request to a non-failing node receives a response. Partition tolerance describes operation when communication between node groups is delayed or lost.

- **Consistency**: read and write results are equivalent to one valid sequential execution (linearizability)
- **Availability**: requests to non-failing nodes receive responses during a partition
- **Partition tolerance**: the system has defined behavior despite partitioned, delayed, or lost communication between nodes

AI can help compare options and surface risks, but choosing acceptable risks requires explicit business criteria and an accountable owner. Tools should support that decision rather than replace review and accountability.

### 4.2 [Asynchronous](https://kenji.blog/en/p/event-driven-architecture-async/) Communication and Eventual [Consistency](https://kenji.blog/en/p/cap-theorem-distributed-systems-tradeoff/)

As systems scale up, inter-service coordination transitions from synchronous communication via [REST API](https://kenji.blog/en/p/graphql-vs-rest-api-overfetching-type-safety/)s to asynchronous communication using message queues (such as Kafka or RabbitMQ). Here, data consistency shifts from immediate consistency to "Eventual [Consistency](https://kenji.blog/en/p/cap-theorem-distributed-systems-tradeoff/)."
At what point should advanced architectural patterns like the Saga pattern or [CQRS](https://kenji.blog/en/p/event-driven-architecture-async/) (Command Query Responsibility Segregation) be introduced? Making these complex decisions and drawing the blueprint for the entire system is exactly where the true worth of a senior engineer shines.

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

---

## 5. Human-Specific Skill 4: Debugging and Troubleshooting Complex Systems

The more AI-generated code there is, the higher the risk that "code nobody fully understands" runs in the production environment. While it may run smoothly in normal times, the true value of human engineers is tested during troubleshooting when an outage occurs.

### 5.1 Designing Observability

To rapidly resolve system outages, simply pasting error logs into an AI is insufficient. In a microservices environment, a single request traverses dozens of services.
Engineers must appropriately build the "three pillars of observability"—Logs, Metrics, and Traces—into the system. It is a human's role to utilize tools like OpenTelemetry to build a foundation that can pinpoint "which database query in which service is experiencing latency" through distributed tracing.

### 5.2 Environment-Dependent Bugs and Chaos Engineering

Static analysis alone may not reveal these runtime problems; operational telemetry and reproducible or load tests are also important.

With suitable tools and narrowly scoped permissions, an AI agent may help analyze telemetry or run constrained diagnostics. Production access should follow least privilege and require human approval and auditability.
As systems become more complex, the value of engineers possessing "low-level knowledge" of physical infrastructure, network protocols, and OS kernel tuning, along with "intuitive hypothesis-driven reasoning skills", will skyrocket.

---

## 6. The Value Function and Time Allocation of Engineers in the AI Era

As discussed thus far, the skill set required of engineers in the AI era is undergoing a massive paradigm shift. If we model this mathematically, the value created by an engineer ($V$) could be expressed as follows:

$$ V = \left( \sum_{i=1}^{n} \text{DomainKnowledge}_i + \text{ArchitectureSkill} + \text{ProblemSolving} \right) \times \text{AI\_Leverage}^{\alpha} $$

Traditional "coding speed" and "syntax memory" have been eliminated from this formula. Instead, it is structured to generate exponential value by multiplying the "sum" of deep domain knowledge, architecture design skills, and complex problem-solving abilities by the leverage of mastering AI ($\text{AI\_Leverage}^{\alpha}$).

This paradigm shift will also be clearly evident in how engineers use their time on a daily basis (time allocation).

```mermaid
pie title Engineer Time Allocation (Pre-AI)
  "Coding / Fixing Syntax Errors": 50
  "Requirements Definition / System Design": 20
  "Implementing and Running Tests": 20
  "Production Ops / Debugging": 10
```

```mermaid
pie title Engineer Time Allocation (AI Era)
  "Domain Modeling and Architecture Design": 40
  "Prompting AI and Code Validation": 20
  "Advanced Production Debugging and Ops": 30
  "Self-Coding (Core Areas)": 10
```

In the AI era, engineers will be elevated from "code typists" to "conductors orchestrating the entire system." Precisely because AI will write massive amounts of code, the role of "reviewer" and "architect"—who monitors and governs whether the code is pointing in the right direction, satisfies security requirements, and aligns with the overall system architecture—will be demanded of all engineers, from junior to senior levels.

---

## 7. Conclusion: Don't Resist Evolution, Ride the Wave

The "era of AI writing code" is not a threat to engineers, but the greatest opportunity in history. Just as the transition from assembly language to C occurred in the past, and just as the evolution from manual memory pointer management to [Java](https://kenji.blog/en/p/programming-languages-history-paradigm-evolution/)'s garbage collection took place, code generation by AI is simply "moving up one level of abstraction."

Engineers of the future will not be swayed by the trivial specifications of a particular programming language or framework upgrades, but will be able to concentrate their resources on more essential, higher-order human problem solving, such as: **"What is the business challenge?", "How should data be partitioned and integrated?", and "How do we rapidly recover when the system goes down?"**

A true engineer is not someone who writes code, but someone who solves problems.
Domain modeling, scalable architecture design, communication with stakeholders, and debugging complex systems. For those who continue to polish these "human-specific engineering skills," AI will not be an enemy that takes away jobs, but the ultimate partner that expands their own creativity and productivity tens of times over.




