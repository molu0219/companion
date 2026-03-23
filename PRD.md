# PRD.md — Companion

> 專案唯一事實來源。所有開發決策以本文件為依據，沒有規格不得實作。
> 功能狀態：📋 待開發 / 🔄 進行中 / ✅ 已完成 / [-] 已移除
> 功能 ID（F001、F002...）為專案級遞增，刪除功能不重排 ID。

## 目錄

| ID   | 功能名稱 | 狀態 |
|------|---------|------|
| F001 | 3D 角色系統 | 📋 待開發 |
| F002 | 表現系統 | 📋 待開發 |
| F003 | 語音互動 | 📋 待開發 |
| F004 | 角色個性系統 | 📋 待開發 |
| F005 | AI 對話引擎 | 📋 待開發 |
| F006 | 記憶系統 | 📋 待開發 |
| F007 | 環境感知 | 📋 待開發 |
| F008 | 小遊戲互動 | 📋 待開發 |
| F009 | 插件系統 | 📋 待開發 |

## 專案概述

**產品定位**：開源桌面 AI 陪伴角色，一個住在你桌面上的 3D Q版動漫角色，透過語音、表情、動畫與你互動。不是工具，是有個性、有記憶的夥伴。
**目標用戶**：想要桌面陪伴角色的開發者與動漫愛好者
**核心價值**：開源、可自訂角色個性、語音互動、社群驅動（角色模型/語音包/小遊戲均可社群貢獻）
**MVP 範圍**：Phase 1-2（F001 + F002 + F004 + F005），讓角色能站在桌面上、有動畫表情、能用文字對話
**不做的事**：不是生產力工具（不寫 code、不管排程），不是語音助手（不控制電腦、不開 app），重點是「陪伴感」和「角色魅力」

## 技術規格

### 技術棧
- **桌面框架**：Tauri 2（Rust 後端 + WebView 前端）
- **3D 渲染**：React Three Fiber + @pixiv/three-vrm
- **前端框架**：React + TypeScript
- **狀態管理**：Zustand
- **打包工具**：Vite
- **儲存**：SQLite（tauri-plugin-sql）
- **STT**：whisper-rs（本地 Whisper）
- **TTS**：VOICEVOX（預設）+ 可插拔（ElevenLabs / Azure）
- **AI 對話**：Provider-agnostic（OpenAI / Claude / Ollama）

### 外部 API
| 來源 | 用途 | 認證方式（env var） |
|------|------|-------------------|
| OpenAI / Claude / Ollama | AI 對話回應 | LLM_API_KEY |
| ElevenLabs（可選） | 高品質 TTS | ELEVENLABS_API_KEY |

### 資料庫 Schema
| 表名 | 用途 | 關鍵欄位 |
|------|------|---------|
| messages | 對話歷史 | role, content, emotion, timestamp |
| memories | 長期記憶 | category, content, importance |
| character_state | 角色狀態 | key, value |
| game_results | 遊戲記錄 | game_type, result, timestamp |

### 環境變數
| 變數名稱 | 用途 | 必填 |
|---------|------|------|
| LLM_PROVIDER | AI 供應商（openai / claude / ollama） | 是 |
| LLM_API_KEY | LLM API 金鑰 | 是（Ollama 除外） |
| LLM_MODEL | 使用的模型名稱 | 否（有預設值） |
| ELEVENLABS_API_KEY | ElevenLabs TTS | 否 |

## 功能架構

### 模組總覽

| 模組 | 職責 | 對應功能 |
|------|------|---------|
| Character Renderer | 3D 角色載入、渲染、拖動 | F001 |
| Expression & Animation | 表情切換、動畫狀態機 | F002 |
| Voice Pipeline | STT + TTS + 嘴型同步 | F003 |
| Personality Engine | YAML config 載入、角色 preset 切換 | F004 |
| AI Conversation | LLM 呼叫、prompt 組裝、情緒解析 | F005 |
| Memory Store | 對話歷史、長期記憶抽取與檢索 | F006 |
| Environment Sensor | 前景視窗偵測、系統狀態監控 | F007 |
| Mini Games | 小遊戲邏輯、結果影響角色反應 | F008 |
| Plugin Loader | 插件目錄掃描、載入、安全沙盒 | F009 |

### 模組關係

