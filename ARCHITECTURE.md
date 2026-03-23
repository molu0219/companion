# Companion - 技術架構

## 技術選型

| 模塊 | 選擇 | 原因 |
|------|------|------|
| 桌面框架 | **Tauri 2** | 記憶體 30-50MB（Electron 要 200-300MB），Rust 後端直接存取 OS API，已有桌面寵物先例 |
| 3D 渲染 | **React Three Fiber + three-vrm** | VRM 是虛擬角色開放標準，內建表情/骨骼/彈簧骨，React 宣告式管理 3D 場景 |
| 狀態管理 | **Zustand** | 輕量，搭配 React 無樣板代碼 |
| 語音輸入 (STT) | **whisper-rs（本地）** | 隱私優先，免 API 費用，Rust 原生整合 |
| 語音輸出 (TTS) | **VOICEVOX（預設）+ 可插拔** | 動漫風格語音，開源免費，本地運行 |
| AI 對話 | **Provider-agnostic** | 使用者自選 LLM（OpenAI / Claude / Ollama），不綁定供應商 |
| 儲存 | **SQLite（tauri-plugin-sql）** | 官方插件，支援 migration，桌面應用首選 |
| 打包工具 | **Vite** | Tauri 2 預設，HMR 快 |
| 插件格式 | **檔案式（YAML + 資產）** | 簡單安全，資料型插件不執行程式碼 |

---

## 系統架構圖

```
+-------------------------------------------------------------------+
|  Tauri 2 Application                                              |
|                                                                   |
|  +-----------------------+     +-------------------------------+  |
|  |   Rust Backend        |     |   React Frontend              |  |
|  |                       |     |                               |  |
|  |  window_monitor.rs    |---->|   CharacterCanvas (R3F)       |  |
|  |  (active window)      |     |     VRMModel                  |  |
|  |                       |     |     AnimationController       |  |
|  |  system_monitor.rs    |---->|     ExpressionController      |  |
|  |  (CPU/battery/time)   |     |     LipSync                   |  |
|  |                       |     |     DragHandler                |  |
|  |  whisper.rs           |     |                               |  |
|  |  (STT local)          |<----|   VoiceInput (mic capture)    |  |
|  |                       |---->|   VoiceOutput (TTS playback)  |  |
|  |  ai.rs                |     |                               |  |
|  |  (LLM provider calls) |<--->|   ChatBubble / TextInput      |  |
|  |                       |     |                               |  |
|  |  storage.rs           |     |   MiniGameFrame (iframe)      |  |
|  |  (SQLite)             |     |   SettingsPanel               |  |
|  |                       |     |   PluginBrowser               |  |
|  |  plugins.rs           |     |                               |  |
|  |  (plugin loader)      |     |                               |  |
|  +-----------------------+     +-------------------------------+  |
|                                                                   |
+-------------------------------------------------------------------+
         |                                    |
         v                                    v
   +----------+                    +------------------+
   |  SQLite   |                    |  Plugin 目錄      |
   |  DB       |                    |  ~/.companion/   |
   +----------+                    +------------------+
```

---

## 語音互動流程

```
使用者說話
    |
    v
麥克風錄音 (Web Audio API)
    |
    v
VAD 偵測語音結束
    |
    v
whisper-rs 語音轉文字 (Rust 端本地處理)
    |
    v
prompt-builder 組裝 prompt
  = 基礎指令 + 角色個性(YAML) + 記憶上下文 + 環境狀態
    |
    v
LLM 回應（結構化）
  { text, emotion, action, intensity }
    |
    +---> ExpressionController 切換表情
    +---> AnimationController 播放動畫
    |
    v
TTS 合成語音 (VOICEVOX / ElevenLabs / Azure)
    |
    v
LipSync 分析音頻驅動嘴型
    |
    v
角色開口說話 + 表情 + 動作同步
```

---

## 環境感知系統

```rust
// Rust 端每 3-5 秒輪詢
active-win-pos-rs -> 取得前景視窗標題 + 程序名
sysinfo -> CPU 使用率、記憶體、電量
系統時鐘 -> 時段判斷

// 映射規則
"chrome.exe" / "firefox.exe"   -> "browser"
"Code.exe"                     -> "coding"
title 含 "YouTube"             -> "watching_video"
"spotify.exe"                  -> "music"
遊戲程序                       -> "gaming"

// 冷卻機制：同一類反應至少間隔 5 分鐘，避免洗版
```

---

## 角色個性設定（YAML config）

```yaml
# characters/tsundere-miku.yaml
name: "Miku"
personality_type: "tsundere"
speaking_style: "冷熱交替，常說「別誤會了」"
relationship: "childhood_friend"
catchphrases: ["別誤會了!", "才...才不是擔心你呢"]
language: "zh-TW"
voice_pack: "voicevox-zundamon"
vrm_model: "models/miku.vrm"
```

---

## 資料庫 Schema

