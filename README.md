# Elton Chung

**IT Manager · Software Engineering · System Integration**  
**IT 主管 · 軟體工程 · 系統整合**

把實際需求，做成可使用、可維護的工具與作品。  
*Turning practical needs into useful, maintainable software.*

## 關於我 · About

我是一位在台灣、持續投入軟體實作的 IT 主管，專注系統開發與整合、軟體工程，以及團隊與專案管理。工作領域涵蓋金融科技與支付、雲端及資訊安全；工作之外，我也開發 iOS App、遊戲與日常工具，把想法帶進實際使用情境。

I'm a Taiwan-based IT manager who stays hands-on with software development. My work spans system integration, software engineering, and team and project management across fintech, payments, cloud, and information security. Outside of work, I build iOS apps, games, and practical tools.

我使用 AI 輔助開發來加快實作與迭代，同時重視需求釐清、測試、資料保護與文件。

I use AI-assisted development to accelerate implementation and iteration, while keeping requirements, testing, data protection, and documentation part of the process.

## 專業與技術 · Expertise & Toolkit

| 領域 · Area | 技術與實務 · Technologies & Practice |
| --- | --- |
| 原生 App 與遊戲 · Native Apps & Games | Swift · SwiftUI · SpriteKit · SwiftData · Core Location |
| 網頁與工具 · Web & Utilities | PHP / Laravel · React · TypeScript · Python · PowerShell / WPF |
| 系統整合與交付 · Integration & Delivery | Linux · Docker · CI/CD · AWS · GCP |
| 管理與治理 · Management & Governance | Team & Project Management · Information Security · PMP · ISO 27001 |

## 旗艦作品 · Featured Projects

### [Slow Journey｜旅行探索遊戲 · Travel Exploration Game](https://github.com/eltonchung/slow-journey-showcase)

`iOS` `Swift` `SpriteKit` `SwiftUI` · **開發中展示 / In-development showcase**

散步、攝影與旅行手帳結合的原生 iOS 遊戲。探索山城、海港與森林，透過觀察、交談與拍照推進故事，並保存跨章節的照片與旅程紀錄；目前前三章已接入可玩流程。

A native iOS exploration game built around walking, photography, and travel journaling. Discover stories across mountain towns, harbors, and forests, with photos and progress preserved between chapters. The first three chapters are playable; development is ongoing.

