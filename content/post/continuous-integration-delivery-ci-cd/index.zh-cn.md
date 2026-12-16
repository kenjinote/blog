---
title: "CI/CD 的演进：从 Jenkins 到 GitHub Actions 再到 GitOps 的轨迹"
description: "将软件发布变为'无聊工作'的技术。解开从手动部署的恐惧到 GitOps 的历史与实践。"
date: "2026-09-27T18:56:58+09:00"
slug: "continuous-integration-delivery-ci-cd"
categories: ["software-development", "devops"]
tags: ["tech", "devops", "ci-cd", "gitops", "automation"]
image: "eyecatch.jpg"
---

## 序章：名为“恐惧”的部署与苦工 (Toil)

过去，软件的发布与“恐惧”是同义词。工程师们在夜间或休息日聚集在一起，手动操作 FTP 客户端，将文件上传到服务器。名为“操作手册”的冗长 Excel 文件中列有无数的检查项目，只要出现一个错误，系统就会陷入沉默，随之而来的是为了回滚而熬夜工作（死亡行军）。

这种手动部署是所谓的“苦工（Toil：缺乏生产力的重复性劳动）”的典型代表。Toil 会削弱工程师的动力，并夺走用于创新的时间。在本文中，我们将深入探讨从这个手动部署的黑暗时代到现代 GitOps，CI/CD（持续集成 / 持续交付）是如何演进的，以及它如何从根本上改变了软件开发世界。

## 第1章：极限编程 (XP) 与持续集成的诞生

持续集成（Continuous Integration: CI）是一种频繁集成变更，并通过构建和测试逐次验证的开发实践。Kent Beck 等人在 20 世纪 90 年代后期倡导的极限编程 (XP)，是帮助团队普及并系统化这一实践的重要范例。CI 的历史不能只归因于 XP。

在当时的开发环境中，被称为“大爆炸集成”的方法是主流。每位开发者花费几周到几个月的时间独立编写代码，最后尝试将所有代码结合（集成）在一起。然而，在这个瞬间，几乎必然会刮起“合并冲突的风暴”。仅仅是为了找出是谁的修改导致了系统崩溃，就浪费了大量的时间。

XP 试图通过“频繁结合”来解决这个问题。开发者每天多次将代码合并到主分支，并每次运行自动化测试。其哲学是“如果坏了，就立即发现并修复”。然而，为了实践这一点，自动化构建和测试，并建立让任何人都能轻松执行的机制是必不可少的。

## 第2章：通过 Hudson (Jenkins) 实现自动化的民主化

2000 年代中期，“Hudson”（后来的“Jenkins”）作为 CI 自动化工具开始广泛使用。

由川口耕介开发的 Hudson 作为一款基于 Java 的开源 CI 服务器，获得了爆炸性的人气。Jenkins 的革命性在于其强大的插件生态系统。版本控制系统（Subversion 或 Git）、构建工具（Ant、Maven、Gradle）、测试框架，甚至通知工具（邮件或 Slack 等），它可以无缝集成各种工具。

```mermaid
graph TD
    A["开发者"] -- "提交代码" --> B["Git 仓库"]
    B -- "Webhook" --> C["Jenkins 服务器"]
    C -- "执行构建" --> D["编译"]
    D -- "成功" --> E["自动化测试"]
    E -- "成功" --> F["准备部署"]
    E -- "失败" --> G["错误通知"]
```

Jenkins 通过插件连接多种工具，使团队更容易采用自动构建和测试。共享构建结果也帮助团队更早发现并修复失败。

然而，Jenkins 也存在挑战。它需要服务器的运维和管理，并且容易陷入插件依赖关系复杂化的“插件地狱”。此外，配置通常是通过 GUI 进行的，从基础设施即代码（Infrastructure as Code）的角度来看，也存在不足之处。

## 第3章：与容器技术 (Docker) 的融合

2013 年，随着 Docker 的出现，软件开发的范式发生了戏剧性的变化。“在我的环境中是能运行的 (It works on my machine)”这种古老的借口，因为容器技术而成为了过去。

CI/CD 与容器结合可以帮助统一环境并提高交付的可复现性。将应用程序、库和运行时打包进镜像，并不能消除宿主机内核、硬件、配置或外部服务的所有差异。仅靠容器无法完全消除开发、测试和生产环境之间的差异。

