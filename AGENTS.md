# AGENTS.md

## Resume organization

- Base LaTeX resumes live in the `latex/` folder:
  - `latex/technical support.tex`
  - `latex/Fullstack-resume.tex`
  - `latex/backend-resume.tex`
  - `latex/backend-resume-h.tex`
  - `latex/frontend-resume.tex`
- All new tailored resumes must be stored in `latex/tailored resumes/` as `.tex` source files. Do not add new tailored/job-specific `.tex` files directly to the repository root or `latex/`.
- Tailored cover letters and other application-specific `.tex`/`.txt` documents also go in `latex/tailored resumes/`.
- PDFs belong in the repository root, mirroring the source layout:
  - **Base resume PDFs** → repo root (`latex/../`, e.g., `technical support.pdf`)
  - **Tailored resume and cover-letter PDFs** → `tailored resumes/` at the repo root (`latex/../tailored resumes/`, e.g., `tailored resumes/Canvas-Medical-Technical-Support-Specialist-Resume.pdf`)
  Do not add PDFs to `latex/`, `latex/tailored resumes/`, or anywhere else.
- Auxiliary LaTeX build files (`.aux`, `.log`, `.fls`, `.fdb_latexmk`, `.out`, `.synctex.gz`) stay beside their `.tex` sources.

## Building PDFs

- Use `latexmk` from the `latex/` folder; `latex/latexmkrc` routes output based on the target:
  - **Base resume** — run from `latex/`:
    ```bash
    cd latex
    latexmk "technical support.tex"
    ```
    Auxiliary files stay in `latex/`; the PDF is written to `../` (repo root).
  - **Tailored resume** — also run from `latex/`:
    ```bash
    cd latex
    latexmk "tailored resumes/Canvas-Medical-Technical-Support-Specialist-Resume.tex"
    ```
    Auxiliary files stay in `latex/tailored resumes/`; the PDF is written to `../tailored resumes/` (repo root `tailored resumes/`).
- The `latex/latexmkrc` file enforces this layout; keep it in place. Clean build artifacts with `latexmk -c` from `latex/`.
- When creating a tailored resume, start from the relevant base resume in `latex/`, save the tailored `.tex` in `latex/tailored resumes/`, compile with `latexmk` from `latex/`, and leave the base resume unchanged.
