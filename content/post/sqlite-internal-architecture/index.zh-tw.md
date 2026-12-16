---
title: "SQLite 的內部結構：如何用單一檔案守護交易"
description: "實務解析 SQLite 如何透過單一檔案實作 B-tree、WAL 及鎖定機制，以實現安全的交易。"
date: 2026-09-25T16:11:50+09:00
slug: sqlite-internal-architecture
categories: ["technology", "engineering"]
tags: ["tech", "database", "sqlite", "architecture"]
image: eyecatch.jpg
---

## 前言

在現代軟體開發中，資料庫是不可或缺的存在。其中，「SQLite」可以說是在全球被最廣泛使用的資料庫引擎之一，從智慧型手機應用程式到嵌入式系統、網頁瀏覽器，甚至是小型的網頁伺服器，都能看到它的身影。

SQLite 是在應用程式行程中執行的函式庫，而非獨立管理的資料庫伺服器。主要資料庫通常儲存在一個檔案中，但資料庫開啟期間也可能使用還原日誌或 WAL 等輔助檔案。這種運作模式與 MySQL、PostgreSQL 等用戶端－伺服器系統不同。

SQLite 支援 ACID 交易，並會在使用相容設定及本機檔案系統時協調並行連線。可用的並行能力與停電後的持久性，取決於日誌模式、同步設定、VFS 及檔案系統。

本文將深入探討這個魔法般的機制是如何實現的，實務解析 SQLite 的內部結構（B-tree、WAL、鎖定機制）。

---

## 1. 單一檔案的魔法：分頁與 B-tree 架構

從作業系統的角度來看，SQLite 的資料檔不過是一個二進位檔案。但在 SQLite 內部，這個檔案會被劃分為固定大小的區塊（通常為 4KB），稱為「分頁（Page）」來進行管理。

### 分頁的結構

整個檔案會以從 1 開始的分頁編號建立索引。分頁 1 是一個特殊的分頁，包含了資料庫的標頭資訊（版本、分頁大小、編碼等），以及儲存資料庫綱要（Schema）資訊的特殊資料表（`sqlite_schema`）的根節點。

資料庫檔案中的分頁各有不同用途，包括：
- **B-tree 分頁**：儲存資料表或索引的鍵與記錄
- **溢位分頁（Overflow Page）**：儲存無法放入 B-tree 分頁的大型記錄或鍵的一部分
- **空閒列表分頁（Freelist Page）**：管理刪除後可重複使用的分頁
- **指標對應分頁（Pointer-map Page）**：為 auto-vacuum 相關功能追蹤分頁參照

### 透過 B-tree 進行資料管理

SQLite 使用以分頁組織的 **B-tree（B 樹）** 儲存資料表與索引。在資料表 B-tree 中，資料列儲存在葉分頁；內部分頁則包含子分頁指標與引導搜尋的整數鍵。在索引 B-tree 中，鍵會儲存在葉分頁與內部分頁。

```mermaid
graph TD
    Root["根分頁 (Page N)"] --> Internal1["內部分頁 (Page X)"]
    Root --> Internal2["內部分頁 (Page Y)"]
    Internal1 --> Leaf1["葉分頁 (資料1-10)"]
    Internal1 --> Leaf2["葉分頁 (資料11-20)"]
    Internal2 --> Leaf3["葉分頁 (資料21-30)"]
    Internal2 --> Leaf4["葉分頁 (資料31-40)"]
```

B-tree 的高度會隨資料量以對數方式成長，因此即使是大型資料表，搜尋所需讀取的分頁數仍可有限。實際磁碟讀取次數取決於樹高、快取、分頁大小及搜尋方式。

---

## 2. 守護交易的機制：從還原日誌到 WAL

在資料庫中，最重要的任務之一就是「對崩潰的容錯能力」。即使在資料寫入途中發生停電或作業系統當機，也必須確保資料不會陷入不一致的狀態。

