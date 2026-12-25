---
title: "AI Agent 架构设计的深度剖析：从 Prompt 到自主多智能体系统"
description: "AI Agent 的进化、ReAct 模式、Plan-and-Solve、记忆机制、反思机制，以及多智能体系统，构建下一代 AI 系统的全面指南"
date: 2026-09-25T23:13:32+09:00
slug: ai-agent-architecture-design
categories: ["technology", "software-development"]
tags: ["tech", "ai", "agent", "architecture", "design"]
image: eyecatch.jpg
---

# AI Agent 架构设计的深度剖析：从 Prompt 到自主多智能体系统

基于大型语言模型（LLM）的智能体是一个活跃的研究与软件开发领域。有些系统会组合使用工具、维护状态、制定计划并评估结果，但自主程度取决于任务和权限设计；工作流也可以包含人工审批。

本文介绍智能体设计中的常见模式。这些模式是可选方案，并非适用于所有任务的唯一架构。

## 1. 从 Prompting 到智能体系统

早期的 LLM 应用常使用 Zero-shot Prompting 或 Few-shot Prompting，根据单次输入生成文本。在不执行工具、也不管理状态的基本配置中，处理不会自动延续到多个步骤。

*   **上下文遗忘与缺乏长期推理**: 由于过程在单次输入输出中结束，在复杂的多阶段任务中很难基于过去的步骤进行连贯的推理。
*   **事实核查不足**：如果不与外部来源核对，模型可能会令人信服地生成错误内容。搜索、工具、验证器和人工审核可以降低风险，但无法彻底消除错误。
*   **缺乏行动能力**: 没有主动作用于数字世界（API、文件系统、数据库）的手段。

为了解决这些问题，“Agent（智能体）”的概念应运而生。Agent 不再仅仅将 LLM 视为“文本生成器”，而是将其作为“系统的首脑（推理引擎）”。

### Agent 架构的基本组成部分

一般而言，自主型 AI Agent 由以下核心组件构成：

1.  **画像 / 人设 (Profile / Persona)**: 定义 Agent 的角色、目标和约束条件。
2.  **计划模块 (Planning Module)**: 将任务分解为子任务，并制定执行步骤。
3.  **记忆系统 (Memory System)**: 管理短期记忆（上下文窗口内）和长期记忆（外部数据库），积累经验。
4.  **工具 / 动作 (Tools / Actions)**: 调用 API、执行代码、Web 搜索等，是作用于环境的接口。
5.  **反思模块 (Reflection Module)**: 评估执行结果并在必要时修改计划的自我反省机制。

如何协调这些组件，正是考验架构设计功力的地方。

## 2. 推理与行动的整合：ReAct 模式的基础与实践

作为 AI Agent 基础的最重要的范式之一是“ReAct (Reasoning and Acting)”模式。由普林斯顿大学和 Google Research 的研究人员提出的这种方法，通过让 Agent 交替进行“思考（Thought）”和“行动（Action）”，从而能够解决复杂的任务。

### ReAct 的工作机制

ReAct 循环通常按以下周期进行：

1.  **Thought (思考)**: LLM 分析当前情况，用自然语言推理接下来应该做什么。
2.  **Action (行动)**: 基于推理，选择可用的工具（例如：Web 搜索、计算器、API），指定参数并执行。
3.  **Observation (观察)**: 从系统接收工具执行的结果。

```mermaid
graph TD
    A["Task Input"] --> B["Thought: Analyze situation"]
    B --> C["Action: Select Tool & Execute"]
    C --> D["Observation: Get Tool Result"]
    D --> E{"Is Task Complete?"}
    E -- "No" --> B
    E -- "Yes" --> F["Final Answer"]
```

### ReAct 的优势与局限

**优势:**
*   **检查执行轨迹**：记录 Thought、Action 和 Observation 有助于检查执行过程，但不能保证 Thought 忠实解释了内部推理，也不能保证行为完全透明。
*   **对环境的适应性**: 基于行动结果（Observation）进行下一步思考，能灵活应对意外错误和动态的环境变化。

**局限:**
*   **Token 消耗激增**: 每次循环都需要将过去的历史（Thought, Action, Observation）包含在上下文中，这会迅速消耗上下文窗口。
*   **短视循环**: 过度专注于眼前的 Action，可能导致失去总体目标，陷入重复相同 Action 的“无限循环”风险。

为了解决这种“短视循环”，引入了下一节将要讲解的“Plan-and-Solve”方法。

