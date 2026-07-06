# Aphasia Diagnosis Guide

這是一個可直接用瀏覽器打開的靜態單頁應用，提供：

- 失語症互動式判斷流程
- 視覺化決策樹
- 各類型失語症的快速資訊彈窗

## 檔案

- `index.html`：主應用頁面

## 本地使用

直接雙擊 `index.html` 即可開啟，或使用本地伺服器：

```bash
python -m http.server 8000
```

然後打開 `http://localhost:8000/`

## GitHub Pages

這個專案是純靜態頁面，推到 GitHub 後可直接用 GitHub Pages 發佈。

1. 建立一個新的 GitHub repository
2. 上傳 `index.html` 和 `README.md`
3. 到 GitHub 專案設定中的 `Pages`
4. Source 選擇從 branch 發佈
5. Branch 選 `main`，資料夾選 `/root`
6. 儲存後等待 GitHub 產生公開網址

## 這次修正

- 修正 HTML 文字中的未跳脫 `<` 符號
- 重寫損壞的內嵌 JavaScript
- 恢復 Wizard 步驟切換
- 恢復診斷結果渲染
- 恢復決策樹節點彈窗