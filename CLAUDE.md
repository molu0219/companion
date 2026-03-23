# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## 常用指令

```bash
npm run dev        # 啟動 Tauri 開發模式（前端 + Rust 後端）
npm run build      # 生產建置
npm run lint       # ESLint 檢查
cargo tauri dev    # 直接用 cargo 啟動開發
cargo tauri build  # 生產建置桌面應用
```

## 技術棧

- **桌面框架**：Tauri 2（Rust 後端 + WebView 前端）
- **前端**：React + TypeScript + Vite
- **3D 渲染**：@react-three/fiber + @pixiv/three-vrm
- **狀態管理**：Zustand
- **儲存**：SQLite（tauri-plugin-sql）
- **STT**：whisper-rs（本地）
- **TTS**：VOICEVOX（預設）+ 可插拔
- **AI**：Provider-agnostic（OpenAI / Claude / Ollama）

## 架構說明

- Rust 後端負責：環境感知（視窗偵測、系統監控）、STT（whisper-rs）、SQLite 儲存、插件載入
- React 前端負責：3D 角色渲染（R3F + VRM）、UI（聊天氣泡、設定面板）、TTS 播放、動畫狀態機
- 前後端透過 Tauri commands 和 events 溝通
- LLM 回應格式：`{ text, emotion, action, intensity }`，驅動表情和動畫
- 角色個性透過 YAML config 定義，注入 LLM system prompt
- 詳細架構見 ARCHITECTURE.md

## 環境變數

| 變數 | 用途 |
|------|------|
| LLM_PROVIDER | AI 供應商（openai / claude / ollama） |
| LLM_API_KEY | LLM API 金鑰 |
| LLM_MODEL | 模型名稱 |
| ELEVENLABS_API_KEY | ElevenLabs TTS（可選） |

## 工作流程規範

> 核心原則：所有開發決策以 PRD 為唯一依據，沒有規格不得實作。

### 文件角色

| 文件 | 角色 | Agent 權限 |
|------|------|-----------|
| `PRD.md` | 功能規格 + 完成狀態快照 | 讀＋寫 |
| `TODO.md` | 實作任務清單 + 進度追蹤 | 讀＋寫 |
| `DECISION.md` | 跨 session 技術決策記錄 | 讀＋新增 |

### 啟動流程

1. 讀 TODO.md → 選群組：有 `[~]` 優先；否則選 F 編號最小含 `[ ]` 的群組
2. 讀 PRD 對應 F 編號章節 → 確認規格
3. 讀 DECISION.md 核心守則 + 對應 F 群組
4. 宣告「準備實作 FXXX」→ 等人類確認後執行

### 任務狀態

| PRD 狀態 | 意義 | TODO 對應 |
|---------|------|----------|
| `📋 待開發` | 規格已定，未開始 | 全部 `[ ]` |
| `🔄 進行中` | 部分任務完成 | 有 `[x]` 也有 `[ ]` |
| `✅ 已完成` | 實作並驗收 | 全部 `[x]` |
| `[-] 已移除` | 功能取消，ID 保留 | 群組整體 `[-]` |

TODO 任務標記：`[ ]` 未開始 / `[~]` 進行中 / `[R]` 待審核 / `[x]` 已完成 / `[-]` 擱置

### 執行規則

**開始任務**：標 `[~]`；若 PRD 為 `📋` → 改 `🔄`（目錄 + 章節標題兩處同步）

**API 驗證（涉及外部 API 的任務必做，寫 code 之前執行）**：
1. 讀 PRD「外部 API」表 + 該功能規格，確認預期的 request/response 結構
2. 實際呼叫 API（用 curl / fetch / MCP tool），取得真實 response
3. 比對：回傳欄位、資料型別、分頁方式、錯誤格式是否與 spec 一致
4. 若有差異 → `[PAUSE]`，列出差異並建議 PRD 修正方案，等人類確認後才繼續
5. 驗證通過 → 將確認結果記錄在 DECISION.md 對應 F 群組（欄位名、實際格式、注意事項）

**完成任務前必跑 Checklist**（全部確認才能標 `[R]`）：
- [ ] 對應 TODO 任務已標 `[x]`
- [ ] PRD 該功能驗收條件已打勾
- [ ] 若有下一個 Agent 應該知道的經驗（技術選擇、踩坑、困難解法）→ DECISION.md 已新增記錄
- [ ] 若群組全 `[x]` → PRD 目錄 + 章節標題兩處已改 `✅`
- [ ] git diff 確認沒有超出 PRD 範圍的改動

**[PAUSE] 暫停條件**（遇到以下任一情況，輸出 `[PAUSE]` 並說明原因，等人類回應後才繼續）：
- 需要安裝任何 npm 套件
- PRD 驗收條件有歧義，不確定「完成」長什麼樣子
- 發現規格與現有 code 矛盾
- 需要存取 PRD 未列出的外部 API
- API 實際回傳與 PRD spec 不符（欄位缺失、型別不同、格式差異）
- 需求有變動

不是暫停條件（可自行決定）：Tailwind class 選擇、函式拆分方式、變數命名

**DECISION.md 寫入判斷**：問自己「這件事是下一個 Agent 應該知道的嗎？」

寫：做了什麼技術選擇（為什麼選 A 不選 B）、遇到什麼困難（怎麼解決的）、踩了什麼坑（避免重蹈覆轍）、引入新依賴的原因、刻意不做某事的理由。
不寫：變數命名、元件拆分、照 PRD 直接實作、簡單 Bug 修復。

### 新功能 SOP（嚴格順序）

1. 人類提出需求（Agent 不得自行新增 F 編號）
2. Agent 草擬規格（使用者能做什麼 / 驗收條件 / 範圍限制），等人類確認
3. 確認後 → PRD 寫入（`📋`，目錄 + 章節）+ TODO 新增 `[ ]` 群組
4. 宣告「準備實作 FXXX」→ 等人類確認後執行

### 閱讀規範

- 禁止載入整份 PRD，只讀當前 F 編號章節
- DECISION.md：`核心守則` 每次必讀；`F 群組` 只讀當前對應；`跨功能` 需要時才讀
