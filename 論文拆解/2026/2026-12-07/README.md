# 2026-12-07 論文研究

今日新增 **1 篇方法閱讀筆記**；不為每日上限湊第二篇。候選提交日窗口為 2026-11-30 至 2026-12-06；本輪實際擷取／閱讀於 2026-12-07（Asia/Taipei）10:52 後，不冒稱是 09:00 已取得的資料。開始時今日非 README Markdown 為 0，本輪新增 1，上限 2。

## 今日選文

1. [NoteTaker：後續獎勵能訓練記憶，但長流收益不等於持續更新有用](./01-notetaker-後續獎勵能訓練記憶但長流收益不等於持續更新有用.md)
   - [Learning to Learn Experiential Knowledge／2612.06319v1](https://arxiv.org/abs/2612.06319v1)，Tong Chen、Teng Xiao、Mohan Cao、Chuanyang Jin、Faeze Brahman、Akari Asai、Hannaneh Hajishirzi、Luke Zettlemoyer；2026-12-03 18:59:55 UTC 提交。
   - **實讀**：官方 32 頁 PDF 摘要、§1、§3–7、附錄 A.1–A.6、B、C.1–C.3、表 1–8 與圖說；§2 讀方法定位段落，附錄 D 僅開頭及 Base 範例前段。未逐幅核圖、完整讀 D、審碼或重跑，亦沒有獨立 Limitations 章可宣稱已讀。
   - **入選理由**：補上昨日延後的記憶更新政策與延遲信用方法；凍結第八次更新後的 notebook 消融，能區分「長流仍受益」與「後半段持續更新有用」，比只讀摘要多出可改變研究判斷的證據。
   - **重要保留**：causal suffix 是時間可影響邊界，非逐條記憶的反事實驗證；細診斷在 AppWorld 影響很大；長流持續更新收益非各環境一致；主要訓練僅單 seed，無真機安全驗證。

## 有界發現、去重與取捨

以昨天延後候選為種子，重新開啟 [cs.RO recent](https://arxiv.org/list/cs.RO/recent?show=50)，檢視前段第 1–18 筆題名／metadata；可見最新公告批次為 2026-12-04。另核對 NoteTaker 與 LoopEngine 的官方無版本摘要頁、submission history。這不是掃完所有分類或近七日所有提交；公告日與提交日分開。

- **入選 [NoteTaker（2612.06319v1）](https://arxiv.org/abs/2612.06319v1)**：庫內先前只有 12-05／12-06 候選連結，沒有獨立方法筆記。本輪首次讀其方法、回饋協定與長流凍結對照，不改寫昨天「未讀方法」的歷史紀錄。
- **延後 [LoopEngine（2612.06147v1）](https://arxiv.org/abs/2612.06147v1)**：2026-12-03 17:41:07 UTC 提交。已讀官方摘要／metadata；作者提出從成功及失敗部署 rollout 做遞迴後訓練，並跨前一輪比較任務結果。與 embodied 自我改善直接相關，但本輪未讀方法、跨輪 credit 的定義或真機實驗／獨立驗收，不根據摘要成績湊第二篇。
- **去重 [WAIT（2612.06308）](https://arxiv.org/abs/2612.06308)**、[Agentic Data Curation（2612.06252）](https://arxiv.org/abs/2612.06252)：recent 前段仍列出，但 12-05／12-06 已有正式筆記，不再新增同 ID。
- 其他可見題目只作 metadata 線索；沒有讀原方法，就不對其方法或有效性下結論。

本輪 NoteTaker、LoopEngine 無版本摘要頁均只列 v1，未見撤稿標示。以精確 arXiv ID 搜庫，區分「出現在候選清單」與「已有獨立筆記」，不是遇到字串就一律排除。

## 庫務與發布

已核對 repo root、origin、main、乾淨工作樹與 gh 認證。首次 `git pull --ff-only` 回傳「無法快轉至多個分支」；檢查 main tracking 及 local／origin SHA 後，以明確指定的 `git pull --ff-only origin main` 成功回傳已最新，未更動設定或強制覆寫。

寫作中偵測同日新聞作業也在更新首頁；先撤回本輪尚未提交的入口改動、保留新論文檔，等待新聞完成提交與 Pages branch build，再重新讀取最新首頁並最小追加論文入口。沒有提交新聞作業的未完成變更，也沒有並行執行兩次本機部署。

新增本篇／日期索引，更新年度、論文總索引與根 README 短入口。研究導覽保留原狀：本篇把現有凍結驗收問題拆細，但不足以改寫跨篇成熟度判斷；未補讀任何舊原件。

提交前檢查今日篇數、相對連結、diff 與 `git diff --check`；只 stage 本輪檔案，以繁中 commit 推送 main。再依 `scripts/deploy_pages_local.sh` 本機 strict build、推送 gh-pages、讀回 Pages branch source／build，並獨立核對首頁、今日索引與文章的 HTTP 和正文。完成結果與 SHA 見交付回報；不使用 GitHub Actions 建置或部署。

[年度索引](../README.md)｜[論文總索引](../../README.md)｜[研究導覽](../../../研究導覽.md)