```sql
-- 對話歷史
CREATE TABLE messages (
  id INTEGER PRIMARY KEY,
  role TEXT NOT NULL,            -- 'user' | 'assistant'
  content TEXT NOT NULL,
  emotion TEXT,
  timestamp DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 長期記憶（抽取的事實）
CREATE TABLE memories (
  id INTEGER PRIMARY KEY,
  category TEXT NOT NULL,        -- 'preference' | 'fact' | 'habit' | 'topic'
  content TEXT NOT NULL,
  importance REAL DEFAULT 0.5,
  last_referenced DATETIME,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- 角色狀態
CREATE TABLE character_state (
  key TEXT PRIMARY KEY,
  value TEXT NOT NULL
);

-- 遊戲記錄
CREATE TABLE game_results (
  id INTEGER PRIMARY KEY,
  game_type TEXT NOT NULL,
  result TEXT NOT NULL,           -- 'win' | 'lose' | 'draw'
  details TEXT,
  timestamp DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

## 插件系統

```
~/.companion/plugins/
  characters/           # 角色模型 + 個性設定
    custom-char/
      character.yaml
      model.vrm
      animations/
      thumbnail.png
  voice-packs/          # 語音包
    custom-voice/
      voice-pack.yaml
  games/                # 小遊戲（iframe 沙盒）
    custom-game/
      game.yaml
      index.html
      game.js
  personality-presets/   # 純個性設定（不含模型）
    cool-preset/
      preset.yaml
```

**安全模型**：角色/語音/preset 插件是純資料（YAML + 素材），不執行程式碼。遊戲插件在 iframe 沙盒中運行，只能透過定義好的 message API 跟角色互動。

---

## 專案目錄結構

```
companion/
  src-tauri/                        # Rust 後端
    src/
      main.rs
      commands/                     # Tauri command handlers
        environment.rs
        speech.rs
        ai.rs
        storage.rs
        plugins.rs
      services/                     # 核心服務
        window_monitor.rs
        system_monitor.rs
        whisper.rs
        memory.rs
    migrations/                     # SQLite migrations
    Cargo.toml
    tauri.conf.json

  src/                              # React 前端
    main.tsx
    App.tsx
    components/
      character/                    # 3D 角色相關
        CharacterCanvas.tsx
        VRMModel.tsx
        AnimationController.tsx
        ExpressionController.tsx
        LipSync.tsx
        DragHandler.tsx
      ui/                           # UI 元件
        ChatBubble.tsx
        TextInput.tsx
        MiniGameFrame.tsx
        SettingsPanel.tsx
        PluginBrowser.tsx
      voice/                        # 語音相關
        VoiceInput.tsx
        VoiceOutput.tsx
    hooks/
      useCharacter.ts
      useAI.ts
      useEnvironment.ts
      useMemory.ts
      useVoice.ts
      usePlugins.ts
    services/
      ai-provider.ts
      tts-provider.ts
      prompt-builder.ts
      emotion-parser.ts
      animation-state-machine.ts
    stores/                         # Zustand stores
      character-store.ts
      conversation-store.ts
      environment-store.ts
      settings-store.ts
    types/
      character.ts
      conversation.ts
      environment.ts
      plugin.ts
    assets/
      animations/
      models/

  characters/                       # 內建角色預設
    default/
      character.yaml
      model.vrm

  package.json
  tsconfig.json
  vite.config.ts
```

---

## MVP 開發順序

### Phase 1 - 角色站在桌面上
- Tauri 2 專案初始化，透明無框視窗
- 載入 VRM 模型，R3F 渲染
- Idle 動畫循環（呼吸、眨眼）
- 滑鼠拖動角色

### Phase 2 - 文字對話 + AI
- 點擊角色開啟聊天氣泡
- LLM 整合（先接 OpenAI API）
- 角色個性 config（YAML）
- 情緒驅動表情切換
- SQLite 對話歷史

### Phase 3 - 語音系統
- 麥克風錄音 + whisper-rs STT
- TTS 整合（VOICEVOX / Edge TTS）
- 音頻驅動嘴型同步
- 快捷鍵 Push-to-talk

### Phase 4 - 環境感知
- 前景視窗偵測
- 系統狀態監控
- 主動反應系統 + 冷卻機制
- 桌面走動動畫

### Phase 5 - 記憶 + 小遊戲 + 插件
- 長期記憶抽取與檢索
- 第一個小遊戲（猜拳）
- 插件目錄掃描與載入
- 設定 UI

---

## 參考資源

- [Tauri 桌面寵物範例 (CrabNebula)](https://crabnebula.dev/blog/building-a-desktop-pet-with-tauri/)
- [pixiv/three-vrm](https://github.com/pixiv/three-vrm) - VRM 模型載入與渲染
- [moeru-ai/airi](https://github.com/moeru-ai/airi) - 開源 AI 陪伴角色參考
- [active-win-pos-rs](https://github.com/dimusic/active-win-pos-rs) - 跨平台前景視窗偵測
- [whisper-rs](https://github.com/tazz4843/whisper-rs) - Whisper 本地 STT
- [VOICEVOX](https://voicevox.hiroshiba.jp/) - 開源動漫風格 TTS