SQLite 提供還原日誌與 WAL 兩種日誌模式。WAL 在 SQLite 3.7.0 加入，可改善讀取者與寫入者之間的並行性；其限制與取捨會依環境及工作負載而異。

### 舊方式：還原日誌（Rollback Journal）

在還原日誌方式中，在修改資料之前，會將即將被修改的分頁的「修改前狀態」複製到另一個檔案（日誌檔案）中。
如果交易失敗或發生崩潰，下次啟動時便會使用這個日誌檔案將變更「還原（Rollback）」，以恢復一致性。

在還原日誌模式下，寫入者持有 RESERVED 鎖時，其他連線仍可繼續讀取。要將變更套用至主資料庫檔案，寫入者必須取得 EXCLUSIVE 鎖，期間會暫時阻擋其他存取。若快取分頁在提交前寫出，此鎖可能會持續到交易提交為止。

### 新方式：WAL（Write-Ahead Logging）

SQLite 3.7.0 引入的 WAL 模式改善了讀取與寫入之間的並行性。

在 WAL 模式下，修改過的分頁不會直接寫入原始資料庫檔案，而是附加到另一個輔助檔案；其名稱通常是在資料庫檔名後加上「-wal」。

```mermaid
sequenceDiagram
    participant App as 應用程式
    participant DB as db檔案
    participant WAL as db-wal檔案
    
    App->>WAL: 開始交易
    App->>WAL: 附加修改分頁 (Write)
    Note over WAL: 僅在 WAL 中<br/>存在資料
    App->>WAL: 提交 (Commit)
    App->>DB: 讀取 (Read)
    Note over App, DB: 最新資料會參照<br/>WAL 與 DB 兩者取得
```

**WAL 的優點：**
1. **提升並行性**：寫入會附加至 `-wal` 檔案，因此一個寫入者可與多個讀取者同時運作。WAL 模式仍然一次只允許一個寫入者；由於會使用共享記憶體，通常要求所有連線位於同一主機，因此不可用於網路檔案系統上的資料庫。
2. **寫入特性**：WAL 寫入主要採用循序附加，在部分工作負載下可能比還原日誌模式更快。讀取效能也會受到 WAL 大小與檢查點影響。

「**檢查點（Checkpoint）**」會將 WAL 累積的變更複製回主資料庫檔案。通常 WAL 達到 1000 個分頁時會執行自動檢查點，但設定或明確執行檢查點可改變時機。長時間執行的讀取交易可能阻礙檢查點繼續，讓 WAL 維持較大。

---

## 3. 控制同時存取：鎖定機制

當多個行程（或執行緒）同時存取單一檔案的 SQLite 時，為了防止資料衝突，鎖定機制是不可或缺的。

### SQLite 的鎖定狀態

在還原日誌模式下，作業系統檔案鎖會使用以下五種狀態保護主資料庫檔案。WAL 模式使用不同的並行控制機制。

1. **UNLOCKED（未鎖定）**：連線尚未存取資料庫的狀態。
2. **SHARED（共用鎖定）**：為了讀取資料的鎖定。多個連線可以同時取得 SHARED 鎖定（允許多個同時讀取）。
3. **RESERVED（保留鎖定）**：宣告未來計畫寫入資料的鎖定。整個資料庫只能有 1 個連線取得。在此狀態下，其他連線依然可以繼續取得 SHARED 鎖定。
4. **PENDING（待定鎖定）**：寫入準備就緒，正在等待目前作用中的 SHARED 鎖定被釋放的狀態。會阻擋新的 SHARED 鎖定取得。
5. **EXCLUSIVE（排他鎖定）**：為了進行實際寫入的鎖定。在此狀態下，其他任何連線都無法進行讀寫。

### 鎖定的升級（Escalation）

在還原日誌模式的預設延遲交易（DEFERRED）中，`BEGIN` 本身不會取得鎖定。第一次讀取會取得 SHARED，第一次寫入會取得 RESERVED。需要將分頁寫入主資料庫或提交變更時，SQLite 可能需要經過 PENDING 再取得 EXCLUSIVE；若快取分頁提早寫出，這可能在提交前發生。這五種狀態的說明不直接適用於 WAL 模式。

