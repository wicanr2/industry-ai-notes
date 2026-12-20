# 2026-12-20 論文研究

今日新增 **1 篇方法閱讀筆記**，不湊第二篇。候選提交窗口為 2026-12-13 至 2026-12-19；擷取於 2026-12-20（Asia/Taipei）09:00 後。開始時計數本日非 README Markdown 為 0，本次新增 1，上限 2。

## 今日選文

1. [FOCUS：輔助觀測的一致不是充分可見；篩掉遮擋不是補回感測](./01-focus-輔助觀測的一致不是充分可見而篩掉遮擋不是補回感測.md)
   - [2612.29411v1](https://arxiv.org/abs/2612.29411v1)，2026-12-17 18:56:28 UTC 提交。
   - **實讀**：13 頁官方 PDF，摘要、導論、相關工作、§3–4 方法、Algorithm 1、§5 全部實驗分析、§6 限制及附錄 A.1–A.3；以 pdftotext 抽取，未逐幅視讀圖、猜曲線數值、審碼或重跑。
   - **新增判準**：負條件 KL 測的是相對輔助觀測的缺口，不是充分可見證書；history 只用於離線選樣，部署策略不因此有記憶。同段數／同 updates 不等於等總成本，離線三密度 seeds 不等於下游多策略 seeds。
   - **仍未知**：held-out 排名泛化、多策略 seeds、history lag 與密度配方敏感度、篩除稀有布局的代價，以及等成本的加感測／加歷史比較。本篇是昨日摘要候選的首次方法閱讀，不改舊文紀錄。

## 有界發現與候選取捨

即時讀 [cs.RO recent 前 25 筆](https://arxiv.org/list/cs.RO/recent?show=25)，頁面顯示 12-18 批次 107 entries 的前 25 筆，recent 集合 597 entries。僅局部標題篩選，**不是近七天完整普查**；不以頁面批次日冒充各論文提交日。再核對 FOCUS 與 WAMology 官方摘要／版本頁，選一篇方法讀透。

- **入選 [FOCUS（2612.29411v1）](https://arxiv.org/abs/2612.29411v1)**：VLA × robot data curation，具體回答老師／學生資訊不對稱；方法、評估協定及限制完整可讀，與庫內資訊瓶頸路徑互補。
- **延後 [WAMology（2612.29375v1）](https://arxiv.org/abs/2612.29375v1)**：12-17 18:47:30 UTC；本次核摘要／metadata。分離影片預訓練、影片 loss 與未來條件的研究設計值得後讀；尚未讀方法、各基準配方與算力口徑，不把摘要規模與效能當已驗證，不為第二名額寫摘要重述。
- **僅標題候選 [SwiftWAM（2612.29342）](https://arxiv.org/abs/2612.29342)**：recent 顯示 rolling multi-horizon latent world-action models 與即時操作題目。未開摘要／方法及無版本頁，版本與撤稿狀態未核，故不評方法或結果，亦不入選。

FOCUS、WAMology 的無版本頁當下均僅列 v1、未見撤稿標記。精確搜庫：FOCUS 先前只在 12-19 候選，沒有正式筆記；WAMology 亦僅候選。今日不是將舊導論速覽冒充補讀全文。

## 庫務與發布

已先查 root、origin、main、乾淨工作樹、gh 認證，再 pull --ff-only（已最新）。只用既有 curl／pdfinfo／pdftotext，未裝重型套件；原件放 runtime scratch，不提交。

更新本日文章／索引、年度／論文總索引、根 README 短入口；研究導覽既有資訊與整段工作路徑可承接，不追加同義段落。相對連結、篇數／去重、diff、精確 stage、繁中 commit 與 main push 檢查後，依本機腳本 strict build、推 gh-pages 並以 Pages branch source 發布；獨立讀回 SHA、source/build、首頁／當日／文章 HTTP 與正文識別。這是發布驗收規格，不預先宣告成功，執行結果見排程回報。

[年度索引](../README.md)｜[論文總索引](../../README.md)｜[研究導覽](../../../研究導覽.md)
