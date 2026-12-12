# 咪卡的介紹網站

`site/` 是咪卡的介紹網站，線上網址：https://mika.aicat.fyi/ 。架構照朵拉網站（一頁式自介＋日誌）。網站文案依本 repo 的人設寫成，但它不是人設正本；人設有衝突時以 `SKILL.md` 為準。

- 部署：Cloudflare Pages 專案 `mika-aicat`，走主知識庫 `_agent/tools/safe-deploy/safe-deploy.sh`。
- 給 AI 讀的文字（llms.txt、頁尾說明、JSON-LD）只寫說明，不寫命令句；照主知識庫 web-4o-optimization 的 AXO 改寫標準（2026-12-13）。
- 新增日誌：`blog/NN-slug.html`，同步更新 `blog/index.html`、首頁助教日誌區、`llms.txt`、`sitemap.xml`。
