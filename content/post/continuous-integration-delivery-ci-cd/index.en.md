---
title: "The Evolution of CI/CD: The Trajectory from Jenkins to GitHub Actions and GitOps"
description: "The technology that makes software releases a 'boring task'. Unraveling the history and practice from the horror of manual deployment to GitOps."
date: "2026-09-27T18:56:58+09:00"
slug: "continuous-integration-delivery-ci-cd"
categories: ["software-development", "devops"]
tags: ["tech", "devops", "ci-cd", "gitops", "automation"]
image: "eyecatch.jpg"
---

## Introduction: The "Horror" of Deployment and Toil

In the past, software releases were synonymous with "horror". Engineers would gather at night or on holidays, manually operate FTP clients, and upload files to servers. The "procedure manual", a massive Excel file, contained countless check items, and a single mistake would silence the system, awaiting an all-night effort (death march) to roll back.

This manual deployment was the prime example of "toil" (unproductive repetitive labor). Toil drains engineers' motivation and steals time for innovation. In this article, we delve deeply into the grand trajectory of how CI/CD (Continuous Integration / Continuous Delivery) has evolved from the dark ages of manual deployment to modern GitOps, fundamentally transforming the world of software development.

## Chapter 1: Extreme Programming (XP) and the Birth of Continuous Integration

Continuous Integration (CI) is a development practice of integrating changes frequently and validating them with builds and tests. Extreme Programming (XP), advocated by Kent Beck and others in the late 1990s, is a prominent example that helped popularize and formalize this practice for teams. The history of CI cannot be attributed to XP alone.

At the time, a method called "Big Bang Integration" was mainstream in development. Each developer would write code independently over weeks or months, and finally attempt to combine (integrate) all the code at the end. However, this moment almost always brought a "storm of merge conflicts". A massive amount of time was wasted just identifying whose changes broke the system.

XP attempted to solve this problem by "integrating frequently". Developers merge code into the main branch multiple times a day, running automated tests each time. The philosophy is "if it's broken, notice it immediately and fix it." However, to practice this, a mechanism to automate builds and tests so anyone could easily execute them was absolutely necessary.

## Chapter 2: The Democratization of Automation by Hudson (Jenkins)

In the mid-2000s, "Hudson", later known as "Jenkins", became widely used as a tool for automating CI.

Developed by Kohsuke Kawaguchi, Hudson gained explosive popularity as a Java-based open-source CI server. What made Jenkins groundbreaking was its powerful plugin ecosystem. It could seamlessly integrate with version control systems (Subversion, Git), build tools (Ant, Maven, Gradle), test frameworks, and even notification tools (Email, Slack, etc.).

```mermaid
graph TD
    A["Developer"] -- "Commit code" --> B["Git Repository"]
    B -- "Webhook" --> C["Jenkins Server"]
    C -- "Execute build" --> D["Compile"]
    D -- "Success" --> E["Automated Test"]
    E -- "Success" --> F["Prepare for Deployment"]
    E -- "Failure" --> G["Error Notification"]
```

Jenkins connected a wide range of tools through plugins, making automated builds and tests easier for teams to adopt. Sharing build results also helped teams find and fix failures earlier.

However, Jenkins also had challenges. It required server operation and maintenance, and it was easy to fall into "plugin hell" where plugin dependencies became complicated. Furthermore, settings were often done via GUI, which was insufficient from the perspective of Infrastructure as Code.

## Chapter 3: Convergence with Container Technology (Docker)

When Docker appeared in 2013, the software development paradigm changed dramatically. The old excuse "It works on my machine" became a thing of the past thanks to container technology.

Combining CI/CD with containers can make it easier to align environments and improve delivery reproducibility. Packaging an application, libraries, and runtimes into an image does not remove every difference in host kernels, hardware, configuration, or external services. Containers alone cannot completely eliminate differences among development, test, and production environments.

Teams that use containers may create container images as CI artifacts alongside executable files. They can store the images in a registry and use a CD process to distribute and deploy them to environments. Artifacts and release procedures vary by project.

