# P2 英文全文草稿與交接清單

日期：2026-12-26。報告基底 `DeepMIR_Report@8b2bffd`；實驗證據 `DeepMIR_Final@c6efdf1`。七個 P2 專屬 LaTeX 檔已寫成英文正文。尚未核實的內容在 PDF 中以紅色 `VERIFY` 標示，全文仍是供團隊檢查的草稿。

## 已完成、放置位置與閱讀順序

| 範圍 | 檔案 | 本次完成內容 |
|---|---|---|
| §4.3 | `sections/4_3_dpo.tex` | pair 建構、flank-only flow-matching preference loss、兩輪 DPO、winner-only SFT 與 real-chorus Option B 的區別 |
| §6.5 | `sections/6_5_option_b_failure.tex` | 沿用佩瑄既有 draft 的解釋，加入已重算的 10 列結果表；區分觀察與機制推測 |
| §6.4 | `sections/6_4_it2_vs_picker.tex` | IT2 單候選與 M1 best-of-5 比較、逐組 p 值、候選數成本與資料使用時序 |
| §5.3 | `sections/5_3b_ab_test.tex` | 新版 IT2 vs M1 設計、挑大 FT2 差距案例、第一個 join、anchors/repeats |
| Appendix C | `sections/appC2_ab_test.tex` | 可追溯至程式的選題、裁切、左右配置與計分規則；部署版本待核對 |
| §6.6 | `sections/6_6_listening_results.tex` | 完整結果敘述架構；46/64 明確列為未核實摘要，另外兩項不填造數字 |
| §2 | `sections/2c_related_preference.tex` | DPO、Diffusion-DPO、MusicRL 的關係；明確說明本案用自動偏好而非真人訓練標籤 |
| Appendix A | `sections/appA_contributions.tex` | 已依本人確認填入第二作者 Pei-Hsuan Chang 與貢獻句；`p2_handoff/p2_contribution.tex` 保留交接副本 |
| References | `p2_handoff/p2_references.bib` | 4 筆 BibTeX，交給 P4 合併；既有 `references.bib` 未改 |

建議先看 §4.3 → §6.5 → §6.4，確認方法與主張，再看 §5.3／Appendix C／§6.6，最後檢查 related work 與貢獻句。七個檔案都已完成草稿，不必依這個順序重新撰寫。

## 必須核對，不能直接交稿的項目

1. **人評原始資料**：四位 listener 的最終 `votes`／trial mapping／統計檔仍未取得。46/64 若確認無誤是 71.9%，但目前只保留為 provisional；modern、join、natural 三題、缺答、排除、anchors、swapped-repeat consistency 都需逐人核對。不能用公開 repo 中另一版單人 IT2 vs H2/picker 的舊 JSON 替代。
2. **測試部署版本**：`m2_abtest_clear.py` 的常數為 16 main + 3 anchor + 3 repeat，合計 22 trials；註解殘留十題字樣。需用實際 `trials` 確認。選擇為每首最大 FT2 差距 seed，再取差距最大的 16 首，不是隨機歌曲樣本。介面的逐字題目、是否強制完整播放、是否允許「無法分辨」仍待核對。
3. **最終 DPO 訓練紀錄**：Doc 與 IT2 model README 都寫 175 個訓練片段，已在 §4.3 明確標為文件記載；每輪真正保留的 B／pair 數、learning rate、beta 仍缺 run log 交叉核對。不要以程式預設值或 175×3 推定確實使用的數量。round 1 的 2,000 steps 與 round 2 的 1,000 steps 來自團隊方法紀錄；完整 log 應一併補齊。早期 era-adaptation baseline 的確切數字交由 P3 提供。
4. **已完成作者確認**：本人已確認第二作者為 Pei-Hsuan Chang，Graduate Institute of Communication Engineering, National Taiwan University，r14942079@ntu.edu.tw。已更新主檔本人作者資料與 Appendix A 自己那一列；貢獻採組員相同的分號列舉風格，涵蓋 Option B 方法與資料建構、結果分析及 Module 2 報告撰寫。

## 已核實的重要數字

