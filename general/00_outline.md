---
title: "General Learning Map - 通用核心能力大綱"
type: outline
status: active
created: 2025-11-10
updated: 2026-12-31
version: "2.22"
project: LearningMap
author: maple
tags:
  - learning-path
  - onboarding
audience:
  - all
summary: |
  3-5 天通用核心能力學習路徑，涵蓋產品理解、資料工程、軟體工程、
  測試 QA、AI 輔助開發等基礎，適用所有團隊角色。
---

# General Learning Map - 通用核心能力大綱

---

## 設計原則

- **可遷移技能**: 聚焦通用概念，而非專案特定細節
- **跨角色適用**: 對 Test & Business Analysis 和 Crawler Engineer 都相關
- **漸進式學習**: 從基礎到進階的結構化內容
- **實務應用**: 每個概念都包含實際應用場景

---

## 學習路徑概覽

### 📚 完整學習地圖 (01-09) - 總共 3-5 天
**目標**：建立基本概念，不求精通，快速了解全貌

- 01-05：基礎核心能力（必修）
- 06-09：進階主題（依角色需求選修）

> **📌 檔案狀態說明**：目前只有 **02 (Unix/Linux)** 與 **03 (資料工程)** 拆分為獨立檔案；
> 其餘章節（01、04-09）的內容以本大綱各節摘要為準，獨立主題檔為**規劃中**、尚未成文。
> 編號說明：02 為 Unix/Linux 基礎、03 為資料工程（心智圖中的概念編號與檔案編號不完全對應，以檔名為準）。

### 🗺️ 學習地圖

```mermaid
mindmap
  root((General<br/>Learning Map<br/>3-5天))
    基礎階段<br/>Day 1-3
      01 產品與業務
        產品核心價值
        產業知識
        分類法
        資料品質
        ⭐本體論
      02 資料工程
        JSON/CSV
        📚資料庫補充
      03 軟體工程
        Git版本控制
        文檔驅動
        API設計
      04 測試QA
        測試概念
        測試案例
        Bug報告
      05 AI輔助開發
        AI代理
        Prompt工程
        ⭐ML基礎名詞
    進階階段<br/>Day 4-5<br/>選修
      06 網頁基礎
        HTML/CSS/JS
        HTTP協定
      07 資料分析
        統計思維
        視覺化原則
        資料故事化
      08 系統思維
        模組化
        分層思維
      09 程式碼品質
        Clean Code
        Code Smells
        重構技巧
    補充資料<br/>工具與環境
      Claude Code Tips
        Memory管理
        Context管理
        SDD/TDD流程
      Ubuntu Desktop
        Byobu
        視窗管理
```

---

## 📋 完整大綱

### **01_product-business.md - 產品與業務理解**
> 學習階段：基礎 | 深度：概念理解

#### 1.1 產品核心價值
- 產品定位與目標客戶
- 資料生態系統理解
- 各角色在資料鏈中的位置

#### 1.2 營養補充品產業知識
- 常見補充品類型（維他命、礦物質、益生菌等）
- 劑型分類（膠囊、片劑、粉末、液體）
- 常見成分與功效
- 產業認證標準（NSF、USP、GMP）
- 法規環境

> 📖 本節的術語對照已獨立成 [supplement-industry-terminology.md](./supplement-industry-terminology.md)（含認證標準與法規環境）

#### 1.3 分類法 (Taxonomy) 設計思維
- 什麼是分類法？
  - 系統化分類組織資訊
  - 目的：一致性標註、搜尋、分析
- 分類法類型
  - 階層式（樹狀結構）
  - 扁平式（列表式）
  - 分面式（多維度）
- 設計原則
  - 一致性、可擴展性
  - 互斥性、完整性
  - 以使用者為中心

#### 1.4 資料品質意識
- 六大品質維度
  - 完整性 (Completeness)
  - 準確性 (Accuracy)
  - 一致性 (Consistency)
  - 時效性 (Timeliness)
  - 唯一性 (Uniqueness)
  - 有效性 (Validity)
- 常見資料問題
  - 缺失值、重複資料
  - 格式不一致、異常值
  - 類型錯誤

#### 1.5 本體論 (Ontology) 與知識表示基礎 ⭐ NEW
- 什麼是本體論？
  - 本體論 vs 分類法的差異
  - 形式化知識表示