## 3. 具备全局视野：Plan-and-Solve 方法

ReAct 根据行动结果决定下一步，Plan-and-Solve 则先规划子任务。对于有依赖关系的多阶段任务，规划可能有帮助，但会增加成本，环境变化时也需要修订。

### Plan-and-Solve 的流程

这种架构将系统大致分为“计划者（Planner）”和“执行者（Executor）”。

1.  **Planning (计划阶段)**:
    *   计划者接收用户的请求，将其分解为多个独立或存在依赖关系的子任务。
    *   有时也会以 DAG（有向无环图）的形式确定任务的执行顺序。
2.  **Solving/Executing (执行阶段)**:
    *   执行者依次（或并行）处理每个子任务。
    *   这里的执行者本身通常作为一个小型的 ReAct Agent 来运作。

```mermaid
graph TD
    A["User Request"] --> B["Planner Agent"]
    B --> C["Subtask 1"]
    B --> D["Subtask 2"]
    B --> E["Subtask 3"]
    C --> F["Executor Agent"]
    D --> F
    E --> F
    F --> G["Synthesizer Agent"]
    G --> H["Final Output"]
```

### 动态计划变更（Replanning）的重要性

在现实任务中，很多时候无法完全按照预先的计划进行。例如，在子任务 1 进行 Web 搜索后，发现子任务 2 预定的处理不再需要，或者需要采用全新的方法。

因此，在高级的 Plan-and-Solve 架构中，会包含在每个子任务结束时评估结果并**动态修改剩余计划（Replanning）的机制**。这使得 Agent 不会迷失总体目标，同时又能保持行动的灵活性。

## 4. 将过去转化为力量：短期记忆与长期记忆的整合

智能体记忆用于保留对话或任务信息以便后续使用。相关信息可能有帮助，但过时数据或错误检索会损害判断，因此要规定保存、更新、删除和来源管理方式。

将对话内状态与跨对话保留的信息分开是一种设计方式。需要哪些记忆类型和存储方式取决于应用。

### 短期记忆 (Short-term Memory)

短期记忆是保存在 **LLM 上下文窗口内** 的信息。这包括当前的对话历史、最近的 ReAct 循环历史、当前任务的上下文等。

*   **挑战**：上下文窗口的上限因模型而异。较长历史和大量工具结果会影响输入限制与成本。
*   **对策**: 需要上下文管理策略，例如对旧信息进行摘要保留（Summary Buffer Memory），或删除重要性较低的历史记录。

### 长期记忆 (Long-term Memory) 与向量数据库

长期记忆用于跨对话保存信息。向量搜索是查找语义相近内容的一种方式；也可选择结构化存储、全文检索或键值存储，并按需组合。

1.  **记忆保存**: 当 Agent 完成任务时，将获得的知识、成功的代码片段或用户的偏好等提取为文本，利用嵌入模型（Embedding Model）将其转换为高维向量，并保存在向量数据库中。
2.  **记忆检索 (RAG: Retrieval-Augmented Generation)**: 在处理新任务时，将当前情况或查询向量化，并对向量数据库进行相似度检索。
3.  **记忆利用**: 将检索到的高度相关的过去记忆作为上下文提供给 LLM，以促进更高精度的推理。

### 记忆路由器的设计

在高级系统中，会实现一个“记忆路由器模块”，负责判断哪些信息应当作为记忆保存，以及何时应当进行检索。不仅 Agent 可以显式调用“检索知识的工具”，系统中也存在隐式地将相关信息注入提示词的架构。

## 5. 自我进化之路：Reflection (自我反省·修正) 机制

通过一次 Prompt 就能成功执行是很困难的，Agent 在早期的行动中也可能失败。真正自主的 Agent 具备从失败中学习并修正自身方法的机制，即“Reflection（反省）”。

### Reflection 的基本模式

Reflection 是通过构建“行动”→“评估”→“改进”的循环来实现的。

1.  **Actor (执行者)**: 生成初步的解决方案或代码。
2.  **Evaluator (评估者)**: 评估 Actor 的输出。这包括通过另一个 LLM 提示词进行逻辑检查、通过编译器进行语法检查，或者执行单元测试等。
3.  **Critique (批评)**: 将 Evaluator 发现的问题点和需要改进的地方，用自然语言作为“批评”反馈出来。
4.  **Refinement (修正)**: Actor 接收原始指令和 Critique，生成改进后的新解决方案。

