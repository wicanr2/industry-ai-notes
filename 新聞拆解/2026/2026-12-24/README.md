# 2026-12-24 新聞拆解索引

本輪新增 **台灣 1 篇、國外 1 篇**。研究於 2026-12-24 08:01 後（Asia/Taipei）執行，選入 12-23 公開材料；不是把後取得資料寫成整點已知。先讀編輯規範、根 README、研究導覽、12-23／12-22 日期索引及年度索引開頭，確認 git root、origin、main、乾淨工作樹與 gh 認證，才 `git pull --ff-only`（已最新）。開始時今日目錄不存在；依矽穿孔／GrayMatter／Ingalls 等關鍵字巡檢既有新聞，未見兩項事件已發布，不重寫 12-23 鴻海川崎案。

## 台灣

1. [國科會｜深紫外光結合深度學習的矽穿孔檢測](https://www.nstc.gov.tw/folksonomy/detail/a8e4eddb-0c28-4bba-9228-29ebf47a5144?l=ch)（2026-12-23；機關新聞稿、無個人作者），對讀[中央社原文](https://www.cna.com.tw/news/afe/202612230133.aspx)（趙敏雅；12-23 13:10，13:21 更新）。
   - [01｜光譜反算、規格交集與產線判退](./01-矽穿孔檢測要分開光譜反算規格交集與產線判退.md)。
   - **入選**：具名技轉和量測規格提供可追蹤新增證據；雙向模型一致性、各項極值能否同時成立、產線判退各需不同驗證。
   - **讀取限制**：已讀官方及中央社新聞主文，未讀論文、原始量測、技轉契約與客戶驗收；兩篇部分同源，不能當兩組實驗。解析度不是準確度，單次量測不是整片節拍。

## 國外

1. [HII｜HII and GrayMatter Robotics Deploy First Physical AI Capability at Ingalls Shipbuilding](https://www.hii.com/news/hii-and-graymatter-robotics-deploy-first-physical-ai-capability-at-ingalls-shipbuilding)（2026-12-23；公司新聞稿、無個人作者），補讀[8 月條件採購背景](https://www.hii.com/news/hii-signs-performance-based-production-agreements-with-path-robotics-and-graymatter-robotics)（2026-08-06，非今日候選）。
   - [02｜現場驗收、人工監督與條件採購](./02-HII現場驗收要分開測試移轉人工監督與條件採購.md)。
   - **入選**：有具名買方場址 SAT 聲明，比供應商展示多一層證據；同時可校正最高額度與實際釋單的差別。
   - **讀取限制**：主稿直接頁面及 reader 正文、背景 reader 正文；未讀 FAT／SAT 報告、影片、合約、完整班次與安全紀錄。超過 40 表面的案例屬 FAT；最高 9 億美元是兩供應商七年附條件合計，不歸入本次設備收入。

## 候選、取捨與來源限制

本輪是有界巡檢，不宣稱完整涵蓋市場。入口包括[中央社產經列表](https://www.cna.com.tw/list/afe.aspx)（reader 轉向產經新版）、國科會原件、HII 公開新聞與[日經中文網繁體版](https://zh.cn.nikkei.com/)。正文、列表與背景舊文分開。

- **台灣／已讀新聞主文，未選**：[中央社｜台灣保險大語言模型專案啟動　首版拚明年第4季出爐](https://www.cna.com.tw/news/afe/202612230343.aspx)（蘇思云；12-23 21:25，22:01 更新）。主文到編輯署名可讀，新增共同資料權責、評測及專業人員保留理賠決策的規劃；本輪未取得授權／治理與評測原件。將「2027 年初版」保留為規劃，不從 34 家響應推付費部署與爭議減少；值得追蹤但不為第二篇台灣名額擴寫成已實現成效。
- **台灣／僅列表，未選**：[科學園區審議會通過 8 投資案](https://www.cna.com.tw/news/afe/202612230340.aspx)、[亞翔新簽約題](https://www.cna.com.tw/news/afe/202612230242.aspx)、[光隆精密 AIDC 應用](https://www.cna.com.tw/news/afe/202612230298.aspx)。未讀審議／合約／產品原件，不由標題計算可用產能、營收或採用。
- **台灣／僅列表，未選**：[研華網路攻擊](https://www.cna.com.tw/news/afe/202612230348.aspx)。未讀事件公告、影響範圍與恢復證據；不從「未影響營運」標題推完成排除或安全性。
- **國外／僅列表，未選**：[AI 代理治理風險評估報導](https://www.cna.com.tw/news/ait/202612230167.aspx)。未取得該測試原件與情境、分母，不把擬人標題變成通用模型行為判斷。
- **國外／日經不可讀**：一般 reader 與 skill 指定巢狀 reader 均返回系統維護通知，標示目標 403；未取得新聞正文。這是本次讀取結果，不沿用前日 504 或空白情況，不補日本產業消息、不繞過登入／付費。
- **工具限制**：網頁抽取工具回報目前後端只能搜尋、不能抽取；改直接 HTTP／公開 reader 讀正文。額外 HTML metadata 掃描命令遭 cron 安全閘擋下，未執行；未降低安全設定，不為缺失發布時刻或論文連結補值。原始擷取只存 scratch、不提交。

## 共同觀察與跨日判斷

兩案共有的是**局部證據搬到下一個責任環節時，需要重新定義適用條件**：雙模型相符不是獨立真值，FAT 案例不是 SAT 全部分布；技轉與條件採購也不是已交付收入。它們是證據接口對讀，不是共同技術、供應關係或相同實驗。

新增事件使既有問題更具體，尚未改變跨日判斷；研究導覽不更新，舊筆記不批次重寫。根 README 只更新最新新聞入口與一則精選連結。

## 庫務與發布界線

本輪只提交兩篇新聞、當日索引、年度索引與根 README 小幅入口變更。先檢查相對連結、diff 與 `git diff --check`，只 stage 本次檔案，以繁中訊息提交與 push main；核對遠端 SHA 後執行本機 `scripts/deploy_pages_local.sh` strict build、推 gh-pages、Pages branch build。此處不預寫發布成功，實際 SHA、source、build 與首頁／索引／各篇正文驗證見本輪交付；不用 GitHub Actions 建置或部署。