- 核心概念
  - 概念 (Concepts)
  - 關係 (Relations)
  - 屬性 (Properties)
- 知識建模基礎
  - 實體-關係-實體 (Entity-Relation-Entity)
  - 類別與實例 (Class vs Instance)
  - 繼承與層級關係
- 知識圖譜 (Knowledge Graph) 簡介
  - 什麼是知識圖譜
  - 圖的組成：節點與邊
  - 三元組 (Triple) 結構：主語-謂語-賓語
- 實務應用
  - 產品知識結構設計
  - 如何建模營養補充品領域知識
  - 為什麼本體論對查詢系統重要

---

### **02_unix-linux-basics.md - Unix/Linux 基礎**
> 學習階段：基礎 | 深度：概念理解與實務操作
> 詳細內容請見：[02_unix-linux-basics.md](./02_unix-linux-basics.md)

#### 核心概念
- Unix/Linux 與 Windows 的差異
- Everything is a File 哲學
- Shell / Terminal / Console 的區別
- 單一根目錄樹 vs 多磁碟機結構

#### 實用技能
- 檔案與目錄操作 (ls, cd, mkdir, rm, cp, mv)
- 檔案內容查看 (cat, less, head, tail, grep)
- 命令組合 (管道 |、重導向 >)
- 檔案權限管理 (chmod, chown)
- Process 管理 (ps, top, kill)
- 環境變數與 PATH

#### 適用對象
- 習慣 Windows 的使用者
- 第一次接觸命令列的人
- 需要在 Linux 伺服器工作的開發者

---

### **03_data-engineering.md - 資料工程基礎**
> 學習階段：基礎 | 深度：概念理解

#### 2.1 資料結構與格式
- JSON
  - 何時使用、基本語法
  - 最佳實踐
- JSON Schema
  - 什麼是 JSON Schema
  - 資料驗證與結構定義
  - Schema 定義語法
  - 使用場景：API 規格、資料驗證
- CSV
  - 優缺點、使用時機
  - 常見問題處理
- XML/YAML (簡介)

#### 2.2 資料庫基礎 📚 (補充資料 - 可選)
> 此章節作為補充資料，不列入核心學習路徑

- 關聯式資料庫核心概念
  - 表格、主鍵、外鍵、索引
  - 基本 SQL 操作 (SELECT, WHERE, JOIN, GROUP BY)
  - JOIN 類型 (INNER, LEFT, RIGHT, FULL)
- 正規化 vs 非正規化
  - 何時使用哪一種
  - 權衡考量
- NoSQL 簡介
  - 何時使用 NoSQL
  - 常見類型 (Document, Key-Value, Graph)

#### 2.3 資料處理流程 ⭐ NEW
- ETL (Extract, Transform, Load)
  - Extract (提取): 從來源系統讀取資料
  - Transform (轉換): 資料清洗、格式轉換、業務邏輯處理
  - Load (載入): 寫入目標系統
  - ETL vs ELT 的差異
- Enrich (資料充實)
  - 什麼是資料充實
  - 充實來源: 外部 API、參考資料表、計算欄位、規則引擎
  - 使用場景: 產品分類標註、補充缺失屬性、關聯多個資料源
  - 資料充實 vs 資料清洗的差異
- 在 LuminNexus 的應用
  - Crawler → 清洗 → 充實 → PostgreSQL → Smart Insight Engine
  - 實際範例: 營養補充品資料處理流程

---

### **03_software-engineering.md - 軟體工程實踐**
> 學習階段：基礎 | 深度：概念理解

#### 3.1 版本控制 (Git)
- 為什麼需要版本控制
- 核心概念
  - Repository, Commit, Branch, Remote
- 基本工作流程
  - clone, add, commit, push, pull
  - 分支策略 (Git Flow, GitHub Flow)
- Commit Message 規範
- 處理合併衝突

#### 3.2 文檔驅動開發
- 文檔優先原則
  - 為什麼先寫文檔
  - 文檔類型（規格、設計、API、使用手冊）
- SSOT (Single Source of Truth)
  - 概念與重要性
  - 如何組織文檔
- 技術寫作技巧
  - Markdown 語法
  - 圖表工具 (Mermaid)
  - 文檔結構設計