```mermaid
graph TD
    A["Task"] --> B["Actor Agent"]
    B --> C["Output"]
    C --> D["Evaluator"]
    D --> E{"Passes Criteria?"}
    E -- "Yes" --> F["Final Result"]
    E -- "No" --> G["Critique / Error Log"]
    G --> B
```

### Self-Refine 与 Reflexion

作为代表性的方法，有以下两种：

*   **Self-Refine**: 单个 LLM 兼任 Actor 和 Evaluator 的角色，对自身的输出进行“自我批评”，并不断迭代改进。
*   **Reflexion**: 一种高级架构，Agent 从环境（如：游戏分数、API 错误信息）接收反馈，据此用语言表达“为什么会失败”的教训（情景记忆 Episodic Memory），并将其运用到下一次尝试中。

Reflection 在特定任务和基准测试中取得过改进，但不能普遍保证减少幻觉或提高成功率。批评本身也可能有误，因此需要验证结果并限制重试次数和运行时间。

## 6. 下一个前沿：多智能体系统（Multi-Agent System）的构成与实践

复杂任务有时难以由单个智能体承担所有职责。多智能体分工是一种选择，但会增加协调、通信和验证成本，并不总是优于单智能体或常规工作流。

### 通过角色分工进行协同

在多智能体系统中，就像软件开发团队一样进行角色分工。

*   **Product Manager Agent (产品经理)**: 负责需求定义和任务分解。
*   **Researcher Agent (研究员)**: 负责必要信息的检索和总结。
*   **Coder Agent (程序员)**: 负责实际代码实现。
*   **QA/Reviewer Agent (测试/审核员)**: 负责代码质量检查和测试。

这样一来，每个 Agent 都能专注于自身的专业领域（系统提示词和工具），从而提高整体质量。

### 代表性框架：LangGraph 和 Microsoft Agent Framework

构建多智能体的框架也在快速发展。

**1. LangGraph (LangChain 生态系统)**
LangGraph 是一种编排运行时，通过共享状态、节点和边定义工作流，并可组合确定性步骤与模型驱动步骤。需要明确控制状态和执行流程时可以考虑使用；框架本身不保证生产质量。

**2. Microsoft Agent Framework（AutoGen 的后继项目）**
Microsoft Agent Framework 是面向智能体和工作流的 SDK，承接了 AutoGen 与 Semantic Kernel 的经验。AutoGen 项目已归档，不再维护。现有用户应查看迁移指南；新项目应核实当前文档和支持状态。

### 多智能体架构的拓扑结构

根据任务依赖、失败影响、通信量、成本和人工检查点选择拓扑，并用小型评估集与单智能体或普通工作流进行比较。

1.  **顺序型 (Sequential)**: A -> B -> C，按顺序交接任务的流水线模式。
2.  **层级型 (Hierarchical)**: 管理员 Agent 统辖多个工作者 Agent，负责指令下达和结果汇总。
3.  **讨论型 (Debate/Group Chat)**: 多个专家 Agent 自由交换意见，达成共识。

根据目标任务的性质选择最合适的拓扑结构，是架构设计的关键。

## 7. 结语：自主型 AI Agent 的未来展望

智能体设计包含工具、规划、状态、评估和协作等模式。这些不是必然的演进阶段，也不是普遍适用的解决方案；应按任务选择并评估。

展望未来，预计以下领域将得到进一步发展：

*   **多模态 Agent (Multimodal Agent)**: 不仅理解文本，还能理解视觉和听觉，并直接操作 GUI 的 Agent 的普及（例如：计算机操作 Agent）。
*   **边缘 AI Agent (Edge AI Agent)**: 不依赖云端，在设备本地完成推理和行动的轻量级 Agent 的发展。
*   **人机协同 (Human-in-the-Loop)**: Agent 并非完全自主，而是在重要决策或不确定情况下无缝向人类寻求帮助的混合系统的完善。

AI Agent 架构的设计超越了单纯的编程，是一项关于“如何将认知模型作为系统来实现”的充满智慧且令人兴奋的挑战。希望本文所讲解的模式和原则，能为读者构建下一代系统提供助力。

## 8. 参考资料

* [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
* [Plan-and-Solve Prompting](https://arxiv.org/abs/2305.04091)
* [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651)
* [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)
* [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
* [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/agent-framework-overview)
* [AutoGen archive and Microsoft Agent Framework migration guide](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen)