[![Slow Journey 森林探索：iPhone 模擬器實際遊戲畫面 / Actual forest exploration gameplay in the iPhone simulator](https://raw.githubusercontent.com/eltonchung/slow-journey-showcase/main/media/forest-exploration.png)](https://github.com/eltonchung/slow-journey-showcase)

*2026-10-01 iPhone 模擬器實際操作畫面。 / Captured in the iPhone simulator on October 1, 2026.*

[作品與功能 / Explore](https://github.com/eltonchung/slow-journey-showcase) · [更多畫面 / Gallery](https://github.com/eltonchung/slow-journey-showcase/blob/main/GALLERY.md) · [技術架構 / Architecture](https://github.com/eltonchung/slow-journey-showcase/blob/main/ARCHITECTURE.md)

---

### [雀山奇譚｜Taiwan Mahjong](https://github.com/eltonchung/TaiwanMahjong-Showcase)

`iOS` `Swift` `SwiftUI` `XCTest` `Xcode Cloud` · **[台灣 App Store 下載連結 / App Store Taiwan](https://apps.apple.com/tw/app/id6828071751)**

台灣首發，核准上架後即可免費下載。 / Free to download in Taiwan once approved and released.

我把台灣十六張麻將做成兩種單機玩法。牌局對戰讓玩家先在教學桌練吃碰，再和三位 AI 開桌選技能。六章劇情冒險則把牌局和 44 張分鏡串起來，離開後能接回同一句對白或同一手牌。為了讓 iPhone Duo 切換姿態時也能繼續操作，我用介面測試驗證摺疊前後的手牌、技能選擇和事件按鈕。

I built two modes for Taiwanese 16-tile mahjong. Players can learn at a guided table and play matches against three AI opponents, or follow a six-chapter story told through 44 illustrated panels. Players can resume mid-hand or mid-dialogue. On the iPhone Duo simulator, I tested folding and unfolding the table while a skill or event choice was still open.

2026-12-19 · 1.0 · 修訂 204。我把「三打追色」的出牌進度與比賽分數分開保存，讓玩家能從中斷的那一手繼續挑戰。換牌可先看再決定，分數只用於比賽排名與戰報。180 項 Swift 測試、32 項腳本測試與 353 項 iOS 整合測試通過，涵蓋舊存檔升級與重複操作。

I separated the three-discard suit challenge from match scoring so players can resume a challenge mid-hand. They can also preview both tiles before deciding on a free exchange. All 565 automated tests passed, including checks for older saves and repeated actions. The game works offline with no ads or in-app purchases.

[![第三章與田中練牌的分鏡 / A conversation with Tanaka in chapter three](https://raw.githubusercontent.com/eltonchung/TaiwanMahjong-Showcase/main/media/story-chapter-three.jpg)](https://github.com/eltonchung/TaiwanMahjong-Showcase/blob/main/GALLERY.md)

*iPhone 17 Pro 模擬器實際畫面，修訂 20261201.202。 / Captured on the iPhone 17 Pro simulator, revision 20261201.202.*

[27 秒遊戲預覽（無聲） / Gameplay preview](https://github.com/eltonchung/TaiwanMahjong-Showcase/blob/main/media/gameplay-preview.mp4) · [作品與玩法 / Explore](https://github.com/eltonchung/TaiwanMahjong-Showcase) · [畫面與影片 / Gallery](https://github.com/eltonchung/TaiwanMahjong-Showcase/blob/main/GALLERY.md) · [技術架構 / Architecture](https://github.com/eltonchung/TaiwanMahjong-Showcase/blob/main/ARCHITECTURE.md) · [本版驗證 / Testing](https://github.com/eltonchung/TaiwanMahjong-Showcase/blob/main/QUALITY.md)

---

### [OpenPlanTeam｜專案規劃工作台 · Project Planning Workspace](https://github.com/eltonchung/OpenPlanTeam-Showcase)

`React` `TypeScript` `Zustand` `Vite` · **本機試行版展示 / Local-trial showcase**

以 OpenPlan 為基礎延伸開發的瀏覽器專案規劃工具，整合甘特圖、任務看板、資源負載、基準比較與交接報告。加入繁體中文工作流程、匯入驗證與報表功能，讓時程、資源衝突及交接資訊更容易掌握；並非即時多人協作服務。

A browser-based planning tool extended from OpenPlan, combining Gantt scheduling, task boards, resource workloads, baseline comparisons, and handoff reports. It adds Traditional Chinese workflows, import validation, and reporting. It runs locally in the browser, not as a real-time collaboration service.

[![OpenPlanTeam 甘特圖：含任務階層、相依關係與基準線的實際介面 / Actual OpenPlanTeam Gantt interface with task hierarchy, dependencies, and baseline bars](https://raw.githubusercontent.com/eltonchung/OpenPlanTeam-Showcase/main/docs/screenshots/01-gantt.png)](https://github.com/eltonchung/OpenPlanTeam-Showcase)

*實際程式截圖，採用完全虛構的 Atlas Portal 示範專案。 / Actual application capture using the entirely fictional Atlas Portal project.*

基於 **MNS Baanu** 的 [OpenPlan](https://github.com/MNSBaanu/OpenPlan) 延伸開發，保留原作來源與授權聲明。 / Built on **OpenPlan by MNS Baanu**, with upstream attribution and license notices retained.

[作品介紹 / Explore](https://github.com/eltonchung/OpenPlanTeam-Showcase) · [功能與畫面 / Feature Tour](https://github.com/eltonchung/OpenPlanTeam-Showcase/blob/main/docs/FEATURE-TOUR.md) · [公開範圍 / Public Scope](https://github.com/eltonchung/OpenPlanTeam-Showcase/blob/main/docs/PUBLIC-SCOPE.md)

## 工具與自動化 · Tools & Automation

### [AI Control Center｜本機 AI 工具管理 · Local AI Tool Manager](https://github.com/eltonchung/ai-control-center)

`Windows` `PowerShell` `WPF` `Python` · **原始碼與操作文件 / Source & documentation**

將 Ollama、Open WebUI、Hermes Desktop、ComfyUI 與 Tailscale 集中到同一個管理入口。依各工具的支援範圍提供狀態檢查、啟停、版本維護與備份復原流程，減少本機 AI 環境的維護負擔。

A Windows control panel for Ollama, Open WebUI, Hermes Desktop, ComfyUI, and Tailscale. It brings service checks, start/stop controls, version maintenance, and supported backup and recovery workflows into one place.

[![AI Control Center：本機 AI 工具管理概念架構圖 / AI Control Center: conceptual architecture for local AI tool management](assets/ai-control-center-overview.svg)](https://github.com/eltonchung/ai-control-center)

*本機 AI 主控台與整合工具的概念架構圖。 / Conceptual architecture of the local AI control panel and its integrated tools.*

[專案與文件 / Repository](https://github.com/eltonchung/ai-control-center) · [操作說明 / User Guide](https://github.com/eltonchung/ai-control-center/blob/main/docs/USER-GUIDE.md)

---

### [Boardmarks｜書籤工作台 · Bookmark Workspace](https://github.com/eltonchung/boardmarks)

`React` `TypeScript` `Vite` `Chrome Manifest V3` · **原始碼與安裝指南 / Source & installation guide**

以 Chrome 原生書籤為基礎的新分頁擴充功能，將工作空間、分類收藏與開啟中的分頁放在同一個畫面。支援拖曳、全域搜尋、整個視窗收藏與 Toby 匯入，讓整理好的資料能在下次工作時接著使用。

A Chrome new-tab extension built on native bookmarks. Organize workspaces, collections, and open tabs in one view, with drag-and-drop, global search, window saving, and Toby imports to help you pick up where you left off.

[![Boardmarks 書籤工作台：深色介面與工作空間、收藏、分頁 / Boardmarks dark interface with workspaces, collections, and open tabs](https://raw.githubusercontent.com/eltonchung/boardmarks/main/docs/compact-header-1.0.9.png)](https://github.com/eltonchung/boardmarks)

*1.0.9 示範資料畫面。 / Demo-data capture from version 1.0.9.*

[專案介紹 / Repository](https://github.com/eltonchung/boardmarks) · [安裝指南 / Installation](https://github.com/eltonchung/boardmarks/blob/main/docs/INSTALL.md)

---

### [Redmine Hours Helper｜工時補填助手](https://github.com/eltonchung/redmine-hours-helper)

`Python` `Tkinter` `REST API` `GUI + CLI` · **MIT 授權 / MIT licensed**

先預覽每日已填工時與目標差額，確認後再補登到指定議題。桌面與命令列共用邏輯，包含寫入前重新查詢、日期規則及進度回饋，讓重複行政操作有明確的檢查步驟。

A desktop and command-line helper that previews daily Redmine time-entry gaps before submitting confirmed entries to a selected issue. Shared logic, pre-write rechecks, calendar rules, and progress feedback make repetitive administration easier to review.

[![Redmine Hours Helper 桌面介面：離線虛構資料示範 / Redmine Hours Helper desktop interface with synthetic offline data](https://raw.githubusercontent.com/eltonchung/redmine-hours-helper/main/docs/gui-demo.png)](https://github.com/eltonchung/redmine-hours-helper)

*離線虛構資料示範。只應登錄實際工作且符合組織規則的工時。 / Synthetic offline demo. Record only actual work in accordance with your organization's rules.*

[專案與操作方式 / Repository & Usage](https://github.com/eltonchung/redmine-hours-helper) · [授權 / License](https://github.com/eltonchung/redmine-hours-helper/blob/main/LICENSE)

---

### [iBeaconLog｜iBeacon 進出紀錄工具 · Entry & Exit Logger](https://github.com/eltonchung/BeaconLogger-Showcase)

`iOS` `SwiftUI` `SwiftData` `Core Location` · **產品與技術展示 / Product & engineering showcase**

iBeaconLog 將具名 iBeacon 的進出紀錄保存在 iPhone 本機，支援本機通知與防重複冷卻。1.2 版在 iPhone Duo 展開時並排顯示監控狀態與紀錄清單，收合回到單欄後，仍保留篩選條件與已勾選的紀錄。

iBeaconLog records arrivals and departures for named beacons on the iPhone, with local notifications and a cooldown to reduce duplicate entries. In version 1.2, the SwiftUI log places monitoring status beside the event list on an unfolded iPhone Duo. Folding back to one column preserves the active filter and selected entries.

[![iPhone Duo 展開時，左側顯示監控狀態、右側列出進出紀錄 / Monitoring status and the event log side by side on an unfolded iPhone Duo](https://raw.githubusercontent.com/eltonchung/BeaconLogger-Showcase/main/assets/iphone-duo-open.png)](https://github.com/eltonchung/BeaconLogger-Showcase)

*取自 iPhone Duo 模擬器的展開畫面，使用範例進出紀錄。 / Captured on the unfolded iPhone Duo simulator with sample entries.*

[App Store](https://apps.apple.com/tw/app/ibeaconlog/id6793816179) · [操作示範 / Demo GIF](https://github.com/eltonchung/BeaconLogger-Showcase/blob/main/assets/iphone-duo-demo.gif) · [功能與技術展示 / Product & Engineering Showcase](https://github.com/eltonchung/BeaconLogger-Showcase)

## 目前關注 · Current Focus

**AI Agents · Local LLMs · Automation · AI-assisted Development**

探索如何把本機模型、AI 代理與自動化接入實際工作流程，從可驗證的小工具開始，逐步改善開發、維運與日常操作。

Exploring how local models, AI agents, and automation fit into real workflows—starting with small, verifiable tools for development, operations, and everyday tasks.

---

### 關於公開內容 · About the Public Repositories

Showcase 儲存庫以作品畫面與技術說明為主，不代表提供完整原始碼或可執行版本。其他專案的使用與散布權利，請依各儲存庫授權說明確認；公開可閱讀不等於所有內容皆採開源授權。

Showcase repositories focus on product visuals and engineering notes; they do not necessarily include full source code or a runnable application. Check each repository's license for usage and redistribution terms. Publicly viewable does not automatically mean open source.
