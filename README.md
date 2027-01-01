# WILSON — Local CSV QBank Quiz Interface

**WILSON** is a lightweight, 100% client-side medical question bank runner built for **USMLE, MCCQE Part I, NAC OSCE, and Royal College** exam preparation. Drop any properly formatted `.csv` question bank into your browser to run customizable Tutor or Exam sessions with zero servers, accounts, or API keys required.

---

## Features

- **100% Local & Private:** Runs entirely in your browser (`index.html`). No data leaves your machine.
- **RFC-4180 CSV Parser:** Handles UTF-8 BOMs, case-insensitive headers, arbitrary column order, quoted commas, and multi-line stems/explanations.
- **Built-in Sample QBank & Template:** Test immediately with a 6-vignette sample bank or download the starter `.csv` template in one click.
- **Flexible Session Setup:**
  - Filter by **Subject/Category** and **Difficulty**.
  - Choose exact **Question Count** with a slider.
  - Toggle **Shuffle Questions**.
  - **Automatic Answer-Option Shuffling:** Every session (including retries) randomly shuffles options `A`–`E` and re-maps the correct answer automatically.
- **Two Study Modes:**
  - **Tutor Mode:** Instant grading, live score tracking in the header, and immediate explanations/rationales.
  - **Exam Mode:** Simulates test conditions by tracking answered count only and revealing scores and rationales on submit.
- **Active Test-Taking Tools:**
  - **Flagging & Navigation:** Flag tough questions, filter navigator pills by **All** vs. **Flagged**, and jump straight to the next flagged item.
  - **Distractor Elimination:** Right-click any option or click `×` to strike it out.
- **Results & Analytics:**
  - Overall accuracy percentage and correct/incorrect/unanswered summary.
  - **Subject Breakdown** accuracy bars.
  - Expandable **Question Review** list (filterable by **Flagged**).
  - One-click **Retry Incorrect Only** session launcher.

---

## Quick Start

1. Download or clone the repository containing `index.html`.
2. Open `index.html` directly in any modern web browser (Chrome, Firefox, Safari, Edge).
3. Drag and drop your `.csv` file onto the upload zone — or click **Load Sample QBank** to try it out right away.
4. Configure your filters, question count, and mode, then click **Start Quiz**.

---

## CSV Format Requirements

Files should be **UTF-8 encoded** and follow standard **RFC-4180** CSV formatting (wrap fields containing commas or line breaks in double quotes `"..."`). Headers are **case-insensitive** and column order does not matter.

### Required Columns
| Column | Description |
| :--- | :--- |
| `stem` | The clinical vignette or question text. |
| `option_a` | Answer choice A. |
| `option_b` | Answer choice B. |
| `option_c` | Answer choice C. |
| `option_d` | Answer choice D. |
| `correct` | Single letter corresponding to the right answer (`A`–`E`). |

### Optional Columns
| Column | Description |
| :--- | :--- |
| `option_e` | Answer choice E (supports 4- or 5-option questions). |
| `explanation` | Detailed rationale and citations shown after grading. |
| `subject` | Category/organ system used for filtering and results breakdown. |
| `difficulty` | Label such as `Easy`, `Medium`, or `Hard` used for filtering. |
| `source` | Citation or exam tag displayed as a badge on the question card. |

### Example Row
```csv
stem,option_a,option_b,option_c,option_d,option_e,correct,explanation,subject,difficulty,source
"A 54-year-old man with gout and hypertension needs BP control. Which drug may trigger a gout flare?","Lisinopril","Amlodipine","Hydrochlorothiazide","Losartan","Metoprolol",C,"Thiazide diuretics compete with uric acid secretion via OAT in the proximal tubule, increasing serum uric acid.",Pharmacology,Easy,"StatPearls (NBK546606)"
```

---

## Keyboard Shortcuts

While inside a quiz session:

| Key | Action |
| :--- | :--- |
| `A` – `E` | Select an answer choice |
| `←` / `→` | Navigate to previous / next question |
| `F` | Flag / unflag the current question |
| `Enter` | Advance to next question (or submit on the last question) |
| Right-click option | Strike through / eliminate a distractor |

---

## Tech Stack

- **HTML5 & Vanilla JavaScript** (single self-contained file)
- **Tailwind CSS** (CDN)
- **Google Fonts:** Inter & JetBrains Mono

---

## License

Free for personal study and educational use.
