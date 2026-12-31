# Database Security — Interactive Practice Exams

Self-contained, mobile-friendly interactive exam web app for **Database Security (DSC 303 — Fall 2025, Dr. Mohamed Attia)**, ready to deploy as a static site on Vercel.

## Included Exams

- **`index.html` — Fall 2025 Final Exam (Model B):** 50 questions (42 in-scope + 8 out-of-scope tagged in red), including `Figure 1` SQL context for Q15–Q20 and Part B True/False (`A` / `E`).
- **`trial-exam-2.html` — Final Trial Exam 2 (Model B):** 66 questions — 50 MCQs + 16 Essay-as-MCQ questions covering Multilevel Integrity, Bell-LaPadula query analysis, `SafeETL_EmployeeReport` SQL blanks, and 3-step K-Safe (`k = 4`) SQL blanks.
- **`mistakes-retest.html` — My 32 Mistakes Blank Re-Test:** 32 targeted questions (22 from Lectures 1–10 + 10 from Fall 2025 Final), complete with SQL context blocks, FD closure notes, tracker attack sets, and source badges.
- **`duas.html` — أدعية المذاكرة والامتحان:** 14 Arabic study & exam supplications (RTL) with All / One-by-One reading modes, font size controls (`A-` / `A+`), copy & check-off progress tracking, and a closing reminder to read Surah Yaseen.

## Features

- Question-by-question instant grading with model answer explanations
- No timer — self-paced practice
- Upgraded **Question Navigator** with tappable **Correct (`✓`) / Wrong (`✗`) / Left** summary cards, status filters, and a built-in **Reset All** button
- Persistent progress per exam (`localStorage`) + synced Dark/Light mode
- Mobile-first thumb-zone navigation, swipe support, and desktop keyboard shortcuts (`A–E` / `1–4`, `←` / `→`, `F`, `G`)

## Deploy on Vercel

Import this repository in Vercel — no build command or framework preset is needed (Framework Preset: **Other**, Output Directory: **`.`**).
