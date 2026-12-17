# AtomHarness：省下逐步推理，要先付出可檢查介面；交接通過不等於任務完成

> **三行導讀**
> - 它不讓 LLM 逐步選動作，而讓 LLM 描述目標，再由固定規則、幾何控制與凍結 VLA 執行；檢查失敗才呼叫修復 agent。
> - 真正可重用的是「受限目標語彙 → 可量測效果 → 有條件交接」；但抓寬、容差與視覺 predicate 都是代理，不是通用完成／安全證明。
> - 兩個 benchmark 的 VLA 角色不同；80 倍 token 比較不是同 LLM 配對，且 LIBERO 的純 VLA 與 harness 步數預算不同，不能把整個增益歸給原子化。

## 來源與實際閱讀邊界

- **原文**：Wenrui Bao、Anh Dao、Chetan Choudhary、Huanrui Yang、Di Wu、Yuzhang Shang，*AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots*。
- **版本**：[2612.22959v1](https://arxiv.org/abs/2612.22959v1)；2026-12-14 18:59:36 UTC 提交；[無版本頁／版本歷史](https://arxiv.org/abs/2612.22959)於擷取時只列 v1，未見撤稿標記。這是當下頁面檢查，不保證未來狀態。
- **原件**：[官方 PDF](https://arxiv.org/pdf/2612.22959v1)；[作者列出的程式庫](https://github.com/BWR-hhh/AtomHarness)與[專案頁](https://bwr-hhh.github.io/AtomHarness/)，後兩者本次未審查。
- **擷取／閱讀日**：2026-12-17，Asia/Taipei，09:00 後。
- **實讀**：13 頁 PDF 以 `pdftotext -layout` 抽取，讀摘要、§1 導論、§3.1–3.5 方法、§4 設定、§5 結果、§6 消融／交接、§7 結論、Limitations，以及附錄 A–F（協定、配對結果、分組、predicate、check、agent 成本），相關表 1–11 與圖說。§2 作定位參照，References 未逐篇查證；未逐幅視讀、審碼、重跑或真機驗證。抽取出現字型警告，但方法與表格文字可讀；圖像細節不據此推斷。
- **閱讀歷史**：昨日僅列候選及摘要；本篇是今日首次方法／實驗閱讀，不回寫成昨日已讀。

以下數字都是作者報告，並非本筆記獨立重現。段末標示原文章節／表格；分析另標「本筆記判讀」。

## 1. 問題不是「LLM 要不要控制機器人」，而是哪一層還需要推理

逐工具呼叫的 agent 同時決定做什麼、如何移動、是否完成。這讓每一步都付出長上下文、等待和模型不確定性；但直接把整項任務丟給凍結 VLA，又可能在新目標、位置變化或失敗狀態下失效。

AtomHarness 的假設是：把工作切到一個效果可檢查的短動作後，大量決策已可由量測與固定控制器接手。這不是發明「高層規劃＋低層控制」，而是將原本由 agent 每步選工具／參數的責任移入 **benchmark 共用的目標語彙、展開規則、幾何量測及交接檢查**；LLM 不再輸出任意座標與程式。相對需要同任務先前記憶的 Harness VLA，本系統也不依賴那種 task memory。（§1–3）

**本筆記判讀**：省掉的不是所有知識，而是部署時的模型決策；知識有一部分先被寫成介面與規則。無微調／無 task memory，不等於無資料依賴或零工程成本。

## 2. 方法：目標、控制與驗收各自看見什麼

### 任務定義與輸入輸出

輸入包括自然語言指令、固定／腕部 RGB-D、camera model、關節及夾爪狀態。系統輸出控制動作與交接／失敗決定。最終成功由 benchmark 自己判定，該成功訊號不提供給 planner、harness 或 agent 作決策；episode 結束本身可被系統知道。LIBERO 的 simulator 物件／關節狀態另由 logger 記離線分析，不參與決策；RoboTwin 關閉 ground-truth 介面。（§3、§4、附錄 A）

### Scan → Plan → Execute → Recover

1. **Scan**：depth proposal 配合 SAM 3 的 point-prompt masks，建立整數 instance ID、三維位置及 extent；先產生實例，不需先知道名稱。
2. **Plan**：LLM 看帶 ID 的圖、各實例 crop、量測表及指令，輸出 ID 上的 goal predicates 與名稱。schema 不允許座標、姿態、motion 或程式；LLM 可建議順序，先決條件及最後順序由 harness 決定。無法表達的目標標為 unexpressed，改走 VLA。
3. **Execute**：固定規則展開 atom chain。例如運送物件是移到上方、下降、對準、抓取、抬起、運送、下降、對準、釋放與退出；手臂、抓姿及路徑參數由幾何決定。
4. **Check / Recover**：每個邊界用量測檢查；未通過就停止正常鏈。LIBERO 的 VLA atom 可重試一次，再用存在的 scripted 版本替代；選項用盡後 agent 看當前圖、目標與失敗歷史，用有限工具修復。agent 宣告 done 仍須由 harness 檢查，也可要求重跑鏈或放棄。（§3.1–3.5）

### 「原子」不是相同的跨平台執行單位

- **LIBERO-PRO**：7 種 predicates，planner 另標 28 類物件；10 類 atom 由 harness 負責，8 類先試 VLA，控制為末端 delta。正常先叫一次 planner，但 malformed reply 可修補、無法服務 goal 時可短查詢；不能把「只有開始和失敗才叫 LLM」誤讀為每局恆為一次。
- **RoboTwin 2.0**：6 種 predicates；scripted chain 用 cuRobo 關節空間規劃，選可完成整鏈的較近手臂。該 checkpoint 不可靠地跟隨 atom 指令，於是 VLA **接整項任務，不接單 atom**。先只用固定相機掃描並規劃，決定是否拒接；接受才移動掃描、再規劃，盡量讓拒接的 VLA 從未動過的場景開始。（§4、附錄 D）

這個差異不是實作小節：第二個 benchmark 支持的是「scripted 可做的先篩出，剩下交整任務 VLA」，不能全部解釋為 VLA 原子化成功。

### 資料、訓練與控制目標

本系統不訓練新 policy／loss；使用公開凍結的 π0.5 checkpoints，LIBERO 用 RLinf 版本，RoboTwin 用官方版本（作者稱其據所知只以 clean scenes 訓練）。planner／agent 皆使用作者標示的 GPT-6 Astra、low reasoning；感知用 SAM 3。這是論文的模型配置記錄，非本次對供應商產品的另行驗證。（§4）

**仍有離線資料依賴**：LIBERO atom 的 tolerance boxes 取自 benchmark 訓練 demonstrations 的離線統計。附錄 E 列出來源，未完整展開每個閾值如何估計與對不同場景的校準；本次未審碼，不能補出估計流程。無新 loss，不表示沒有 fitting／開發選擇。（附錄 E、表 10）

## 3. Check 到底驗了什麼？

表 10 中，移動檢查末端是否在 target tolerance box；carry 另看 finger width 是否仍持物；lift 檢查仍持物且抬高至少 3 cm；release 看手指張開；grasp 看夾寬是否符合預期類別物件；pull／push／turn 看感知 goal predicate。整個 goal 的最後還要再做感知檢查。（§3.4、附錄 E）

可用下式表達它的操作意義，**這是本筆記記號，不是原文的新保證**：

$$
c_i=h_i(o_{t_i},q_{t_i},g_i),\qquad c_i=1\Rightarrow\text{允許交接到下一 atom}.
$$

其中 $i$ 是 atom 索引，$o_{t_i}$ 是邊界時刻的感知量測，$q_{t_i}$ 是關節／夾爪狀態，$g_i$ 是該 atom 的幾何或效果目標，$h_i$ 是手寫檢查，$c_i$ 是通過與否。白話是「目前量測符合這一小步的放行條件」，**不是**「物件必然抓穩、整段任務完成或動作安全」。

**本筆記判讀**：夾住別的同尺寸物件、滑移未被即時看見、視覺遮擋或容差偏寬，都可能讓代理與真正效果分離。論文沒有提供 check 對獨立真值的完整誤通過／誤拒絕校準；不能把 goal verified 當成 benchmark success。附錄 C 甚至明列 goal verified 後仍交 VLA 的群組，正好提示兩者不是同一個判定。

## 4. 實驗：支持哪個機制，哪些比較不能合併？

### 資料集、分母與成功率

- **LIBERO-PRO**：四 suites × task／position 擾動，80 tasks、每 task 10 episodes，共 800；每欄 100。表 4 同 checkpoint／同 episodes 的純 VLA 44.0%、no VLA 83.1%、no agent 86.1%、full 92.0%。表 1 引用文獻的 RLinf checkpoint 50.0% 是別的報告列，不能替換本次 44.0% 分母。
- **RoboTwin 2.0**：domain-randomized 50 tasks、每 task 10 scenes，共 500；表 4 純 VLA 46.8%、no VLA 33.4%、no agent 62.0%、full 62.6%。表 2 文獻最佳列有 Qwen-RobotManip 62.6%，而表 3 另列 ORA 69.2%；因此不能稱本文全 benchmark 最佳。
- **baseline 邊界**：LIBERO 純 VLA 各 suite 上限為 220／280／300／520 policy steps，harness 則 9,000 environment steps、1,500 秒、最多 8 planner calls。RoboTwin 各配置均採官方 400–1,700 steps，含 scan 與 scripts。前者不是等步數預算的原子化因果比較。（§4–6、附錄 A）

### 消融不是「每個元件普遍必要」

表 4 的 no VLA **同時關掉 agent**；因此 83.1 → 86.1 是無 agent 時加入 VLA 的條件差異，不是完整 2×2 獨立因子設計。LIBERO agent 有 5.9 個百分點淨差，RoboTwin 僅 0.6；後者附錄 B 配對為 full 單獨成功 22、no agent 單獨成功 19，說明平均淨增很小，也有退步樣本，不能只報「救回 22 次」。（表 4、8）

表 5 只用每 task 2 episodes，共 160，full 為 94.4%，VLA 僅 pull 為 91.9%，去掉 atom-end checks 為 88.8%，後者 environment steps 多 17%。**不可拿該 94.4% 對主表 92.0% 當改進**。去 checks 也改變重試／替代何時發生，支持整個交接機制有用，不能純歸給偵測器準確度。（§6、附錄 A–B）

表 6 的 first-attempt check pass 中，scripted grasp 180/180，VLA 309/362；pull 則 VLA 8/18，scripted 0/28。這推翻「所有接觸都 VLA 更好」的簡化故事。但樣本來自 full 與 no-VLA 不同執行軌跡，分母／起始狀態不同，不能視為同狀態隨機配對的 executor 勝負。完整任務中兩種 executor 的互補性比單看局部通過率更合理。（表 6）

### 交接狀態，是比工具選擇更硬的限制

RoboTwin 開發測試（另個公開 checkpoint）reset start 成功 70.0%，接 harness 留下狀態為 33.3%，每列 30 episodes；正式 checkpoint 的對應「harness 先做過、VLA 接續」101 scenes 群組，也由 VLA alone 41.6% 降到 no agent 29.7%。它支持分布偏移的顧慮，但前者小樣本／不同 checkpoint，後者是選定子群，不能外推所有交接。（§6、表 7、附錄 B–C）

**本筆記判讀**：選對 executor 不夠，還要把它放在會做的起始狀態。RoboTwin 選擇在動手前拒接，是承認交接狀態比再多一句 prompt 更難補救。

## 5. 成本：80 倍省在什麼帳上？

表 3 的 LIBERO full 平均每 episode 3.4 calls、27.1k input、0.5k output；「7.1 倍 calls／81 倍 input」對照的是另一篇以 GPT-5.6-sol 重跑 Harness VLA 的 24.2 calls／2.2M input，其成功率 78.8%；92.6% 則是原 Harness VLA 使用 GPT-6 Astra 的結果，該列 token 沒報。**相近成功率與 81 倍 token，來自不同 baseline 列，不能包成同模型、同成功率的一次受控比較。**

作者另以同 LLM 在 Long position 10 tasks 重跑，Harness VLA 29.8 calls／2.7M input，本文 9.2／76k；這較接近公平的成本對照，但只限該子集，該段未同列配對成功率，不能代替整個 80 tasks 的同等可靠度驗收。（§5、表 3）

時間同樣分帳：本文 LIBERO 全 episode **mean 82 秒／median 57 秒**，LLM mean 22.3 秒；純 VLA median 15 秒。比逐步 agent 快，不等於比裸 policy 快。引用 Harness VLA 的 344／529 秒是 planner duration，作者重跑 523 秒也屬 planner session；不能混同所有系統完整交付時間，更不是實廠節拍。（§5）

附錄 F 中 LIBERO agent 只在 83/800 episodes 出現，卻產生 1,752 calls、15.25M input，planner 為 936 calls、6.46M input：少數失敗可集中消耗成本。RoboTwin agent 出現於 42/500 scenes。作者遇 provider error 會不論結果丟棄重跑，故報告不是含 API 故障的服務可用性量測。（附錄 A、F）

## 6. 第一性原理：省推理的前提是可保留的狀態與可負擔的檢查

**最小必要狀態**不只是目標座標，至少包含：實例身份與幾何、當前 predicate／atom、是否仍持物、各 executor 已試過什麼、檢查結果及剩餘預算。缺少持物／進度會把交接當 reset；缺少重試歷史會把失敗變成反覆試同一條路。

**有效條件**是目標能被有限語彙表達、幾何量測足夠、固定規則覆蓋工作、checker 能及時辨識關鍵效果，且後手 executor 接得住前手狀態。其收益來自把經常發生、低歧義的判斷搬到便宜元件，而不是證明「一旦切小就不需要推理」。

**可能失效**：未覆蓋的物件／關節機構、遮擋與身份換錯、訓練資料容差不適合新尺度、柔性／摩擦／接觸狀態無法從夾寬辨識，以及失敗後已不可逆的物理配置。本文只做模擬；未驗證真機安全、急停、負載或跨場工程成本。作者限制章節聚焦 VLA 不擅長 atom 指令，本筆記另外保留感知校準與部署限制，不冒充作者已測。

## 7. 可以帶走的研究問題

1. **check 與真效果分開測**：凍結閾值，在獨立新布局／物件以真值標註誤放行、誤拒絕、偵測延遲與最終成功；不要再用 checker 自己當自己的真值。
2. **在同起始狀態、同預算比較交接**：保存相同邊界狀態，隨機分派 scripted／VLA／退回分布內姿態後 VLA；分報完整成功、動作步數、牆鐘、失敗尾端與救援成本。
3. **凍結工程成本後驗收省費**：同 LLM、同任務、同總時間上限，記入 scan／perception、規則／容差開發與 provider failures，檢查 token 收益是否仍換來可交付工作，而不只是便宜的正常路徑。

## 對讀與可重用模型

- [昨日 PLAMI：接管分母與交還時狀態](../2026-12-16/01-plami-選擇性接管不是少量接管而曾經成功不是交還時完成.md)：PLAMI 問持續取得執行回報、必要時接管；本文更積極把正常路徑移出 agent。這是接口／成本問題對讀，不是兩文的同條件實驗。
- [SkilledVLA：技能終點與下次派工](../2026-12-02/01-skilledvla-技能交還的終點也在決定下一次派工.md)：兩者都提醒「交還的物理狀態」會影響下一個元件；不宣稱共用方法或已整合。

可重用思考模型是：**減少在線推理之前，先辨認哪些知識被編進介面、哪些量測允許交接、哪些交接狀態仍超出後手能力。** 本文增加具體案例，尚不足以改寫研究導覽既有路徑。

[當日候選與索引](./README.md)｜[年度索引](../README.md)｜[研究導覽](../../../研究導覽.md)
