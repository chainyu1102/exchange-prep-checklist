# 交換生行前待辦檢查小幫手

這是一個簡單的 Vibe Coding 靜態網頁作品，可以直接用 GitHub Pages 發布。

## 作品功能

- 輸入交換地點、出發日期、每月生活預算
- 勾選目前已完成的行前準備事項
- 自動計算距離出發剩餘天數
- 顯示完成進度百分比
- 依照未完成項目產生下一步優先待辦
- 使用 `localStorage` 暫存資料，重新整理後仍可保留上次填寫內容

## 檔案結構

```text
exchange-prep-checklist/
├── index.html
├── README.md
├── vibe-coding-prompt.md
├── report-outline.md
└── .nojekyll
```

## GitHub Pages 發布方式

1. 到 GitHub 建立一個新的 repository，例如 `exchange-prep-checklist`。
2. 上傳本資料夾內所有檔案，尤其是 `index.html`。
3. 進入 repository 的 **Settings**。
4. 左側找到 **Pages**。
5. Source 選擇 **Deploy from a branch**。
6. Branch 選擇 `main`，資料夾選 `/root`，儲存。
7. 等待 1 到 3 分鐘後，GitHub 會產生網址：

```text
https://你的帳號.github.io/exchange-prep-checklist/
```

## 報告方向

這個作品可以放在期末報告中，主題是：「用 Vibe Coding 快速建立個人化交換生行前管理工具」。

重點不是程式多複雜，而是說明如何把自己的生活問題轉換成可執行的網頁工具。
