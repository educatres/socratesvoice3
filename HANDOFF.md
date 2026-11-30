# Socrates Voice AI 專案交接手冊

> 版本：2026-12-01　|　Repository：<https://github.com/educatres/socratesvoice3>  
> 線上環境：<https://educatres.github.io/socratesvoice3/>

本手冊提供下一位維護者接手本專案所需的架構、開發、部署、設定與故障排除資訊。這是一個不含後端的純前端網站；使用者在瀏覽器輸入自己的模型與搜尋 API Key，瀏覽器直接呼叫對應服務。

## 1. 專案現況

- 預設分支：`main`
- GitHub Pages：已啟用，來源為 GitHub Actions，部署目錄為 `dist/`
- Actions workflow：`.github/workflows/pages.yml`
- 線上部署：每次推送 `main`，或手動執行 workflow，都會重新建置與部署
- 目前使用的主要 commit：`353aeaa fix: default whiteboard to drag mode`
- 本機沒有 `node_modules` 需求；測試與建置使用 Node.js 內建模組及已提交的 PDF.js

## 2. 使用者可用功能

### 主頁（`index.html`）

- 語音辨識：`SpeechRecognition`／`webkitSpeechRecognition`，支援中英文；瀏覽器不支援時可手動輸入
- 語音朗讀：`speechSynthesis`，可選聲音與 0.7–1.2 倍速；Safari 必要時使用「重新朗讀」
- 對話模式：蘇格拉底、一般對話、引導思考／釐清
- Provider：OpenAI、Grok（xAI）、Google AI Studio、CGU
- 最近最多 10 輪（20 則）訊息；部分重要回覆可同步到白板訊息區
- 可開啟獨立白板頁面（`board.html`）

### 白板（`board.html`）

- Canvas 繪圖、拖曳平移、縮放、清除與匯出畫面
- 以 `postMessage` 與主頁同步 API 設定、對話、朗讀及分析結果
- CGU Gemma 多模態白板分析（固定在按下「AI 分析」時擷取的畫面）
- Google Programmable Search JSON API 搜尋與 AI 整理結果
- 上傳文字層 PDF、TXT、MD，使用本地 PDF.js 抽取文字並進行講義討論
- 教師指引、主題跳轉、討論結束後的主題完整度評量

## 3. 目錄與責任範圍

| 路徑 | 用途 |
| --- | --- |
| `index.html` | 主頁介面、設定欄位、聊天輸入與訊息區 |
| `board.html` | 白板介面、Canvas、搜尋與講義面板；含頁面控制邏輯 |
| `css/app.css` | 主頁共用樣式 |
| `js/app.js` | 主頁事件、對話流程、白板通訊、朗讀／收音協調 |
| `js/settings.js` | Provider、預設模型、設定與 Key 儲存策略 |
| `js/gemini-client.js` | Provider API 呼叫、逾時／錯誤處理、聊天、JSON、Vision |
| `js/speech-recognition.js` | 語音辨識包裝與重啟控制 |
| `js/speech-synthesis.js` | 語音選擇、分句朗讀、watchdog 與停止 |
| `js/state-machine.js` | `idle`、`listening`、`thinking`、`speaking` 等狀態機 |
| `js/guided.js` | 引導思考的結構化狀態與回覆解析 |
| `js/question.js` | 蘇格拉底提問與對話資料處理 |
| `js/search-client.js` | 產生搜尋詞、呼叫 Google Search、整理結果 |
| `js/lesson.js` | PDF/TXT/MD 抽取、分段、講義 session、主題與評量解析 |
| `js/avatar.js` | 人像／貓咪動畫素材控制 |
| `vendor/pdfjs/` | 已提交的 PDF.js 與 worker；不要改成依賴遠端 CDN |
| `avatar/` | 動畫與人像素材、manifest、展示頁 |
| `scripts/build.mjs` | 清除並重建 `dist/`，複製網站所需檔案 |
| `scripts/check-syntax.mjs` | 以 `vm.SourceTextModule` 檢查 JS 語法 |
| `tests/` | Node test runner 單元測試 |
| `.github/workflows/pages.yml` | GitHub Pages 建置與部署 |

