# 2026-12-05 論文研究

今日新增 **1 篇方法閱讀筆記**。近七日候選窗口為 2026-11-28 至 2026-12-04；擷取／閱讀於 2026-12-05（Asia/Taipei）09:00 排程期間。開始時今日非 README Markdown 為 0，本輪新增 1；每日最多二篇，不為上限湊第二篇。

## 今日選文

1. [WAIT：內部關係能預警失敗，但早報不等於及時救回](./01-wait-內部關係能預警失敗但早報不等於及時救回.md)
   - [2612.06308v1](https://arxiv.org/abs/2612.06308v1)，Ziyao Shangguan、Ann Song、Tesca Fitzgerald；2026-12-03 18:59:09 UTC 提交。
   - **實讀**：官方 27 頁 PDF 摘要、主文 §1–7，表 1–10，附錄 A.1–A.5、B.1–B.7 與 C 的圖說／評估協定。D／E 僅確認 survivor 圖說；曲線未逐點視覺量測，未審碼／重跑／真機驗證。使用既有 pdftotext，無重型依賴。
   - **入選理由**：關係特徵對照原始訊號、task-disjoint 切分及監測器運作點，能具體檢查「內部訊號有用」到「報警是否有現場收益」之間的證據交接。
   - **重要保留**：終局標籤不是失敗起點；首次偵測只平均已抓到的失敗；目標 episode FPR 不等於未見任務實得 FPR；沒有閉迴路救援與完整監測延遲量測。

## 有界發現與候選取捨

檢查 [cs.RO recent](https://arxiv.org/list/cs.RO/recent?skip=0&show=50) 的前五十筆題名與 metadata，當時頁面為 2026-12-04 公告批次；另直接核對下列 LLM 經驗記憶候選的官方摘要頁。沒有完整掃描全部 arXiv 分類，也不把公告批次視為提交日。候選均在近期窗口內。

- **入選 [Introspective Features for Failure Prediction in Vision-Language-Action Models（2612.06308v1）](https://arxiv.org/abs/2612.06308v1)**：完成方法、實驗協定與相關分析閱讀；主文到附錄有足夠原件辨別優勢與未驗部署條件。
- **延後 [Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates（2612.06252v1）](https://arxiv.org/abs/2612.06252v1)**：2026-12-03 18:43:37 UTC 提交。已讀官方摘要與 metadata；coding agent 修改示範產生程式、再訓練與評估學生政策的閉環很有價值，但未讀方法、反覆搜尋預算、獨立凍結測試與 sim-to-real 協定。摘要的成功率宣稱未在本輪核實，不以數字熱度湊第二篇。
- **延後 [Learning to Learn Experiential Knowledge／NoteTaker（2612.06319v1）](https://arxiv.org/abs/2612.06319v1)**：2026-12-03 18:59:55 UTC 提交。已讀官方摘要與 metadata；以後續任務回饋學 notebook 更新，能對接「經驗取得／凍結驗收」線索，但未讀 reward credit、任務流隔離與遷移實驗，不把摘要的 held-out 成績當已審查的泛化證據。

三篇摘要頁均只列 v1，本次未見撤稿標示。以精確 arXiv ID 搜尋庫內既有內容，寫入前皆無紀錄；每日上限按今日非 README 的 .md 計數，不按候選數計。

## 庫務與發布

先驗證 root／origin／main、乾淨工作樹與 gh 認證，再 git pull --ff-only（已最新）。新增一篇與本日索引，更新年度／論文總索引、根 README 短入口；研究導覽不改：本次新增具體機制與評估限制，未提高現場救援／安全成熟度判斷，不需重寫跨篇路徑，舊筆記的閱讀範圍維持不變。

發布依本機 scripts/deploy_pages_local.sh：提交前檢查相對連結、每日篇數、diff／git diff --check；只 stage 本輪檔案，main push 後確認遠端 SHA，再本機 strict build／gh-pages 發布，讀回 Pages source／branch build 並驗證首頁、日期索引與文章正文。實際 SHA 與結果見本次交付；不使用 GitHub Actions 建置部署。

[年度索引](../README.md)｜[論文總索引](../../README.md)｜[研究導覽](../../../研究導覽.md)
