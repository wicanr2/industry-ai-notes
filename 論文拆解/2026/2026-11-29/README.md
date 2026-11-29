# 2026-11-29 論文研究

今日新增 **1 篇方法閱讀筆記**。候選窗口為 2026-11-22 至 2026-11-28；擷取／實讀於 2026-11-29（Asia/Taipei）09:00 後。開始時本日非 README Markdown 為 0，新增後為 1；上限二篇不等於配額。

## 今日選文

1. [SOLVE：幾何可壓縮，不等於接觸可開環；低費用也不等於低延遲](./01-solve-幾何可壓縮不等於接觸可開環而低費用不等於低延遲.md)
   - [2611.34750v1](https://arxiv.org/abs/2611.34750v1)，Xiang Li、Hongyu Zhou、Ya-Li Li、Tao Li、Rui Zhang、Junjie Lai、Weihua Zhang、Shengjin Wang；2026-11-25 17:25:17 UTC 提交。
   - **實讀**：版本 PDF 的摘要、§1–5、同檔補充 A–E，含任務／keypose／executor／查點／經驗方法、主表、消融、評估分母、查點 coverage、失敗分析、公開子集配對比較、真機與 RoboTwin 協定；另取官方 HTML 核對導論與方法。F 僅圖說，未逐圖視覺核驗、看影片、審碼或重跑。
   - **新增機制／判準**：LLM 決策稀疏不代表底層控制稀疏；把幾何壓縮、接觸可執行、API 費用、反應時間及全部署成本分層。一次一個絕對位姿與舊逐小步控制不是同一基線。
   - **保留限制**：不把 DROID 可壓縮當物理重播；不把 37% 接受點的誤差當全 coverage 精度；不把 training-free 當零經驗成本，或 75/85 當接觸任務一致可靠。舊候選索引維持未讀方法的歷史記錄。

## 有界搜尋與候選取捨

本次重新取得並讀完 [cs.RO recent 首 50 筆](https://arxiv.org/list/cs.RO/recent)標題／metadata；頁面標示 2026-11-26 首 50／109 筆，recent 總數 592，未顯示更晚日批次。本次未遍查全站／所有分類，不因此斷言週末或近兩日完全沒有新論文。以下日期採官方 submission history，不把公告日誤作提交日。

- **入選 SOLVE（2611.34750v1）**：延續 11-27／11-28 候選，今日取得並讀方法及補充資料，能對「工具鏈／觀測時機／物理承諾」增加可檢驗的介面問題。
- **延後 [Toward Agentic Robotics（2611.34778v1）](https://arxiv.org/abs/2611.34778v1)**：2026-11-25 17:39:10 UTC。今日重讀官方摘要／metadata；harness 與底座能力的交互作用值得讀，但未讀七組研究的方法／公平比較與預算，摘要規模和增益不作核實結果。
- **延後 [Cairn（2611.34914v1）](https://arxiv.org/abs/2611.34914v1)**：2026-11-25 18:57:29 UTC。今日已讀官方摘要／metadata；物件持握後的 SE(3) 軌跡 prior 與凍結 VLA 引導，適合後續追控制責任及障礙物條件，但尚未讀方法、資料切分與真機協定，不能把摘要的泛化率當獨立驗證。
- **已收錄而排除**：Memory Is Not Ground Truth、DTU-Bench 分別已於 11-27／11-28 作單篇，不重複寫。
- 其他只達標題級：DexLink、FineDex、RePace、RoboEvo² 等；未查其完整方法／版本／撤稿，不列為方法已核實的候選。

三篇正式候選現行摘要皆僅見 v1、未見 withdrawn／retracted 標記；全庫 Git-tracked Markdown 精確 ID 查重，寫入前皆只存在 11-27／11-28 的候選 README，沒有既有非 README 單篇。候選提及不算已收錄。本日不為第二篇壓縮 SOLVE 的補充材料與口徑核對。

## 庫務與發布範圍

先確認 root、origin、main、乾淨工作樹與 gh 認證，pull --ff-only 顯示已最新。用官方頁面、版本 PDF／HTML 及既有 pdftotext 輕量抽取；未安裝重型研究依賴。新增本日索引與一篇筆記，更新年度／論文總索引、根 README 短入口；研究導覽只補「決策批次／底層控制／接觸回饋」的新接口判準，不改舊文閱讀範圍。

提交前檢查相對連結、每日上限及 git diff --check，只 stage 本次檔案。push main 後本機執行 scripts/deploy_pages_local.sh，另讀回遠端 main／gh-pages、Pages source／branch build，驗首頁、本日索引及文章 HTTP／正文。實際發布結果以本次交付回報為準，不使用 GitHub Actions 建置或部署。
