# Relate2Act：關係成立不是程序完成，而選物瓶頸也會丟掉障礙資訊

> **問題**：同一個碗先是要搬的物件，下一步卻成為橘子的目的地，控制器怎樣知道現在輪到誰？
> **方法**：先預測當前命令、來源與目的物件，再只把選中兩物件的幾何與關係交給 diffusion 控制器；每段動作後重選。
> **判讀**：最有力的證據是結構化命令與選物瓶頸的消融，不是「小模型勝大模型」。關係現在不成立，不能推出那一步從未完成；而不讓障礙物進入控制器，也不是安全保證。

## 原文、版本與實讀邊界

- **原文**：Daniel Ekpo、Pranav Puranik、Prateksha Udhayanan、Anubhav Gupta、Pulkit Kumar、Abhinav Shrivastava，*Relate2Act: A Relationship-Conditioned Policy for Long-Horizon Manipulation*，University of Maryland, College Park。
- **版本**：[arXiv:2612.02433v1](https://arxiv.org/abs/2612.02433v1)，2026-12-01 18:58:24 UTC 提交；[官方 PDF](https://arxiv.org/pdf/2612.02433v1)／[HTML](https://arxiv.org/html/2612.02433v1)／[作者專案頁](https://relate2act.github.io/)。擷取與實讀：2026-12-03（Asia/Taipei）。現行摘要頁只列 v1，擷取時未見撤稿標示。
- **實讀**：官方 24 頁 PDF，摘要、§1–9；補充材料 A.1 的偵測／追蹤、遮蔽、歷史與模擬輸入段落，A.2–A.5 的標籤恢復、編碼器、動作目標與執行；B 的資料／任務／成功判準；C.1–C.5 評估與基線協定；D.1–D.2、E、F.1–F.3 的表格、觀測比較、表示消融與失敗歸因；G.1–G.2 訓練預算。主表 1–3 與補表 7–17 的相關數值已讀。不是逐圖視覺審核，未逐項核完任務清單或參考文獻；未審程式、觀看影片或重跑。
- **取得限制**：以既有 `pdftotext -layout` 抽取；工具有字型型別警告，但方法段落與主要表格可讀。未將圖中文字或動作影像當成已獨立核實的物理證據。以下數字均為作者實驗，不是本筆記重現。

## 1. 缺的不是物件名稱，而是「這一刻的角色」

任務是多任務模仿學習：輸入有序命令清單、按物件分組的三維點歷史與機器人狀態，輸出連續動作。不是讓 LLM 每個控制步自由規劃，也不是開放世界任意物件操作。研究要處理的是熟悉物件與熟悉關係，在新次序或新配對中是否仍能接續。

碗可先是 source，後是 destination；「罐子放到秤上，再移到秤右側」甚至會刻意取消第一步的空間關係。因此，單查每個 predicate 現在真不真，不足以恢復任務進度。模型必須同時利用命令次序、觀測歷史與當前關係。這也是原文沒有直接採「找第一個為假的關係」規則的原因（§4.2、B）。

## 2. 真正改動：誰選物件，誰看到多少資訊

### 編碼器先作可檢查的離散決策

以原文式 (1) 簡記：

$$
r_t=(k_t,s_t,d_t)=f_\phi(P_{t-H:t},x_{t-H:t},C).
$$

$t$ 是觀測時間；$P$ 是分物件三維點，$x$ 是機器人狀態，$C$ 是有序命令清單，$H=4$ 表示當前加前四幀；$\phi$ 是關係編碼器參數。輸出 $k_t$ 是目前命令，$s_t,d_t$ 是 source／destination 的物件索引，不是幾何座標，也不是已完成事件帳本。

Transformer 聯合處理物件、機器人、命令及 summary token。predicate head 先估每項命令關係是否成立；其 logit 經 **stop-gradient** 後嵌入命令特徵，再以跨命令 attention 幫 command head 選當前步。source／destination heads 用所選命令查詢物件特徵，分別 argmax 選索引。沒有以連續動作 loss 自由重寫整套表示作為預設訓練法。

### 解碼器刻意看得少

控制器只收到兩個選中物件的質心、axis-aligned extent（各軸最大座標減最小座標）五幀歷史、機器人狀態與所選關係 one-hot；不收命令在清單中的位置，也不收 encoder 連續 summary feature（A.4）。這不是把完整物件點雲交給另一個大模型。

上述向量經 MLP 後，透過 FiLM 產生 temporal U-Net 各通道的縮放與偏移。U-Net 生成 16 步 action chunk；在線用 20 次 DDPM 去噪，先執行前八步，更新觀測再重算關係狀態（A.4–A.5）。因此閉迴路發生在 chunk 前綴之間，不是每個控制 tick 都重新判進度。模擬 RoboCasa-Relations 使用 20 Hz 控制；真機示範重採樣為 10 Hz，不把這些頻率當成已量測端到端推論延遲。

**本筆記判讀**：這是「全場景辨識 → 角色選擇 → 精簡幾何控制」的資訊瓶頸。它可能移除無關外觀／場景干擾；但兩物件的質心與軸向尺寸不含完整表面、接觸力、材質或第三物件障礙資訊。其成功適用於資料支持的技能與場景，不推出通用碰撞避免。

## 3. 資料、標籤及兩階段訓練

原文式 (5) 的 encoder 目標為：

$$
\mathcal L_{\mathrm{rel}}=\mathcal L_{\mathrm{cmd}}+\mathcal L_{\mathrm{src}}+\mathcal L_{\mathrm{dst}}+\lambda_{\mathrm{pred}}\mathcal L_{\mathrm{pred}}.
$$

前三項是命令／來源／目的物件分類的 cross-entropy；最後是關係真假的 binary cross-entropy，$\lambda_{\mathrm{pred}}=0.5$ 為權重。encoder 訓練時以示範的正確命令教選物件；之後凍結 encoder，用其**預測**結果訓練控制器，部署也用預測，而非測試時偷用正確命令。

動作模型的目標可寫成（原文 A.4 的白話數學整理）：

$$
\mathcal L_{\mathrm{act}}=\mathbb E\left[\|\epsilon-\epsilon_\theta(\widetilde A_t^{(n)},n,z_t)\|_2^2\right].
$$

$\epsilon$ 是加入示範 chunk 的標準高斯噪聲，$n$ 是 diffusion 噪聲層級，$\widetilde A_t^{(n)}$ 是加噪後動作，$z_t$ 是上述幾何／關係條件，$\theta$ 是解碼器參數。原文對 chunk 各位置取均方誤差；這是**模仿示範去噪**，不是最小化任務失敗風險或安全違規的 loss。

- RoboCasa-Relations 有 55 個 base tasks、23 個 families、六種空間關係與一至四個子任務。模擬點設定訓練／驗證示範為 3,350／671；追蹤點設定為 3,245／646。示範由 scripted planner、運動規劃與 IK 產生，成功 checker 通過才保留，不是零工程資料。
- 模擬 metadata 提供命令及角色標籤；真機用整段示範的抓放、物件運動與相對幾何恢復標籤。離線恢復可利用完整示範，政策在線輸入仍是因果窗口；兩者不應混稱看未來控制。
- 恢復假設物件剛性且只由機器人搬動。遮蔽時以剛體擬合補點，擬合不足則保留前一位置。這使追蹤連續，也使「物件已移動但觀測沒更新」成為合理失效來源。
- encoder 訓練 100 epochs，另加隨機物件關係輔助標籤；decoder 於 RoboCasa-Relations 使用 300k updates，真機 150k。圖 6 的 policy-update 效率不含 encoder 預訓練，不能稱整體訓練便宜六倍。

## 4. 實驗到底驗了什麼

### 分清分母與感知條件

主要指標是**依要求順序完成全部子任務**；每 seed 的 trained／held-out orders／novel combinations 分別為 549／406／160 trials。缺失 trial 與初始化失敗算失敗。模擬點五個 seeds、追蹤點三個；原文「±」是跨訓練 seeds 的 sample standard deviation，不是母體信賴區間。

- **已訓練任務的新擺放**：追蹤點 Relate2Act 為 78.9 ± 2.7%，3DDA 為 46.0 ± 3.2%；模擬點則為 88.2 ± 1.5% 與 42.0 ± 2.8%（表 8）。不要把 78.9 與模擬點 baseline 混比。
- **新物件—關係配對**：個別物件及關係均曾看過，只留出三者組合。模擬點完整任務為 47.4 ± 5.0%，3DDA 12.1 ± 3.5%；Relate2Act 完成那個新命令本身為 60.1 ± 4.0%，兩者不能互換。新組合測試使用熟悉 kitchen layouts／styles，且沒有 distractors，不是新物件、場域與干擾同時泛化。
- **未見命令次序**：模擬點 41.7 ± 3.3%，MT-ACT 1.9 ± 0.4%；追蹤點 Relate2Act 29.4 ± 1.7%。這仍表示多數新次序任務未完整成功。
- **真機**：UR5e、十任務，每任務十 trials；各方法用 300 示範，另 54 驗證示範。整體 81% 對 3DDA 70%，三步任務 63.3% 對 23.3%；單步 3DDA 95% 高於 Relate2Act 92.5%，兩步均 83.3%。不能概括為每種任務都更強。
- **其他資料集**：另測 LIBERO-Spatial、LIBERO-10 及 RoboCasa-Atomic 的操作任務；但 tracked setting 初始實例關聯仍用模擬幾何，Atomic fixtures／articulated parts 與指定 LIBERO slots 保留 simulator geometry。不是完全感知自主部署。

真機 3DDA 保留同相機 RGB-D 原生 frontend；模擬主比較則改接 shared points。作者另在 E 比較原生影像基線、相機視角、執行聚合與訓練預算。BAKU 按其完整雙相機／600k updates／temporal aggregation recipe 可到 LIBERO-10 87.2%，接近原報告 86%；因此不宜把主表的單一低分直接解釋成該方法本質無能。本文也不是同預訓練與資料規模的通用 VLA 排行。

### 哪些消融支持機制，而不只支持整包系統

表 13–14 使用 RoboCasa-Relations 模擬點與五 seeds：

1. **命令結構**：把逐命令 token 改成單一句向量，trained tasks 仍 86.8%，但 held-out orders 降到 2.1%、新組合 9.8%。保住熟悉任務分數，並不代表學會程序組合。
2. **關係訊號**：去掉 predicate head，trained tasks 88.4%，held-out orders 降為 22.4%（完整法 41.7%）。支持「關係狀態幫助改序」，不代表關係真值本身就是程序帳本。
3. **誰能進控制器**：所有物件幾何加角色 flags、pool 到同寬 context，完整法的 trained／改序／新組合 88.2／41.7／47.4% 變成 81.1／27.0／34.6%。這支持選中物件的顯式瓶頸；但無法由此宣稱所有更大容量的全場景控制都較差。
4. **不只 diffusion 有用**：把同一關係條件接給 ACT，trained tasks 10.7% 提高到 66.0%，新組合 1.9% 到 27.9%；但 diffusion 版本仍更好。貢獻包含條件介面和動作模型，不是二選一。
5. **凍結與硬選擇分開**：公平比較 joint training 要對照 frozen soft selection；前者 trained 90.3% 對 89.1%，新組合反降為 39.5% 對 45.9%。硬選／soft 選、FiLM／concatenation 差異較小，不把功勞全歸於不可微 argmax 或 FiLM。

以上都是作者控制實驗的證據，並非本筆記獨立重現；尤其尚未以 oracle 命令替換證明「修正進度就會修復所有後續失敗」。

## 5. 最重要的失效：離線知道下一步，不代表在線跟得上

§7.5 與 F.3 另重跑每感知設定 135 trials，失敗樣本過度抽樣後按原 split 成敗比例重加權。命令離線 validation accuracy 99.5%，追蹤點在線卻是 trained 92.0%、改序 65.2%、新組合 80.8%；目的物件通常仍高準確，改序 source 則降至 56.9%。不能把每次 replan 的準確率直接當整段成功率。

「93／100／89% 失敗前出現 encoder error」的分母，是追蹤點下**重跑後仍失敗的 trials**，不是所有 rollout。時間上先出錯支持優先研究進度，但不是對整體失敗的因果歸因比例。

這裡還有一個容易錯接的介面：VLM planner 可用 `execute(source, relation, destination)` 取代 encoder 的選擇；原文說選擇在該 request 內固定，幾何與 robot state 仍持續更新。不應因此描述為已證明通用 LLM 多任務恢復或在線改單，主比較也不是此介面的完整受控驗收。

## 6. 第一性原理：最小狀態必須同時容納事實與事件

**本筆記推論**：可靠的長任務狀態至少要分開三類東西：

- 現在的幾何關係：碗是不是還在盤上。
- 先前已驗收的事件：把碗放盤上這一步是否曾依序完成。
- 當前控制條件：正在搬誰、往哪裡、哪些物體不可撞、觀測已多舊。

Relate2Act 把第一類、短歷史與命令次序壓到可檢查的角色狀態；它沒有直接建立不可逆事件帳本，也沒給精簡控制器完整障礙／接觸狀態。這是可研究的分工，不是論文已完成的安全設計。benchmark checker 卻會把已完成命令保持完成，即使後續操作取消那個關係；政策必須學到的進度與驗收器的事件記錄，實作上不是同一件事。

可與 [Grana 的程序進度標籤](../2026-11-21/01-grana-進度標籤是程序帳本不是物理完成度.md)及 [SkilledVLA 的交還姿勢](../2026-12-02/01-skilledvla-技能交還的終點也在決定下一次派工.md)對讀：一個顯式標程序，一個以交還狀態改善下一次判別，本篇則把關係證據送入派工。這是接口問題對照，不是已測整合；未改舊筆記實讀範圍。

## 7. 三個後續驗證問題

1. **幾何 vs. 事件**：在同物件終態卻不同完成歷史的配對任務，以相同預算比較短窗口 encoder、顯式完成帳本與 oracle 命令；分報提前跳步、反覆舊步及完整成功，避免只比離線分類。
2. **瓶頸 vs. 障礙**：固定模型容量，加入與任務無關但擋路的物體，比較 selected pair、全場景與 pair 加障礙摘要；同報碰撞、接觸副作用及整段成功。被移除的資訊究竟無關，還是只在 benchmark 中沒被計價？
3. **觀測及成本**：取消模擬實例關聯，加入相似物件、遮蔽和外力移動；記錄追蹤失效、觀測年齡、停止／重選及端到端尾延遲。把 encoder 訓練、資料標註／恢復與推論都入帳，才評估省下多少總成本。

回到[當日候選與索引](./README.md)／[年度索引](../README.md)。