使用容器的团队可以在可执行文件之外，将容器镜像作为 CI 产物。团队可将镜像存入镜像仓库，再通过 CD 流程分发并部署到不同环境。产物和发布流程因项目而异。

## 第4章：GitHub Actions 与托管式 CI/CD runner

Travis CI、CircleCI 等云端 CI/CD 服务逐渐普及，成为减少 Jenkins 服务器管理工作的选项，随后 GitHub 也推出了 GitHub Actions。服务的选择取决于现有开发平台、需求、成本和运维方式。

GitHub Actions 可定义响应 GitHub 仓库事件的工作流，通常以 YAML 文件保存在 `.github/workflows` 中。作业可在 GitHub 托管或自托管的 runner 上运行；所需权限、网络访问和环境管理取决于具体配置。

使用 GitHub 托管的 runner 可减少团队维护自有 runner 主机的工作。使用自托管 runner 时，团队仍需管理主机及其安全。可将可复用的 Action 组合成流水线，同时也应评估第三方 Action 的权限和可信度。

```mermaid
graph LR
    A["Pull Request"] -- "触发" --> B["GitHub Actions"]
    B -- "Lint / Test" --> C["状态检查"]
    C -- "通过" --> D["允许合并"]
    D -- "合并" --> E["构建生产用容器"]
```

## 第5章：GitOps — 采用 Pull 模式的状态管理

GitOps 是一种运维实践：以声明方式定义受管理系统的期望状态，由代理从版本化来源获取，并持续与实际状态协调。OpenGitOps 将其原则概括为声明式、版本化且不可变、自动拉取、持续协调。Git 仓库可以作为受管理资源期望状态的来源，但这不表示系统的所有事实和秘密都必须放进同一个 Git 仓库。

不使用 GitOps 代理的部署方式，可以由 CI/CD 流水线向目标环境应用变更。流水线可能持有该环境的凭据，因此需要管理其权限。无论采用哪种模式，手动修改生产环境都可能造成声明配置与实际状态之间的漂移。

Argo CD 和 Flux 等工具可以实现 Pull 模式，由代理获取并协调期望状态。

1. **声明式定义**：通过 Kubernetes 清单、Helm Chart 等配置声明受管理基础设施和应用的期望状态。
2. **自动获取**：GitOps 代理从 Git 仓库等来源获取期望状态。获取频率和通知方式取决于工具配置。
3. **持续协调**：声明状态与实际状态不一致时，代理会发现差异，并按配置策略尝试同步到期望状态。同步可能失败，也可能需要额外审批或配置。

```mermaid
graph TD
    A["应用程序代码 Git"] -- "CI 流水线" --> B["容器注册表"]
    B -- "更新镜像" --> C["清单 Git 仓库"]
    D["开发者"] -- "提交配置变更" --> C
    C -- "监控 (Pull)" --> E["ArgoCD (Kubernetes 集群内)"]
    E -- "应用状态" --> F["生产环境"]
    E -- "自我修复" --> F
```

借助 GitOps，团队可以在 Git 中审查并记录期望状态的变更，再由代理协调完成部署。要撤销变更，可以在 Git 中恢复先前的期望配置并重新同步。应用不一定立即完成；同步错误或数据库变更也可能导致仅靠回退 Git 无法安全恢复。

## 结论：为了让发布变得“无聊”

成熟的 CI/CD 和 GitOps 实践旨在通过可验证、可重复的流程，让发布变得更可预测。

从手动 FTP 上传、XP 实践，到 Jenkins 插件、Docker 环境标准化、GitHub 托管的 Actions runner，以及 GitOps 代理的持续协调，这些变化都是减少手工劳动、帮助开发者专注于有价值工作的努力。

技术和运维实践会继续变化。通过自动化减少重复劳动，并在验证质量的同时交付价值，仍是设计 CI/CD 时有用的理念。

## 参考资料

- [Docker Docs: Continuous integration with Docker](https://docs.docker.com/build/ci/)
- [GitHub Docs: Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions)
- [GitHub Docs: Self-hosted runners reference](https://docs.github.com/en/actions/reference/runners/self-hosted-runners)
- [OpenGitOps: GitOps Principles](https://opengitops.dev/)
- [Argo CD: Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
