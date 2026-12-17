# 2026-12-17 新聞拆解索引

本輪新增 **台灣 1 篇、國外 1 篇**，不補滿上限。研究於 2026-12-17 08:00 後（Asia/Taipei）執行，入選原件均發表於 12-16。先讀編輯規範、根 README、研究導覽、最近的 12-16 日期索引及年度索引開頭，依已載入的本機 Pages 發布 skill 與 repo 腳本操作。核對 git root、origin、main、乾淨工作樹與 gh 認證後，`git pull --ff-only` 回報已最新；當日原無新聞檔案。以 Silicon Box／SiPlet、Almae／Lumiere 搜尋新聞庫，未見同事件稿件；公告的不同來源形式只算同一事件。

## 台灣

1. [聯華電子｜與 Silicon Box 合作推進面板級封裝](https://www.umc.com/zh-TW/News/press_release/Content/technology_related/20261216)（12-16）。
   - [01｜聯電面板封裝：設計沿用、產品世代與量產驗收](./01-聯電面板封裝要分開設計沿用產品世代與量產驗收.md)。
   - **入選**：官方明列整合進度、產品世代及設計移轉主張，可辨認新平台該接受哪些驗收，不只追 AI 封裝需求。
   - **讀取邊界**：公開 reader 正文已讀；原站直接擷取 403。未取得客戶驗收、成本、良率或契約，也未逐圖讀取。20 億顆屬 SiPlet-F 的公司歷史出貨聲明，不能移植為 SiPlet-L 成績。

## 國外

1. [STMicroelectronics｜Almae 雷射能力與 ST Lumiere 平台](https://newsroom.st.com/media-center/press-item.html/stmicroelectronics-acquires-laser-capabilities-from-almae-and-unveils-st-lumiere-2026-c3430.html)（12-16），合讀原站 [PR C3430C PDF](https://newsroom.st.com/wp-content/uploads/2026/12/C3430C-Dec-16-2026-ST-Lumiere-announcement_FINAL-FOR-PUBLICATION.pdf)。
   - [02｜ST Lumiere：光源能力、授權邊界與整鏈交付](./02-STLumiere要分開光源能力授權邊界與整鏈交付.md)。
   - **入選**：附錄明限 end-to-end 範圍，且各製造節點有不同進度；適合分析一站式究竟減少哪些協調，而非把光源能力取得寫成全公司收購。
   - **讀取邊界**：網頁正文／附錄及四頁官方 PDF 文字層已讀；兩者同稿，不作獨立查證。未讀契約、技術資料表、法說問答或客戶驗收。完整平台的性能與供應韌性未獨立驗證。

## 候選取捨與擷取限制

這是有界公開來源巡檢，不是完整全球新聞普查。本輪包含中央社產經／科技與國際列表、公司原件及日經中文網繁體版；只有實際讀到正文者才分析其內容。

- **台灣，列表候選／正文不可讀、未選**：[中央社｜聯電通過 1389 億元預算供建置產能](https://www.cna.com.tw/news/afe/202612160349.aspx)（列表 12-16 20:52）。reader 回目標 503／no healthy upstream，未取得正文或重訊原件，不解析預算用途，不將其與本日封裝合作拼成同一筆 AI 投資。
- **台灣，列表候選／正文不可讀、未選**：[中央社｜台鋼跨 AI 光通訊市場、新產線 2028 年放量](https://www.cna.com.tw/news/afe/202612160358.aspx)（列表 12-16 21:51）。reader 同樣回目標 503；沒有取得訂單、投資及量產細節，不從標題推供應關係或已可交付規模。同列表的[台鋼跨入 AI 賽道](https://www.cna.com.tw/news/afe/202612160359.aspx)先視為同題候選，不拆兩篇湊額。
- **台灣，僅列表、未選**：[中央社｜鴻海亞灣超算取得設備](https://www.cna.com.tw/news/afe/202612160312.aspx)（12-16 18:47）。未讀採購重訊與接電／驗收文件，不將設備交易等同已上線或持續付費算力。留待有交付原件時再看。
- **國外，僅列表、未選**：[中央社轉路透｜SpaceX 與博通開發 AI 晶片](https://www.cna.com.tw/news/aopl/202612170012.aspx)（12-17）。本輪未讀原報導及公司證實，不從標題補設計分工、客戶或產品時程；不為第二篇國外稿湊額。
- **國外／日經，來源不可讀**：[日經中文網繁體首頁](https://zh.cn.nikkei.com/)直接請求 403；正常與 skill 指定巢狀 reader 均僅取得系統維護通知及目標 504 警告。沒有可據以選文的正文，不把維護頁當今日新聞，也不從片段補日本企業／製造新聞。
- **工具限制**：通用抽取後端回報僅支援搜尋、不能抽取，改用 curl／公開 reader；ST PDF 由原站直接下載並讀文字層。中央社列表經 reader 取得且可辨認時間，個別頁失敗另列，不能將列表可讀視為正文已讀。原始取得檔案只留 scratch；未繞過登入、付費或驗證碼。

## 共同觀察與跨日判斷

**能力拼圖和客戶驗收不是同一份證據。** 聯電案應把 SiPlet-F 的製造履歷與 SiPlet-L 的新平台分開；ST 案應把已量產模組與仍在轉移／建置的環節分開。兩案都可用「保留什麼、變更什麼、誰驗收、誰負責」追蹤，但不是供應商採用、合作或相同規格的證明。

本輪增加平台與製造進度原件，尚無新的客戶全鏈驗收、完整成本或持續交付結果，不提高跨日商業成熟度判斷，故研究導覽不改。分析不回填舊日期、不批次改寫舊筆記，也不變更任何排程。

## 庫務與發布

本次只新增兩篇與日期索引，最小更新年度索引、根 README 的最新入口與一則近期連結。相對連結及 `git diff --check`、diff 審查通過後，只 stage 本次五個檔案，以繁中 commit／push main，再執行本機 `scripts/deploy_pages_local.sh` strict build、gh-pages 推送與 Pages branch build。不使用 GitHub Actions；實際 SHA、source 與正式站驗證見本輪最終回報，不在索引預寫上線成功。
