# AGENTS.md

## Resume organization

- Base resumes for each job title live in the repository root (`.tex` files):
  - `technical support.tex`
  - `Fullstack-resume.tex`
  - `backend-resume.tex`
  - `backend-resume-h.tex`
  - `frontend-resume.tex`
- All new tailored resumes must be stored in the `tailored resumes/` folder as `.tex` source files. Do not add new tailored/job-specific resumes to the repository root.
- Tailored cover letters and other application-specific `.tex`/`.txt` documents also go in `tailored resumes/`.
- All final PDFs live in the `pdfs/` folder at the repo root. Do not add PDFs to the root or `tailored resumes/`.

## Building PDFs

- Use `latexmk` so the local `latexmkrc` files route output correctly:
  - **Base resume** — run from the repo root:
    ```bash
    latexmk "technical support.tex"
    ```
    Auxiliary files (`.aux`, `.log`, `.fls`, etc.) stay in the repo root; the PDF is written to `pdfs/`.
  - **Tailored resume** — run from inside `tailored resumes/`:
    ```bash
    cd "tailored resumes"
    latexmk "Canvas-Medical-Technical-Support-Specialist-Resume.tex"
    ```
    Auxiliary files stay in `tailored resumes/`; the PDF is written to `pdfs/`.
- The `latexmkrc` files enforce this layout; keep them in place. Clean build artifacts with `latexmk -c` from the relevant folder.
- When creating a tailored resume, start from the relevant base resume in the root, save the tailored `.tex` in `tailored resumes/`, compile with `latexmk` from that folder, and leave the base resume unchanged.
