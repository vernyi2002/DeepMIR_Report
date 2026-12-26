# P2 英文全文與交接清單

2026-12-26。報告基底 `DeepMIR_Report@8b2bffd`；實驗證據 `DeepMIR_Final@c6efdf1`。P2 全文已完成，並以最新 Drive 資料包核實四人聽測、DPO 兩輪設定及早期 LoRA 結果，移除這些項目的紅色 `VERIFY`。本分支供團隊審閱，尚需 P4 整合全稿。

## 逐節內容與閱讀順序

| 範圍 | 檔案 | 本節寫了什麼 |
|---|---|---|
| §4.3 | `sections/4_3_dpo.tex` | 自動偏好 pair、flank-only flow-matching loss、兩輪 DPO 的實際資料量與設定；早期 SFT 診斷及 real-chorus Option B 方法 |
| §6.5 | `sections/6_5_option_b_failure.tex` | 沿用佩瑄既有 Option B draft，整理 era、harmony、seam 的取捨；可能降低對 B 的依賴，尚未證明模型完全忽略 B |
| §6.4 | `sections/6_4_it2_vs_picker.tex` | IT2 單候選與 M1 best-of-5 的逐組比較；不把不顯著稱為等效，不把候選數當成量測速度 |
| §5.3 | `sections/5_3b_ab_test.tex` | 四人 IT2 vs M1 聽測，選最大 FT2 差距案例，只測第一個 join；比較包含訓練及 conditioning 兩種差異 |
| Appendix C | `sections/appC2_ab_test.tex` | 裁切、題序、左右配置、anchors、swapped repeats、逐人計數與限制 |
| §6.6 | `sections/6_6_listening_results.tex` | 現代感 46/64，接縫 30/64，自然度 34/64；重複題一致性 27/36。現代感較偏向 IT2，其餘兩項未呈明確偏好 |
| §2 | `sections/2c_related_preference.tex` | DPO、Diffusion-DPO、MusicRL 的關係；自動偏好訓練與獨立人評的區別 |
| Appendix A | `sections/appA_contributions.tex` | 第二作者姓名與本人實作的 Option B、資料建構、分析及報告撰寫貢獻 |
| References | `p2_handoff/p2_references.bib` | 四筆新增文獻交給 P4 合併，正式 `references.bib` 保留原樣 |

建議按上表順序檢查方法與結果，再看聽測、related work 和個人貢獻；全部段落已寫成英文，不需按此順序重新起稿。

## 本次核實及修正

- DPO round 1：**175 B / 525 pairs，2,000 steps**；round 2：**167 B / 501 pairs，1,000 steps**。兩輪均 14 validation B / 42 pairs，lr=2e-5、beta=2000。
- 四份原始答卷與 merged votes 一致，依 trial mapping 重算 main、anchor、repeat；舊版 26/32 確認只是其中兩人，最終採四人 46/64。
- 四人實際題序不同；main 的左右配置共用且 IT2 為 6 左、10 右，修正「同題序」推定並保留可能位置影響。
- 早期 LoRA 表使用 D3 24 首及 **FT** judge；最終評估使用 **FT2**。Winner-only SFT 的 all-song era 是 -9.05，舊 -9.5 是 cross-era 子集。
- 詳細計數、檢查方式、每項原始檔案連結與剩餘交接見 [VERIFIED_RESULTS_zh_TW.md](VERIFIED_RESULTS_zh_TW.md)。[GOOGLE_DOC_RECHECK_zh_TW.md](GOOGLE_DOC_RECHECK_zh_TW.md) 保留收到新資料包前的查找紀錄，不再代表資料缺漏現況。

## 先前已核實的主結果

- D4/D5/D6 = 19/19/17，共 55 首（40 cross-era、15 same-era）；D3 24 首含四首 pilot。79−4=75，所以 75 不是 D4–D6 的數目。
- 54/55 是 IT2 vs H2 的 **FT2 自動比較**（19/19、18/19、17/17），不是人類投票。
- D4 的 IT2 評估 retrospective；D5 生成前已指定 IT2；D6 固定 IT2，但用來決定 IT3 是否替換 incumbent。不把 repo 的時序紀錄稱為外部註冊。
- Option B：343 aligned → 257 kept → 240 train / 17 validation；validation flank loss 起終點為 1.0390546 → .9821286，不宣稱單調下降。
- Option B 表先平均同曲五個 seeds，再平均歌曲；採 chord-progression RRI。Google Doc 舊表採三項平均 `rri_comp`，不能直接混用。
- IT2 vs best-of-5 的 era p=.798/.922/.306；未檢出差異不等於等效或非劣性。1 vs 5 指候選數，未測量整體加速比。

