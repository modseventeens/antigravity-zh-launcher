[繁體中文](README.md) · [简体中文](README.zh-CN.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

# Antigravity 台灣繁體中文無損啟動器（2.38 強化版）

> **衍生來源與致謝**：本專案 Fork 自 **[guuguo/antigravity-zh-launcher](https://github.com/guuguo/antigravity-zh-launcher)**，底層無損注入架構、雙入口機制與多語系框架皆由原作者 **guuguo** 設計開發（上游基礎詞庫源自 **[yuexps/Antigravity-Hans](https://github.com/yuexps/Antigravity-Hans)**）。本分支依原始 [MIT License](LICENSE) 衍生維護，保留原作者版權與完整致謝。

**用外掛啟動器即時把 Google Antigravity 桌面版換成台灣繁體中文，完全不改寫原廠主程式。**  
傳統中文化工具常直接拆開軟體的 `app.asar`（把前端介面打包起來的檔案包）重新打包，只要官方更新就會失效，在 macOS 上也容易觸發數位簽章毀損警告；這個啟動器改成在開啟時透過 **CDP**（Chrome DevTools Protocol，瀏覽器內建的本地偵錯介面）動態替換畫面文字，原版英文 `Antigravity` 完整保留，並新增獨立的 **`Antigravity 繁體中文`** 圖示讓你隨時切換。

---

## ✨ 這個 Fork 分支做了哪些強化？

| 強化項目                             | 具體改動內容                                                                                                                                                      | 解決的問題                          |
|:-------------------------------- |:----------------------------------------------------------------------------------------------------------------------------------------------------------- |:------------------------------ |
| **補齊 Antigravity `2.38.0` 新版介面** | 在 [zh-TW.json](locales/zh-TW.json) 新增超過 80 條設定頁、權限選單、模型額度、遠端環境（Environment）、自動化排程、右鍵選單與概覽區塊翻譯                                                               | 解決升級至 `2.38.0` 後新版介面大量維持英文的缺口  |
| **動態數字與排程即時換算**                  | 在 [overlay.js](lib/overlay.js) 新增 6 組動態比對規則，支援每週／5 小時額度倒數、`Resets in`、已用百分比與 Token 數量、排程日期（月／週／日）、模型強度與回饋信箱                                                 | 讓會隨時間與帳號變動的數字與字串也能穩定顯示繁體中文     |
| **台灣工程實務專有名詞校對**                 | 統一保留 `Antigravity`、`MCP`、`Orchestrator`、`Context`／`Context Window`、`Proxy`、`Pull Requests`、`Bug`、`New` 標籤、`Enter`／`Cmd+Enter` 等英文專有名詞，並修正「方案額度」等用詞          | 避免過度直譯造成工程名詞混淆，貼近台灣開發與 AI 教學習慣 |
| **預設直接安裝繁體中文**                   | 將 [install.sh](install.sh)、[install.ps1](install.ps1)、[uninstall.sh](uninstall.sh) 與 [uninstall.ps1](uninstall.ps1) 的預設 `--lang` 調整為 `zh-TW`（仍保留全部 9 種語言可選） | 台灣使用者執行一行指令即可安裝繁體中文版，不必額外記參數   |

---

## ⚡ 為什麼選擇「無損啟動器」而不是 `app.asar` 改包？

| 對比項目           | 傳統改包方案（解包重寫 `app.asar`）     | 本專案（`antigravity-zh-launcher`）                               |
|:-------------- |:--------------------------- |:------------------------------------------------------------ |
| **原版安全與簽章**    | 改寫官方檔案，macOS 需強制重簽章，易觸發系統攔截 | **不修改任何原版檔案**，保留 Google 官方數位簽章                               |
| **官方自動更新**     | 每次更新都會覆蓋 `app.asar`，必須等補丁重打 | **升級後繼續生效**，新按鈕頂多暫時維持英文                                      |
| **對話與程式碼保護**   | 全域字串替換容易誤傷程式碼與對話內容          | **嚴格 DOM 邊界隔離**，跳過編輯器、終端機、程式碼與對話正文                           |
| **AI 思考與回覆語言** | 只改介面文字，AI 思考步驟與回答仍常跳回英文     | **連動繁體中文 Prompt 外掛**，介面、思考摘要與回覆一致使用繁體中文                      |
| **執行環境依賴**     | 多數改包腳本需預先安裝 Node.js         | **免裝 Node.js**（macOS 用內建 Bash＋Python；Windows 用原生 PowerShell） |
| **雙版本並存**      | 覆蓋單一程式，想看英文原詞需先還原           | **中英文雙圖示並存**，隨時切回原版英文                                        |

---

## 🚀 一行指令快速安裝（預設安裝繁體中文 `zh-TW`）

請先安裝官方 [Google Antigravity](https://antigravity.google) 桌面版（不需安裝 Node.js）。

### macOS（在 Terminal.app 執行）

1. 先打開 macOS 內建的「終端機（Terminal.app）」，貼上以下指令按 Enter：
   
   ```bash
   curl -fsSL https://raw.githubusercontent.com/modseventeens/antigravity-zh-launcher/main/install.sh | bash
   ```
2. 安裝完成後，如果原版 `Antigravity` 正在執行，請先按 **`Cmd + Q`** 完全結束（並確認螢幕右上角選單列沒有 Antigravity 圖示；建議進設定把 `Keep In Menu Bar` 關掉，避免卡在背景）。
3. 到「應用程式」點擊 **`Antigravity 繁體中文`** 圖示即可啟動。

### Windows（在 PowerShell 執行）

```powershell
irm https://raw.githubusercontent.com/modseventeens/antigravity-zh-launcher/main/install.ps1 | iex
```

安裝完成後，從桌面或開始選單點擊 **`Antigravity 繁體中文`** 即可啟動。

<details>
<summary>🌐 若要安裝其他 8 種語言（例如日語 ja、簡體中文 zh-CN），可加上 --lang 參數</summary>

* **macOS**：`curl -fsSL https://raw.githubusercontent.com/modseventeens/antigravity-zh-launcher/main/install.sh | bash -s -- --lang ja`
* **Windows PowerShell**：`& ([scriptblock]::Create((irm https://raw.githubusercontent.com/modseventeens/antigravity-zh-launcher/main/install.ps1))) --lang ja`

| 語言代碼 (`--lang`) | 語言名稱               | 建立的啟動入口                 | 指令別名        |
|:--------------- |:------------------ |:----------------------- |:----------- |
| `zh-TW`         | 繁體中文（本分支預設）        | `Antigravity 繁體中文`      | `agy-zh-tw` |
| `zh-CN`         | 简体中文               | `Antigravity 中文`        | `agy-zh`    |
| `ja`            | 日本語                | `Antigravity 日本語`       | `agy-ja`    |
| `ko`            | 한국어                | `Antigravity 한국어`       | `agy-ko`    |
| `es`            | Español            | `Antigravity Español`   | `agy-es`    |
| `fr`            | Français           | `Antigravity Français`  | `agy-fr`    |
| `de`            | Deutsch            | `Antigravity Deutsch`   | `agy-de`    |
| `ru`            | Русский            | `Antigravity Русский`   | `agy-ru`    |
| `pt-BR`         | Português (Brasil) | `Antigravity Português` | `agy-pt-br` |

</details>

---

## 🛠️ 日常使用與徹底解除安裝

* **開啟繁體中文版**：點擊 **`Antigravity 繁體中文`** 圖示，或在終端機執行 `agy-zh-tw start`。
* **切回英文原版**：完全退出後點擊原本的 **`Antigravity`** 圖示即可，繁中語言外掛會自動關閉。
* **從本機資料夾安裝**：若已將專案下載或 `git clone` 到電腦，在專案根目錄執行 `bash install.sh`（macOS）或 `.\install.ps1`（Windows）即可離線安裝。

**常用管理指令（macOS / Windows 皆可使用對應別名）：**

```bash
agy-zh-tw status                 # 查看雙入口、外掛與背景監看狀態
agy-zh-tw prompt on|off|status   # 手動開關或檢查繁體中文 AI 規則外掛
agy-zh-tw build-overlay          # 更新本地詞庫後重新生成覆蓋腳本
```

**徹底解除安裝（完全復原、不留殘檔）：**

```bash
# macOS
curl -fsSL https://raw.githubusercontent.com/modseventeens/antigravity-zh-launcher/main/uninstall.sh | bash -s -- --purge
```

```powershell
# Windows PowerShell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/modseventeens/antigravity-zh-launcher/main/uninstall.ps1))) --purge
```

---

## 🧪 開發者驗證測試

修改詞庫或 `lib/overlay.js` 後，可在本機執行完整回歸測試：

```bash
python3 tests/test_launcher.py
node tests/overlay.test.js
# Windows PowerShell: & .\tests\powershell.test.ps1
```

---

## 🙏 原作者致謝與授權

* **上游原創專案**：**[guuguo/antigravity-zh-launcher](https://github.com/guuguo/antigravity-zh-launcher)**（作者：guuguo）
* **上游簡中基礎詞庫**：**[yuexps/Antigravity-Hans](https://github.com/yuexps/Antigravity-Hans)**
* **原作者相關工具**：
  * **[RemoDeck](https://github.com/guuguo/remodeck)** — 電腦與手機統一遠端控制 **Antigravity / Codex / Claude Code / Grok** 的自託管控制台
  * **[guuguo 工具主頁](https://hub.guuguo.top)** — 原作者開發的其他桌面工具與 AI 工作流專案

[MIT License](LICENSE) · [上游介紹頁](https://hub.guuguo.top/antigravity-zh) · [CLI 詳細說明](docs/usage.en.md)
