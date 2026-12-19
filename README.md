# DeepMIR Final Project Report

Our final report, written in LaTeX with the official **ISMIR 2026** paper template.

## Which files to edit

| File | What it is | Edit? |
|---|---|---|
| `dmir_report.tex` | **The report itself.** Title, authors, abstract and all sections | ✅ Yes |
| `ISMIRtemplate.bib` | References (BibTeX). Add your citations here | ✅ Yes |
| `figures/` *(create if needed)* | Put your figures here and include them with `\includegraphics{figures/xxx.png}` | ✅ Yes |
| `ISMIR2026_template.tex` / `.pdf` | **Reference only.** The original, unmodified ISMIR template. Read it for formatting rules and LaTeX examples (figures, tables, equations, citations) | ❌ Don't edit |
| `ismir.sty`, `cite.sty`, `IEEEtran.bst` | ISMIR style and citation formatting | ❌ Don't touch |
| `cc_by.eps`, `cc_by.pdf`, `cc_by.png` | Creative Commons logo used on page 1 | ❌ Don't touch |
| `example.png` | Example figure from the template. Delete once we have real figures | — |

## Which file to view

- **`ISMIR2026_template.pdf`**: the official guidelines. Check it when you're unsure how to format something.
- **`dmir_report.pdf`**: the compiled report. Open it to see how the paper looks.
  It only updates after someone compiles `dmir_report.tex` and commits the new PDF.

## How to compile

Compile `dmir_report.tex` with **pdfLaTeX** and BibTeX. Run them in this order so references resolve:

```
pdflatex dmir_report
bibtex   dmir_report
pdflatex dmir_report
pdflatex dmir_report
```

Or use `latexmk -pdf dmir_report.tex`, or the build button in VS Code (LaTeX Workshop) or Overleaf.
Build files (`.aux`, `.log`, `.bbl` and so on) are ignored by git, so don't worry about them.

## Working together

1. `git pull` before you start, so you have everyone's latest changes.
2. Edit **only the sections you're responsible for**, so we don't create merge conflicts.
3. Commit with a clear message (e.g. `Add lyrics generation method section`), then `git push`.
4. If `git push` is rejected, run `git pull --rebase`, fix any conflicts, then push again.

## Formatting rules (from ISMIR)

- Up to **6 pages** of content, plus extra pages only for references (and optional acknowledgments / AI usage statement)
- Don't change fonts, margins or column layout. `ismir.sty` handles all of that
- Use a colour-blind-friendly palette for plots (e.g. Matplotlib `tableau-colorblind10`)
- References in IEEE style; cite with `\cite{key}`
