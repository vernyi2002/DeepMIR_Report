# P2 最終資料核對紀錄

2026-12-26。以組員提供的 [Module 2 原始紀錄資料包](https://drive.google.com/drive/folders/1rCVeF3z0kfEtJXE7r3TohJ1vwrLv0Rjz) 核對；README 是導覽，數字另與原始答卷、manifest、training log 及逐曲評估表交叉檢查。沒有重跑訓練、生成或聽測。

## 四人 A/B：已核實

四份原始 CSV 均有 22 題，每題三個二選一回答；逐筆比對 `votes.json` 一致，再依 `trials.json` 將 L/R 轉回方法。16 main + 3 anchor + 3 repeat，四份答卷全數納入且無缺答。

| main 問題 | IT2 次數 | 比例 | 原分析的雙尾二項 p |
|---|---:|---:|---:|
| 較現代 | 46/64 | 71.875% | .0006174 |
| 接縫較順 | 30/64 | 46.875% | .7079808 |
| 較自然 | 34/64 | 53.125% | .7079808 |

上述 p 已由計數重算，與 `result.json` 一致。64 票來自四人重複評同一組 16 首歌曲，並非 64 個獨立受試者；正文將 p 標為 nominal、未校正的 pooled test，以次數為主要結果，不推論一般聽眾或整個曲庫。

| 匿名標籤 | 現代感 | 接縫 | 自然度 | 重複題一致性 |
|---|---:|---:|---:|---:|
| L1 | 11/16 | 5/16 | 5/16 | 5/9 |
| L2 | 12/16 | 9/16 | 11/16 | 7/9 |
| L3 | 14/16 | 9/16 | 9/16 | 9/9 |
| L4 | 9/16 | 7/16 | 9/16 | 6/9 |

- Google Doc 舊版的現代感 26/32、接縫 18/32、自然度 20/32，恰為 L2 + L3 子集；已確認是兩人中途版本。
- Repeat 與其原題先轉回方法後比較，一致性為現代感 8/12、接縫 10/12、自然度 9/12，合計 **27/36 = 75%**。不要把 repeat 選 IT2 的 8/12、4/12、6/12 當成一致性。
- Anchor 選 M0 的次數分別為 12/12、3/12、9/12；anchor 只提供年代辨識診斷，不能作為每一題的品質標準答案。
- 16 main = D4 九首、D5 五首、D6 兩首；FT2 差距 12.2–30.2 年。選題先取各曲差距最大的 seed，再取差距最大的 16 首，所以是明顯案例的可聽辨性檢查。
- 四份答卷的 `order` **不同**，修正先前由單一 manifest 推定共用題序的寫法。左右方法配置共用，main 的 IT2 為 6 題在左、10 題在右。
- 每人 66 個回答的選左次數為 39、34、40、39。隨機配置不能排除小樣本中的位置影響；未沿用 README「不會系統性偏向方法」的較強敘述。
- 現代感與自然度選同側的題數為 14、21、14、22（各 22 題），因此不把兩題視為獨立的支持證據。
- 強制二選一、兩段皆播放完才能作答，依本次組員提供的實際流程紀錄寫入。未取得部署 HTML，未捏造逐字題目或招募／人口背景資料。

來源：[README](https://drive.google.com/file/d/1WuPYtI7beXdnZu2Za97gApyCgffiqAPo/view)、[四份原始答卷](https://drive.google.com/drive/folders/1LAEi6R5sNuU7zDQ6EWl3lKjBwlDTt0ON)、[votes.json](https://drive.google.com/file/d/1KRKyiZu1zyLWzhzsnf9JBodL9DvLDuzw/view)、[trials.json](https://drive.google.com/file/d/15YUWJ1WATJs952QCyU9rhwwnnL6cOisy/view)、[result.json](https://drive.google.com/file/d/1j9GLdTWqn3-nthGAK0Q9qBSl776Q7OD6/view)。

## DPO：已核實

| 項目 | Round 1（era2k） | Round 2（IT2） |
|---|---:|---:|
| 候選來源 | M1 | 第一輪模型 D1 |
| training B | 175 | **167** |
| training pairs | 525 | **501** |
| validation B / pairs | 14 / 42 | 14 / 42 |
| steps | **2,000** | 1,000 |
| 初始化 | base SFT | era2k final |

共同設定：AdamW，lr = 2e-5，beta = 2000，weight decay = .01，gradient accumulation = 4，seed = 3029。lr、beta、steps、accum、seed 由實際 `training.json` 核實；weight decay 與 LoRA 設定另由程式和 README 核對。

Pair manifest 中每個 B 有三個不同 loser，winner 不等於 loser，沒有重複 pair；訓練與驗證 B 不重疊。第二輪訓練 B 是第一輪的子集，少八個 B；兩輪驗證 B 相同。這裡的 167 才是 IT2 實際使用的數目，不以 175×3 代替第二輪紀錄。

來源：[DPO 資料夾](https://drive.google.com/drive/folders/1N4AlyDDfEsR0J-CvawS__5Sdx9ItkDV0)、[round 1 training](https://drive.google.com/file/d/1v_y1bhx_FalRtOtUPZff1Y3I3jo3gvK8/view)、[round 2 training](https://drive.google.com/file/d/1khUbwmp-G0EWekgyq79soHT0SjhOMBNI/view)、[round 1 pairs](https://drive.google.com/file/d/16_D-RyGimc8OorTfGLo9m09PVbj_rc_o/view)、[round 2 pairs](https://drive.google.com/file/d/1Z3OTu9H8waFvUwOfiXMrWsiH2aM_mjYQ/view)。

## 早期 LoRA：已核實

下面是 **D3 all 24 首、原始 FT judge**；與 final table 的 FT2 不混在同一欄比較。逐曲 CSV 平均與 JSON 的 all／cross／same 表一致，正文引用的 era 配對 Wilcoxon p 亦已重算。

| 方法 | Era shift（FT，年） | Seam z |
|---|---:|---:|
| M1 | -5.28 | .78 |
| Clean-context SFT | -10.27 | 1.08 |
| Aged-context SFT | -6.39 | 1.66 |
| Flow-aged SFT | -5.24 | 1.20 |
| Winner-only SFT | -9.05 | .81 |
| Random-candidate SFT | -9.48 | .83 |

Clean 相對 M1 老 4.99 年（p=.000239）；flow-aged 相對 M1 +.038 年（p=.833），seam 較高。未將不顯著寫成等效，也未將 clean control 的退步泛化為「LoRA 一定有害」。舊紀錄 winner-only 約 -9.5 年是 cross-era 子集，all 24 首應使用 -9.05。

Clean／aged 為 320 train、32 validation；flow-aged 為 201 train、32 validation。各 1,000 steps；lr=1e-4 由本次設定紀錄及既有實作支持。

來源：[early_lora 資料夾](https://drive.google.com/drive/folders/1Urky5MiQSngkodoOTUDSpVLrS_Zapbxe)、[eval.json](https://drive.google.com/file/d/1B_8cqA-87TrcbXtZwtJeL9-WIomyaqVZ/view)、[eval.csv](https://drive.google.com/file/d/1-cGz-VRjXMsDWQjqEDw-7poV6RLh1O91/view)。

## 剩餘交接

1. P4 合併四筆 `p2_references.bib` 至正式 bibliography，確認標題、其他作者與整份報告格式。
2. P3／P4 調整 `sections/4_2_best_of_n.tex` 第 25 行的「used for all reported era results」；§4.3 新增的歷史診斷表明確使用 FT，應列為例外。
3. 如需補受試者招募、音樂訓練背景、設備要求或逐字題目，再向聽測負責組員取資料；目前正文沒有聲稱這些未提供的資訊。
4. 如保留其他章節的 7/75 fallback-section 敘述，由 P3 提供 preprocessing 證據。本次只確認 75 是全部 79 首扣四首 pilot。

原始答卷、完整 trial/pair manifests 留在 Drive 與本地證據資料夾，沒有加入報告 GitHub。尤其 pair 清單含 Music4All track ID，依資料包要求不重新發布。