```
Environment Sensor ──> AI Conversation <── Voice Pipeline (STT)
                            |
                   Personality Engine
                   Memory Store
                            |
                            v
                   AI Response { text, emotion, action }
                            |
              +-------------+-------------+
              v             v             v
    Voice Pipeline    Expression &    Character
      (TTS)          Animation        Renderer
              |             |             |
              v             v             v
         語音輸出      表情/動畫切換   3D 角色顯示
```

### 資料流

1. 使用者語音/文字輸入 → STT 轉文字
2. prompt-builder 組裝：角色個性(YAML) + 記憶上下文 + 環境狀態 + 使用者訊息
3. LLM 回應結構化 JSON：`{ text, emotion, action, intensity }`
4. 分流：text → TTS 語音 → LipSync 嘴型；emotion → 表情切換；action → 動畫播放
5. 對話存入 SQLite，定期抽取長期記憶

---

## 功能規格

### F001 3D 角色系統 `📋 待開發`

**使用者能做什麼**：看到一個 Q版 3D 角色浮在桌面上，角色會自主走動閒晃，可以用滑鼠拖動角色到任意位置。

**驗收條件**：
- [ ] Tauri 透明無框視窗，角色浮在桌面上，桌面可透視
- [ ] 載入 VRM 模型並正確渲染（MToon 材質、彈簧骨物理）
- [ ] 角色有基本 idle 動畫循環（呼吸、眨眼）
- [ ] 滑鼠可拖動角色移動位置
- [ ] 視窗 always-on-top，點擊穿透（角色以外區域不擋滑鼠）

**範圍限制**：不含走動動畫（F007 才做），不含表情系統（F002）

---

### F002 表現系統 `📋 待開發`

**使用者能做什麼**：角色有豐富的表情和動畫，會根據對話情緒自動切換，閒置時做隨機小動作。

**驗收條件**：
- [ ] 表情系統：開心、難過、驚訝、生氣、害羞、思考、睏、興奮（至少 8 種）
- [ ] 動畫系統：走路、跑步、跳躍、坐下、揮手、跌倒、跳舞（至少 7 種）
- [ ] 動畫狀態機管理轉場（不會出現動畫跳切）
- [ ] 閒置時隨機播放小動作（打哈欠、伸懶腰、東張西望）
- [ ] 表情和動畫可由外部事件觸發（供 F005 AI 回應驅動）

**範圍限制**：動畫素材來源（Mixamo retarget 或自製）為獨立決策，不在此功能規格內

---

### F003 語音互動 `📋 待開發`

**使用者能做什麼**：按住快捷鍵對角色說話，角色用語音回應並同步嘴型動畫。也可以切換到文字模式。

**驗收條件**：
- [ ] 麥克風錄音，VAD 偵測說話結束
- [ ] whisper-rs 本地語音轉文字（base 或 small 模型）
- [ ] TTS 語音合成（至少支援 VOICEVOX）
- [ ] 音頻驅動嘴型同步（VRM BlendShape A/I/U/E/O）
- [ ] Push-to-talk 快捷鍵
- [ ] 文字輸入作為備用模式

**範圍限制**：不含連續聆聽模式（MVP 只做 push-to-talk）

---

### F004 角色個性系統 `📋 待開發`

**使用者能做什麼**：透過 YAML config 自訂角色的名字、性格、說話風格、口頭禪、與使用者的關係。可在多組 preset 間切換。

**驗收條件**：
- [ ] YAML config 定義角色個性（name, personality_type, speaking_style, relationship, catchphrases, language, voice_pack, vrm_model）
- [ ] 載入 config 並注入 LLM system prompt
- [ ] 內建至少一組預設角色 preset
- [ ] 支援多組 preset 切換（設定 UI 或指令）
- [ ] config 變更後即時生效，不需重啟

**範圍限制**：不含角色成長系統（好感度、解鎖），待後續評估

---

### F005 AI 對話引擎 `📋 待開發`

**使用者能做什麼**：跟角色自然對話，角色會根據設定的個性回應，回應附帶情緒和動作指令驅動表現系統。

