# 2026-12-04 論文研究

今日新增 **1 篇方法閱讀筆記**。近七日候選窗口為 2026-11-27 至 2026-12-03；擷取／實讀於 2026-12-04（Asia/Taipei）09:00 排程期間。開始時本日非 README Markdown 為 0，完成後為 1；每日最多二篇，不為上限湊第二篇。

## 今日選文

1. [能力導向交接：能到達的交接點，不等於 VLA 能接好；抓穩也不等於完成](./01-capability-handoff-能到達的交接點不等於VLA能接好而抓穩也不等於完成.md)
   - [2612.03777v1](https://arxiv.org/abs/2612.03777v1)，Xu Han、Ziyi Liu、Xin Liu、Tao Li、Qichen Tan、Zhijun Li；2026-12-02 13:00:39 UTC 提交。
   - **實讀**：官方 17 頁 PDF 摘要、主文 §1–7 與補充 A–C 的方法、資料／訓練、基線、評估、真機與限制段落；主表 1–4、補表 S1–S2。未逐圖、逐參考文獻或 S3 狀態編號審核，未審碼／重跑。圖 4 抽取重疊，不用該圖判讀時序秒數。
   - **新增機制**：到達後抓取經驗監督、候選條件 cross-attention 評分，以及到達驗證後再交接；能與技能交還終點及編譯場的既有問題對讀。
   - **主要保留**：到達、抓穩、完整工作分開；歷史最佳固定點是強 baseline。八十場景不是新任務測試，All Top-1 只比歷史點多一次成功；真機是另一種 joint-only 模型，不當作主文視覺 scorer 已移植。

## 有界發現與候選取捨

檢查 [cs.RO recent 頁](https://arxiv.org/list/cs.RO/recent) 的近期題名／metadata 作發現入口，頁面當時為 2026-12-03 公告批次，首頁至多五十筆；再對以下三篇取得官方摘要與 submission history。沒有宣稱完整掃過所有近期 Robotics／LLM 分類，公告日期也不當成提交日期。

- **入選 [Where Should VLA Policies Take Over?（2612.03777v1）](https://arxiv.org/abs/2612.03777v1)**：方法與補充協定可取得，具有明確強基線和「抓取排名不等於整段收益」的判別證據；優先把狀態選擇、標籤條件與整段分母讀清楚。
- **延後 [PACE（2612.04051v1）](https://arxiv.org/abs/2612.04051v1)**：2026-12-02 15:53:23 UTC。已讀摘要與 metadata；終局表徵、進度主動條件化及 committed／realized 差異可接進度主題，但本次未讀方法、資料標註、校準與失敗偵測協定，不把摘要的 calibrated 或效能宣稱當已核實結果。
- **延後 [Noise-Space Safety Corrector（2612.03665v1）](https://arxiv.org/abs/2612.03665v1)**：2026-12-02 11:40:40 UTC。已讀摘要與 metadata；noise-space CBF／QP 和有限步安全主張值得追，但未讀證明假設、障礙模型、求解延遲與閉迴路實驗，不把摘要定理擴成現場全臂安全保證。

三篇現行摘要頁均只列 v1，擷取時未見撤稿標示；以精確 arXiv ID 搜索既有庫內內容，寫入前未有紀錄。只有入選篇完成方法／實驗／補充閱讀，另外兩篇保留候選，不因題目有價值就假裝已實讀。

## 庫務與發布

root／origin／main／乾淨工作樹與 gh 認證先檢查，安全執行 git pull --ff-only（已最新）。PDF 使用既有 pdftotext，無重型套件安裝。新增單篇與本日索引，更新年度／論文總索引和根 README 短入口；研究導覽不改，本次先把新材料留在具體對讀，尚不足以改變跨篇判斷或另開路徑。舊筆記閱讀範圍不變。

提交前檢查相對連結、每日篇數、diff 與 git diff --check；僅 stage 本次檔案。main 推送後依 scripts/deploy_pages_local.sh 本機 strict build／gh-pages 發布，再讀回 source／branch build，驗證首頁、本日索引及文章 HTTP 與正文識別。實際 SHA 與發布結果見當次交付，不使用 GitHub Actions 建置部署。

[年度索引](../README.md)｜[論文總索引](../../README.md)｜[研究導覽](../../../研究導覽.md)
