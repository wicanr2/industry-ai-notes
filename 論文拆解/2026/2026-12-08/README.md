# 2026-12-08 論文研究

今日新增 **1 篇方法閱讀筆記**，不為上限湊第二篇。候選提交日窗口為 2026-12-01 至 2026-12-07；擷取／閱讀於 2026-12-08（Asia/Taipei）09:01 後。執行前今日非 README Markdown 為 0，本輪新增 1，每日上限 2。

## 今日選文

1. [LoopEngine：跨輪基準能保留回饋，但不能憑空產生成功或逐步歸因](./01-loopengine-跨輪基準能保留回饋但不能憑空產生成功或逐步歸因.md)
   - [2612.06147v1](https://arxiv.org/abs/2612.06147v1)，Bofang Jia 等 20 位作者，2026-12-03 17:41:07 UTC 提交。
   - **實讀**：官方 25 頁 PDF 摘要、§1–5、附錄 A–G 的方法、推導條件、實驗協定與表 1–14、圖說；未逐幅檢圖、審碼或重跑。無獨立 Limitations 章，不冒稱讀過；限制由方法與結果整理。
   - **入選**：補讀前兩天延後的 deployment post-training 方法；跨輪參照、flow ratio proxy、兩階段錨點，以及真機人工判定／零分任務，提供可檢驗的機制與失效邊界。
   - **重點保留**：同輪全敗不一定沒有回饋，但兩輪全敗仍無；負向整段權重不是逐步因果定位；理想 policy-gradient 推導不等於實際 proxy 更新保證，真機仍依賴人工擺回與二元驗收。

## 有界發現、去重與取捨

本輪取得 [cs.RO recent，50 筆頁面](https://arxiv.org/list/cs.RO/recent?show=50)，檢視題名／metadata，頁面最新公告批次為 2026-12-07。另以昨日延後候選作種子，直接取得下列三篇無版本官方摘要頁及版本歷史。這是聚焦 Robotics × foundation policy／agent 的有界發現，不是掃盡全部 LLM／七日提交。

- **入選 [LoopEngine（2612.06147v1）](https://arxiv.org/abs/2612.06147v1)**：精確 ID 搜庫僅出現在 12-06、12-07 候選，未有獨立筆記；今天首次讀方法、主實驗與補充材料，不覆寫舊閱讀標記。
- **延後 [AOPSI（2612.07980v1）](https://arxiv.org/abs/2612.07980v1)**：2026-12-04 18:59:39 UTC 提交。已讀摘要／metadata；作者描述以 scene graph 診斷、輔助動作和成功 rollout 擴充訓練池。值得對照「修正狀態後收成功」與本篇「直接負向更新失敗」，但本輪未讀方法、輔助權限或實驗協定，摘要成績不作驗證結果，也不湊第二篇。
- **延後 [Cléo（2612.07934v1）](https://arxiv.org/abs/2612.07934v1)**：2026-12-04 18:34:49 UTC 提交。已讀摘要／metadata；從 robot-use 轉 development-time agent，與開發成本／凍結策略路徑相關。尚未讀環境建立、資料生成、迭代預算與真機驗收方法，不根據「零任務專家示範」推成零工程或零人工。
- **只留 metadata 線索**：recent 中 A Simple World Action Model、TempoLAM 等題名，未讀原方法，不論斷其有效性。本輪研究深度集中在 LoopEngine 的方法與評估，不以候選數替代閱讀。

三篇精確 ID 已搜庫；LoopEngine 只有既有候選連結，AOPSI／Cléo 未見既有條目。三篇無版本摘要頁擷取時均只列 v1，未見撤稿標記。公告日與提交日分開記錄；沒看到標記不代表後續不會撤稿。

## 庫務與發布

已核對 repo root、origin、main、乾淨工作樹、gh 認證；`git pull --ff-only` 回傳已最新。PDF 原件成功下載，以既有 `pdftotext` 輕量擷取，未安裝重型研究依賴；網頁抽取工具因 backend 不支援而失敗，改以直接 HTTP 取得官方摘要與 recent，未假裝 HTML 抽取成功。

新增本文與日期索引，最小更新年度、論文總索引及根 README。研究導覽不變：本文細化經驗取得／凍結驗收與信用分配邊界，尚不足以改寫跨篇判斷；未補讀其他舊文原件。

發布程序為相對連結檢查、`git diff --check`、只 stage 本輪檔案、繁中 commit／push main，再執行本機 `scripts/deploy_pages_local.sh`。以實際輸出與獨立讀回的 main／gh-pages SHA、Pages source／branch build、首頁／日期頁／本文 HTTP 與正文驗證為完成依據；最終結果見本次交付，不使用 GitHub Actions 建置部署。

[年度索引](../README.md)｜[論文總索引](../../README.md)｜[研究導覽](../../../研究導覽.md)
