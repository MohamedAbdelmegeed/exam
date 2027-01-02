# COM104 · Data Analysis & Algorithms — Interactive Exam Prep

Self-contained, mobile-friendly interactive exam prep web app for **COM104 · Data Analysis & Algorithms**, ready to deploy as a static site on Vercel.

## Included Pages

- **`index.html` — Lecs 1–3 Refresh + Prob / Time-Series Gap (30 MCQs):** 30 scenario MCQs covering Lec 1 & Stats Intro (`Q1–Q5`), Lec 2 (`Q6–Q16`), Lec 3 (`Q17–Q23`), and the ★ Hidden Exam Gap Pack (`Q24–Q30`), plus a pop-up **Refresh Sheet** containing every slide typo fix and the 10-row Gap Pack table.
- **`mock-exam.html` — Full Mock Final Exam (Exact 50-Mark Blueprint):** 40 interactive items totaling **50 marks**:
  - **Section A** — 15 MCQs from Lectures 1–5 (15 marks)
  - **Section B** — 15 MCQs from Lectures 6–8 (15 marks)
  - **Sections C & D** — 20-mark Essay questions converted to 10 interactive MCQs (`Q1a` TF-IDF, `Q1b` Confusion Matrix & Metrics, `Q2` Filter vs. Wrapper & PCA vs. ICA vs. Autoencoders), plus a pop-up **Essay Rubric & Model Answers** sheet.
- **`fall-2024-final.html` — Fall 2024–2025 Final Exam (Model A, Dr. Marwa Moustafa):** 51 interactive items (printed Q1–Q50, with fused Q43 split cleanly into `Q43a` & `Q43b`). Original printed option labels (including `A,B,D,E`, `B..E` on Q26, `D*` on Q35, and `D/E` on Q49) are preserved verbatim, plus a **Paper Notes** sheet noting the Q16 duplicate and that the original PDF had no printed answer key page (answers & explanations are derived from course concepts).
- **`guide.html` — Complete Syllabus Revision Guide & Formula Vault (9 Pages):** Clean, searchable revision hub covering Lectures 1–8, the Hidden Fall 2024 Gap, Top 8 Professor Slide Typos Shield, Morning-of-Exam Essay Strategy, Skewness SVG visuals, color-coded 2×2 Confusion Matrix, filterable & copyable **Formula Vault**, quick live **Min-Max / Confusion Matrix sanity-check calculator**, mark-read chapter tracking, and interactive **6 Final Checks** checklist.
- **`duas.html` — أدعية المذاكرة والامتحان:** 14 Arabic study & exam supplications (RTL) with All / One-by-One reading modes, font size controls (`A-` / `A+`), copy & check-off tracking, and a closing reminder to read Surah Yaseen.

## Features

- Question-by-question instant grading with short reasons / model answers
- No timer — self-paced practice
- Upgraded **Question Navigator** with tappable **Correct (`✓`) / Wrong (`✗`) / Left** cards, filters, and built-in **Reset All**
- Independent `localStorage` auto-save per page + synced Dark/Light mode
- Mobile-first thumb-zone navigation, swipe support, and desktop keyboard shortcuts (`A–E` / `1–4`, `←`/`→`, `F`, `G`, `R`)

## Deploy on Vercel

Import this repository in Vercel — no build command or framework preset is needed (Framework Preset: **Other**, Output Directory: **`.`**).
