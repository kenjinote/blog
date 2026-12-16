---
title: "CI/CD 的進化：從 Jenkins 到 GitHub Actions 與 GitOps 的軌跡"
description: "讓軟體發布變成 '無聊工作' 的技術。解開從手動部署的恐懼到 GitOps 的歷史與實踐。"
date: "2026-09-27T18:56:58+09:00"
slug: "continuous-integration-delivery-ci-cd"
categories: ["software-development", "devops"]
tags: ["tech", "devops", "ci-cd", "gitops", "automation"]
image: "eyecatch.jpg"
---

## 序章：名為「恐懼」的部署與瑣事 (Toil)

曾經，軟體發布是「恐懼」的代名詞。工程師們會在夜間或假日聚集，手動操作 FTP 客戶端，將檔案上傳到伺服器。名為「步驟書」的冗長 Excel 檔案中列滿了無數的檢查項目，只要有一個失誤，系統就會停擺，隨之而來的是為了還原 (Rollback) 而熬夜工作的「死亡行軍」(Death March)。

這種手動部署可說是「瑣事」（Toil：沒有生產力的重複性勞動）的最佳寫照。瑣事會削弱工程師的動力，並剝奪創新的時間。本文將深入探討 CI/CD（持續整合／持續交付）如何從手動部署的黑暗時代演進到現代的 GitOps，以及它如何徹底改變軟體開發世界，為這段宏大的軌跡進行深度解析。

## 第1章：極限程式設計 (XP) 與持續整合的誕生

持續整合 (Continuous Integration: CI) 是一種頻繁整合變更，並透過建置與測試逐次驗證的開發實踐。Kent Beck 等人在 1990 年代後期提倡的極限程式設計 (XP)，是協助團隊普及並系統化這項實踐的重要範例。CI 的歷史不能只歸因於 XP。

當時的開發環境主流是所謂的「大爆炸整合 (Big Bang Integration)」。每位開發者花費數週甚至數個月的時間獨立編寫程式碼，最後再試圖將所有程式碼結合（整合）在一起。然而，在這個時刻，幾乎必然會掀起「合併衝突的風暴」。光是找出是誰的變更導致系統崩潰，就浪費了大量時間。

XP 試圖透過「頻繁整合」來解決這個問題。開發者每天多次將程式碼合併到主分支，每次都運行自動化測試。這是一種「如果壞了，就立刻發現並修復」的哲學。但是，為了實踐這一點，自動化建置與測試，並建立任何人都能輕鬆執行的機制是不可或缺的。

## 第2章：Hudson (Jenkins) 帶來的自動化民主化

2000 年代中期，「Hudson」（後來的「Jenkins」）開始作為 CI 自動化工具廣泛使用。

由川口耕介開發的 Hudson，作為一個基於 Java 的開源 CI 伺服器，獲得了爆炸性的受歡迎程度。Jenkins 的劃時代之處在於其強大的外掛程式生態系統。它可以無縫地將版本控制系統（如 Subversion 和 Git）、建置工具（如 Ant、Maven、Gradle）、測試框架，甚至通知工具（如電子郵件和 Slack）等各種工具連接起來。

```mermaid
graph TD
    A["開發者"] -- "提交程式碼" --> B["Git 儲存庫"]
    B -- "Webhook" --> C["Jenkins 伺服器"]
    C -- "執行建置" --> D["編譯"]
    D -- "成功" --> E["自動測試"]
    E -- "成功" --> F["準備部署"]
    E -- "失敗" --> G["錯誤通知"]
```

Jenkins 透過外掛程式連結多種工具，讓團隊更容易採用自動化建置與測試。分享建置結果也有助於團隊提早發現並修正失敗。

然而，Jenkins 也存在一些挑戰。它需要進行伺服器的營運維護，而且很容易陷入外掛程式依賴關係複雜化的「外掛地獄」。此外，設定通常是透過 GUI 進行，從基礎設施即代碼 (Infrastructure as Code) 的角度來看，也有不盡完善之處。

## 第3章：與容器技術 (Docker) 的融合

2013 年 Docker 的出現，讓軟體開發的典範發生了戲劇性的變化。容器技術讓「在我的環境裡會動 (It works on my machine)」這句古老的藉口成為歷史。

CI/CD 與容器結合，有助於讓環境更一致並提升交付的可重現性。將應用程式、函式庫與執行環境打包進映像檔，並不能消除主機核心、硬體、設定或外部服務的所有差異。僅靠容器無法完全消除開發、測試與正式環境之間的差異。

