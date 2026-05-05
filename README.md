# Kling AI 短影音製作工具

從發想到 Kling Prompt，一步一步完成的製作流程工具。

## 功能

- **專案設定** — 影片目的、主題、受眾、平台、比例、時長
- **參考圖 Prompt（選填）** — 中文描述轉 ChatGPT/DALL-E 英文 Prompt
- **3段式分鏡** — Hook / Content / Ending，可 AI 自動生成並填入欄位
- **鏡頭設定** — 景別、角度、運動、特性、光影、色調、特效，標籤可自訂管理
- **一致性設定** — 色調、材質、光線，自動附加到每段 Prompt
- **生成輸出** — Kling Prompt + Negative Prompt + 轉場 Prompt + 參考圖建議

## 部署到 GitHub Pages

1. 在 GitHub 建立新 Repository
2. 把 `index.html` 上傳到 Repository 根目錄
3. 進入 Repository → Settings → Pages
4. Source 選 `Deploy from a branch`，Branch 選 `main`，資料夾選 `/ (root)`
5. 儲存後等約 1 分鐘，網址會出現在 Pages 設定頁

## 使用方式

1. 打開工具後，在頂部填入 **Anthropic API Key**（格式：`sk-ant-...`）
2. API Key 會儲存在瀏覽器 localStorage，下次打開不用重填
3. 依序填完六個步驟，點「生成所有 Prompt」

## 取得 API Key

前往 [Anthropic Console](https://console.anthropic.com/) 建立 API Key。

> **注意**：API Key 只存在你的瀏覽器本機，不會上傳到任何伺服器。但請勿在公用電腦使用。

## 標籤自訂

Step 4 鏡頭設定中點「管理標籤」，可新增或刪除各分類的選項，設定自動存入 localStorage。
