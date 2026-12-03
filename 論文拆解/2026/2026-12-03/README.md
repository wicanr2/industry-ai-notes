# 2026-12-03 論文研究

今日新增 **1 篇方法閱讀筆記**。候選提交窗口為 2026-11-26 至 2026-12-02；擷取／實讀於 2026-12-03（Asia/Taipei）09:00 排程執行期間。開始時本日非 README Markdown 為 0，完成後為 1，每日上限二篇，不強制補第二篇。

## 今日選文

1. [Relate2Act：關係成立不是程序完成，而選物瓶頸也會丟掉障礙資訊](./01-relate2act-關係成立不是程序完成而選物瓶頸也會丟掉障礙資訊.md)
   - [2612.02433v1](https://arxiv.org/abs/2612.02433v1)，Daniel Ekpo、Pranav Puranik、Prateksha Udhayanan、Anubhav Gupta、Pulkit Kumar、Abhinav Shrivastava；2026-12-01 18:58:24 UTC 提交。
   - **實讀**：官方 24 頁 PDF 摘要、§1–9；補充 A 的相關感知／標籤／模型／訓練／控制段落，B、C 的資料與評估協定，D–F 的相關結果、原生基線及表示／失敗消融，G 的訓練預算。主表及補表 7–17 相關數值已讀；非逐圖、逐任務清單或參考文獻審核，未審碼或重跑。
   - **新增機制**：當前命令與 source／destination 的顯式選擇，將任務進度與精簡幾何控制分流；有 predicate、命令結構、all-object、ACT transfer、freeze／joint 等消融可判別整包提升來自哪裡。
   - **證據界限**：空間關係可被後續步驟撤銷，不能當永久完成事件；模擬 tracked 設定有幾何輔助；選物瓶頸不是障礙避免。保留真機短任務例外、baseline 原生觀測／預算及 failure rerun 分母。

## 有界搜尋與候選取捨

取得 [cs.RO recent 首頁](https://arxiv.org/list/cs.RO/recent)，檢視首 50 筆標題／分類 metadata；擷取頁為 2026-12-02 公告批次的首 50／150，recent 共 821 筆。這是偏 LLM × Robotics／Physical AI 的有界搜尋，不是所有 LLM 分類的完整回顧，也不把公告日當提交日。

- **入選 [Relate2Act（2612.02433v1）](https://arxiv.org/abs/2612.02433v1)**：完整方法、協定、消融可讀，能與進度帳本及交還姿勢舊題形成具體對照；優先釐清關係真值與程序完成、資訊瓶頸與完整物理狀態的差別。
- **延後 [WASD: Writing Agents Steer Dreams（2612.02446v1）](https://arxiv.org/abs/2612.02446v1)**：2026-12-01 18:59:27 UTC。已讀摘要／metadata；改寫 imagined future 的介面及 guidance／skill 差別值得追，但本次未讀方法、恢復協定、post-training 資料及 runtime 校準，不能把摘要成果寫成已核對實驗。
- **延後 [Supervise, Intervene, Improve（2612.02316v1）](https://arxiv.org/abs/2612.02316v1)**：2026-12-01 17:51:40 UTC。已讀摘要／metadata；多人機監督、介入覆蓋與後續學習可接既有救援成本問題，但未讀受試者研究設計、統計敏感度及 preparation cost，不能由摘要推出最佳監督配置或吞吐已顯著增加。

三篇現行摘要頁 submission history 均只列 v1，擷取時未見撤稿標示。寫入前以精確 arXiv ID 查整個 Markdown 庫，均無既存紀錄。只完成 Relate2Act 的方法閱讀，不把延後候選提升為第二篇；這是閱讀取捨，不是宣稱另外兩篇較弱。

## 庫務與發布

先查 root／origin／main／乾淨工作樹及 gh 認證，再 git pull --ff-only（已最新）。PDF 用既有 pdftotext，未裝重型套件；網頁抽取 backend 不支援 URL extraction，改以 Python 標準函式庫取得官方 recent／摘要原頁，沒有從標題補造方法。

新增單篇及日期索引，更新論文總／年度索引與根 README 短入口。研究導覽本次不改：新材料先留在日期與單篇對讀，不為既有「進度、控制、整段驗收分流」重複增加路徑，也不改舊文閱讀標記。提交前檢查相對連結、篇數及 git diff --check，只 stage 本次檔案；push main 後依 scripts/deploy_pages_local.sh 本機 strict build、推 gh-pages，另讀回 Pages source／branch build 與首頁／日期／單篇正文。實際發布結果見當次交付；不使用 GitHub Actions 建置部署。