#### 3.3 API 設計與整合
- 什麼是 API
  - API 的作用與價值
- URI 結構與 Schema
  - URI 組成部分 (Scheme, Host, Path, Query)
  - Scheme 的作用與定義
  - 常見 URI Schemes (http, https, ftp, ws, wss)
  - URI vs URL vs URN 的區別
- RESTful API 基礎
  - HTTP 方法 (GET, POST, PUT, DELETE)
  - 狀態碼 (2xx, 4xx, 5xx)
  - Request/Response 結構
- API 設計原則
  - 資源導向設計
  - 版本管理
  - 錯誤處理設計

#### 3.4 專案管理核心術語
> 簡要介紹，詳見 [Project Manager 學習路徑](../roles/project-manager.md)

- **Technical Debt (技術債)**
  - 為了快速交付而累積的未來維護成本
  - 需要平衡速度與長期品質

- **Legacy Code (遺留代碼)**
  - 缺少測試、難以維護的舊程式碼
  - 修改需要額外時間與謹慎

- **Scope Creep (範圍蔓延)**
  - 專案範圍不斷擴大但資源未增加
  - 學會守護專案邊界

- **Sprint / Backlog / Velocity**
  - 敏捷開發核心概念
  - 詳見 [PM 學習路徑 - 敏捷開發術語](../roles/project-manager.md#2-敏捷開發核心術語)

#### 3.5 規格驅動開發 (Spec-Driven Development, SDD)
> 簡要介紹，詳見 [Speckit 工具文檔](../tools/speckit.md)

- **核心概念**
  - 先寫規格文檔，再寫程式碼
  - 規格即文檔，文檔即測試
  - 規格是 Single Source of Truth

- **SDD 流程**
  1. 撰寫規格文檔 (Spec)
  2. 根據規格實作功能
  3. 用規格驗證實作

- **優點**
  - 💡 需求清楚，減少溝通成本
  - 📚 文檔與程式碼同步
  - 🎯 實作目標明確
  - 🧪 測試案例可自動生成

- **在 LuminNexus 的應用**
  - 使用 [Speckit 工具](../tools/speckit.md) 實踐 SDD
  - 查詢規格文檔參考：`spec/Canonical_Query_Schema.md`
  - 從規格自動生成測試案例

- **相關連結**
  - [TDD 測試驅動開發](#45-測試驅動開發-test-driven-development-tdd)
  - [Speckit 工具使用](../tools/speckit.md)

---

### **04_testing-qa.md - 測試與品質保證基礎**
> 學習階段：基礎 | 深度：概念理解

#### 4.1 為什麼需要測試
- 預防問題而非事後補救
- 確保功能正確運作
- 降低修改程式的風險

#### 4.2 基本測試概念
- 測試的三個層級
  - 單元測試：測試單一功能
  - 整合測試：測試多個功能組合
  - 端對端測試：測試完整流程
- 測試案例類型
  - 正向測試 (Happy Path)：正常使用情境
  - 失敗案例：錯誤輸入情境
  - 邊界案例：極端值測試

#### 4.3 撰寫測試案例的基本思路
- 成功情境：用戶正確使用時會發生什麼
- 失敗情境：用戶輸入錯誤時會發生什麼
- 邊界情境：最大值、最小值、空值

#### 4.4 Bug 報告基礎
- 好的 Bug Report 包含
  - 清楚的標題
  - 如何重現問題
  - 預期結果 vs 實際結果
  - 截圖或錯誤訊息

#### 4.5 測試驅動開發 (Test-Driven Development, TDD)
> 簡要介紹，與 SDD 相輔相成

- **核心概念**
  - 先寫測試，再寫程式碼
  - 測試即規格

- **TDD 流程 (Red-Green-Refactor)**
  1. 🔴 Red: 寫失敗的測試 (定義預期行為)
  2. 🟢 Green: 寫最少程式碼讓測試通過
  3. 🔵 Refactor: 重構程式碼，保持測試通過

- **優點**
  - ✅ 確保程式碼可測試
  - 🐛 減少 bug，提早發現問題
  - 📖 測試即文檔
  - 🛡️ 重構時的安全網

- **缺點/挑戰**
  - ⏰ 初期速度較慢
  - 📚 需要學習曲線
  - 🤔 需求不明確時難以實踐

- **何時使用 TDD？**
  - ✅ 需求明確的核心邏輯
  - ✅ 複雜的計算或演算法
  - ✅ 需要高度可靠性的功能
  - ❌ UI 原型探索階段
  - ❌ 需求頻繁變動時

- **與 SDD 的關係**
  - **SDD**: 從規格文檔驅動開發
  - **TDD**: 從測試案例驅動開發
  - **最佳組合**: Spec → Test → Code
  - 在 LuminNexus 中，使用 [Speckit](../tools/speckit.md) 結合兩者優勢

- **相關連結**
  - [SDD 規格驅動開發](#35-規格驅動開發-spec-driven-development-sdd)
  - [Speckit 工具使用](../tools/speckit.md)

---

### **05_ai-assisted-dev.md - AI 輔助開發**
> 學習階段：基礎 | 深度：概念理解

#### 5.1 AI 代理 (Subagent) 架構
- 什麼是 AI 代理
  - 代理 vs 聊天機器人
  - 自主性與任務導向
  - 工具使用能力
- 常見代理類型
  - 程式碼生成代理
  - 測試生成代理
  - 程式碼審查代理
  - 除錯代理
  - 研究代理
  - 資料分析代理
  - 文檔代理

#### 5.2 建立自訂 AI 代理
- 代理架構組成
  - System Prompt（職責說明）
  - Tools（可用工具）
  - Context（知識範圍）
  - Output Format（輸出格式）
- 設計原則
  - 單一職責
  - 清楚的邊界
  - 適當的自主性
  - 失敗處理機制
  - 驗證策略
- 建立流程
  1. 定義目的與使用場景
  2. 指定所需工具
  3. 設計 System Prompt
  4. 測試與迭代
  5. 撰寫使用文檔

#### 5.3 Prompt Engineering
- 核心原則
  - 具體明確
  - 提供上下文
  - 提供範例 (Few-shot)
  - 指定輸出格式
  - 拆解複雜任務
- 進階技巧
  - Chain-of-thought prompting
  - 角色設定 (Role Prompting)
  - 限制條件設定
- Prompt 反模式
  - 模糊不清的指令
  - 假設上下文
  - 多任務混合
  - 缺少成功標準

#### 5.4 AI 程式碼審查與驗證
- AI 擅長偵測的問題
  - 語法錯誤、常見反模式
  - 缺失的錯誤處理
  - 潛在安全問題
  - 程式碼重複
- 驗證 AI 生成的程式碼
  - 功能性檢查清單
  - 安全性檢查清單
  - 效能考量
  - 可維護性評估
  - 測試性驗證
- 常見 AI 程式碼問題
  - 虛構的函式庫 (Hallucination)
  - 過時的 API
  - 過度工程化
  - 缺少錯誤處理
  - 忽略專案上下文

#### 5.5 AI 與機器學習基礎名詞 ⭐ NEW
- AI 領域基本概念
  - 人工智慧 (AI)
  - 機器學習 (Machine Learning)
  - 深度學習 (Deep Learning)
  - 生成式 AI (Generative AI)
- 常見任務類型
  - 分類 (Classification)
  - 回歸 (Regression)
  - 聚類 (Clustering)
  - 生成 (Generation)
- 大型語言模型 (LLM) 相關術語
  - Token（標記）：文本的最小單位
  - Context Window（上下文窗口）：模型能處理的最大長度
  - Temperature（溫度參數）：控制輸出的隨機性
  - Top-p / Top-k：控制生成的多樣性
- 模型訓練與應用
  - Pre-training（預訓練）
  - Fine-tuning（微調）：針對特定任務調整模型
  - Few-shot Learning（少樣本學習）：即 §5.3「提供範例」的正式名稱
  - Zero-shot Learning（零樣本學習）
- 進階概念
  - Embedding（嵌入向量）：文本的數值表示
  - RAG (Retrieval-Augmented Generation)：檢索增強生成
  - Vector Database（向量資料庫）
  - Prompt Template（提示模板）
- 模型評估
  - Accuracy（準確率）
  - Precision（精確率）vs Recall（召回率）
  - F1 Score
- 為什麼要了解這些術語
  - 與 AI 工具更有效溝通
  - 理解 AI 的能力與限制
  - 設計更好的提示詞
  - 評估 AI 輸出品質

---

### **06_web-basics.md - 網頁基礎概念**
> 學習階段：進階 | 深度：概念理解

#### 6.1 網頁的組成
- HTML：內容與結構
- CSS：樣式與外觀
- JavaScript：互動功能

#### 6.2 網路通訊基礎
- HTTP 協定
  - Request（請求）：客戶端向伺服器要資料
  - Response（回應）：伺服器回傳資料
- 常見 HTTP 方法
  - GET：取得資料
  - POST：傳送資料

---

### **07_data-analysis.md - 資料分析與視覺化**
> 學習階段：進階 | 深度：概念理解

#### 7.1 統計思維
- 描述性統計
  - 平均值、中位數、眾數
  - 標準差、變異數
  - 百分位數與分布
- 資料探索技巧
  - 如何探索新資料集
  - 發現異常與模式
  - 提出假設與驗證

#### 7.2 視覺化原則
- 選擇正確的圖表
  - 長條圖 (Bar Chart)：比較類別
  - 折線圖 (Line Chart)：趨勢變化
  - 圓餅圖 (Pie Chart)：比例關係
  - 直方圖 (Histogram)：分布
  - 散佈圖 (Scatter Plot)：相關性
  - 熱圖 (Heatmap)：矩陣數據
- 視覺化最佳實踐
  - 清晰性：標題、標籤、圖例
  - 簡潔性：避免圖表雜訊
  - 色彩使用：有意義、無障礙

#### 7.3 資料故事化
- 從資料到行動
  - 資料 → 資訊 → 洞察 → 行動
- 針對不同受眾調整
  - 技術受眾 vs 業務受眾 vs 管理層
  - 調整深度與重點
- 敘事結構
  - 問題陳述
  - 分析過程
  - 發現與洞察
  - 建議行動

---

### **08_systems-thinking.md - 系統思維入門**
> 學習階段：進階 | 深度：概念理解

#### 8.1 模組化思維
- 什麼是模組化
  - 將複雜系統分解成小單元
  - 每個模組負責單一功能
- 為什麼需要模組化
  - 易於理解
  - 易於測試
  - 易於維護
- 基本原則
  - 高內聚：相關功能放在一起
  - 低耦合：減少模組之間的依賴

#### 8.2 分層思維
- 什麼是分層
  - 將系統分成不同層級
  - 每層負責不同職責
- 常見分層範例
  - 前端 → 後端 → 資料庫
  - 展示層 → 業務邏輯層 → 資料層
- 為什麼要分層
  - 職責清楚
  - 可以獨立修改某一層

---

### **09_code-quality.md - 程式碼品質基礎**
> 學習階段：進階 | 深度：概念理解

#### 9.1 Clean Code 原則
- 有意義的命名
  - 變數名稱要能看出用途
  - 避免縮寫和無意義的名稱
  - 範例：`productCount` 比 `x` 好
- 小函數
  - 一個函數只做一件事
  - 函數長度建議不超過 20-30 行
- DRY 原則 (Don't Repeat Yourself)
  - 避免複製貼上程式碼
  - 重複的邏輯應該提取成函數
- 註解的正確使用
  - 註解解釋「為什麼」而非「是什麼」
  - 好的程式碼應該自我說明
  - 範例：
    ```python
    # Bad: Increment counter
    counter += 1

    # Good: Skip first row because it's header
    start_index = 1
    ```

#### 9.2 常見的程式碼壞味道 (Code Smells)
- 長函數
  - 超過 30-50 行的函數
  - 解決：拆分成小函數
- 重複程式碼
  - 多處出現相同邏輯
  - 解決：提取共用函數
- 過長的參數列表
  - 超過 3-4 個參數
  - 解決：使用物件或字典傳遞參數
- 魔術數字
  - 程式碼中出現沒有說明的數字
  - 解決：定義成常數並命名
  - 範例：`MAX_RETRY_COUNT = 3` 比 `3` 好

#### 9.3 基本重構技巧
- 何時該重構
  - 新增功能前
  - 發現重複程式碼時
  - 程式碼難以理解時
- 重構的安全網
  - 先寫測試
  - 小步驟修改
  - 每次修改後都跑測試

---

### **claude-code-tips.md - Claude Code CLI 使用技巧**
> 學習階段：補充資料 | 深度：實務操作
> 詳細內容請見：[claude-code-tips.md](./claude-code-tips.md)

#### 核心主題
- Memory 記憶管理 (`#memory`)
- Skill 技能系統 (`@skill_name`)
- Compact Conversation 與 Context 管理
- TodoWrite 與 Decision 對齊
- 快捷鍵 (Ctrl+O, Ctrl+T)
- SDD/TDD 工作流程整合

#### 適用對象
- 使用 Claude Code 進行開發的團隊成員
- 希望提升 AI 輔助開發效率的人

---

### **ubuntu-desktop-tips.md - Ubuntu GNOME 桌面環境技巧**
> 學習階段：補充資料 | 深度：實務操作
> 詳細內容請見：[ubuntu-desktop-tips.md](./ubuntu-desktop-tips.md)

#### 核心主題
- Byobu Terminal Session 管理
- GNOME 視窗管理快捷鍵 (Super + 方向鍵)
- 多螢幕設定

#### 適用對象
- 使用 Ubuntu GNOME 桌面環境的團隊成員
- 習慣 Windows 轉換到 Linux 的使用者

---

## 📊 學習順序建議

### 快速概覽路徑（3-5 天）

**目標**: 建立基本概念，快速了解全貌，不求精通

**Day 1: 產品與資料基礎**
- 上午：產品與業務理解（本大綱 01 節，1.1-1.4）
- 下午：[03_data-engineering.md](./03_data-engineering.md)（快速瀏覽）＋ [02_unix-linux-basics.md](./02_unix-linux-basics.md)（依需求）

**Day 2: 工程實踐**
- 上午：軟體工程實踐（本大綱 03 節：Git 基礎、文檔概念）
- 下午：測試與品質保證（本大綱 04 節：測試思維）

**Day 3: AI 工具與進階概念**
- 上午：AI 輔助開發（本大綱 05 節：AI 代理、Prompt、ML 名詞）⭐
- 下午：產品與業務理解（本大綱 01 節，1.5 本體論）⭐

**Day 4-5: 進階主題（依角色選修，皆為本大綱章節摘要）**
- 06 網頁基礎
- 07 資料分析
- 08 系統思維
- 09 程式碼品質

### 學習重點

- ✅ 理解「是什麼」、「為什麼」
- ✅ 知道「何時使用」
- ❌ 不需要「如何實作細節」
- ❌ 不需要「完全精通」

---

## 📌 能力驗證標準

完成學習後，員工應該能夠：

### 基礎能力（01-05）
1. ✅ 理解並說明產品的核心價值與資料生態系統
2. ✅ 理解分類法與本體論的差異，能設計基本的知識結構 ⭐
3. ✅ 識別並處理常見的資料品質問題
4. ✅ 使用 Git 進行日常協作開發
5. ✅ 撰寫清晰的技術文檔與 API 規格
6. ✅ 設計完整的測試案例集（含邊界案例）
7. ✅ 建立自訂的 AI 代理來輔助工作
8. ✅ 撰寫有效的 Prompt 完成複雜任務
9. ✅ 理解常見 AI/ML 術語，能與 AI 工具有效溝通 ⭐

### 進階能力（06-09）
10. ✅ 理解網頁爬蟲的倫理與技術考量
11. ✅ 選擇合適的圖表呈現資料洞察
12. ✅ 理解模組化與分層思維
13. ✅ 撰寫乾淨易讀的程式碼
14. ✅ 識別並改善程式碼壞味道

---

## 📚 參考文件索引（隨查隨用）

以下為 general/ 目錄下的獨立參考文件，不屬於 Day 1-5 循序路徑，依需求查閱：

### Claude Code 系列（建議閱讀順序）
1. [claude-code-tips.md](./claude-code-tips.md) - CLI 使用技巧入門（Memory、Slash Commands、快捷鍵）
2. [claude-code-cli-discussion.md](./claude-code-cli-discussion.md) - 深度討論（Context 管理、開發流程、Skills、Headless）
3. [claude-code-cli-discussion-advanced.md](./claude-code-cli-discussion-advanced.md) - 進階補充篇（設計哲學）
4. [claude-agent-skill.md](./claude-agent-skill.md) - Agent Skill 參考

### 文檔治理與知識管理
- [contextops-discipline.md](./contextops-discipline.md) - ContextOps 方法論
- [knowledge-management.md](./knowledge-management.md) - PKM 與 Frontmatter
- [progressive-disclosure.md](./progressive-disclosure.md) - Progressive Disclosure 概念

### 概念基礎
- [emergence-data-compute.md](./emergence-data-compute.md) - Emergence 湧現：Data、Compute 與遞歸循環
- [compute-state-context.md](./compute-state-context.md) - Compute、State 與 Context：Stateless 設計（系列第二篇）
- [tension-value-perspective.md](./tension-value-perspective.md) - Tension 張力：不同角度的 Value（系列第三篇）
- [isomorphism-projection.md](./isomorphism-projection.md) - Isomorphism 與 Projection：可比較的前提（系列第四篇・骨架）
- [no-one-is-home.md](./no-one-is-home.md) - 沒有人在家：運算、基質與湧現的所在（湧現也發生在資料裡）
- [paradigm-shift-task-to-wish.md](./paradigm-shift-task-to-wish.md) - 範式轉移：從描述任務到許願（實務層前篇・三次反轉，含 2026-02 agentic engineering）
- [clarification-wish-and-plan.md](./clarification-wish-and-plan.md) - 澄清：許願與計畫的一體兩面（實務層鉸鏈）
- [know-your-unknowns.md](./know-your-unknowns.md) - Know Your Unknowns：四象限與三階段技巧（實務層工具箱）
- [agent-work-forms.md](./agent-work-forms.md) - 與 Agent 協作的形態：Pairing / 委派 / 自主 Loop（實務層收頂）
- [automation-trigger-and-wait.md](./automation-trigger-and-wait.md) - 自動化的觸發與等待：herdr 長輪詢、排程對帳與交件驗收
- [stigmergy-trails-log.md](./stigmergy-trails-log.md) - 痕跡式協調（Stigmergy）：螞蟻、黏菌與 SOP.md 的 trails.log 衰減計分
- [heuristic-learning.md](./heuristic-learning.md) - 啟發式學習（Heuristic Learning）：讓 AI 改程式，而不是訓練神經網路（資料蒐集，含影像類專案）
- [atomization-context-isolation.md](./atomization-context-isolation.md) - 原子化＝Context 隔離：什麼時候切、什麼時候絕不能切（沙漏、L1–L4 複用、TheJournalism v4 案例）

### 工具設計
- [script-vs-cli.md](./script-vs-cli.md) - Script 與 CLI 差在哪：以 TheTally 改版過程為例（入門）
- [agent-first-cli-design.md](./agent-first-cli-design.md) - 為 Agent 重寫 CLI：MCP vs CLI 的判準與 Agent-First 設計慣例（進階）

### 術語與環境
- [ai-data-terminology.md](./ai-data-terminology.md) - Infer / Derive / Reasoning 術語辨析
- [supplement-industry-terminology.md](./supplement-industry-terminology.md) - 保健食品產業術語：標籤結構、成分角色、BI/BT/BP、voice 家族
- [classification-terminology.md](./classification-terminology.md) - 分類體系術語：taxonomy vs facet、realm / kind、macro 四義
- [design-token-component-layers.md](./design-token-component-layers.md) - Design System 分層思維：token 三層、元件依賴分層、variant
- [ubuntu-desktop-tips.md](./ubuntu-desktop-tips.md) - Ubuntu Desktop 環境技巧

---

## 🔄 版本歷史

| 版本 | 日期 | 變更內容 | 作者 |
|------|------|---------|------|
| 1.0 | 2025-11-10 | 初始版本 | Learning Team |
| 2.0 | 2025-11-10 | 新增本體論與 AI/ML 基礎名詞章節 | Learning Team |
| 2.1 | 2025-11-10 | 在 03_software-engineering 新增專案管理核心術語 (3.4 章節) | Learning Team |
| 2.2 | 2025-11-10 | 新增 SDD (3.5 章節) 和 TDD (4.5 章節)，連結到 Speckit 工具文檔 | Learning Team |
| 2.3 | 2025-11-10 | 新增 02_unix-linux-basics 章節索引，連結到 02_unix-linux-basics.md | Learning Team |
| 2.4 | 2025-11-11 | 新增 JSON Schema (2.1 章節) 和 URI Schema (3.3 章節) | Learning Team |
| 2.5 | 2025-11-11 | 新增 ETL 與 Enrich 資料處理流程 (2.3 章節)，創建完整的 03_data-engineering.md | Learning Team |
| 2.6 | 2025-12-16 | 新增 Claude Code CLI Tips 和 Ubuntu GNOME Desktop Tips 補充文檔 | Learning Team |
| 2.7 | 2026-07-04 | 標注章節檔案狀態（僅 02、03 有獨立檔）、修正 Day 計畫檔名引用、新增參考文件索引收編 9 份參考文件 | maple |
| 2.8 | 2026-07-05 | 新增概念基礎系列：emergence-data-compute.md（湧現、Data/Compute 差異、遞歸循環）與 compute-state-context.md（Stateless 設計與 Context 本質），收入參考文件索引 | maple |
| 2.9 | 2026-07-05 | 新增系列第三篇 tension-value-perspective.md（張力、事實單一價值多元、B 端多角色視角）與第四篇 isomorphism-projection.md（同構與投影：系列的數學骨架） | maple |
| 2.10 | 2026-07-06 | 新增 paradigm-shift-task-to-wish.md（範式轉移：兩次反轉、2025-02 錨點、許願四部分）；Claude Code 系列三篇加時代標注 | maple |
| 2.11 | 2026-07-06 | 新增 know-your-unknowns.md（Thariq 四象限與三階段技巧，整合 null space / re-entry / 假湧現概念） | maple |
| 2.12 | 2026-07-06 | 新增 no-one-is-home.md（Vehicles / 中文房間 / 螞蟻：湧現在耦合裡，也發生在累積的 ontology 裡） | maple |
| 2.13 | 2026-07-07 | 新增 atomization-context-isolation.md（原子化判準、Truth/Worth 兩軸、承諾物、四層推理鏈複用；TheJournalism v4 四切口案例） | leana |
| 2.14 | 2026-07-08 | 新增 agent-work-forms.md（實務層收頂：Pairing/委派/自主 Loop、停止條件品質、blast radius 與正門紀律） | maple |
| 2.15 | 2026-07-08 | 新增 clarification-wish-and-plan.md（實務層鉸鏈：許願與計畫一體兩面、計畫換了作者、澄清 loop 的停止點）；agent-work-forms 加「回望」coda 點破實務層四相位同構 | maple |
| 2.16 | 2026-07-29 | 術語與環境索引收錄 supplement-industry-terminology.md 與 classification-terminology.md；1.2 營養補充品產業知識加指路（認證標準與法規環境已收進術語文）；1.3 分類法類型的「面向式」改為「分面式」——facet 中文定案為「分面」（依國教院《圖書館學與資訊科學大辭典》「分面式分類法」），「面向」已被 aspect 義佔用（thejournalism.md 8 處） | Dustin |
| 2.17 | 2026-08-14 | paradigm-shift-task-to-wish.md 升 v1.1：補入第三次反轉（2026-02 agentic engineering），並修正「2025-04 起重心移到 loop 與驗收」的時間線錯誤（loop 是 2025-11、驗收是 2026-01）；參考文件索引該行描述同步改為「三次反轉」 | maple |
| 2.18 | 2026-11-06 | 術語與環境索引收錄 design-token-component-layers.md（token 三層、元件依賴分層、variant） | yijou14 |
| 2.19 | 2026-12-08 | 參考文件索引收錄 automation-trigger-and-wait.md（herdr 長輪詢、排程對帳與交件驗收） | Dustin |
| 2.20 | 2026-12-10 | 參考文件索引收錄 stigmergy-trails-log.md（痕跡式協調與 trails.log 衰減計分） | maple |
| 2.21 | 2026-12-30 | 參考文件索引新增「工具設計」，收錄 script-vs-cli.md 與先前漏列的 agent-first-cli-design.md | Dustin |
| 2.22 | 2026-12-31 | 參考文件索引收錄 heuristic-learning.md（啟發式學習資料蒐集） | maple |

---

## 📝 備註

- ⭐ 標記為 v2.0 新增內容
- 各主題詳細內容將分別撰寫於對應檔案中
- 此大綱作為整體學習地圖的導航與索引
