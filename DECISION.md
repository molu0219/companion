# DECISION.md

> 跨 session 經驗記錄。回答「為什麼程式碼長這樣？」和「之前踩過什麼坑？」，讓下一個 Agent 不重蹈覆轍。
> 讀取：核心守則每次必讀；F 群組只讀當前任務對應區塊；跨功能需要時才讀。
> 寫入判斷：這件事是下一個 Agent 應該知道的嗎？如果不記錄，他會重複踩坑或做出不同選擇嗎？是就寫。
> 不寫：變數命名、元件拆分、照 PRD 直接實作、簡單 Bug 修復。

## 核心守則

1. **桌面框架選 Tauri 2，不用 Electron**。記憶體 30-50MB vs 200-300MB，角色常駐桌面不能吃太多資源。Rust 後端可直接存取 OS API（視窗偵測、系統監控），不需 Node.js FFI。已有桌面寵物先例（CrabNebula koi-pond）。

2. **3D 角色用 VRM 格式 + three-vrm**。VRM 是 VTuber 社群的開放標準（基於 glTF 2.0），內建 BlendShape 表情、LookAt 眼球追蹤、SpringBone 彈簧骨物理。社群模型資源豐富（VRoid Studio 免費）。透過 @react-three/fiber 宣告式管理。

3. **AI 對話 provider-agnostic**。使用者自選 LLM（OpenAI / Claude / Ollama），不綁定供應商。抽象 AIProvider 介面，MVP 先做 OpenAI provider。

4. **語音本地優先**。STT 用 whisper-rs（whisper.cpp Rust bindings）本地運行，隱私優先、免 API 費用。TTS 預設 VOICEVOX（開源動漫風格語音），可選接 ElevenLabs / Azure。

5. **LLM 回應必須結構化**。回應格式 `{ text, emotion, action, intensity }`，emotion 驅動表情，action 驅動動畫。不是純文字回應。

6. **插件安全模型**。角色/語音/preset 插件是純資料（YAML + 素材），不執行程式碼。遊戲插件在 iframe 沙盒中運行，僅透過 message API 互動，無檔案系統或網路存取。

7. **參考專案**。moeru-ai/airi 是類似的開源 AI 陪伴角色專案，架構設計可參考。CrabNebula koi-pond 是 Tauri 桌面寵物範例。

---

## 跨功能

### [2026-03-23] 透明視窗 + 3D 渲染的技術組合

**情況**：需要在桌面上顯示透明背景的 3D 角色
**決定**：Tauri 透明無框視窗 + R3F Canvas alpha:true + CSS background:transparent
**原因**：Tauri 2 的 tauri.conf.json 支援 `transparent: true` + `decorations: false` + `alwaysOnTop: true`，WebView 的 WebGL 支援足夠渲染 VRM 模型
**影響**：HTML 和 body 都要設 transparent，Canvas clear color 要 0x000000 alpha 0。點擊穿透需額外處理（角色以外區域不擋事件）。
