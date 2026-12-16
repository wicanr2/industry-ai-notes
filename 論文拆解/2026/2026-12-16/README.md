# 2026-12-16 論文研究

今日新增 **1 篇方法閱讀筆記**，不湊第二篇。候選提交日窗口為 2026-12-09 至 2026-12-15；實際在 2026-12-16（Asia/Taipei）09:00 後擷取。開始時程式計數今日非 README Markdown 為 0，本次新增 1，每日上限 2。

## 今日選文

1. [PLAMI：選擇性接管不是少量接管，曾經成功也不是交還時完成](./01-plami-選擇性接管不是少量接管而曾經成功不是交還時完成.md)
   - [2612.19034v1](https://arxiv.org/abs/2612.19034v1)，2026-12-11 18:59:41 UTC 提交。
   - **實讀**：官方 PDF 摘要、導論、§3 方法、§4 相關主實驗、§5，附錄 A 工具／執行／隔離、B.1–B.4 成本／基線／oracle／換 policy、C.1–C.2 評分與接管統計、D 真機協定／失敗、E 限制及系統指令文字；B.5 僅相關模型比較文字，未逐一讀完 C 的後續案例。未逐幅視讀、審碼或重跑，詳細邊界見文首。
   - **新增判準**：同工具下省推論費不保證省工期；選擇性接管不表示真機多數只靠 VLA；模擬任一步曾成功，不保證 agent 準確停止及交還時仍完成。
   - **關鍵限制**：真機動作逐次人工批准，報告時間排除批准等待；collision model 不含桌上物件。原文三次到上限的彙總說法與逐案例的兩次超時／一次誤判有口徑差異，保留而不自行修補。

## 有界發現與候選取捨

即時取得 [cs.RO recent 前 25 筆頁面](https://arxiv.org/list/cs.RO/recent?show=25)，顯示 2026-12-15 公告批次 190 entries 的前 25 筆，recent 全頁集合標 605 entries；只局部篩標題，**不是讀完 605 筆，也不是完整七日普查**。公告日不等於提交日。另重訪既有尚未正式成文的兩個候選，讀下列四篇官方摘要／版本頁。

- **入選 [PLAMI（2612.19034v1）](https://arxiv.org/abs/2612.19034v1)**：交會 LLM、VLA、執行監督和真機接管，有同工具 baseline、成本／時間分母、oracle 及真機批准協定可核對。昨日只有候選；今日首次讀方法與相關實驗，不冒充舊筆記已補讀。
- **延後 [AtomHarness（2612.22959v1）](https://arxiv.org/abs/2612.22959v1)**：2026-12-14 18:59:36 UTC；已讀摘要與 metadata。摘要提出以可檢查效果的 atomic action 組織執行、按 executor 強項派工並在失敗時呼叫 agent，值得與 PLAMI 的介面／監督成本對照；但本輪未讀它的 effect checker、失敗判斷來源及實驗公平性，不把少呼叫／高成功的摘要數字寫成已核讀結論。不是判為弱文，而是不為第二個名額寫未讀方法的筆記。
- **延後 [Don't Retrain, Re-Frame（2612.22954v1）](https://arxiv.org/abs/2612.22954v1)**：2026-12-14 18:59:19 UTC；已讀摘要與 metadata。凍結 VLA 的幾何座標介面值得追；摘要同時列真值 offsets／masks、合成或 simulator-rendered views 與 deployable perception 等不同協定，本輪未讀方法及各表分母，不把它們合併成現場泛化結果。
- **保留 [Probe Hygiene（2612.16903v1）](https://arxiv.org/abs/2612.16903v1)**：2026-12-10 15:12:27 UTC；今日重讀官方摘要／metadata。它的 nested configuration selection、paired interventions 與 readout 基線值得另讀，本輪仍未讀方法，不重複生成摘要筆記。

四份無版本官方頁當下皆只列 v1，未見 withdrawn／withdrawal 標記。寫作前精確搜庫：PLAMI 原僅命中 12-15 候選，Probe Hygiene 僅既有候選 README；AtomHarness／Re-Frame 無命中。寫作後再搜確認 PLAMI 僅多本日一篇正式筆記；未新增重複 arXiv 筆記。

## 庫務與發布

root／origin／main／工作樹／gh 認證先驗；起始乾淨，`git pull --ff-only` 回報已最新。HTML 擷取工具因 backend 限制不可用，改從官方摘要頁直接 HTTP 取得 metadata，並用既有 curl／pdftotext 讀 PDF，未安裝重型依賴。擷取暫存留在 runtime scratch，不入庫。

本次最小更新本日、年度、論文總索引與根 README；研究導覽不改，現有交接／完成驗收路徑不因單篇擴寫。發布門檻為相對連結檢查、`git diff --check`、精確 stage／繁中 commit、main push、`scripts/deploy_pages_local.sh` 本機 strict build 和 gh-pages branch build，最後獨立讀回遠端 SHA、Pages source／build 及首頁／本日索引／文章 HTTP 與正文。此處記流程，不預先宣稱執行成功；結果以本次排程回報為準。

[年度索引](../README.md)｜[論文總索引](../../README.md)｜[研究導覽](../../../研究導覽.md)
