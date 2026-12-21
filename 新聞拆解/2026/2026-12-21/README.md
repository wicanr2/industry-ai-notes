# 2026-12-21 新聞拆解索引

本輪新增 **台灣 1 篇、國外 1 篇**；不湊滿每日上限。實際研究於 2026-12-21 **11:05 後（Asia/Taipei）**執行，不把本輪讀到的更新冒充 08:00 已知。先讀編輯規範、根 README、研究導覽、12-20／12-19 日期索引及年度索引開頭；已核對 git root、origin、main、乾淨工作樹與 gh 認證，`git pull --ff-only` 回報最新。本日原無日期資料夾；搜尋 Garmin／LG Innotek 等關鍵字未見同事件筆記。沿用本機 Pages 發布 skill，不新增排程、不回填日期。

## 台灣

1. [中央社｜Garmin台灣扛9成產值　整合自製是企業DNA不吃「低成本鴉片」【專訪】](https://www.cna.com.tw/news/afe/202612200035.aspx)（江明晏；12-20 11:20，11:47 更新）。
   - [02｜Garmin：在地運作、跨廠移轉與全成本收益](./02-Garmin自製要分開在地運作跨廠移轉與全成本收益.md)。
   - **入選**：新專訪補進台南智慧倉儲運作及方法輸出線索，可以追跨廠能力移轉，而不只是再報台灣占比。
   - **去重**：已讀 [12-11 舊報導](https://www.cna.com.tw/news/afe/202612110221.aspx)，占比與設備支援非本日首次披露；舊稿不作當日新事件。
   - **已讀／限制**：兩篇公開 reader 新聞全文及具名說法；未讀跨廠驗收、系統可靠度或財報原件，不推投報率。

## 國外

1. [The Korea Herald｜LG Innotek gives robots eyes and hands at CES 2027](https://www.koreaherald.com/article/10975107)（Hwang Sun-jun；12-20），對讀 [The Korea Times](https://www.koreatimes.co.kr/business/companies/20261220/lg-innotek-to-showcase-physical-ai-technologies-at-ces-2027)（Lee Gyu-lee；12-20 14:40 KST）及 [CES 官方公司名錄](https://exhibitors.ces.tech/8_0/exhibitor/exhibitor-details.cfm?exhid=0013000001KaMOnAAN)。
   - [01｜LG Innotek：前處理責任、閉迴路驗收與量產採用](./01-LGInnotek感測整合要分開前處理責任閉迴路驗收與量產採用.md)。
   - **入選**：感測與前處理封裝新增責任邊界問題，值得分開元件功能、展車資料顯示與整段工作驗收。
   - **已讀／限制**：兩家公開 reader 全文，官方名錄公司／分類文字。兩篇媒體仍是公司同次預告，不是獨立測試；本次公司發布原件未取得，所試 newsroom 路徑 404，首頁 HTTP 200 但未由首頁取出對應發布連結，不能據此說全站故障或沒有公告。未讀規格、合約與性能原件。

## 候選取捨與來源限制

這是有界巡檢，不是全市場普查。從中央社頁面即時／產經／科技／國際列表、韓國媒體公司報導及日經中文網繁體入口找候選；列表與正文分開，不把標題當完整證據。

- **台灣／僅列表未選**：[總統盃無人機競賽評選惹議](https://www.cna.com.tw/news/afe/202612200125.aspx)（12-20）。本輪未讀完整規則、評分及評審紀錄，無法判斷技術／程序爭議；不從標題裁定公平性。
- **台灣／僅列表未選**：[華碩暫停出貨至部分國家](https://www.cna.com.tw/news/afe/202612200140.aspx)（12-20）。未讀公司正式聲明及管制原文，不推法律身分、受影響範圍或收入規模。
- **台灣／僅列表未選**：[國泰世華網路服務疑遭攻擊](https://www.cna.com.tw/news/afe/202612210020.aspx)及[前一日說明](https://www.cna.com.tw/news/afe/202612200152.aspx)。同一事件合併候選；未取得事故原件，不把銀行說法等同完整鑑識，不湊第三篇。
- **國外／僅列表未選**：[The Korea Times｜AI reshapes banking workforce as Korean banks accelerate job cuts](https://www.koreatimes.co.kr/business/banking-finance/20261220/ai-reshapes-banking-workforce-as-korean-banks-accelerate-job-cuts)（12-20）。僅見 LG 稿側欄，未讀裁員資料及正文，不能把裁員歸因為 AI，不湊第二篇。
- **國外／日經不可讀未選**：[日經中文網繁體版](https://zh.cn.nikkei.com/)正常公開 reader 及 skill 指定巢狀 reader 都回系統維護文字，並標示目標 504。沒有新聞正文；不從片段補日本製造／AI 動向、不繞過付費或登入。
- **工具限制**：一般網頁抽取工具回報目前後端只支援搜尋，無法抽取；改用 curl／公開 reader。全文可讀不等於圖像、引用外部文件與附件全已查證；抓取輸出保留 scratch／工具快取，不提交 repo。
- **按事件去重**：12-20 台大與 Teradyne、12-19 緯創與 Renesas 不重寫。本輪文章序號按實際撰寫順序，分類由本索引明確區分，不用檔號推地域。

## 共同觀察與跨日判斷

**封裝工作不等於免除維護工作。** Garmin 要問母廠方法輸出後，例外和支援成本是否仍留在母廠；LG Innotek 要問前處理進入模組後，買方保留哪些診斷訊號與驗收責任。這是問題對照，不是兩家公司合作、採用相同技術或具同等商業成熟度的證據。

本輪新增的是公司運作說法及產品預告，尚未新增獨立跨廠比較或整鏈驗收。不更新研究導覽，不批次重寫舊筆記；根 README 只更新最新入口與一則近期連結。

## 庫務與發布界線

本輪範圍為兩篇、當日索引、年度索引與根 README。相對連結、`git diff --check` 及 staged diff 檢查後，只 stage 本次檔案；繁中 commit／push main、核對 SHA，再用本機 `scripts/deploy_pages_local.sh` strict build、推送 gh-pages 及 Pages branch build，不用 GitHub Actions 建置／部署。此處不預寫成功；實際 SHA、Pages source／build 與首頁／日期／文章讀回結果見交付回報。
