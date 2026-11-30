# 2026-11-30 論文研究

今日新增 **1 篇方法閱讀筆記**。候選窗口為 2026-11-23 至 2026-11-29；本次擷取／實讀於 2026-11-30（Asia/Taipei）11:17 後，不冒充 09:00 已知資訊。開始時本日非 README Markdown 為 0，新增後為 1；二篇是上限，不是配額。

## 今日選文

1. [Cairn：物件路線能引導凍結 VLA，但不能代替全臂安全與抓握](./01-cairn-物件路線能引導凍結VLA但不能代替全臂安全與抓握.md)
   - [2611.34914v1](https://arxiv.org/abs/2611.34914v1)，Agelos Kratimenos、Kostas Daniilidis、Evangelos Chatzipantazis；2026-11-25 18:57:29 UTC 提交。
   - **實讀**：版本 PDF 摘要、§1–5，含路線 prior／資料生成／雙向引導、表 1–3、消融與失敗敘述；取得 HTML 核對主文範圍。未取得／未讀 supplement，未逐圖視覺核驗、影片、審碼或重跑。
   - **新增機制**：VLA 意圖反向挑選／修正物件 SE(3) 路線，路線再引導凍結 VLA 的動作生成；分清路線可用、動作可跟隨、全臂執行與完整工作。
   - **重要限制**：Shift 從預先持物開始，不把 95.1% 當完整抓放；PRO 全 episodes 38.0% 與可引導子集 81.1% 分帳；物件路線可通過不保證手臂不碰撞，真機仍是實驗室模擬適配後的小樣本測試。

## 有界搜尋與候選取捨

重新取得並讀 [cs.RO recent 首 50 筆](https://arxiv.org/list/cs.RO/recent)標題與 metadata；頁面顯示 2026-11-26 批次首 50／109、recent 總數 592，未顯示更晚批次。此為本次可取得的頁面，不宣稱全 arXiv 近兩日沒有新文；沒有遍查全分類。候選日期採摘要頁 submission history，不混用公告日。

- **入選 Cairn（2611.34914v1）**：延續 11-29 候選，今日首次完成主文方法與相關實驗閱讀；物件形狀／旋轉、雙向協商及成功分母提供新判準，不重寫既有摘要候選成「昨天已讀方法」。
- **延後 [Toward Agentic Robotics（2611.34778v1）](https://arxiv.org/abs/2611.34778v1)**：2026-11-25 17:39:10 UTC；本次重讀官方摘要／metadata。harness 與模型能力的交互作用值得深讀，但未核七組研究、調參預算與 benchmark 切分，不把摘要規模或增益當本次驗證結果。
- **已有單篇而排除**：Memory Is Not Ground Truth、DTU-Bench、SOLVE 已於 11-27／11-28／11-29 收錄，不因仍在 recent 重寫。
- **僅標題級線索**：DexLink、FineDex、RePace、RoboEvo²、CoTacWAM；未核其完整版本、撤稿與方法，沒有從標題推論效果。為保留 Cairn 方法／分母／未讀 supplement 的界限，不勉強加第二篇。

兩篇正式候選的現行摘要頁皆只列 v1，未見 withdrawn／retracted。全庫 Markdown 精確 ID 查重：Cairn 與 Toward Agentic Robotics 在本次寫入前只出現於候選 README，無既有非 README 單篇。候選提及不等於已收錄。

## 庫務與發布範圍

先確認 root、origin、main、乾淨工作樹及 gh 認證；git pull --ff-only 顯示已最新。以官方版本 PDF／HTML、現行摘要頁及既有 pdftotext 輕量閱讀，未安裝重型依賴。web_extract 後端不支援擷取，改以 urllib 取官方 HTML；未安裝 BeautifulSoup，改用標準庫處理 metadata。新增一篇與本日索引，更新年度／論文總索引及根 README 短入口；本日沒有足以改寫跨篇路徑的結論，不追加研究導覽。

提交前核對相對連結、每日上限及 git diff --check；只 stage 本次檔案並 push main。接著本機執行 scripts/deploy_pages_local.sh，另讀回 main／gh-pages SHA、Pages source／branch build，驗首頁、本日索引及文章 HTTP／正文。發布結果以本次交付回報為準，不使用 GitHub Actions 建置或部署。