根目錄的 `dist/` 是本機建置產物，已被 `.gitignore` 忽略；不要手動編輯它。`Socrates_Avatar_Assets*.zip` 是素材備份，不會被部署流程複製。

## 4. 本機開發

### 環境需求

- Node.js（建議目前 LTS；`npm run check` 使用 ESM 與 `vm.SourceTextModule`）
- 支援麥克風的瀏覽器。語音 API 通常需要 HTTPS 或 `localhost`
- 不需要安裝資料庫或後端

### 啟動與驗證

```bash
# 在專案根目錄
npx serve .
# 或
python -m http.server 4173
```

開啟 `http://localhost:4173/`。每次修改後至少執行：

```bash
npm run check     # JS 語法
npm test          # 單元測試
npm run build     # 產生 dist 並確認部署檔案可複製
```

手動驗收建議：主頁載入、設定 Provider、測試模型、文字送出、朗讀／停止、開啟白板、白板分析、搜尋、上傳文字層 PDF、刷新後確認講義 session 可恢復。

## 5. 建置與 GitHub Pages

`npm run build` 執行 `scripts/build.mjs`：

1. 刪除並重新建立 `dist/`。
2. 複製 `index.html`、`board.html`、`.nojekyll`、`Socrates_Voice_AI_Spec.md`。
3. 複製 `css/`、`js/`、`vendor/` 與 `avatar/`。

Workflow 由 `main` push 或 `workflow_dispatch` 觸發，執行 `npm run build`，再使用 `actions/upload-pages-artifact@v3` 與 `actions/deploy-pages@v4` 發布。部署網址是：

```text
https://educatres.github.io/socratesvoice3/
```

查看狀態：

```bash
gh run list --repo educatres/socratesvoice3 --workflow pages.yml
gh run watch <RUN_ID> --repo educatres/socratesvoice3
gh api repos/educatres/socratesvoice3/pages
```

若 Pages workflow 失敗，先確認 `Configure Pages` 成功，再查看 `Build static site`、`Upload site` 與 `Deploy` 的詳細 log。若上傳成功但 Deploy 找不到 `github-pages` artifact，通常是 Actions artifact 服務的短暫一致性問題，重新執行同一個 run 即可。

## 6. Provider 與 API 行為

目前預設值位於 `js/settings.js`：

| Provider | 預設 Base URL | 預設模型 |
| --- | --- | --- |
| OpenAI | `https://api.openai.com/v1` | 使用者填寫 |
| xAI | `https://api.x.ai/v1` | 使用者填寫 |
| Google AI Studio | `https://generativelanguage.googleapis.com/v1beta/openai` | `gemini-flash-lite-latest` |
| CGU | `https://air.cgu.edu.tw/cgullmapi/v1` | `gemma-4-26b-a4b-it` |

- 一般相容 API 使用 `/models` 與 `/chat/completions`。
- Google 原生 `generativelanguage.googleapis.com/v1beta` 會使用 `x-goog-api-key` 與 `generateContent`。
- CGU 的 Luna 模型走 `/responses`；其他 CGU 模型走 `/chat/completions`。
- 所有模型請求預設 45 秒逾時，`credentials: omit`，並將 401、403、404、429、5xx、CORS 轉為介面可讀錯誤。
- 白板 Vision 目前不支援 Google 原生 endpoint，預期使用支援影像輸入的 CGU Gemma。
- CGU 可列舉／使用的模型會在客戶端限制為 `gemma-4-26b-a4b-it`、`gpt-oss:20b`、`gpt-oss-120b`。

### Key 與本地資料

API Key 預設只留在記憶體；勾選「記住此瀏覽器」後才寫入瀏覽器儲存。Provider Key 使用 `socrates-voice.api-keys.session.v1`／`socrates-voice.api-keys.local.v1`，設定使用 `socrates-voice.config.v1`。搜尋 Key 另以 `search` 欄位保存。講義 session 使用 `socrates.lesson.session.v1`，白板自動保存使用 `infinite-whiteboard.autosave.v1`。

