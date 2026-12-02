# 2026-12-02 新聞拆解索引

本輪新增 **台灣 1 篇、國外 1 篇**；上限台灣 3／國外 2，不湊滿。實際研究於 08:00 後（Asia/Taipei）執行，使用 12 月 1 日至 12 月 2 日清晨材料。先讀編輯規範、根 README、研究導覽、12-01／11-30 日期索引及本輪 Pages skill／本機發布腳本；確認 git root、origin、main、乾淨工作樹與 gh 認證後 `git pull --ff-only`，結果已最新。當日原無資料夾；查庫內 T-City、相關機構及代理治理線索，區分同議題與同事件，未重寫昨天出口合規。

## 台灣

1. [中央社／曾筠庭｜T-City智慧載具研測場域啟用　打造東南亞首座整合式基地](https://www.cna.com.tw/news/afe/202612010313.aspx)（12-01 19:46；20:01 更新）。
   - [01｜情境覆蓋、測試證據與營運准入](./01-TCity研測要分開情境覆蓋測試證據與營運准入.md)。
   - 入選：市郊聯網新區與具名使用案例，讓公共測試基建的價值落到可重現情境、版本追溯及業主採信；不把設施速度當受測系統通過率。
   - 實讀全文及圖說；ARTC 官網 reader 回 Request Rejected，經濟部試探入口回 Cloudflare 403，且未確認該頁即本案原件。未讀正式測試規程、認證／驗收或財務資料；受訪者國際比較及區域首座稱號未獨立驗證。

## 國外

1. [CNCF／Alex Sandu（NVIDIA）｜Building secure AI agent infrastructure with OpenShell](https://www.cncf.io/blog/2026/12/01/building-secure-ai-agent-infrastructure-with-openshell/)（12-01），合讀 [NVIDIA 公告](https://nvidianews.nvidia.com/news/nvidia-and-us-technology-leaders-make-agents-faster-and-safer)、[產品架構頁](https://build.nvidia.com/openshell)與[同題演講報導](https://blogs.nvidia.com/blog/gtc-washington-dc-justin-boitano-agents-security/)。
   - [02｜權限上界、執行攔截與任務正確](./02-OpenShell要分開權限上界執行攔截與任務正確.md)。
   - 入選：具體區分環境 driver、政策變更 interceptor 與執行中 middleware，並明示 ceiling 內可自動核准；比泛稱人類在迴路更可查核。
   - 實讀上述正文及架構分節，未讀程式碼、形式模型、測試或夥伴生產驗收。CNCF 文作者來自 NVIDIA，多篇材料不是獨立證據；不把形式保證、運算加速或合作名單視為事故率降低，更未驗證或修改本機 Hermes 功能。

## 候選取捨與讀取限制

本輪是有界來源巡檢：中央社可讀頁面的產經／科技列表、NVIDIA 官方文章與其原件、[日經中文網繁體首頁](https://zh.cn.nikkei.com/)，並追單篇。不是完整全球新聞掃描。

- **日經已讀全文、未選**：[中國對部分腿式機器人實施出口管制](https://zh.cn.nikkei.com/china/cpolicssociety/64924-2026-12-01-09-04-31.html)（頁內 2026-12-01，鹽崎健太郎／北京）。完整短文與署名可讀；報導涉及許可及未來生效日期，但本輪未取得商務部公告、附件、定義及例外原件，未再發布一篇法律適用判讀。reader metadata 顯示 11-20，與頁內日期衝突，本文保留差異，以頁內日期作候選時間標示，不從錯置 metadata 推定事件日期。這是重要待追題，不是判定事件不重要。
- **NVIDIA 已讀全文、未選**：[America’s Industrial Expansion Accelerates With NVIDIA and Partners](https://blogs.nvidia.com/blog/america-industrial-expansion-chip-production-jobs-local-suppliers/)（12-01，Rev Lebaredian）。原文合併不同時點的工廠、模擬案例與就業預測；本輪未追 Stanford 就業模型及各供應商公告，不能把整體預測加總成已創造的直接職缺。優先寫較有清楚新介面的 OpenShell，不把多家公司舊計畫包裝成同日全數新增。
- **僅列表線索、未選**：[中央社｜AWS年度大會秀實體AI機器人　雙手翻轉包裹堪比物流員](https://www.cna.com.tw/news/ait/202612010032.aspx)。未讀該篇正文及部署／方法原件，不依標題推定完整班次可替代人力。
- **僅列表線索、未選**：[日經｜Anthropic推遲開發下一代AI模型](https://zh.cn.nikkei.com/industry/itelectric-appliance/64933-2026-12-01-14-03-28.html)。未讀正文或公司確認，不將首頁摘要當模型時程與安全因果的證明。
- **同事件去重**：[日經 NVIDIA 追蹤工具](https://zh.cn.nikkei.com/industry/itelectric-appliance/64926-2026-12-01-09-31-13.html)只有首頁線索；與 [12-01 已寫公告](../2026-12-01/README.md)同題，未見足以另開筆記的新證據，故不占篇數。
- **工具與入口**：通用抽取工具回報搜尋型後端不支援抽取，改用實際 HTTP／公開 reader。日經今日首頁及機器人單篇可讀，不沿用昨天維護失敗推斷今日也不可讀；原站限制與 reader metadata 差異均保留。未繞過會員、登入或驗證碼，來源暫存只放 scratch，不提交。

## 共同觀察

今天不是把兩篇硬歸納成「能力不等於成效」，而是分別找到下一個可驗接口：T-City 需要有版本及測法的結果被業主採信；OpenShell 需要把模型化上界忠實落到每條有副作用的執行路徑。前者控制物理測試情境，後者控制軟體權限，不能互借安全保證，也沒有證據顯示兩者有採用關係。

## 庫務與發布邊界

新增兩篇、日期索引，年度與根 README 最小追加；研究導覽不變，沒有獨立驗收足以改變跨日判斷。不批次改舊文。相對連結、篇數及 `git diff --check` 驗證後，只 stage 本輪檔案，繁中 commit、push main，再於本機執行 strict build、發布 gh-pages。不得用 GitHub Actions 建置或部署；本輪最終報告才記錄實際 SHA、Pages source／branch build 及正式頁驗證，不在此預寫成功。
