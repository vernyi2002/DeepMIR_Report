# §3 Problem Formulation：英文初稿與程式核對

2026-12-26。依佩瑄本次指示協助原由 P4 整合的 §3；保留 P4 owner，註記 P2 起草。本次寫作與圖表先供本地審閱，沒有推送或修改 Google Doc。

## 交付內容

- `sections/3_problem_formulation.tex`：完整英文正文，包含任務定義、Song Layout、Prompts and Lyrics、Baselines。
- `figures/problem_pipeline.pdf`：可放大而不失真的向量流程圖；`figures/problem-pipeline.yaml` 與 `figures/paper.yaml` 是重繪來源，另附 PowerPoint 可編輯版本。
- 方法對照表：M0、M1、H-n、IT2、M1 + picker、Option B、M8。
- 全稿使用現有 `p2_handoff/build_preview.py` 編譯；沿用 ISMIR 格式與既有引用，不另改主檔或正式 bibliography。

## 每段在說什麼

1. **任務定義**：給定參考片段 B 和現代風格的文字條件，生成 B 前後的 A。目標同時包含和聲相容、接縫平順與符合目標 production style；沒有自行發明加權總 loss 或宣稱三者已同時最優。
2. **§3.1 Song Layout**：用 A-minus / A-plus 區分前後生成區域，避免與候選 A1、A2 的符號混淆。說明兩次 repaint、B 的固定區間，以及 leakage 只評 A、join 指標評完整歌曲兩個接點。
3. **§3.2 Prompts and Lyrics**：固定 genre 模板、tempo/key、以音高選取的 vocal tag、歌詞庫和 Whisper transcription；特別區分 M0 的完整歌詞與 repaint 的區域歌詞。M0 不聽 B 音訊，但仍取得 B 衍生的文字資訊。
4. **§3.3 Baselines**：依「聽多少 B／是否載入 adapter／是否挑選候選」比較方法；H0 是不聽 B 的 repaint，不能與 text-to-music M0 視為同一個控制。
5. **圖與表**：圖呈現實際主表流程；表的 candidate 數是每個輸出考慮幾首候選，不是 repaint 呼叫次數。五個 seed 的評估重複也不等於 IT2 在推論時做 best-of-5。

## 程式證據

本次確認實驗 repo 的 main 仍為 `c6efdf1f4af73664ab8d71e620059dbcd7a809e9`，報告 main 為 `8b2bffdb64bc87db32ea3f48341aecdec4eac187`。下列結論均以指定版本的程式為準，而非只採 Google Doc 的早期計畫。

