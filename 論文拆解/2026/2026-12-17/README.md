# 2026-12-17 論文研究

今日新增 **1 篇方法閱讀筆記**，不湊第二篇。提交日候選窗口為 2026-12-10 至 2026-12-16；實際在 2026-12-17（Asia/Taipei）09:00 後擷取。開始時程式計數今日非 README Markdown 為 0，本次新增 1，上限 2。

## 今日選文

1. [AtomHarness：省下逐步推理，要先付出可檢查介面；交接通過不等於任務完成](./01-atomharness-省下逐步推理要先付出可檢查介面而交接通過不等於任務完成.md)
   - [2612.22959v1](https://arxiv.org/abs/2612.22959v1)，2026-12-14 18:59:36 UTC 提交。
   - **實讀**：官方 13 頁 PDF 的摘要、導論、§3 方法、§4 設定、§5–6 實驗／消融／交接、結論與 Limitations、附錄 A–F 及表 1–11；相關圖說已讀，未逐幅視讀、審碼或重跑。昨日僅摘要候選，今日首次方法閱讀。
   - **新增判準**：節省在線推理，先要付出 predicate、規則與 checker 的工程；兩個 benchmark 的 VLA 粒度不同，不能合成通用原子能力。81 倍 token 與相近成功率用的是不同 baseline 列；LIBERO 的裸 VLA／harness 預算也不相同。
   - **仍未驗證**：checker 的獨立誤通過／誤拒絕校準、真機安全與全成本。研究導覽既有交接／驗收路徑已能承接，今日不改。

## 有界發現與候選取捨

即時讀 [cs.RO recent 前 25 筆](https://arxiv.org/list/cs.RO/recent?show=25)，頁面顯示 12-16 公告批次 110 entries 的前 25 筆、recent 全集合 591 entries。只局部篩標題，**不是七日完整普查，也不是讀完 591 篇**；公告日與提交日分開。再讀下列四篇官方摘要／版本頁，優先將昨日延後的交會方法讀透。

- **入選 [AtomHarness（2612.22959v1）](https://arxiv.org/abs/2612.22959v1)**：LLM × VLA × 幾何控制的交接與成本設計，方法／附錄可取得，能核對 checker、executor 分工、配對分母及 headline 比較口徑。庫內此前只有昨日候選，無正式筆記。
- **延後 [RehearseBot（2612.24939v1）](https://arxiv.org/abs/2612.24939v1)**：12-15 17:29:15 UTC；摘要提出共享 formal specification、physical sandbox、同步更新及成功修復轉 skill。值得追「規格與模擬驗收何時能外推真實效果」；本輪僅讀摘要／metadata，未讀模型重建、檢查器與實驗協定，故不把摘要的成功／安全數字寫成已核讀結果。
- **延後 [RoboRSIBench（2612.25122v1）](https://arxiv.org/abs/2612.25122v1)**：12-15 18:54:04 UTC；摘要描述 Playground–Exam、練習預算及凍結 snapshot 後的隔離單次驗收，與研究導覽「經驗取得／凍結驗收」高度相關。尚未讀 reset feedback、隔離機制、DAG transfer 及結果細節，不為第二個名額生成摘要型方法筆記。
- **繼續延後 [Don't Retrain, Re-Frame（2612.22954v1）](https://arxiv.org/abs/2612.22954v1)**：12-14 18:59:19 UTC；今日重讀官方摘要／metadata。座標重錨定與 frozen VLA 的介面很值得比較，但真值 masks／offsets、合成視圖、simulator-rendered views 與 deployable perception 必須逐表分開；尚未讀方法與協定，不合併宣稱部署泛化。

四份無版本官方頁當下皆只列 v1，未見 withdrawn／withdrawal 標記。寫作前精確搜庫：AtomHarness／Re-Frame 僅昨日候選；RehearseBot／RoboRSIBench 無既有命中。寫作後再次核對正式筆記唯一及今日篇數。

## 庫務與發布

起始已核 root、origin、main、乾淨工作樹與 gh 認證，再 `git pull --ff-only`（已最新）。PDF 以現有 curl／pdftotext 取得，未裝重型依賴；字型警告與實讀邊界見正文，暫存僅留 runtime scratch。

本次僅更新本日筆記／日期索引、年度／論文總索引、根 README 短入口；不修改舊筆記閱讀紀錄。發布門檻為相對連結、`git diff --check`、精確 stage、繁中 commit、main push、本機 `scripts/deploy_pages_local.sh` strict build／gh-pages branch build，以及獨立讀回遠端 SHA、Pages source／build 與首頁／本日索引／文章 HTTP 和正文識別。本段不預先宣稱發布成功，執行結果見排程回報。

[年度索引](../README.md)｜[論文總索引](../../README.md)｜[研究導覽](../../../研究導覽.md)
