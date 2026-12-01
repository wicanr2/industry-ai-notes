# 2026-12-01 論文研究

今日新增 **1 篇方法閱讀筆記**。候選提交日期窗口為 2026-11-24 至 2026-11-30；擷取／實讀於 2026-12-01（Asia/Taipei）09:00 排程執行期間。開始時本日非 README Markdown 為 0，新增後為 1；最多二篇，不為配額補摘要。

## 今日選文

1. [COMPASS：編譯任務場能約束選物，但不能代替接觸能力與場景更新](./01-compass-編譯任務場能約束選物但不能代替接觸能力與場景更新.md)
   - [2611.37941v1](https://arxiv.org/abs/2611.37941v1)，Xiaoshen Han、Jiahang Cao、Xinghang Li、Tao Kong、Hang Lai、Weinan Zhang；2026-11-27 18:58:09 UTC 提交。
   - **實讀**：官方版本 PDF 摘要、§1–5、同份 PDF supplement §6–11，包含勢能／編譯／控制方法、資料、主結果、接口及模型／policy 消融、提示、評估分母與計時；HTML 核對版本與章節。未審碼、看影片、逐圖視覺核驗或重跑。
   - **新增機制**：初始語意編成可在線檢查的場，量測更新帳本，近目標交回 policy。把持續語意約束、接觸能力、場景有效期與總工時分帳。
   - **主要邊界**：有限四項桌面真機任務、每布局一次；勢能不是物理安全證明；大場景變化需要重編譯；表中執行時間不含離線編譯。

## 有界搜尋與候選取捨

本次取得並檢視 [cs.RO recent 首 50 筆](https://arxiv.org/list/cs.RO/recent)的標題／metadata，頁面顯示 2026-11-30 批次首 50／177、recent 總數 677。這是有界的機器人交會研究搜尋，不宣稱遍查全 arXiv 或所有 LLM 分類；候選日期以各摘要頁 submission history 為準，不混用 11-30 公告批次。

- **入選 COMPASS（2611.37941v1）**：場／帳本／policy 分工直接延伸庫內控制與記憶線索；取得方法、主結果與附錄，可拆分接口及成本而不只重寫摘要。
- **延後 [CogACT2（2611.37948v1）](https://arxiv.org/abs/2611.37948v1)**：2026-11-27 18:59:03 UTC。已讀官方摘要／metadata；相機座標統一與 ImageAct 監督值得核對，但未讀校準／訓練與公平比較原文，不把摘要效能主張列成已驗證結果。
- **延後 [Metric-VLA（2611.37830v1）](https://arxiv.org/abs/2611.37830v1)**：2026-11-27 17:53:15 UTC。已讀官方摘要／metadata；物件位姿與剩餘目標的接口可供後續對讀，但未核追蹤融合、資料與基線，不由摘要數字推成已驗證機制。
- **仍延後 [Toward Agentic Robotics（2611.34778v1）](https://arxiv.org/abs/2611.34778v1)**：2026-11-25 17:39:10 UTC；重讀官方摘要／metadata，七組 controlled studies 與 tuning 預算仍未讀，不把其 online agent 與今日真機接口比較當成同一已驗證實作。

上述四篇現行摘要頁皆只列 v1，未見撤稿標示。寫入前精確 ID 查重：COMPASS／CogACT2／Metric-VLA 在庫內無紀錄；Toward Agentic Robotics 僅既有日期 README 候選，沒有非 README 單篇。今天優先把 COMPASS 的方法與附錄口徑讀清楚，其餘未完成方法閱讀，不硬加第二篇。

## 庫務與發布

root／origin／main／乾淨工作樹及 gh 認證先確認；git pull --ff-only 顯示已最新。官方版本 PDF 用現有 pdftotext 抽取，有字型警告但文字可讀；未安裝重型套件。新增單篇及本日索引，更新年度／論文總索引、根 README 短入口；研究導覽僅補「語意預付與有效期」的新增接口判準，不改舊文閱讀範圍。

提交前檢查 Markdown 相對連結、每日篇數與 git diff --check，只 stage 本次檔案；push main 後本機執行 scripts/deploy_pages_local.sh。再獨立讀回 main／gh-pages SHA、Pages source／branch build，檢查首頁、日期索引及單篇的 HTTP 與正文識別。發布結果以本次交付回報為準，不使用 GitHub Actions 建置或部署。