採用容器的團隊可以在可執行檔之外，建立容器映像檔作為 CI 成品。團隊可將映像檔存入登錄檔，再透過 CD 流程發佈並部署到不同環境。成品與發布流程依專案而異。

## 第4章：GitHub Actions 與代管式 CI/CD runner

Travis CI、CircleCI 等雲端 CI/CD 服務逐漸普及，成為減少 Jenkins 伺服器管理工作的選項，之後 GitHub 也推出 GitHub Actions。服務選擇取決於既有開發平台、需求、成本與營運方式。

GitHub Actions 可定義回應 GitHub 儲存庫事件的工作流程，通常以 YAML 檔案存放在 `.github/workflows`。工作可在 GitHub 代管或自行代管的 runner 上執行；權限、網路存取與環境管理取決於設定。

使用 GitHub 代管的 runner 可減少團隊維護自有 runner 主機的工作。使用自行代管的 runner 時，團隊仍須管理主機與安全性。可將可重複使用的 Action 組合成管線，但也應評估第三方 Action 的權限與可信度。

```mermaid
graph LR
    A["Pull Request"] -- "觸發" --> B["GitHub Actions"]
    B -- "Lint / Test" --> C["狀態檢查"]
    C -- "通過" --> D["允許合併"]
    D -- "合併" --> E["正式環境容器建置"]
```

## 第5章：GitOps — 採用 Pull 模式的狀態管理

GitOps 是一種營運實踐：以宣告方式定義受管理系統的期望狀態，由代理從版本控管的來源取得，並持續與實際狀態協調。OpenGitOps 將原則概括為宣告式、版本化且不可變、自動提取、持續協調。Git 儲存庫可作為受管理資源期望狀態的來源，但這不代表系統中的所有事實與祕密都必須放在同一個 Git 儲存庫。

不使用 GitOps 代理的部署方式，可以由 CI/CD 管線將變更套用到目標環境。管線可能持有該環境的憑證，因此需要管理其權限。無論採用哪種模式，手動變更正式環境都可能造成宣告設定與實際狀態之間的偏差 (drift)。

Argo CD 和 Flux 等工具可實作 Pull 模式，由代理取得並協調期望狀態。

1. **宣告式定義**：透過 Kubernetes Manifest、Helm Chart 等設定，宣告受管理基礎設施與應用程式的期望狀態。
2. **自動取得**：GitOps 代理從 Git 儲存庫等來源取得期望狀態。取得頻率與通知方式取決於工具設定。
3. **持續協調**：宣告狀態與實際狀態不同時，代理會偵測差異，並依照設定政策嘗試同步至期望狀態。同步可能失敗，也可能需要額外核准或設定。

```mermaid
graph TD
    A["應用程式程式碼 Git"] -- "CI 管線" --> B["容器登錄檔"]
    B -- "映像檔更新" --> C["Manifest Git 儲存庫"]
    D["開發者"] -- "提交設定變更" --> C
    C -- "監控 (Pull)" --> E["ArgoCD (Kubernetes 叢集內)"]
    E -- "套用狀態" --> F["正式環境"]
    E -- "自我修復" --> F
```

透過 GitOps，團隊可在 Git 中審查並記錄期望狀態的變更，再透過代理協調進行部署。要撤銷變更，可在 Git 中將期望設定還原至先前狀態並重新同步。套用不一定即時完成；同步錯誤或資料庫變更也可能使單靠還原 Git 無法安全復原。

## 結論：為了讓發布變得「無聊」

成熟的 CI/CD 與 GitOps 實踐旨在透過可驗證、可重複的程序，讓發布更可預期。

從手動 FTP 上傳、XP 實踐，到 Jenkins 外掛、Docker 環境標準化、GitHub 代管的 Actions runner，以及 GitOps 代理持續協調，這些改變都是為了減少手動工作，並協助開發者專注於有價值的工作。

技術與營運實踐仍會持續變化。透過自動化減少重複工作，並在確認品質的同時交付價值，仍是設計 CI/CD 時有用的理念。

## 參考資料

- [Docker Docs: Continuous integration with Docker](https://docs.docker.com/build/ci/)
- [GitHub Docs: Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions)
- [GitHub Docs: Self-hosted runners reference](https://docs.github.com/en/actions/reference/runners/self-hosted-runners)
- [OpenGitOps: GitOps Principles](https://opengitops.dev/)
- [Argo CD: Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
