# DeepMIR Final Project Report

Our final report, written in LaTeX with the official **ISMIR 2026** paper template.

## Where to write: one file per part, one owner per file

The report is split into small files in **`sections/`**. Each file has **one owner**, written at the top of the file.
**Only edit the files you own.** That's what keeps us from overwriting each other's work.
If you want to suggest something in someone else's file, leave a comment line: `% NOTE(yourname): ...`

| Owner | Files in `sections/` |
|---|---|
| **P1 (Alex)** | `2b_related_seam`, `4_4_seam_critic`, `5_3a_module1_test`, `6_7_seam_critic_results`, `appC1_module1_test` |
| **P2** | `2c_related_preference`, `4_3_dpo`, `5_3b_ab_test`, `6_4_it2_vs_picker`, `6_5_option_b_failure`, `6_6_listening_results`, `appC2_ab_test` |
| **P3** | `2d_related_era`, `2e_related_metrics`, `4_1_leakage`, `4_2_best_of_n`, `5_1_data`, `5_2_metrics`, `6_1_main_results`, `6_2_hear_curve`, `6_3_era_over_time`, `6_8_existing_metrics`, `7_discussion`, `appB_seed_tables` |
| **P4 (editor)** | `0_abstract`, `1_introduction`, `2a_related_continuation`, `3_problem_formulation`, `5_4_implementation`, `8_conclusion`, `appD_templates`, plus `dmir_report.tex` (title, authors, section order) |
| **Everyone** | `appA_contributions`: edit **only your own row** |

Other files:

| File | What it is | Edit? |
|---|---|---|
| `dmir_report.tex` | Main file. Just pulls in the `sections/` files in order | P4 only |
| `ISMIRtemplate.bib` | References. Send your citations to P4, who adds them here | P4 only |
| `figures/` *(create when needed)* | Figures, named with your section, e.g. `figures/6_1_main_table.pdf` | Your own figures |
| `ISMIR2026_template.tex` / `.pdf` | **Reference only.** Original ISMIR template with formatting rules and LaTeX examples | ❌ |
| `ismir.sty`, `cite.sty`, `IEEEtran.bst`, `cc_by.*` | ISMIR style files | ❌ |

## How to compile and view

Compile **`dmir_report.tex`** (not the section files) with pdfLaTeX + BibTeX:

```
pdflatex dmir_report
bibtex   dmir_report
pdflatex dmir_report
pdflatex dmir_report
```

Or `latexmk -pdf dmir_report.tex`, or the build button in VS Code (LaTeX Workshop).
Then open **`dmir_report.pdf`**. The PDF is **not stored in git**, because two people committing it always causes a conflict, so everyone compiles their own. P4 exports the final PDF for submission.

## Git routine

1. **`git pull`** before you start.
2. Edit only your own files. Commit when you finish a meaningful piece (a paragraph, a figure, a subsection). You don't need to commit every small change.
3. **`git pull`** again, then **`git push`** straight away. Don't keep unpushed commits for days.
4. If push is rejected: `git pull --rebase`, then `git push`.

## Deadlines

- **12/23**: your sections as a skeleton with real numbers and figures
- **12/24**: comment on another person's sections (`% NOTE(name): ...`)
- **12/27**: check your numbers against `final_table.md`; P4 does the editor pass
- **12/28**: P4 submits

## Formatting rules (from ISMIR)

- Up to **6 pages** of content, plus extra pages only for references (and optional acknowledgments / AI usage statement)
- Don't change fonts, margins or column layout. `ismir.sty` handles all of that
- Use a colour-blind-friendly palette for plots (e.g. Matplotlib `tableau-colorblind10`)
- References in IEEE style; cite with `\cite{key}`