| 主張 | 核對結果 | 原始來源 |
|---|---|---|
| 歌曲配置 | 4-bar intro、8-bar verse、4-bar pre、B、4-bar outro；B 目標為 8 bars | [d3_prep.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/d3_prep.py#L32)、[build_canvas.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/build_canvas.py#L54) |
| 前後依序生成 | 第一個 pass 為 B 前段，第二個 pass 為 B 後段；第二次使用第一次輸出 | [d3_gen.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/d3_gen.py#L53)、[ace_jobs.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/ace_jobs.py#L87) |
| H-n 的方向 | 前段聽 B 的前 n bars，後段聽 B 的後 n bars，剩餘 B 靜音；輸入裁切邊界用 30 ms fade | [d3_hear.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/module3/d3_hear.py#L31) |
| H2 與 adapter 共用流程 | 固定 n=2，沿用相同 masked canvas、兩次生成，最後放回完整 B | [m2_h2.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/module2/m2_h2.py#L28) |
| M0 的輸入 | 同一份 style/tempo/key metadata 和完整 lyric sheet，但 text2music 的 source audio 為 None | [d3_gen.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/d3_gen.py#L47)、[ace_jobs.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/ace_jobs.py#L85) |
| Prompt 與歌詞 | genre STYLE 模板；voiced median pitch >175 Hz 選 female tag，其餘 male；歌詞銀行供 verse/pre，Whisper 供 chorus，outro 僅 section tag | [d3_prep.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/d3_prep.py#L103) |
| 不由模型重新寫 caption/metadata | thinking 和 use_cot_metas/caption/language 均 False；repaint pass 使用指定區域的 lyrics | [ace_jobs.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/ace_jobs.py#L62) |
| 主表候選數 | N_MAIN=5；同 candidate index 使用相同 base seed；一首 repaint candidate 含兩個 pass | [d3_gen.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/d3_gen.py#L29) |
| 最終 best-of-5 選擇 | score=mean(key/chroma RRI) - max(0,-shift_ft)/10；每曲 M1 取 score 最大者 | [m2_rerank.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/module2/m2_rerank.py#L38)、[final_table.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/final_table.py#L36) |
| Module 1 的位置 | final_table 讀入 v3/beat_ok，依既定 M1 pick 索引合併評分；沒有用兩者先淘汰候選 | [final_table.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/final_table.py#L34)、[m1_final.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/m1_final.py#L76) |
| FT2 用途 | 主表輸出 shift_ft2；選擇分數使用 shift_ft；chord-progression 和 production RRI 亦未進入 score | [m2_rerank.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/module2/m2_rerank.py#L20)、[final_table.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/final_table.py#L48) |
| 放回 B 的邊界處理 | splice 預設 xf=.05，即 B 起終點各混合 50 ms；M0、H-n、H2 adapter 呼叫時沒有覆寫此值 | [multi_methods.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/multi_methods.py#L65)、[d3_gen.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/d3_gen.py#L103)、[m2_h2.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/module2/m2_h2.py#L76) |
| M8 | B 伴奏鋪到 A 區域作 cover guide，最後恢復錄音 B；D3 診斷及人評 anchor 使用，未列為 D4–D6 主 baseline | [d3_gen.py](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/d3_gen.py#L68) |

## 與早期計畫／其他段落的差異

- **8 個候選 + beat gate + seam scorer** 是 Google Doc 舊整合規劃；最終主表是五個候選、依 harmony/FT score 選擇，再報 seam 和 beat 指標。圖以後者為準。DPO pair 建構的八候選及 gates 是訓練資料流程，不應混入 inference 圖。
- **M0 不是沒有任何 B 資訊**：它沒有 B audio，仍有 B 衍生 metadata 及 chorus text。M0 與 H0 的生成模式和 lyrics scope 也不同，不寫成只差一個 audio switch 的完全配對消融。
- **50 ms boundary blend**：`sections/6_1_main_results.tex` 的表說目前稱 M0 join 為 hard cut；最終 `splice()` 的預設其實有邊界混合。建議 P3 改成「text-only generation with B inserted afterward」，避免與實作衝突。本次只指出，不改 P3 文字。
- **Prepared B**：canvas builder 可能因估計 tempo 四捨五入做微小 stretch，且插入時有 crossfade；正文使用「prepared excerpt / recorded B」，沒有宣稱與原始外部音檔逐樣本相同。
- **Pilot 的文字來源**：`d3_prep.py` 的自動流程使用 lyric bank；四首 pilot 另外載入原有 specs。因此正文把自動模板／歌詞流程的範圍寫清楚，未將 pilot 的文字來源一併推定為自動產生。
- **FT 與 FT2**：本節只描述最終 picker / evaluation。§4.1 與 §4.2 的「all reported era results use FT2」仍需 P3 加上 §4.3 歷史 FT 表的例外。

## 寫作處理

原 §3 只有標題；這次是依程式建立完整論述，不把新增內容稱為原稿文法修正。順序為「任務與條件 → 輸出與時間配置 → 文字資訊邊界 → 方法差異 → 選擇與評估」。避免在問題定義重述實驗結果，也不重複 §4.3 的訓練 loss、§4.2 的 score 推導或 §5.1 的資料集細節。

核心方法定義已有程式證據，沒有以缺資料為由留下紅色 VERIFY。P4 整合時仍應確認這張圖描述的是主表比較流程，而不是把舊 demo pipeline 宣稱為最終系統。沒有執行生成、模型推論或外部歌曲下載。

## 本地檢閱

已成功編譯 `dmir_report_p2_preview.pdf`，全稿 13 頁。§3 正文在第 2 頁，縮圖後流程圖與方法對照表同在第 3 頁。新增內容沒有未解析引用或交叉參照，也沒有溢出版面；既有 bibliography 仍有約 2.37 pt 的行寬警告。本次改動保留為本地未提交草稿。


## 流程圖縮圖更新

已依畫圖 skill 改為四階段橫向圖，圖高減少 63.1%，保留正常印刷字級。詳見 `figures/problem-pipeline-README_zh_TW.md`。重新編譯後全稿仍為 13 頁；§3 正文在第 2 頁，流程圖與方法對照表同在第 3 頁。已目視確認整頁排版、箭頭、彩色及灰階圖，沒有新增溢出或未解析參照。