**驗收條件**：
- [ ] Provider-agnostic LLM 整合（至少支援 OpenAI API）
- [ ] prompt-builder 組裝：基礎指令 + 角色個性 + 記憶上下文 + 環境狀態
- [ ] LLM 回應結構化 JSON：{ text, emotion, action, intensity }
- [ ] emotion-parser 解析回應並驅動 F002 表現系統
- [ ] 對話歷史存入 SQLite
- [ ] 錯誤處理：API 失敗時角色顯示困惑表情 + 友善提示

**範圍限制**：MVP 先接 OpenAI，Claude / Ollama 後續擴充

---

### F006 記憶系統 `📋 待開發`

**使用者能做什麼**：角色記得所有對話，能引用過去聊過的話題，長期互動讓關係感加深。

**驗收條件**：
- [ ] 對話歷史持久化（SQLite messages 表）
- [ ] 最近 20 則訊息自動帶入 LLM context
- [ ] 定期記憶抽取：每 N 則訊息讓 LLM 抽取關鍵事實存入 memories 表
- [ ] 建構 context 時檢索相關長期記憶（keyword matching）
- [ ] 角色能自然引用過去對話（「你上次不是說...」）

**範圍限制**：不含 embedding 向量搜尋（MVP 用 keyword matching），不含記憶遺忘機制

---

### F007 環境感知 `📋 待開發`

**使用者能做什麼**：角色能感知你在幹嘛（看 YouTube、寫 code、打遊戲），會根據情境主動反應。深夜提醒你睡覺，CPU 過熱會擦汗。

**驗收條件**：
- [ ] 偵測前景視窗（程式名 + 視窗標題），每 3-5 秒輪詢
- [ ] 程序名映射到活動類別（browser / coding / gaming / music / video / idle）
- [ ] 偵測系統狀態（CPU 使用率、電量、時段）
- [ ] 主動反應系統：環境變化時角色產生對應反應
- [ ] 冷卻機制：同一類反應至少間隔 5 分鐘
- [ ] 桌面走動動畫（角色在桌面邊界內隨機走動）

**範圍限制**：不偵測螢幕內容（只看視窗標題和程序名）

---

### F008 小遊戲互動 `📋 待開發`

**使用者能做什麼**：跟角色玩簡單小遊戲，遊戲結果影響角色反應（贏了開心、輸了不服）。

**驗收條件**：
- [ ] 內建至少一個小遊戲（猜拳）
- [ ] 遊戲結果存入 game_results 表
- [ ] 遊戲結果觸發角色對應表情和語音反應
- [ ] 遊戲勝負統計可查詢
- [ ] 遊戲 UI 與角色同時顯示

**範圍限制**：MVP 只做猜拳，其他遊戲透過插件系統擴充

---

### F009 插件系統 `📋 待開發`

**使用者能做什麼**：從社群下載並安裝新的角色模型、語音包、角色 preset、小遊戲模組。

**驗收條件**：
- [ ] 插件目錄結構：~/.companion/plugins/{characters, voice-packs, games, personality-presets}
- [ ] 啟動時掃描並載入插件目錄
- [ ] 角色/語音/preset 插件為純資料（YAML + 素材），不執行程式碼
- [ ] 遊戲插件在 iframe 沙盒中運行，僅透過 message API 互動
- [ ] 設定 UI 中可瀏覽已安裝的插件

**範圍限制**：不含線上插件商城（MVP 手動放檔案），不含插件自動更新

---

## 互動場景範例

| 使用者行為 | 角色反應 | 相關功能 |
|-----------|---------|---------|
| 打開電腦 | 揮手打招呼：「早安! 今天也要加油喔」 | F005, F002 |
| 很久沒互動 | 無聊地坐在角落嘆氣 | F002, F007 |
| 跟他聊天 | 根據內容切換表情，語音回應 | F003, F005, F002 |
| 拖動他 | 驚訝 → 被放下後整理自己 | F001, F002 |
| 玩猜拳贏了 | 不開心鼓腮/傲嬌回應 | F008, F002 |
| 說了感性的話 | 害羞臉紅 | F005, F002 |
| 長時間工作 | 主動提醒休息 | F007, F005 |
| 在聽 YouTube | 跟著節奏搖擺 | F007, F002 |
| 在打遊戲 | 站在旁邊興奮幫你加油 | F007, F002 |
| CPU 過熱 | 擦汗，表現出很熱的樣子 | F007, F002 |
| 深夜 2 點還在用電腦 | 打哈欠，拉你袖子叫你去睡 | F007, F005 |
