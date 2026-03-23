# TODO.md

> Agent 工作入口。[ ] 未開始 / [~] 進行中 / [R] 待審核 / [x] 已完成 / [-] 擱置
> 群組標題對應 PRD 功能 ID。任務全部 [x] → 更新 PRD 狀態為 ✅（目錄 + 章節兩處）。

## F001 3D 角色系統

- [ ] 初始化 Tauri 2 專案（React + TypeScript + Vite）
- [ ] 設定 tauri.conf.json：transparent, decorations=false, alwaysOnTop
- [ ] 設定前端 HTML/CSS 透明背景，WebGL canvas alpha
- [ ] 安裝 @react-three/fiber, @react-three/drei, @pixiv/three-vrm
- [ ] 建立 CharacterCanvas 元件（R3F Canvas with transparent bg）
- [ ] 建立 VRMModel 元件（載入 VRM 模型、MToon 材質、彈簧骨）
- [ ] 實作 idle 動畫循環（呼吸、眨眼）
- [ ] 實作滑鼠拖動角色移動（DragHandler）
- [ ] 實作點擊穿透（角色以外區域不擋滑鼠事件）
- [ ] 取得或製作一個測試用 VRM chibi 模型

## F002 表現系統

- [ ] 建立 ExpressionController：驅動 VRM BlendShape 表情切換
- [ ] 實作至少 8 種表情：開心、難過、驚訝、生氣、害羞、思考、睏、興奮
- [ ] 建立 AnimationController：管理動畫載入與播放
- [ ] 實作動畫狀態機（idle, walk, run, jump, sit, wave, fall, dance 轉場）
- [ ] 實作閒置隨機小動作系統（打哈欠、伸懶腰、東張西望）
- [ ] 暴露事件介面供外部觸發表情和動畫
- [ ] 取得或製作動畫素材（Mixamo retarget 到 VRM humanoid）

## F003 語音互動

- [ ] 實作麥克風錄音（Web Audio API）
- [ ] 整合 VAD 偵測語音開始/結束
- [ ] 整合 whisper-rs（Rust 端）進行本地 STT
- [ ] 建立 Tauri command 橋接前端音頻到 Rust STT
- [ ] 整合 TTS 引擎（VOICEVOX 或 Edge TTS）
- [ ] 實作 LipSync：分析 TTS 音頻驅動 VRM 嘴型 BlendShape
- [ ] 實作 Push-to-talk 快捷鍵
- [ ] 實作文字輸入備用模式（TextInput 元件）

## F004 角色個性系統

- [ ] 定義角色 YAML config schema（name, personality_type, speaking_style, relationship, catchphrases, language, voice_pack, vrm_model）
- [ ] 實作 YAML config 載入器（Rust 端 serde_yaml）
- [ ] 建立至少一組預設角色 preset
- [ ] 實作 preset 切換功能
- [ ] config 變更後即時生效（不需重啟）

## F005 AI 對話引擎

- [ ] 建立 ai-provider 抽象介面（TypeScript）
- [ ] 實作 OpenAI provider
- [ ] 建立 prompt-builder：組裝基礎指令 + 角色個性 + 記憶 + 環境狀態
- [ ] 定義 LLM 回應結構化 JSON schema：{ text, emotion, action, intensity }
- [ ] 實作 emotion-parser：解析回應並驅動表現系統
- [ ] 對話歷史存入 SQLite（messages 表）
- [ ] SQLite 初始化 + migration（tauri-plugin-sql）
- [ ] API 錯誤處理：失敗時角色顯示困惑表情 + 友善提示

## F006 記憶系統

- [ ] 建立 memories 表（category, content, importance, last_referenced）
- [ ] 最近 20 則訊息自動帶入 LLM context
- [ ] 實作記憶抽取：每 N 則訊息讓 LLM 抽取關鍵事實
- [ ] 實作記憶檢索：keyword matching 找相關長期記憶
- [ ] 將檢索到的記憶注入 prompt context

## F007 環境感知

- [ ] 整合 active-win-pos-rs（Rust 端）偵測前景視窗
- [ ] 建立程序名到活動類別的映射表
- [ ] 整合 sysinfo crate 監控 CPU / 記憶體 / 電量
- [ ] 建立時段判斷邏輯（深夜、工作時間等）
- [ ] 實作主動反應系統：環境變化時觸發角色反應
- [ ] 實作冷卻機制（同類反應間隔至少 5 分鐘）
- [ ] 將環境狀態透過 Tauri event 傳送到前端
- [ ] 實作桌面走動動畫（角色在螢幕邊界內隨機移動）

## F008 小遊戲互動

- [ ] 設計猜拳遊戲 UI 與互動流程
- [ ] 實作猜拳遊戲邏輯
- [ ] 遊戲結果存入 game_results 表
- [ ] 遊戲結果觸發角色表情和語音反應
- [ ] 實作勝負統計查詢

## F009 插件系統

- [ ] 定義插件目錄結構：~/.companion/plugins/
- [ ] 實作啟動時插件目錄掃描（Rust 端）
- [ ] 實作角色插件載入（YAML + VRM）
- [ ] 實作語音包插件載入
- [ ] 實作 personality preset 插件載入
- [ ] 實作遊戲插件 iframe 沙盒 + message API
- [ ] 建立已安裝插件瀏覽 UI
