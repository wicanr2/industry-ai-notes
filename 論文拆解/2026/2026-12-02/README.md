# 2026-12-02 論文研究

今日新增 **1 篇方法閱讀筆記**。候選提交日期窗口為 2026-11-25 至 2026-12-01；擷取／實讀於 2026-12-02（Asia/Taipei）09:00 排程執行期間。開始時今日非 README Markdown 為 0，完成後為 1；每日上限二篇，不為配額補摘要。

## 今日選文

1. [SkilledVLA：技能交還的終點，也在決定下一次派工](./01-skilledvla-技能交還的終點也在決定下一次派工.md)
   - [2611.41634v1](https://arxiv.org/abs/2611.41634v1)，Rumi Loghmani、Mohamed Kari、Dong-Ki Kim、Y. Isabel Liu、Shayegan Omidshafiei、Abraham George；2026-11-30 17:01:33 UTC 提交。
   - **實讀**：官方 8 頁 PDF 摘要、§I–VII，包含任務、技能與訓練／梯度路由、派工／交還、真機與模擬資料／協定、Table I–III、失敗與限制；HTML 另核對主表。未審碼、看影片、逐圖視覺核驗或重跑，沒有將其他候選升格為方法閱讀。
   - **新增機制**：VLA 表徵上學技能分類及參數；技能交還姿勢會影響下一輪是否重觸發。把技能能力、派工、狀態可辨識性、執行頻率與可搶占性分開。
   - **重要邊界**：模擬技能使用 oracle 物件狀態及部分手工 grasp，真機 move_to 非模擬碰撞規劃；無完整元件消融與端到端延遲量測。Table II 的 threading 有 VLM 編排勝出例外，不沿用文字的逐項全勝概括。

## 有界搜尋與候選取捨

取得 [cs.RO recent 首頁](https://arxiv.org/list/cs.RO/recent)，檢視首 50 筆標題與分類 metadata；頁面為 2026-12-01 公告批次首 50／274，recent 總數 862。此為機器人交會研究的有界搜尋，未宣稱遍查所有 LLM 類別。候選提交日期依摘要頁 history，不把公告批次當提交日期。

- **入選 [SkilledVLA（2611.41634v1）](https://arxiv.org/abs/2611.41634v1)**：取得完整方法、評估與限制；可延伸既有「誰交還、交還什麼狀態」與梯度路由問題。優先核對階段分母、技能差異與文字／表格口徑。
- **延後 [Harness²（2611.41846v1）](https://arxiv.org/abs/2611.41846v1)**：2026-11-30 18:39:03 UTC。已讀官方摘要及 metadata；把精密感知／控制的訓練工程交給 coding agent 的方向有價值，但未讀方法、RL expert 成本與 sim-to-real 協定，不把摘要效能數字列為本次驗證結果。
- **延後 [Look Before You Jump In／LBJ-Bench（2611.41406v1）](https://arxiv.org/abs/2611.41406v1)**：2026-11-30 15:31:31 UTC。已讀官方摘要及 metadata；任務能力與造成傷害的關係值得對讀，但未讀危險 taxonomy、閉迴路判定及干擾控制，不由摘要推算安全排名。

三個現行摘要頁擷取時皆只列 v1、未見撤稿標示。寫入前以精確 arXiv ID 查整個 Markdown 庫，三個 ID 均無既存紀錄。今日只完成 SkilledVLA 的方法、實驗與限制閱讀，不硬加第二篇；延後是閱讀邊界，不是認定其他論文價值較低。

## 庫務與發布

先確認 root、origin、main、乾淨工作樹與 gh 認證，再 git pull --ff-only（已最新）。官方 PDF 使用現有 pdftotext，未安裝重型依賴；網頁抽取工具不支援目前 backend，改以 curl 取得官方摘要／HTML，不以工具失敗補造內容。

新增單篇及本日索引，更新年度／論文總索引與根 README 短入口；研究導覽僅補「交還後狀態可辨識性」這一新增判準，不改舊筆記閱讀範圍。提交前檢查相對連結、篇數與 git diff --check，只 stage 本次檔案；push main 後依本機 scripts/deploy_pages_local.sh 建置、推 gh-pages，獨立讀回 SHA、Pages source／branch build 及正式首頁／日期索引／單篇。實際發布結果見當次交付，不使用 GitHub Actions 建置或部署。
