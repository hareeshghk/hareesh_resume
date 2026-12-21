# Résumé and cover letter

## What this repository is about

This repository contains the LaTeX source, local fonts, and generated PDF for a
résumé, together with a cover letter. The résumé is organized so you can keep a
default version and create separate, tailored versions for different companies
and roles without duplicating the shared design and contact details.

## The default résumé

[`default.tex`](default.tex) is the default résumé entry point. Its sections
live in [`cv-sections/default/`](cv-sections/default/), and
[`default.pdf`](default.pdf) is its generated PDF.

Shared styling, fonts, and contact details are configured in
[`resume-preamble.tex`](resume-preamble.tex). The Awesome-CV class and font
files are included in the repository.

## Create a company-and-role version

1. Copy `default.tex` to a top-level file named `<company>-<role>.tex`, for
   example `acme-backend-engineer.tex`.
2. Create `cv-sections/<company>-<role>/`. Copy only the sections that need
   tailoring from `cv-sections/default/` into that folder, then edit the copies.
3. In the new `.tex` file, change the `\input` paths for the tailored sections.
   Leave the other paths pointing at `cv-sections/default/` so those sections
   remain shared. For example, to tailor experience only:

   ```latex
   %!TEX TS-program = xelatex
   \documentclass[11pt, a4paper]{awesome-cv}
   \input{resume-preamble.tex}

   \begin{document}
   \makecvheader
   \input{cv-sections/acme-backend-engineer/experience.tex}
   \input{cv-sections/default/education.tex}
   \input{cv-sections/default/skills.tex}
   \input{cv-sections/default/honors.tex}
   \end{document}
   ```

## Build the PDFs

Build from the repository root with XeLaTeX (included with MiKTeX):

```powershell
xelatex -halt-on-error default.tex
xelatex -halt-on-error acme-backend-engineer.tex
```

Each command creates a PDF with the same base name as its `.tex` file. In
VS Code, you can also open a résumé `.tex` file and select the XeLaTeX build
recipe. LaTeX auxiliary files such as `.aux`, `.log`, and `.out` are ignored by
Git.

## Cover letter

[`cover_letter.tex`](cover_letter.tex) is a separate LaTeX entry point for the
cover letter.

## Repository layout

```text
default.tex                 Default résumé entry point
default.pdf                 Generated default résumé
resume-preamble.tex         Shared style and contact details
cover_letter.tex            Cover letter source
awesome-cv.cls              Résumé and cover letter class
fontawesome.sty             Font Awesome LaTeX package
fonts/                      Bundled fonts
cv-sections/
  default/                  Default résumé content, one file per section
  <company>-<role>/         Sections tailored for a specific role
```
