# PhD Plan of Study — LaTeX template

A LaTeX template for a doctoral **Proposed Plan of Study** document. It was
written for the School of Industrial Engineering and Management at Oklahoma
State University, but the structure is generic and easy to adapt to other
programs.

See [`example/main.pdf`](example/main.pdf) for what the template produces.

## What's inside

The document follows this outline:

| # | Section | File |
|---|---------|------|
| – | Title page (student, department, date, committee chair and members) | `sections/00-titlepage.tex` (filled from `info.tex`) |
| 1 | Educational Background and Professional Experiences | `sections/01-background.tex` |
| 2 | Objectives of Graduate Study | `sections/02-objectives.tex` |
| 3 | Anticipated Research Emphasis (motivation, literature review, problem statement, objectives) | `sections/03-research-emphasis.tex` |
| 4 | Subject Area Classification of Courses | `sections/04-course-classification.tex` |
| 5 | Proposed Plan of Study (chronological course list) | `sections/05-plan-of-study.tex` |
| 6 | Timeline and PhD Milestones | `sections/06-timeline.tex` |
| – | References | `references.bib` |

```
.
├── main.tex            # entry point; compile this
├── info.tex            # your name, department, date, committee  <-- start here
├── pos-style.tex       # layout and helper macros (no need to edit)
├── references.bib      # your BibTeX references
├── sections/           # one file per section
└── example/main.pdf    # compiled example
```

## Quick start

### Overleaf
1. Download this repository as a ZIP (**Code → Download ZIP**).
2. In Overleaf: **New Project → Upload Project** and choose the ZIP.
3. Make sure the compiler is **pdfLaTeX** (Menu → Compiler) and the main
   document is `main.tex`.

### Locally
Requires a TeX distribution (TeX Live, MiKTeX or MacTeX).

```bash
latexmk -pdf main.tex
# or
pdflatex main && bibtex main && pdflatex main && pdflatex main
```

## Filling it in

1. **`info.tex`**: set your name, degree, department, university and date, then
   one `\committeechair{...}` and as many `\committeemember{...}` lines as you
   need. Each takes four arguments: title and name, department, institution,
   e-mail.
2. **`sections/*.tex`**: replace the red placeholder text. Anything wrapped in
   `\fillin{...}` prints in red so you can spot what is left. When you are done,
   uncomment `\renewcommand{\fillin}[1]{#1}` in `pos-style.tex` to print
   everything in black.
3. **Course tables** use small helper commands, so you never touch `&` or `\\`:

   ```latex
   % Section 4: grouped by subject area
   \begin{classificationtable}
     \subjectarea{Optimization}
     \classcourse{IEM-6033}{Linear Optimization}{OSU}{3}{A}{PhD}{2024 S}
   \end{classificationtable}

   % Section 5: grouped by term
   \begin{plantable}
     \term{Fall 2025}
     \plancourse{IEM-6000}{Doctoral Research Dissertation}{3}{OSU}{}
   \end{plantable}
   ```

   Both tables break across pages automatically, repeat their header, and
   print *Continued on next page*. Use `5\ectsmark` for ECTS credits.
4. **Milestones** (Section 6): one `\milestone{Name}{2026 Spring}` per row.
   Check your program handbook for the required list.
5. **References**: add entries to `references.bib` and cite them with
   `\cite{key}`. The default style is `ieeetr` (numbered, in order of
   citation); change it in `main.tex`.

## Customizing

- Paper size: change `a4paper` to `letterpaper` in `main.tex`.
- Font size: `10pt` in `main.tex` (try `11pt` for larger text).
- Margins: the `geometry` line in `pos-style.tex`.

Always check the current requirements of your department and graduate college;
this template is not an official university document.

## License

MIT; see [LICENSE](LICENSE). You are free to use, modify and share it.
