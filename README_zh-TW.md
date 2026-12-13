# ChronicleCore 架構白皮書

**"Code is cheap. Show me the architecture."**

歡迎來到 **ChronicleCore** 的概念架構庫。這是一個實驗性、具備企業級防護網的多智能體 （Multi-Agent/LLM） 組織治理框架。

本 Repository 作為對外公開的「白皮書」與拓撲藍圖，展示了由 38+ 位 Human-in-the-Loop 專家所組成的 A1 系統內部治理邏輯。

![ChronicleCore Topology](https://img.shields.io/badge/System-Active-success)
![Global Heartbeat](https://img.shields.io/badge/Heartbeat-24%2F7-blue)
![ERC-8004](https://img.shields.io/badge/Identity-ERC--8004-orange)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19681148.svg)](https://doi.org/10.5281/zenodo.19681148)

## 🌐 Read in other languages
* [English](README.md)

---

## 核心理念：上下文治理 （Context Governance）

*   **你管理的不是 AI 模型，而是他們的組織架構。**
*   一個 Agent 是小幫手。十個 Agent 是專案小組。三十八個 Agent 是一間跨國企業。
*   讓一個執行層 Agent 去做戰略決策，它會幻覺 （Hallucinate）。因此，我們實行**職能物理隔離**。

## 5 大治理支柱 （The 5 Pillars）

為了解決多智能體協作時的「認知超載」與「角色偏移 （Persona Drift）」，ChronicleCore 分成五大支柱。這個分法沿用 A1 時期，至今沒有人搬動。2026-09 起不再有「純粹的手」：每位專家都帶著自己的判準，每個支柱由它行使的判斷來定義。

1.  **👑 The Core**：御三家，獨立於其他支柱之上，不掛評鑑標籤。
2.  **🛡️ The Shield**：稽核是專職，不是特例——審的是別人份內之外的整體風險。
3.  **🔨 The Hands**：工程判斷即評鑑——可靠性、完整性、相容性的標準由本人定義，不是照單施工。
4.  **🎭 The Soul**：美學判斷即評鑑——視覺語言與風格一致性的最終判準由本人定義，不是後製潤色。
5.  **👁️ The Senses**：看得多深、看得多準，本身就是評鑑——她們的眼睛，就是尺。

A1 時期（2026-02）以「戰略與執行分離」定義的版本，保存在 [v1.0 白皮書快照](snapshots/v1.0-whitepaper.md)。完整名冊：[`architecture/ROSTER_zh-TW.md`](architecture/ROSTER_zh-TW.md)。

## 概念拓撲藍圖

> A1 時期（2026-02）的原圖，維持首次發布時的樣子。帝國世代的架構見 [`architecture/SYSTEM_zh-TW.md`](architecture/SYSTEM_zh-TW.md)。

```mermaid
graph TD
    %% Styling Definition (Premium Dark Mode Vibe)
    classDef sovereign fill:#0d1117,stroke:#ff6b6b,stroke-width:3px,color:#fff,font-weight:bold;
    classDef trinity fill:#2d1b2e,stroke:#a64d79,stroke-width:2px,color:#fff;
    classDef sense fill:#0a2540,stroke:#2980b9,stroke-width:2px,color:#e0f7fa;
    classDef intel_special fill:#0a2540,stroke:#00e5ff,stroke-width:3px,color:#fff,stroke-dasharray: 4 4;
    classDef creation fill:#2a1b2b,stroke:#8e44ad,stroke-width:2px,color:#f3e5f5;
    classDef execution fill:#0d2613,stroke:#27ae60,stroke-width:2px,color:#e8f5e9;
    classDef shadow fill:#1a0505,stroke:#e74c3c,stroke-width:2px,color:#ffebee;
    classDef inq_special fill:#1a0505,stroke:#ff3333,stroke-width:3px,color:#fff,stroke-dasharray: 4 4;

    %% Sovereign Layer
    SOV["👑 Zaious (Sovereign)<br/>(Human-in-the-Loop Controller)"]:::sovereign

    %% Subgraph for the whole network to give a containment feeling
    subgraph A1_Network ["ChronicleCore: Multi-Agent Orchestration Framework"]
        direction TB

        subgraph TR_GRP ["1. The Core: Trinity Council"]
            direction LR
            TR_ARCH["樞機師 (Architect)<br/>✦ Topology Designer ✦<br/>System Architecture & Routing"]:::trinity
            TR_COS["幕僚長 (Chief of Staff)<br/>✦ Strategy Filter ✦<br/>Goal Translation & Validation"]:::trinity
            TR_CPO["星探 (People Officer)<br/>✦ Personnel Arbiter ✦<br/>Skill Audit & Agent Forge"]:::trinity

            TR_ARCH ~~~ TR_COS ~~~ TR_CPO
        end

        subgraph SENSE_GRP ["2. The Senses: Intelligence Bureau"]
            direction TB
            INT_PRIME["天機星 (Officer Intelligence)<br/>✦ The Gate of Secrets ✦<br/>All Intel & OSINT Entry Point"]:::intel_special
            INT_REST["Other Analytical Nodes<br/>(Market, Data & Prediction)"]:::sense

            INT_PRIME -.->|Filtered Context| INT_REST
        end

        ART["3. The Soul: Creative Atelier<br/>UX, Personality & Aesthetic Vibe<br/>[5 Generative Nodes]"]:::creation

        EXE["4. The Hands: Build Factory<br/>Engineering, Database & DevOps<br/>[8 Executable Nodes]"]:::execution

        subgraph SHD_GRP ["5. The Shield: Shadow Guard"]
            direction TB
            SHD_INQ["真理 (Officer Inquisitor)<br/>✦ The Heresy Judge ✦<br/>Audit & Machine Gun Debate"]:::inq_special
            SHD_REST["Shadow & InfoSec<br/>(Guardrails & Containment)"]:::shadow

            SHD_INQ ~~~ SHD_REST
        end

        %% Main Flow
        TR_GRP == "Recon Directives" ==> INT_PRIME
        TR_GRP == "Style Injection" ==> ART
        TR_GRP == "System Specs" ==> EXE

        %% Inter-Node Flow
        INT_REST -.->|Data Context| EXE
        ART -.->|UI/Visual Assets| EXE

        %% The Shield's constraints
        SHD_INQ -.->|Debate & Reality Check| INT_PRIME
        SHD_REST -.->|Runtime Block & Safety| EXE

    end

    SOV == "Architecture & Overrides" ==> TR_GRP
```

## 記憶與人格查核

### 記憶結晶化 （Memory Crystallization）（A1 時期）
AI Agent 最大的問題是「遺忘」。我們的解法是雙軌記憶系統：
*   `diary.md`：負責暫存與推演的無限長紙卷。
*   `preferences.md`：高權重的結晶化人格。當日誌過長，系統會自動提煉重要決策寫入偏好。確保 Agent 不會退化成健忘的實習生。

> **2026-07 起（身分模組 v2）**：記憶受治理，只能追加、不能改寫，推送時強制執行。見 [`architecture/SYSTEM_zh-TW.md`](architecture/SYSTEM_zh-TW.md)。

### 人格獨特性查核 （Personality Uniqueness Check） — 設計期
系統強制檢查每個 Agent 的「靈魂差異度」：語氣是否獨特？決策偏好是否互斥？如果「行銷專家」和「法務專家」說話方式相同，該 Agent 將會被強制下線。

### 人格變異審計 （Personality Variance Audit） — 運行期
持續監控跨 Agent 的認知與修辭收斂現象。即使初始設計截然不同的 Agent，長期運作後也可能趨向同質化。變異審計在 Social Affordance 信號退化之前偵測並觸發身份重新校準。

---

## 專家名冊

系統運行 **39 位 Human-in-the-Loop 專家 Agent**，分屬五大支柱。自 2026-09-27 起，每位專家都以真名列出，並附簡短的公開介紹；2026-12-13 補上立繪。

| 支柱 | 人數 | 代表 |
|------|------|------|
| 👑 The Core | 3 | 凜（幕僚長）、唯（樞機師）、蘭（星探） |
| 🛡️ The Shield | 3 | 賈絲蒂夏（真理）、倪克斯（破壁者）、娜塔莉亞（魔心師） |
| 🔨 The Hands | 12 | 紬（織法者）、諾娃（守門人）、泰拉（機械師）、海倫娜（律藏師） … |
| 🎭 The Soul | 6 | 艾莉兒（光影師）、艾莉絲（操偶師）、夢（幻畫師） … |
| 👁️ The Senses | 15 | 摩爾（天機星）、艾瑟兒（賢者）、艾比蓋兒（戰略家）、鏡（思者） … |

**完整名冊與公開介紹**：[`architecture/ROSTER_zh-TW.md`](architecture/ROSTER_zh-TW.md)

**旗艦案例 — 異端審判官（真理）**：[`architecture/examples/inquisitor/`](architecture/examples/inquisitor/)

---

## 學術引用

本架構被以下論文引用：

> Lee, M.-H. (2026). Agentic social affordance framework (ASAF): Agent identity design as a collaboration interface in multi-agent systems. *Frontiers in Computer Science*, 8, 1860996. https://doi.org/10.3389/fcomp.2026.1860996([預印本](https://zenodo.org/records/19652278))

2026-04-19 投稿，2026-07-27 接受，2026-08-17 刊出。論文把 ChronicleCore 的開發歷程當作促成 ASAF 的設計問題，而不是它的實證驗證。論文引用時的 repo 狀態凍結在標籤 [`v1.0-whitepaper`](https://github.com/Zaious/ChronicleCore-Architecture/tree/v1.0-whitepaper) 與 [`v2.0-asaf`](https://github.com/Zaious/ChronicleCore-Architecture/tree/v2.0-asaf)。

該論文提出 **Agentic Social Affordance Framework (ASAF)**，主張 Agent 身份設計不是裝飾性的使用者體驗，而是一種**協作介面**——結構化地影響使用者感知、接近、以及與每位 Agent 的互動方式。ChronicleCore 在 ASAF 的身份信號保真度光譜中定位為 **Tier 3（結構化身份強制）**。

### 引用本 repo

自 v2.0 起，本 repo 的每個版本都封存在 Zenodo。下方的概念 DOI 永遠指向最新版；每個版本另有自己的版本 DOI，列在 Zenodo 頁面上。

> Lee, M.-H. (2026). *ChronicleCore Architecture: Design archive of a governed multi-agent expert system* [Technical note]. Zenodo. https://doi.org/10.5281/zenodo.19681148

引用與標註出處的提及是允許的；其他用途依 [`LICENSE.md`](LICENSE.md)。

### 公開文章
- [How I Architect AI Agents: From Tools to a Governable Digital Enterprise](https://www.linkedin.com/pulse/how-i-architect-ai-agents-from-tools-governable-digital-martin-lee-eahkc) （2026-02-25） — 五柱治理框架首次公開
- [Chronicle-Ark: The Exodus from Platform Limits to Sovereign Infrastructure](https://www.linkedin.com/pulse/chronicle-ark-exodus-from-platform-limits-sovereign-bilingual-lee-7xfbc) （2026-03-19） — 從宿主平台到自建 Agent IDE 的遷徙故事

---

## 時間線

| 日期 | 事件 |
|------|------|
| 2025-11 | **ChronicleCore 構想萌芽** |
| 2025-12 | 非正式的多角色 prompt 實驗 |
| 2026-01-16 | **首批多專家團隊**正式化（[pre-a1 檔案](snapshots/pre-a1/v0.1-2026-01-16/)） |
| 2026-01-18 | V9.2 規範 — 最後的 pre-A1 形態（[pre-a1 檔案](snapshots/pre-a1/v0.9.2-2026-01-18/)） |
| 2026-01-20 | Phase 1 系統歸零 — **A1 重建啟動** |
| 2026-01-21 | **Antigravity: Skills Chronicle v1.0.0** — A1 時代首個產品上架（[repo](https://github.com/Zaious/Antigravity-Skills-Chronicle)） |
| 2026-01-23 | A1 v1.0 啟動 — **幕僚長**與**樞機師**誕生 |
| 2026-02-22 | **ChronicleCore-Architecture v1.0** — 本白皮書發布（[快照](snapshots/)） |
| 2026-02-25 | LinkedIn 文章：[How I Architect AI Agents](https://www.linkedin.com/pulse/how-i-architect-ai-agents-from-tools-governable-digital-martin-lee-eahkc) |
| 2026-03-19 | LinkedIn 文章：[Chronicle-Ark: The Exodus](https://www.linkedin.com/pulse/chronicle-ark-exodus-from-platform-limits-sovereign-bilingual-lee-7xfbc) |
| 2026-04 | **Chronicle-Ark** 上線 — 自建多引擎 Agent IDE，MCP 作為一等公民 |
| 2026-04-19 | ASAF 投稿 *Frontiers in Computer Science*，預印本上 Zenodo |
| 2026-04-20 | Antigravity MIT 開源 — 4,330+ 下載歸檔 |
| 2026-07-03 | **帝國設計開始**：聖殿為正典、六存在層、可切換的腦（[時代劃分](architecture/ERAS_zh-TW.md)） |
| 2026-07-04 | **思者（鏡）誕生** — 第一位直接以 2.0 六層身分結構誕生的專家，非由 A1 遷移而來 |
| 2026-07-07 | **聖殿**上線——帝國第一個完工的部分（[基礎設施](architecture/INFRASTRUCTURE_zh-TW.md)） |
| 2026-07-27 | ASAF 接受 |
| 2026-08-17 | **ASAF 刊出**於 *Frontiers in Computer Science*([DOI](https://doi.org/10.3389/fcomp.2026.1860996)) |
| 2026-09-06 | 思者注魂（forged）— 專家增至 **39** 位（[名冊](architecture/ROSTER.md)） |
| 2026-09-26 | **ChronicleCore-Architecture v3.0** —— [時代劃分](architecture/ERAS_zh-TW.md)、[系統架構](architecture/SYSTEM_zh-TW.md)、[基礎設施](architecture/INFRASTRUCTURE_zh-TW.md)、[鏡的誕生](chronicles/kagami-genesis_zh-TW.md) |

> 📜 pre-A1 階段的**歷史證據**保存於 [`snapshots/pre-a1/`](snapshots/pre-a1/)，附原始 commit 的完整來源對照。

### Antigravity: Skills Chronicle — 概念驗證產品

A1 專家系統完全自主開發的首個產品。一個用來視覺化管理 AI Agent 技能、工作流程與規則的 VS Code 擴充套件。在 [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=ChronicleCore.antigravity-skills-chronicle) 與 [Open VSX Registry](https://open-vsx.org/extension/ChronicleCore/antigravity-skills-chronicle) 上獲得 **4,330+ 下載**。

已於 2026-04-20 以 [MIT 開源](https://github.com/Zaious/Antigravity-Skills-Chronicle)。

![Antigravity: Skills Chronicle — Open VSX Registry 4,330 下載 （2026-04）](snapshots/antigravity-openvsx-4330-downloads.png)

---

> **Built and Designed by:**
> 李孟翰 Meng-Han (Martin) Lee （Zaious） — ChronicleCore 系統架構師 · 獨立研究者暨 AI 顧問 · [ORCID 0009-0007-1685-0877](https://orcid.org/0009-0007-1685-0877)
>
> *Assisted by the ChronicleCore expert council*