- D4/D5/D6 = 19/19/17，共 55 首（40 cross-era、15 same-era）。D3 24 首，其中 4 首 pilot；79−4=75，因此 75 是扣 pilot 後的總數，不是 D4–D6 的數目。
- 54/55 = IT2 vs H2 的 **FT2 自動比較**，逐組 19/19、18/19、17/17；不是人類投票。
- D4 的 IT2 評估 retrospective；D5 在生成前指定 IT2；D6 固定 IT2，但用來決定 IT3 是否替換 incumbent。repo 內的規則紀錄不等於已核實外部註冊。
- Option B：343 aligned → 257 kept → 240 train / 17 validation；validation flank loss 1.0390546 → 0.9821286（1,000 steps）。只表示起終點下降，不宣稱過程單調。
- Option B 表格：從原始 CSV 先平均同一歌曲的五個 seeds，再平均歌曲；H2 + Option B 與 canonical final table 相符。
- 新表採 **chord-progression RRI (`rri_progr`)**。原 Google Doc 的 harmony 表使用三項平均 `rri_comp`，數字不同不是算錯。未把原稿的 FT p=.73/.71 配上 FT2 欄。
- IT2 one-candidate vs M1 best-of-5 的 era p=.798/.922/.306；未檢出差異不等於等效或非劣性。1 vs 5 是候選數，未量測整體速度或訓練攤提。

## 論述與語言調整

| 原內容／來源 | 本次英文的論述安排 | 調整原因 |
|---|---|---|
| Option B draft：方法、表格、findings、可能失敗原因 | 方法移入 §4.3；§6.5 以 era–harmony–seam 的取捨開頭，再談可能原因與限制 | 保留原稿的審慎結論，避免方法重複，讓結果先於解釋 |
| 原始 RESULTS.md 宣稱「learned to ignore B」 | 使用「consistent with reduced reliance on B」，指出缺乏只改 B 的介入實驗 | 自動指標不能證明模型完全忽略 B，也不能確定因果機制 |
| Plan A／Plan B／Option A 名稱交錯 | 明稱 winner-only SFT、DPO round 1、IT2、real-chorus Option B | 避免把失敗的 SFT 與最終 DPO 混稱為 Option A |
| IT2「matches」picker | 報告差值、paired tests 與限制 | 未設等效界線，不把不顯著包裝成同等表現 |
| 人評摘要 | 暫定計數和完整論述保留，未核對處標紅 | 不補造缺失的答卷、p 值或品質結論 |
| 只有 headings/comments 的 P2 檔 | 寫成連貫英文段落，使用既有 labels、eqref、cite | 沿用 ISMIR 結構，不另造格式或改其他人的章節 |

英文依 jhu-paper-editor 及相關段落規則整理：以具體設計、比較或結果開頭；保留必要技術術語；減少泛泛背景和重複句型；將觀察、可能解釋與未驗證主張分開。原檔多為骨架，因此這是撰寫與整合，不將風格調整冒充原稿文法錯誤。

## 給 P3／P4 的跨節一致性提醒（未代改他人檔案）

- 檢查正文其他段落是否仍把 D4–D6 全稱 selection-free、把不顯著稱 equivalent，或把 Option B 描述為已證明 ignores B。
- 目前 title／部分作者資料仍是模板文字；這不是 P2 段落能修正的內容。
- 最新 Google Doc Report Plan 明寫「English, no page limit」；repo README 的六頁規則是 ISMIR 模板說明，兩處不同。本次依團隊 Report Plan 保留完整 prose，不以六頁截斷；P4 最後確認課程提交要求。未更動 ISMIR 字型、邊界或欄寬。
- 如果保留 7/75 fallback-section 敘述，需 P3 補 preprocessing 證據；本次僅核實 75 的總數來源。
- 先將 `p2_references.bib` 的四筆資料合併進正式 `references.bib`，再確認引用 keys 不重複。LoRA 採已核對的 arXiv 版本，未混填未讀到的會議版本資料。

## 本地 PDF 與 VS Code

