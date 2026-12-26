# §3 緊湊流程圖

依 cvpr-figure 的 pipeline 模板重畫，以固定的 ISMIR 雙欄寬 172 mm 設計。PDF 約 487.56 × 117.24 pt；相較原圖在同寬下的 317.48 pt，高度減少 **63.1%**。主文字約 7.5 pt，圖說另由 LaTeX 排版。

## 檔案與重新產生

- `problem_pipeline.pdf`：報告使用的向量圖。
- `problem_pipeline.pptx`：可用 PowerPoint 編輯；另有 SVG 與 VSDX。
- `problem-pipeline.yaml`、`paper.yaml`：宣告式來源與共用配色／符號表。
- 原先的 TikZ 來源及舊 PDF 已備份在本機工作區的 `section3_figure_revision/original/`，避免以舊來源覆蓋新圖。

尚未手動編輯 PPTX 時，可用 cvpr-figure 的 `scripts/render.py problem-pipeline.yaml -o problem_pipeline -f svg,pptx,vsdx` 重建，再由 PowerPoint 匯出 PDF。本版以本機 PowerPoint 2019 匯出，使用嵌入的 Times New Roman 字型。

**一旦手動修改 PPTX，該 PPTX 就是新來源。請從它匯出 PDF，不要再用 YAML 覆蓋。**

## 設計範圍

這是主表比較流程的示意圖，說明輸入、生成、候選處理及評估；沒有圖片占位符，也沒有把示意波形當成真實生成結果。方法細節留在 §3 正文及方法表。

- 橘色：IT2；淡藍：其餘生成路徑；淡黃：錄音參考 B；灰色：其他條件、候選處理與評估。
- A-minus 是生成前段，B 是錄音參考，A-plus 是生成 outro；小節數是標準配置的名義數值。
- 只有 M1 best-of-5 選候選；其餘保留五個 seed 的評估重複。Harmony/FT 是選擇分數，FT2 和 join 指標用於評估。

## 檢查結果

- 規格與 SVG：零錯誤。`no-real-content` 提醒保留並說明：這張圖的目的在定義協定，不呈現音訊範例，因此刻意沒有 image slots。
- PPTX：標題邊界已修正；`lost-subscript` 對 H2、M0、M1 的提醒是方法代號的誤判，沿用正文的直立寫法。A-minus／A-plus 的上標有保留。
- PDF 字級／字型檢查：零錯誤、零警告；主文最小 7.0 pt，中位 7.6 pt，標題 8.5 pt，字型已嵌入。
- 已實際檢查彩色及灰階圖，箭頭連接清楚，文字沒有截斷或重疊。