- 延遲交易的第一個 `SELECT` 陳述式會在還原日誌模式下取得 **SHARED** 鎖定。
- 延遲交易的第一個寫入陳述式會在還原日誌模式下取得 **RESERVED** 鎖定。
- 需要將分頁寫入主資料庫檔案時，SQLite 會嘗試經過 **PENDING** 取得 **EXCLUSIVE**。快取分頁提早寫出可能使這一步在提交前發生。

如果另一個行程長時間持有 SHARED 鎖定，寫入行程就會無法取得 EXCLUSIVE 鎖定，進而發生 `SQLITE_BUSY`（資料庫被鎖定）的錯誤。

### Busy Timeout 的設定

在應用程式開發中，應對這個 `SQLITE_BUSY` 錯誤最簡單且有效的方法就是設定**逾時（busy_timeout）**。

```sql
PRAGMA busy_timeout = 5000; -- 等待 5000 毫秒（5 秒）
```

對於 busy handler 處理的鎖定衝突，SQLite 會等待並重試直到逾時。若衝突仍持續，就會回傳 `SQLITE_BUSY`；逾時設定無法避免所有鎖定錯誤。應用程式仍須判斷哪些操作可以安全重試。

---

## 4. 最大化效能的最佳實務

在理解了 SQLite 的內部結構後，接下來介紹幾個能將應用程式效能與安全性最大化的實務設定（PRAGMA）。

### 1. 啟用 WAL 模式
當多個連線需要同時讀取與寫入時，可以考慮 WAL。它有同一主機存取等限制，而且不會讓多個寫入者同時寫入。
```sql
PRAGMA journal_mode = WAL;
```

### 2. 最佳化同步模式
在 WAL 模式下，`NORMAL` 可藉由省略每筆交易的同步來提升寫入效能。資料庫一致性仍會維持，但作業系統當機或停電後，最近提交的交易可能遺失（持久性降低）。請依應用程式需求與 `FULL` 比較。
```sql
PRAGMA synchronous = NORMAL;
```

### 3. 增加記憶體快取
請依工作負載與記憶體預算調整分頁快取上限。常見建議預設值約為 2,000,000 位元組（約 2 MB），並非固定的 2000 個分頁。`cache_size` 設定只適用於目前連線。
```sql
-- 負值以 KiB 指定上限。以下範例約為 64 MiB。
PRAGMA cache_size = -65536; -- 目前連線的大致上限
```

### 4. 透過 mmap 加速讀取
記憶體對應 I/O（mmap）透過作業系統虛擬記憶體讀取資料庫。效果取決於平台與工作負載，不一定能加快讀取。SQLite 建置版本與執行環境會限制可用值；啟用前請先量測效益。
```sql
PRAGMA mmap_size = 268435456; -- 範例：上限 256 MiB，實際值受執行環境限制
```

---

## 結語

在 SQLite「單一檔案」極為簡單的外表下，其實隱藏著透過 B-tree 實現的精巧資料結構、透過 WAL 實現的高階交易管理，以及洗鍊的鎖定機制。

「因為是輕量級，所以無法用於正式用途」這是一個很大的誤解。只要正確理解其內部架構，並進行適當的設定（例如啟用 WAL 模式、設定逾時等），SQLite 就能發揮驚人的效能與穩定性。

下次在為您的專案挑選資料庫時，這個「世界上被使用最廣泛的資料庫」，或許會是您最合理的選擇。

## 參考資料

- [SQLite Database File Format](https://www.sqlite.org/fileformat.html)
- [Write-Ahead Logging](https://www.sqlite.org/wal.html)
- [File Locking And Concurrency](https://www.sqlite.org/lockingv3.html)
- [PRAGMA Statements](https://www.sqlite.org/pragma.html)
- [Memory-Mapped I/O](https://www.sqlite.org/mmap.html)
