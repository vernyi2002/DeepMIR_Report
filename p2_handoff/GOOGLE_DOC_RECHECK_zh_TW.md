# Google Doc 連結補查與作者資料更新

> 歷史查找紀錄：以下內容寫於收到新版 Module 2 資料包之前。四人聽測、DPO 兩輪設定及早期 LoRA 結果現已取得原始資料並核實；下表的「還缺什麼」不再代表目前狀態。最新結果與剩餘交接請見 [VERIFIED_RESULTS_zh_TW.md](VERIFIED_RESULTS_zh_TW.md)。

2026-12-26 再次讀取全部 13 個分頁，Google Doc 回報最後修改時間仍為 2026-12-22。實驗 repo 最新樹仍為 `c6efdf1f4af73664ab8d71e620059dbcd7a809e9`。下列「未找到」僅限本次可讀取的文件與連結範圍。

| 待核對項目 | 文件／連結實際提供的資訊 | 還缺什麼 |
|---|---|---|
| 四位 listener、46/64 | TL;DR 與 Report Plan 仍是兩位、26/32；TL;DR 另列 join 18/32、naturalness 20/32，並寫另外兩人若完成才更新為四人 | 新版逐人答卷、trial mapping、最終 tally。不能把兩人數字當四人結果 |
| A/B 設計 | repo 有新版 `m2_abtest_clear.py`，主比較 IT2 vs M1、16 main + 3 anchor + 3 repeat | 最終部署的 manifest、頁面版本與回答資料 |
| DPO 訓練片段數 | Option 1 分頁與 IT2 模型 README 都記載 175 training excerpts；README 也記載從第一輪初始化、第二輪 1,000 steps | 兩輪 run log／pair manifest，以核對實際保留數、pair 數、learning rate、beta |
| Option B | Module 2 資料夾內有 RESULTS.md、pairs_info.csv、train.log、training.json 和 D3/D5 評估檔；已核實的數據足以支持目前 Option B 段落 | 不需再找同一批資料；`training.json` 是 Option B 的，不能當成 DPO 紀錄 |
| 個人貢獻 | Plan 明列 P2 開始 Option B 資料建構；Report Plan 指定 Module 2 報告範圍；既有 Option B draft 與分支紀錄支持方法／資料建構工作 | 本人本次已補齊姓名、第二作者順位、單位和 email |

目前公開 repo 唯一的 `work/m2_abtest/abtest_result.json` 是另一版舊測試，沒有新增版的 `votes` 或 `trials`。Google Doc 第一頁的 Module 2 資料夾目前只有 IT2 模型與 Option B run 兩個子資料夾；IT2 子資料夾含 model README 與 final adapter，未列出 DPO training log。對可存取 Drive 的 votes／trials／abtest 檔名搜尋也未返回結果。

Google Doc 另連到 OneDrive 簡報與 Claude artifact，直接網頁讀取未成功；這兩個連結的內容不納入已核實證據。未下載音訊、模型權重或大型音訊封存檔。

## 已更新的作者與貢獻

- 第二作者：Pei-Hsuan Chang。
- 單位：Graduate Institute of Communication Engineering, National Taiwan University。
- Email：r14942079@ntu.edu.tw。
- 貢獻：Developed the real-chorus Option B approach and its training-data construction for Module 2; analyzed the training and evaluation results; wrote the Module 2 methods, results, and listening-test sections.

更新位置為本地 `dmir_report.tex` 的第二作者及姓名縮寫、`sections/appA_contributions.tex` 自己的列；貢獻句採組員相同的分號列舉方式。新增文獻仍獨立交給 P4 合併；團隊 Google Doc 未修改。P2 稿件以 `p2/report-draft` 分支供審閱。

## 來源

- [TL;DR：兩人聽測摘要與待更新說明](https://docs.google.com/document/d/10LKpfSzUZPXdCyVBhNBzrvW0ghIhgrUZ3Op-T-Fl5fM/edit?tab=t.32kgqr8lti0n)
- [Report Plan：P2 分工與舊聽測數字](https://docs.google.com/document/d/10LKpfSzUZPXdCyVBhNBzrvW0ghIhgrUZ3Op-T-Fl5fM/edit?tab=t.savxytjckbfn)
- [Plan：P2／Option B 資料建構](https://docs.google.com/document/d/10LKpfSzUZPXdCyVBhNBzrvW0ghIhgrUZ3Op-T-Fl5fM/edit?tab=t.r4an5rhx47km)
- [Option 1：175 training excerpts](https://docs.google.com/document/d/10LKpfSzUZPXdCyVBhNBzrvW0ghIhgrUZ3Op-T-Fl5fM/edit?tab=t.kpb0kindwqw9)
- [IT2 模型 README](https://drive.google.com/file/d/1dxEL6CIL1Fscqdq9cu13HzzXiOG0ghvO/view)
- [Module 2 資料夾](https://drive.google.com/drive/folders/1RFRC0zxlsJK7v9NJz9ivmBESVpUeiRLE)
- [新版 A/B 程式](https://github.com/vernyi2002/DeepMIR_Final/blob/c6efdf1f4af73664ab8d71e620059dbcd7a809e9/scripts/module2/m2_abtest_clear.py)
- [台大電信所官方英文名稱](https://gice.ntu.edu.tw/en/Overview.php)