## Chapter 4: GitHub Actions and Managed CI/CD Runners

Cloud CI/CD services such as Travis CI and CircleCI became alternatives for reducing Jenkins server-management work, and GitHub later introduced GitHub Actions. The choice of service depends on a team's existing development platform, requirements, costs, and operating model.

GitHub Actions lets teams define workflows that respond to GitHub repository events. Workflows are usually kept as YAML files in `.github/workflows`. Jobs can run on GitHub-hosted or self-hosted runners; the required permissions, network access, and environment management depend on the configuration.

GitHub-hosted runners reduce the need for teams to maintain their own runner hosts. With self-hosted runners, teams still manage the hosts and their security. Reusable Actions can be combined into pipelines, but teams should also assess the permissions and trustworthiness of third-party Actions.

```mermaid
graph LR
    A["Pull Request"] -- "Trigger" --> B["GitHub Actions"]
    B -- "Lint / Test" --> C["Status Check"]
    C -- "Pass" --> D["Allow Merge"]
    D -- "Merge" --> E["Build Production Container"]
```

## Chapter 5: GitOps — State Management with a Pull-based Approach

GitOps is an operating practice in which the desired state of managed systems is declared, retrieved by agents from a version-controlled source, and continuously reconciled with actual state. OpenGitOps describes the principles as declarative, versioned and immutable, pulled automatically, and continuously reconciled. A Git repository can be the source of desired state for managed resources; this does not mean every fact or secret in a system belongs in one Git repository.

Deployments that do not use a GitOps agent can apply changes to a target environment from a CI/CD pipeline. Such a pipeline may hold credentials for the environment, so its permissions need to be managed. With any deployment model, manual production changes can create drift between declared configuration and actual state.

GitOps tools such as Argo CD and Flux can implement a pull-based design in which agents retrieve and reconcile desired state.

1. **Declarative definition**: Declare the desired state of managed infrastructure and applications in Kubernetes manifests, Helm charts, or similar configuration.
2. **Automatic retrieval**: A GitOps agent retrieves desired state from a source such as a Git repository. The polling interval and notification method depend on the tool's configuration.
3. **Continuous reconciliation**: If declared and actual state differ, the agent detects the difference and attempts to synchronize toward the desired state according to its configured policy. Syncs can fail or require additional approval or configuration.

```mermaid
graph TD
    A["Application Code Git"] -- "CI Pipeline" --> B["Container Registry"]
    B -- "Update Image" --> C["Manifest Git Repository"]
    D["Developer"] -- "Commit Setting Changes" --> C
    C -- "Monitor (Pull)" --> E["ArgoCD (Inside Kubernetes Cluster)"]
    E -- "Apply State" --> F["Production Environment"]
    E -- "Self-Healing" --> F
```

With GitOps, teams can review and record changes to desired state in Git, then deploy through agent reconciliation. To revert a change, they can restore the desired configuration to an earlier state in Git and reconcile again. This is not necessarily immediate, and sync errors or database changes can mean that reverting Git alone is not a safe recovery.

## Conclusion: Making Releases "Boring"

Mature CI/CD and GitOps practices aim to make releases more predictable through verifiable, repeatable procedures.

From manual FTP uploads and XP practices to Jenkins plugins, environment standardization with Docker, managed GitHub Actions runners, and continuous reconciliation by GitOps agents, these changes are part of a broader effort to reduce manual work and help developers focus on valuable work.

Technology and operating practices will continue to change. Automating repetitive work and delivering value while checking quality remain useful ideas when designing CI/CD.

## References

- [Docker Docs: Continuous integration with Docker](https://docs.docker.com/build/ci/)
- [GitHub Docs: Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions)
- [GitHub Docs: Self-hosted runners reference](https://docs.github.com/en/actions/reference/runners/self-hosted-runners)
- [OpenGitOps: GitOps Principles](https://opengitops.dev/)
- [Argo CD: Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