## 論述調整

方法放在 §4.3，結果先描述可觀察的 trade-off，再討論原因。Option B 使用「consistent with reduced reliance on B」，不將指標變化寫成已證明忽略 B。聽測以已核實的計數為主，pooled binomial p 僅作 nominal diagnostics，明示同人與同曲的重複評分以及挑選大差距案例的限制。沒有把自然度與現代感當成兩項獨立支持，也沒有把 IT2 vs M1 說成純 DPO 消融。

## 作者與貢獻

第二作者 **Pei-Hsuan Chang**；Graduate Institute of Communication Engineering, National Taiwan University；r14942079@ntu.edu.tw。主檔已更新本人作者欄及姓名縮寫。

Appendix A 依組員的分號列舉風格寫入：Developed the real-chorus Option B approach and its training-data construction for Module 2; analyzed the training and evaluation results; wrote the Module 2 methods, results, and listening-test sections.

## 尚需團隊整合

- P4 合併四筆 references，完成標題、其他作者資料及其他組員的 section。
- §4.3 歷史診斷使用 FT；請 P3／P4 調整其他章節「所有 era 都用 FT2」的總括敘述，本分支不代改他人段落。
- 如需受試者背景、招募或逐字題目，由聽測組員另補；四人 tally、DPO counts 與設定已不需要再索取。
- 如保留 7/75 fallback-section 敘述，需 P3 補 preprocessing 證據。
- Report Plan 明寫 English, no page limit；repo README 的六頁規則屬模板說明。本次保留完整 prose，P4 最後確認課程要求；未更動 ISMIR 字型、邊界或欄寬。

## 本地 PDF 與 VS Code

從 repo 根目錄執行 `python p2_handoff/build_preview.py`，會從主檔產生 `dmir_report_p2_preview.tex`，加入 P2 獨立 references 後編譯 `dmir_report_p2_preview.pdf`。需 Tectonic 在 PATH，或以 `--tectonic /path/to/tectonic` 指定。P4 合併文獻後可沿用正式編譯流程。

佩瑄本機可開啟預覽入口，以 **Ctrl+Alt+B** 編譯、**Ctrl+Alt+V** 看 PDF，或 **Ctrl+Shift+B** 執行預設編譯工作。預覽入口由腳本重建，不需手動編輯。預覽 PDF、產生的 LaTeX 入口及個人 VS Code 設定不加入 Git。

分支為 `p2/report-draft`。原始答卷及 pair manifests 留在 Drive 與本地證據資料夾，未重新發布到 GitHub；沒有更動 Google Doc，也沒有重跑音樂生成。

本次本地預覽已編譯為 **12 頁**（含組員既有內容、references 與 appendices）。引用及交叉參照均已解析，新增三張表的版面已檢查。編譯仍有既有 bibliography 約 2.37 pt 的行寬警告，未修改 P4 的 bibliography。其餘作者、標題和尚空白的組員 section 仍待團隊完成。

## 主要來源

- [Report Plan（P2 分工）](https://docs.google.com/document/d/10LKpfSzUZPXdCyVBhNBzrvW0ghIhgrUZ3Op-T-Fl5fM/edit?tab=t.savxytjckbfn)、[既有 Option B draft](https://docs.google.com/document/d/10LKpfSzUZPXdCyVBhNBzrvW0ghIhgrUZ3Op-T-Fl5fM/edit?tab=t.ot5y7uqzlvtu)。
- [canonical final table](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/outputs/final/final_table.md)、[DPO 實作](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/module2/m2_dpo.py)、[新版 A/B 程式](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/module2/m2_abtest_clear.py)。
- [新 Module 2 原始紀錄資料包](https://drive.google.com/drive/folders/1rCVeF3z0kfEtJXE7r3TohJ1vwrLv0Rjz)、[Option B run](https://drive.google.com/drive/folders/1ObCOArT-f3K1XDMODJqMr44_DBhZ6iXI)。
- [Option B pairs](https://drive.google.com/file/d/1GtIFdFjQRAPZJP0cA1j3tbZemUB222SH/view)、[training log](https://drive.google.com/file/d/1MIgTBvg7vLWwUPhM5UNoBsaRaQpEq9Hi/view)、[D3 scores](https://drive.google.com/file/d/1uyvX71v04bfXT4EgaAH0NWug3V6WzlNg/view)、[D5 scores](https://drive.google.com/file/d/11sSkRvYIVvYTp1t6TGB4g9WYDuMrmbeY/view)。
