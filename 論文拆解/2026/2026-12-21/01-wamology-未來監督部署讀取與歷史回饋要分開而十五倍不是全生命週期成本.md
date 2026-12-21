# WAMology：未來監督、部署讀取與歷史回饋要分開；十五倍不是全生命週期成本

> **問題**：WAM 比較好，究竟來自影片預訓練、訓練時預測未來，還是部署時真的讀未來？
> **方法入口**：共用骨幹與資料，分拆初始化、影片 loss、future conditioning，再比較接線、空間壓縮及歷史。
> **本筆記判斷**：可重用的是拆解比較的方式；移除項目的配對、測試分布、重規劃頻率及成本邊界，會改變能支持的結論。

## 來源與實際閱讀範圍

- **原題**：WAMology: What Matters in World Action Modeling。
- **作者**：Elie Aljalbout、Moritz Reuss（共同第一作者）、Alperen Degirmenci、Jenai Xuning Yang、Yashraj Narang、Fabio Ramos。
- **版本**：[arXiv:2612.29375v1](https://arxiv.org/abs/2612.29375v1)；2026-12-17 18:47:30 UTC 提交。PDF 首頁另印 2026-12-18，兩種日期不混用。
- **原件**：[版本 PDF](https://arxiv.org/pdf/2612.29375v1)｜[無版本頁／撤稿檢查](https://arxiv.org/abs/2612.29375)｜[作者專案頁](https://research.nvidia.com/labs/srl/projects/wamology/)（保留入口，未審碼）。
- **擷取**：2026-12-21，Asia/Taipei，11:05 後執行；不冒充 09:00 已取得的證據。當下無版本頁僅列 v1，未見撤稿標記。
- **實讀**：下載官方 **61 頁 PDF**，用 pdftotext -layout 抽取；讀摘要、§1–7 主文（含方法、全部主要設計軸、模擬／真機結果及限制）、附錄 D.1、D.5、D.6、D.8、E.1–E.2，以及 Tables 5–6、21–23。D.2 讀兩階段訓練段落；D.7 僅讀 windows/features 的開頭，未完整讀 probe 擬合與全部表。
- **未做**：未逐幅視讀圖、未讀完其餘附錄、未獨立重算所有統計、未驗證外部榜單、程式碼／模型釋出或重跑實驗。以下數值都是作者報告，並非本筆記實測。
- **去重**：12-19／12-20 只曾列摘要候選；本篇是首次方法閱讀筆記，不修改舊日閱讀紀錄。

## 1. 研究缺口：把三件事綁在一起，就無法知道哪件有效

影片預訓練是參數的起點；影片 loss 是機器人資料上的持續監督；future conditioning 是動作頭在訓練與部署時讀什麼。三者有關，但不是同一變數。若再同時換模型大小、資料與 serving 配方，分數更高也無法歸因於新架構。

作者以 Wan 系列為共同起點，一次改一條設計軸；不是跑完整因子網格。因此適合問「這個參考配置附近，改某項會如何」，不適合宣告所有規模、所有元件交互作用都已找到最優解。不同資料集同時改了任務、機身及分布偏移，不能把跨資料集的趨勢當受控資料 scaling law。

## 2. 方法怎麼運作？

### 任務、輸入與輸出

這是語言條件的模仿學習策略，不是任務期間用獎勵在線更新權重。固定一段任務指令，接收當前多視角相機影像，可另加歷史及本體感覺，預測未來影像 latent 與一段動作。

$$
\pi_\theta(a_{t:t+H}\mid \ell,o_{\le t},p_t),\qquad K\le H.
$$

$\theta$ 是策略參數，$\ell$ 是整個 episode 固定的語言指令，$o_{\le t}$ 是可取得的目前／歷史影像，$p_t$ 是可選的關節或末端／夾爪狀態。$H$ 是預測動作段長，$K$ 是實際執行後才重新觀測的步數；不是預測多少就全段執行。本式沿用原文的 chunk 記號，其張量按 $H$ 個動作計。

DROID 預設是外部與腕部兩視角，各 192×320；動作為相對關節加夾爪，8 維。LIBERO 與 RoboDojo 的動作空間不同；不能直接比較 action error 或說相同策略頭就免除機身適配。

### 影像壓縮與訓練流程

凍結的 causal VAE 將第一幀獨立編碼，其後每四幀壓成一個時間 latent；影片 DiT 處理乾淨 context、帶噪未來及文字條件。動作與未來各以 flow matching 學習從高斯噪聲走向示範目標的速度場；context 不加噪，也不計入影片 loss。

$$
\mathcal L=\lambda_v\mathcal L_{\mathrm{video}}+\lambda_a\mathcal L_{\mathrm{action}}.
$$

$\mathcal L$ 是訓練目標；兩個分項分別對未來視覺 latent 與示範動作做速度預測監督，$\lambda_v,\lambda_a$ 是相對權重。Table 5 的 DROID 配方為 1 與 0.25。它約束的是資料上的預測，不提供碰撞或接觸安全保證。移除影片項仍可保留影片預訓練初始化，不能稱為「從零學習」。

資料分三條獨立訓練線：LIBERO、RoboDojo 官方模擬示範、經 idle filter 的 DROID 真機遙操作資料；單一模型不混這三者。共用 AdamW、骨幹與動作模組學習率 1e-4、2,000 步 warm-up、EMA。一般 DROID 比較是 60k steps、三 seeds；RoboDojo 通常 20k、兩 seeds；§5.1 另把 LIBERO 拉至 20k，該主要消融使用三 seeds。各圖的 fixed／best checkpoint 必須分開。

### 部署控制迴圈

給乾淨 context，從噪聲聯合生成未來 latent 與動作，不必解碼 RGB；LIBERO 兩步 Euler，其餘一般四步。執行前 $K$ 個動作，更新觀測，再重算。DROID 的無歷史配置執行 24 步，有歷史執行 15 步。

最終配方採 Wan 2.1 影片骨幹、MoT 動作 expert、凍結 RynnBrain 特徵、稀疏歷史。MoT 的動作可讀影片，但影片不讀動作；因此此配置的未來不是逐候選動作的後果預測，不能直接叫作以世界模型比較候選控制的 MPC。

## 3. 關鍵消融：要看哪一對只差一件事

§5.1 用 Intermediate 架構讓動作頭單向讀影片中間特徵，五模型共用資料／架構／訓練預算並帶凍結 VLM：

- **Full WAM**：影片預訓練＋影片／動作雙 loss＋future-conditioned action head。
- **No video pretraining**：改隨機初始化，保留另外兩項。
- **No future conditioning**：保留影片流與 loss；動作頭改讀另一趟只有 context 的骨幹特徵，訓練和部署都如此。
- **No video loss**：保留預訓練，但關影片 loss，動作頭只讀 context。
- **Action only**：影片骨幹隨機初始化，只有動作 loss。

**不能直接把 Full 對 No video loss 稱為「純影片 loss 貢獻」**，因為後者也拿掉 future conditioning。較乾淨的 loss 配對是 No future conditioning 對 No video loss；future 讀取則比較 Full 對 No future conditioning。

作者報告 RoboLab-120 的上述五者為 38.4%、17.8%、13.9%、2.6%、3.3%；標準 LIBERO 的 Full／No video loss 則為 98.3%／95.4%。這支持「飽和的同分布 benchmark 可能掩蓋差異」，不是支持「影片 loss 在所有任務不可或缺」。附錄 D.1 也提醒：只降低訓練 action loss，不保證更高閉迴路成功。

**內容介入的邊界**：作者把 Full 的部署 future 換成純噪聲，RoboLab-120 為 26.3±1.4%，介於 Full 與從訓練就不讀 future 的版本之間。這比只有接線更接近「部署讀取有作用」；但噪聲同時改內容與分布，不是只改一項物理事實。主文將收益拆成兩段，本筆記不把這個分數分解稱為互相獨立的因果貢獻，也不從四捨五入數值製造精確定律。

**已讀失效場景**：相機視角偏移時，去掉 future conditioning 的版本反而更好；可見讀錯未來會傷控制，未來生成並不是單調增加可靠度。

## 4. 其他設計軸，對工程選擇有什麼意義？

### 接線不應替資訊與監督背書

五種保留聯合預測的接線包含 Action Image、Fused Token、Token Sequence、MoT、Intermediate。Table 2 的彙總分差不大，但拿掉影片預測的 SimpleWAM 明顯較弱。這個彙總不是把所有 rollouts 混成大分母，而是 LIBERO-family 平均、RoboDojo、RoboLab-120 三塊等權平均；RoboLab-120 用各 seed 最佳 checkpoint，MolmoSpaces 固定 60k，SimpleWAM 的 Molmo 列為 10k，不能全當同一步數。

接線會改 latency：同一 H100 的四步 benchmark 設定，Action Image 156 ms／chunk，MoT 230 ms。這是特定 kernel 與 serving 的量測，不是 MoT 理論上一定較慢。原文也指出 masked attention 的實作差異。

### 空間細節可能比參數數量更早成為瓶頸

Wan 2.1 與 2.2 同時換 DiT 大小及 VAE 壓縮，作者以從零 DiT × 兩種 VAE 交叉比較，並對預訓練模型改輸入解析度。

$$
N_{\mathrm{token}}=\frac{h\,w}{(2f)^2}.
$$

$h,w$ 為拼接影像的高寬，$f$ 是 VAE 每邊的空間壓縮倍數，2 是 DiT 的 latent patch 邊長；$N_{\mathrm{token}}$ 為每個時間 latent 的 token 數，不是模型參數。相同畫面下，把壓縮加重會先丟可見細節；更大 DiT 不能憑空還原。把原影像放大，也不等於新增量測資訊。

作者在同 token 條件仍看到較大 DiT 的收益，因此不能把結論簡化成「小模型全面勝出」。也不能拿 1.3B 標籤當全系統參數，還有凍結 2B VLM、action expert 及編碼器。

### 從零訓練不等於沒有預訓練知識

§5.5 把未來目標換成 DINOv2、V-JEPA 2 或 point tracks；DINOv2／V-JEPA 特徵經訓練集 PCA 降維並按時間堆疊。5B 隨機 DiT 的 DINOv2 目標在 RoboLab-120 報告 31.5%，VAE 目標 17.9%。但凍結視覺 encoder 及 RynnBrain 本身已有預訓練，故只能說 **DiT 無影片生成預訓練**。

1.3B 的 RoboLab 結果沒有同樣清楚的差距：DINOv2 對 VAE 的改善 95% Welch CI 為 [-12.6, 15.4] 個百分點。CI 是在該 seeds／估計程序下對平均差的區間，不是下一任務成功率保證；含零表示這批證據無法排除無平均改善。作者也提醒 1.3B／5B 同時用了不同 VAE，不能把跳升全歸給 DiT 大小。線性 probe 可支持幾何表徵的關聯，但本次未完整讀 probe 附錄，不將其寫成機制已證實。

### 歷史可能提供「我剛剛沒抓到」的必要證據

稀疏歷史把 episode 首幀，加上每秒取一幀、含當前在內的八幀，壓為三個乾淨 context latent；DROID 約涵蓋最近七秒。作者看到空抓重試與掉落減少，但新增歷史同時也改重規劃頻率，必須分帳。

未來 horizon 的 2.4 秒選擇則出自 D.5 單 seed sweep，且整個 recipe 圍繞預設調參；不是所有接觸時間尺度都應採 2.4 秒。

## 5. 實驗證據：基準、分母和比較範圍

- **模擬指標**：各 benchmark 自己的任務成功率。LIBERO 每 task 50 episodes；RoboDojo 完整協定 2,100 episodes；RoboLab-120 每次 1,200 episodes（每 task 10 次）；MolmoSpaces 8,915；CommonSense 七個 splits、6,500，未測未公開 grasp annotations 的 affordance split。
- **資料流**：DROID 訓練 → RoboLab／MolmoSpaces 的零樣本 **real-to-sim**，不是這些數字來自真機。LIBERO／RoboDojo 則各自在其模擬示範上訓練。
- **最終配方的作者結果**：RoboLab-120 49.9%、MolmoSpaces 53.6%、CommonSense 26.2%；外部 baselines 多取榜單／論文，並非作者在同配置全部重訓。RoboDojo 23.8% 是無 robot pretraining 子集內領先，整榜仍有 42.4% 的條目，不寫成全榜第一。
- **真機協定**：同一 Franka／DROID 設定，八任務×20 個固定初始條件，每 policy 160 trials；政策順序預先隨機化，逾 60 或 120 秒未完成算失敗。同時報三或四階段的 progress，但進度分數不等於完整成功。
- **真機 baselines**：公開 DROID checkpoints 的 π0.5、DreamZero、Cosmos 3-Nano，作者在自己的 setup 實測；Table 4 平均分別 46.3%、71.3%、61.9%，WAMology-1 80.0%。這是單一場域有限任務，不是部署可靠度證書。
- **關鍵混雜**：有／無歷史真機為 80.0%／60.6%，但執行 15／24 步才重規劃，不能把 19.4 個百分點都歸給記憶。折毛巾甚至從無歷史 20/20 降為有歷史 15/20；平均改善不保證逐任務改善。
- **延遲口徑**：真機 Table 4 在 GB300、同步執行，機器人要等下一 chunk；Table 22 是 H100、compile 後 profiling。365 ms（四步）及 208 ms（兩步、只編碼 context）的 full recipe 不應混成同一個已驗證成功率設定，更不等於已在真機證明非同步不間斷控制。

## 6. 「十五倍省算力」到底省哪一段？

作者圖 13／附錄 E.2 的成本是 **robot-stage**，不是全部 foundation pretraining：

$$
C_{\mathrm{robot}}\approx6NT.
$$

$N$ 是可訓練的 active backbone 參數數量，$T$ 是訓練樣本數乘每樣本骨幹 token 數；$C_{\mathrm{robot}}$ 是這些階段的估計 FLOPs。常數 6 是採用的前後向近似，不含 attention、凍結 VAE／文字／VLM 編碼與 action heads，原文稱為偏低估計。ZFLOPs 是 $10^{21}$ 次浮點運算，不是 GPU 工時。

Table 23 將本文 MoT 的評估 checkpoint 記為 50k，估約 2.5 ZFLOPs；Praxis-1 的 robot/video mid-training 加 DROID 階段估計較大且含範圍，主文以約 38 ZFLOPs 比較，報約十五倍。這不能外推為總訓練能耗、省十五倍 GPU 帳單、或某晶片上的十五倍速度。

Table 22 另列更完整的每樣本 live encoder FLOPs 與 serving latency，邊界不同。原文對 RoboDojo 主文寫 0.41 ZFLOPs，但 Table 23 的 MoT 為 0.34、Action Image 為 0.41；本筆記保留這個配置差異，不將主文的比值當 MoT 精確成本。更不把 200 多次設計搜尋與評估的研究總成本藏進「最終一次訓練」之外後，宣稱整個研究便宜十五倍。

## 7. 第一性原理：真正需要保住什麼狀態？

**最小必要狀態不是最短觀測。** 在抓取問題，單張畫面可能無法區分「正在接近」與「已抓空且需要改策略」；時間線索和本體感覺有機會打破混淆。這是歷史可能有效的機制假說，不是說已證實所有收益來自辨識失敗。

**計算能力不能補回未量測資訊。** 壓縮把細小空隙、接觸邊界抹掉，再加參數只是在較少的證據上算得更久。另一方面，無限增加 token 也受記憶體、推理延遲和動態環境的資訊有效期限制。

**預測有用的條件是與控制相關、及時且不系統性誤導。** loss 可塑造訓練表徵；部署 future 可影響動作；兩者仍不是候選動作後果驗證，更不是物理安全。遇到未見視角、材料／摩擦或超出歷史窗口的狀態，應保持不確定，而非把生成得流暢當接觸可行。

**作者明載的外推限制**：一次改一軸，交互作用未完整測；集中 Wan、最高 5B、單資料集及最高約 350 小時 robot data。大型多機身 mid-training 下是否仍成立，未知。

### 後續只追三個可推翻問題

1. **歷史與重規劃的二乘二實驗**：同一真機、同一訓練 budget，交叉 history on/off × K=15/24，報完整成功、全部空抓、逾時及每任務成本。若收益只隨 K 變，記憶機制的解釋要下修。
2. **future 的內容特異性**：保持噪聲、幾何與樣式分布，僅交換與目標相關／無關的物件狀態，測動作及閉迴路結果；若無關改動同樣影響，不能稱為使用正確物理事實。
3. **凍結配方的跨日驗收**：先鎖 checkpoints、K、denoising steps 與 latency 設定，換視角／遮擋／材質，在未參與調參的真機條件報全啟動任務成功、救援與總工時；兩步低延遲不能直接沿用四步成功率。

## 對讀與可複用模型

對讀 [RelayWAM 的直接讀取與內容介入](../2026-11-20/01-relaywam-可解碼未來不等於動作使用而使用也不等於有益.md)、[WM4VLA 的預測與整段延遲](../2026-12-13/01-wm4vla-預測執行時畫面也會延長必須預測的未來.md)、[FOCUS 的離線選樣與部署可見性](../2026-12-20/01-focus-輔助觀測的一致不是充分可見而篩掉遮擋不是補回感測.md)。這是問題對照，未驗證跨篇整合。

可重用的閱讀順序是：**資訊從哪來 → 訓練監督什麼 → 部署實際讀什麼 → 幾步後能修正 → 用什麼完整成功與成本分母驗收**。不要用一個 leaderboard 分數跳過中間的交接。

[當日候選與索引](./README.md)｜[年度索引](../README.md)｜[研究導覽](../../../研究導覽.md)