不要把 API Key、`.env` 或瀏覽器儲存內容提交到 Git。純前端架構無法真正保護 Key；正式使用時應設定來源限制、配額與費用告警，若需要保密則改由後端代理。

## 7. 白板通訊與資料流

白板由主頁 `window.open()` 開啟，雙方使用 `window.postMessage`。API Key 不放入 URL 或白板資料；主頁收到白板分析、搜尋、講義事件後呼叫模型，再將結果傳回白板並視設定朗讀。

修改通訊事件時，必須同步檢查 `board.html` 的送出／接收處理與 `js/app.js` 的 message handler，並保留 request ID／session ID 的過期請求防護。不可直接將搜尋網頁內容當成 system prompt；目前整理器已把搜尋資料標示為不可信參考資料。

## 8. 常見故障排除

| 現象 | 優先檢查 |
| --- | --- |
| 沒有語音辨識 | 確認 HTTPS/localhost、麥克風權限、瀏覽器支援；改用文字輸入測試 |
| 有回覆但無聲音 | 解除手機靜音、提高媒體音量，點「重新朗讀」；Safari 需要使用者手勢 |
| 401/403 | API Key、模型權限、來源限制與配額 |
| 404 | Base URL 是否重複 `/v1`、模型 ID 是否正確 |
| 429 | 服務配額／頻率限制，稍後重試 |
| CORS 或無法連線 | Provider 是否允許瀏覽器來源；確認 Base URL 與網路 |
| PDF 讀取失敗 | 必須有文字層；掃描影像 PDF 不支援 OCR；檢查 localStorage 容量 |
| 白板分析按鈕不可用 | 主頁需有 API Key，且目前模型需支援多模態；Google 原生 endpoint 不支援此功能 |
| 搜尋無結果 | 確認 Google Search API Key、CX、配額及 Programmable Search 設定 |
| Pages 空白或舊版本 | 查看 Actions run、確認 `dist/` 由 workflow 產生，等待 CDN 快取更新 |

## 9. 修改與發布流程

1. 從 `main` 建立工作分支，例如 `codex/<topic>`。
2. 修改原始檔，不直接修改 `dist/`。
3. 執行 `npm run check`、`npm test`、`npm run build`。
4. 在 localhost 做必要的瀏覽器手動驗收；涉及語音、Safari、CORS 或多模態時要在實機確認。
5. 檢查 `git diff`，確認沒有 API Key、暫存檔或大型不必要素材。
6. Commit 後推送並合併到 `main`；Actions 會自動部署。
7. 在 Actions 頁面確認成功，再用線上網址驗證主頁與 `board.html`。

## 10. 已知限制與後續建議

- 目前是純前端，API Key 與教材資料存在使用者瀏覽器；若要服務正式使用者，建議加上後端代理與配額控管。
- 語音辨識、iOS Safari 自動續聽、TTS voices、背景／鎖屏行為需在目標裝置實測。
- 掃描影像 PDF 尚未加入 OCR。
- 各 Provider 的 CORS、實際模型配額與模型輸出格式可能變動；不要只依賴單元測試。
- 目前 `README.md` 的線上試用連結仍指向舊的 `socratesvoice2`，若對外發布文件，應更新為 `socratesvoice3`。
- `dist/` 由建置流程產生，不應人工維護或當作原始碼來源。

## 11. 重要連結

- Repository：<https://github.com/educatres/socratesvoice3>
- 線上網站：<https://educatres.github.io/socratesvoice3/>
- Actions：<https://github.com/educatres/socratesvoice3/actions>
- Google AI Studio Key：<https://aistudio.google.com/app/apikey>
- Google Programmable Search：<https://programmablesearchengine.google.com/>
- 架構／產品規劃：[`Socrates_Voice_AI_雙螢幕白板規劃書.md`](./Socrates_Voice_AI_雙螢幕白板規劃書.md)
- 技術規格：[`Socrates_Voice_AI_Spec.md`](./Socrates_Voice_AI_Spec.md)
