# USask GPA Calculator

**Estimate your credit-weighted average and see how future grades could change it.** An unofficial Python desktop app for University of Saskatchewan transcript PDFs. It shows a percentage average, not a 4.0-scale GPA.

[See the worked example](#what-if-example) · [Run locally](#run-locally) · [How grades are counted](#how-grades-are-counted)

![Illustrated example with fictional grades: adding a 3-credit course at 76% changes an 88% estimate over 9 credits to 85% over 12 credits.](what-if-example.svg)

## What-if example

No transcript or installation is needed to follow this example. All grades below are fictional.

| Course | Credit hours | Grade |
| --- | ---: | ---: |
| Course A | 3 | 80% |
| Course B | 6 | 92% |
| Projected course | 3 | 76% |

The first two courses give **88.00%**: `(3 × 80 + 6 × 92) ÷ 9`. In the app, choose **Add New Course** and enter `DEMO300,76,3` on a starting record with those first two grades. Adding that course changes the estimate to **85.00%**: `(3 × 80 + 6 × 92 + 3 × 76) ÷ 12`.

## What the app does

- Reads course rows from a text-based USask unofficial transcript PDF and displays them in a desktop table.
- Shows credit hours counted, weighted grade sum, and the estimated average.
- Lets you double-click a grade, add a projected course, or delete a row to compare scenarios. Use **Restore Original Grades** to reset the table to the imported courses and grades.

## Run locally

You’ll need Python 3, a desktop session, and a text-based USask unofficial transcript PDF.

```bash
git clone https://github.com/remker1/USask-Unofficial-GPA-Calculator.git
cd USask-Unofficial-GPA-Calculator
python3 -m venv .venv
source .venv/bin/activate
python -m pip install PyMuPDF PySide6
```

On Windows PowerShell, use `py -m venv .venv` and `.\.venv\Scripts\Activate.ps1` instead of the two environment setup commands.

Put **one** unofficial transcript PDF in the project folder, then run:

```bash
python calculation.py
```

The app reads the first PDF it finds in the current folder. If the table is empty, check whether you can select text in the PDF. The parser expects USask’s transcript layout; image-only scans and different layouts may not parse.

## How grades are counted

The app multiplies each numeric grade by its credit hours, adds the results, then divides by the credit hours counted. Withdrawal (`W`) and non-numeric grades such as transfer credit (`TR`) do not count toward that average. If a course code appears more than once, the app keeps its **last occurrence in the parsed PDF**, which may not match official repeat-course rules.

**Privacy:** The app reads the PDF on your computer. No transcript is included here. PDFs are ignored by Git by default; don’t force-add them or share them in a GitHub issue.

**Unofficial tool:** Not affiliated with USask. Use your official academic record for advising, graduation, or applications.

## Project structure

| File | Purpose |
| --- | --- |
| `calculation.py` | PDF parsing, weighted-average calculation, and PySide6 interface |
| `courses.py` | Course data model |
| `run_calculation.py` | Optional launcher that installs missing dependencies |
