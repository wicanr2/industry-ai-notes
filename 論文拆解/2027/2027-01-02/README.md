# 2027-01-02 論文研究

今日新增 **1 篇方法閱讀筆記**，不湊第二篇。近七日候選提交窗口採 **2026-12-26 至 2027-01-01**；擷取與閱讀於 2027-01-02（Asia/Taipei）09:01 後。開始時今日非 README Markdown 為 0，本次新增 1，每日上限 2。

## 今日選文

1. [PhaseRUA：階段交接不是物理驗收，而少 tokens 也可能多耗時](./01-phaserua-階段交接不是物理驗收而少tokens也可能多耗時.md)
   - [2612.48877v1／官方原文](https://arxiv.org/abs/2612.48877v1)；Jinghong Xu、Shengdong Du、Xiuwen Yi、Jie Hu、Yan Yang、Tianrui Li；2026-12-30 17:05:28 UTC 提交。
   - **實讀**：官方 9 頁 PDF 摘要、§1–5（含全部方法、主要實驗／消融）及附錄 A.1–A.3；另以官方 HTML 交叉核對主表及統計口徑。以文字抽取為主，未逐圖視讀，未審碼或重跑；真機是原文未來工作，不假稱已驗證。
   - **新增判準**：phase 前進可容許位置殘差；支撐／部分插入／鬆爪分離；兩技能合用的 tokens 更少，卻未必比 grasp-only 快。
   - **數字保留**：Table 2 的 K1 calls／episode、tokens／call 與 tokens／episode，不符合 §4.1 所定義的共同分母恆等式；PDF 與 HTML 一致，待逐 episode logs 釐清，不能自行更正。

## 有界候選與取捨

本次讀取 [cs.RO recent 前 100 筆](https://arxiv.org/list/cs.RO/recent?show=100) 題名／metadata；頁面 recent 共標示 538，首 100 是 **2027-01-01 公告批次**。公告日不等於個別提交日。另延續昨日候選、查 arXiv ID 與目前版本。這是機器人與 LLM 交會優先的有界掃描，不是 cs.CL／cs.AI／cs.RO 七日全量普查。

- **入選 PhaseRUA（2612.48877v1）**：庫內原先僅昨日候選，沒有既有單篇。今日取得方法、實驗與訓練／控制附錄，足以實質對讀決策分工與物理交接。查目前未指定版本的官方 abs 頁僅 v1、未見撤稿標記；題名與 PDF 少一個 Efficient 的差異亦保留於筆記。
- **續候選 [MEMI（2612.48606v1）](https://arxiv.org/abs/2612.48606v1)**：提交 2026-12-30 15:09:38 UTC。庫內僅候選紀錄；今日核版本 metadata，版本頁未見撤稿標記。昨日摘要所提出的示範反推記憶監督仍值得讀，但**今日未讀方法／實驗，不評價其成功率或記憶因果機制**。
- **新候選 [DreamOne（2612.51192v1）](https://arxiv.org/abs/2612.51192v1)**：提交 2026-12-31 18:58:47 UTC。今日已讀官方摘要與 metadata，僅 v1、未見撤稿標記；查庫內 ID 未有既有單篇。摘要提出以影片自評篩選與 test-time finetuning 改善 WAM，與既有表徵／經驗線索相關；**本次未讀方法、評分校準與實驗，不能把想像影片成功當作物理執行證據**。

本次把時間用於 PhaseRUA 的訓練、控制邊界、消融與 token 統計對帳；其餘保留候選，不為篇數補摘要文。不入選不是品質判負，也不改寫昨日筆記的實讀範圍。

## 庫務與發布邊界

先確認 root／origin／main／乾淨 status 與 gh 認證。無參數 `git pull --ff-only` 回報「無法快轉至多個分支」，改以明確目標 `git pull --ff-only origin main` 成功，結果已最新；未更改 git 設定或覆蓋其他工作。

已讀編輯規範、README、研究導覽、近期日期／年度／總索引，以及本次本機 Pages 發布規則與腳本。更新日期、年度、論文總索引與首頁短入口；本論文任務不重寫研究導覽。來源暫存僅放 scratch，未加入 repository，未安裝重型 PDF 相依。

**並行邊界**：閱讀期間同時執行的月度整理修改 README、研究導覽、思考模型索引與證據交接模型，並已因本論文目錄出現而停止發布（該次輸出 2027-01-02 09:05:45）。本任務保留其工作樹修改，不代提交或回復；README 只暫存本論文的最新入口與短連結兩項變更。為避免將未提交的月度內容混入正式站，發布改從本次 main commit 的 scratch 乾淨本機 clone 執行原有 `scripts/deploy_pages_local.sh`；不使用 Actions，不改部署腳本。原 checkout 若仍有月度未提交修改，不能宣稱整體工作樹乾淨。

提交前檢查每日篇數、相對連結、diff 與 `git diff --check`；main push 後執行本機 strict build／gh-pages 發布，獨立讀回 Pages source／branch build，驗證首頁、今日索引與新文章正文。此處不預先宣稱部署成功，發布結果以本次排程回報為準。

[2027 年度索引](../README.md)｜[論文總索引](../../README.md)｜[研究導覽](../../../研究導覽.md)
