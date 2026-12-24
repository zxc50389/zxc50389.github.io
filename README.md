# [PI 的筆記](https://zxc50389.github.io/)

GitHub Pages 從 main 分支根目錄建置 Jekyll 網站。更新後可在 Actions 查看 Pages 部署進度。

## 新增文章

在 GitHub 開啟 [新增檔案](https://github.com/zxc50389/zxc50389.github.io/new/main/_posts)，檔名採用 `YYYY-MM-DD-slug.md`，例如 `2026-12-24-first-trip.md`。請依實際發文日期調整，並使用不同的英文短名。

```markdown
---
title: 旅行筆記
category: 旅遊
---

在這裡寫文章。
```

分類可填資訊、投資、旅遊或自訂名稱。首頁可搜尋標題、日期與分類。將檔案提交至 main 後，文章列表、歸檔和 [RSS](https://zxc50389.github.io/atom.xml) 會自動更新。公開專案請勿提交私人草稿或機密資料。

## 本機預覽

安裝 Ruby 後執行 `gem install jekyll -v '~> 3.10'` 及 `gem install jekyll-feed`，在專案目錄執行 `jekyll serve`，開啟 http://localhost:4000/ 。

網站設定在 `_config.yml`，版型在 `_layouts`，樣式與插畫在 `assets`。舊 Hexo 靜態輸出保留在 Git 歷史的 `64172d7`。