`dmir_report_p2_preview.tex` 是從團隊主檔產生的本地預覽入口，加入 P2 的獨立 references；Appendix A 現在直接使用已確認的第二作者貢獻列，不再附重複的暫定段落。它不是要覆蓋團隊主檔的版本。

開啟 `dmir_report_p2_preview.tex`，用 **Ctrl+Alt+B** 編譯、**Ctrl+Alt+V** 看 PDF；也可用 **Ctrl+Shift+B** 執行預設編譯工作。`p2_handoff/build_preview.py` 會從最新本地主檔重新產生預覽入口，因此不要手動編輯預覽入口。

P2 草稿使用 `p2/report-draft` 分支供組員審閱。編譯只使用現有文件和圖檔，不會生成音樂；Google Doc 沒有改動。產生的預覽入口、PDF 與個人 VS Code 設定不納入這次提交。

本地完整預覽為 11 頁（含組員既有內容、references、appendices）。引用與 cross-reference 均已解析，新增公式及表格已檢查；既有參考文獻有一處約 2.37 pt 的行寬警告，未修改 P4 的 bibliography。標題、第三／第四作者資料及其他人的空白 section 仍保留原狀，因此這是 P2 檢閱稿，不是團隊最終提交版。

## 證據來源

- [Report Plan（P2 分工）](https://docs.google.com/document/d/10LKpfSzUZPXdCyVBhNBzrvW0ghIhgrUZ3Op-T-Fl5fM/edit?tab=t.savxytjckbfn)
- [既有 Option B draft](https://docs.google.com/document/d/10LKpfSzUZPXdCyVBhNBzrvW0ghIhgrUZ3Op-T-Fl5fM/edit?tab=t.ot5y7uqzlvtu)
- [Option 1／DPO 方法紀錄](https://docs.google.com/document/d/10LKpfSzUZPXdCyVBhNBzrvW0ghIhgrUZ3Op-T-Fl5fM/edit?tab=t.kpb0kindwqw9)
- [canonical final table](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/outputs/final/final_table.md)
- [DPO 實作](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/module2/m2_dpo.py)、[候選與 gates](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/module2/m2a.py)
- [新版 A/B 程式](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/module2/m2_abtest_clear.py)、[候選預算比較](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/module2/m2_cost.py)
- [D4 paired results](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/work/m2_d4/rerank.json)、[D5](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/work/m2_d5/rerank.json)、[D6](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/work/m2_d6/rerank.json)
- [D4 protocol](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/work/d4/PREREG.md)、[D5](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/work/d5/PREREG.md)、[D6](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/work/d6/PREREG.md)
- [Module 2 資料夾](https://drive.google.com/drive/folders/1RFRC0zxlsJK7v9NJz9ivmBESVpUeiRLE)、[Option B run](https://drive.google.com/drive/folders/1ObCOArT-f3K1XDMODJqMr44_DBhZ6iXI)
- [Option B pairs](https://drive.google.com/file/d/1GtIFdFjQRAPZJP0cA1j3tbZemUB222SH/view)、[training log](https://drive.google.com/file/d/1MIgTBvg7vLWwUPhM5UNoBsaRaQpEq9Hi/view)、[D3 scores](https://drive.google.com/file/d/1uyvX71v04bfXT4EgaAH0NWug3V6WzlNg/view)、[D5 scores](https://drive.google.com/file/d/11sSkRvYIVvYTp1t6TGB4g9WYDuMrmbeY/view)
- 文獻原始出版來源列在 `p2_references.bib`，分別為 NeurIPS、CVPR／arXiv、PMLR、LoRA arXiv。


最新補查結果另見 `GOOGLE_DOC_RECHECK_zh_TW.md`。本次主檔的新增修改僅限本人已明示的第二作者資料與姓名縮寫；Google Doc 未修改。


其他組員可在 repo 根目錄執行 `python p2_handoff/build_preview.py` 產生含 P2 文獻的預覽 PDF。需安裝 Tectonic 並放入 PATH，或使用 `--tectonic /path/to/tectonic` 指定位置；P4 合併文獻後即可沿用原本的正式編譯流程。
