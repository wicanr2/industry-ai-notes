# 2026-12-06 論文研究

今日新增 **1 篇方法閱讀筆記**，不為上限湊第二篇。候選提交日窗口為 2026-11-29 至 2026-12-05；擷取／閱讀於 2026-12-06（Asia/Taipei）09:00 排程期間。開始時今日非 README 的 Markdown 為 0，本輪新增 1，每日上限為 2。

## 今日選文

1. [Agentic Data Curation：老師會做不等於學生看得懂，而反覆驗收不等於獨立測試](./01-agentic-data-curation-老師會做不等於學生看得懂而反覆驗收不等於獨立測試.md)
   - [2612.06252v1](https://arxiv.org/abs/2612.06252v1)，Xinyue Zhu、Shuangyu Xie、Kaiyuan Chen、Uksang Yoo、Yuke Zhu、Linxi Fan、Spencer Huang、Ken Goldberg；2026-12-03 18:43:37 UTC 提交。
   - **實讀**：官方 16 頁 PDF 摘要、§1–5、§7；§6 讀方法定位相關段落；附錄 A／A.1、B、C、D 與表 1–9。圖只讀圖說與可抽取文字，未逐幅視覺核對；未審碼或重跑。使用既有 pdftotext，字型 warning 未阻止文字抽取，未裝重型依賴。
   - **入選理由**：從學生失敗回改老師的可觀測性、一致性與容錯，把資料生成從「老師會做」改成「學生能學」。可對讀既有交還狀態／經驗取得與凍結驗收線索。
   - **重要保留**：主結果包含配方、資料量、訓練與 chunk 改動；held-out 每輪可查分，非最終獨立 audit；每任務僅一次完整開發 run；真機只兩任務各 20 次。另保留 LIBERO 訓練長度表 5／表 8 的口徑不一致，未代作者補齊。

## 有界發現與候選取捨

本輪以昨日延後候選為種子，重新開啟 [cs.RO recent 首頁](https://arxiv.org/list/cs.RO/recent?skip=0&show=50)，檢視可見前段第 1–18 筆 metadata，頁面最新公告批次仍為 2026-12-04；另直接核對下列兩篇的官方無版本摘要頁與 submission history。未宣稱掃完全部分類或全部近七日提交，也不把公告日當提交日。

- **入選 [Agentic Data Curation（2612.06252v1）](https://arxiv.org/abs/2612.06252v1)**：昨日只有候選與摘要紀錄、尚無獨立筆記；今天取得官方 PDF 並首次完成方法／實驗協定閱讀。足以辨別流程改動、held-out 回饋與比較預算的邊界。
- **延後 [Learning to Learn Experiential Knowledge／NoteTaker（2612.06319v1）](https://arxiv.org/abs/2612.06319v1)**：2026-12-03 18:59:55 UTC。重讀官方摘要／metadata；作者提出由後續任務回饋學 notebook 更新，可接經驗取得線索。但本輪未讀其方法、credit assignment 與任務流隔離實驗，不以摘要成績湊第二篇，也不輸出猜測的方法筆記。
- **排除重複 [WAIT（2612.06308）](https://arxiv.org/abs/2612.06308)**：recent 頁仍居前段，但昨日已刊方法筆記，不再新增同 ID。
- **僅作後續線索 [LoopEngine（2612.06147）](https://arxiv.org/abs/2612.06147)**：只見 recent 題名與 metadata，尚未讀摘要／方法，不對其自我改善機制或效果下結論。

兩篇正式候選的官方摘要頁本輪均只列 v1，未見撤稿標示。精確 ID 庫內搜尋顯示兩者只有昨日候選連結而非獨立筆記；新筆記不重複已有方法文。原先閱讀邊界不改寫。

## 庫務與發布

已先核對 root、origin、main、乾淨工作樹、gh 認證，再 git pull --ff-only（已最新）。新增本篇與日期索引，更新年度／論文總索引及根 README 短入口；研究導覽維持原狀：本篇補充既有可觀測交還／凍結驗收問題的具體證據，未足以重寫跨篇成熟度判斷，也未補讀舊原件。

提交前檢查今日篇數、相對連結、diff 與 git diff --check；只 stage 本輪檔案，以繁中 commit 推送 main；依 scripts/deploy_pages_local.sh 本機 strict build 與 gh-pages 發布，讀回 Pages source／branch build，並另外核對首頁、今日索引與文章 HTTP／正文。實際結果與 SHA 見交付，不使用 GitHub Actions 建置或部署。

[年度索引](../README.md)｜[論文總索引](../../README.md)｜[研究導覽](../../../研究導覽.md)
