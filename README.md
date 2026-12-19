# FTEC5660 Homework 5: A Self-Improving Analyst

An equity research desk answers questions about company annual reports in its
own **house style**. For example, it may always answer "the change in revenue"
as a percentage, or "growth over three years" as an average per year. The
house style is **not written down anywhere**. New analysts learn it by being
corrected.

In this homework your LLM analyst learns the house style the same way. You
build a **self-improving loop** (Pattern 16, Learning and Adaptation; Tutorial
11, Part 3):

```
   instructions ──► answer last quarter's questions ──► compare with the desk
        ▲                                                       │
        │ keep the new version only if it scores better         ▼
   new instructions ◄────────── an optimizer LLM reads the mistakes
```

**We grade your loop, not your instructions.** Task 1 runs your `improve()`
on a different desk (also a research desk, with the same kinds of questions)
whose house style is different. Rules you copy by hand from this desk's
answers will not help there: only a loop that really learns will.

## The data

`public_desk/` is the Harbour Equity Research desk:

| File | Questions | What it is for |
| --- | --- | --- |
| `learn.json` | 80 | last quarter's questions **with the desk's answers**: find the mistakes here |
| `check.json` | 100 | more answered questions: test a new version here before you keep it |
| `test.json` | 100 | new questions, used only at the end to print your score |

Each question is about a **real** table and its notes from a company's annual
report (from the TAT-QA dataset, see below). One item looks like this (shortened):

```json
{
  "id": "L000",
  "report": "TABLE\n | 2019 | 2018\nPackaging | 110 | 102\n...\n\nTEXT\n[1] ...",
  "question": "What was the average Packaging over 2018 and 2019?",
  "answer": 106.0
}
```

`answer` is always a number: an amount in the units of the table, or a
percentage written as a number (12.5 means 12.5%). An answer is **correct** if
it is within 0.5% of the desk's number (or within 0.01). So **do not round**:
3.0 for 3.0221 is wrong. Watch for optimizer rules like "round to one decimal".

## Setup

You need **Python 3.10 or newer** (on a Mac, the built-in `python3` may be 3.9:
install a newer Python, e.g. from python.org, and use `python3.12 -m venv .venv`).

```bash
git clone <your fork's url>
cd FTEC5660-HW5
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
echo "DEEPSEEK_API_KEY=your_key_here" > .env
python3 hw5.py --desk public_desk
```

The starter runs as it is, without learning anything. It prints the score of
`INITIAL_INSTRUCTIONS` on `test.json` and writes:

- `best_instructions.txt`: the instructions your loop kept,
- `history.csv`: one row per round of your loop,
- `results.csv`: every test question with your answer and the desk's answer.

A full run with a working loop takes about 5-15 minutes and about US$0.30-0.50
of DeepSeek credit.

## What you write

In `hw5.py`:

| Part | Must you change it? | What it is |
| --- | --- | --- |
| `improve(llm, llm_creative, learn, check, max_rounds)` | **yes** (`### YOUR CODE HERE`) | your self-improving loop; returns `(best_instructions, history)` |
| `INITIAL_INSTRUCTIONS` | optional | where the loop starts (do **not** write this desk's house style here) |
| `answer(llm, instructions, item)` | optional | how the analyst answers one question; e.g. ask for a formula and compute it with `calc()` |

`llm` (temperature 0) answers the questions. `llm_creative` (temperature 0.8)
is for your optimizer, which writes new instructions. Useful helpers, all
provided:

| Helper | What it does |
| --- | --- |
| `score(llm, instructions, items)` | answers every item, returns `(accuracy %, rows)`; each row has `id`, `question`, `report`, `model_answer`, `correct_answer`, `correct` |
| `mistake_text(row)` | one wrong row as text, ready for your optimizer prompt |
| `ask(llm, system, user)` | one model call, returns the reply text |
| `parse_json(text)`, `to_float(x)` | read the model's JSON reply / a number |
| `calc(formula)` | a safe calculator: `calc("(169.8 - 157.5) / 157.5 * 100")` |

Limits (set in `hw5.py`, the same when we grade): at most **5 rounds** and
**1,500 model calls** in `improve()`. After 1,500 calls the model returns empty
replies, so stop before that. One `score()` on `check.json` is 100 calls.

## Data source

The tables and their notes come from TAT-QA (Zhu et al., "TAT-QA: A Question
Answering Benchmark on a Hybrid of Tabular and Textual Content in Finance",
ACL 2021, <https://github.com/NExTplusplus/TAT-QA>), licence CC BY 4.0. The
questions and the desks' answers were written for this course.

## Homework 5 solution

This records a run on the instructor's public dataset. It is **not** a score on the private desk and does not claim authorship of the student's final submission.

### Learning loop

```mermaid
flowchart LR
    A[Initial instruction] --> B[Score current prompt on learn]
    B --> C[Sample errors and correct controls across question types]
    C --> D[Optimizer proposes general interpretation rules]
    D --> E[Score candidate on check]
    E --> F{Did check accuracy improve by the margin?}
    F -- Yes --> G[Retain new prompt]
    F -- No --> H[Keep the previous prompt]
    G --> B
    H --> B
    G --> I[After stopping: test the frozen prompt]
    H --> I
```

The analyst requests a numeric expression and a backup answer in one call. The course calculator evaluates the bounded expression; a finite numeric backup is used only when the expression fails. The optimizer sees at most 14 mismatches and six correct controls, spread across question types. It is told to infer formulas, units and signs from the examples, preserve supported rules, and avoid premature rounding or company-specific rules. The loop keeps a candidate only if check accuracy rises by at least 1.5 percentage points (or one validation example, if larger). It stops at the round limit, after two rejected candidates in a row, at 100% on check, or as the call or time budget approaches its guardrail. Test data do not enter the optimizer or the keep decision.

After the earlier GitHub checkout scored 98/100, the revision separated sign and scale selection from arithmetic. The analyst identifies the applicable learned convention before writing a formula and applies the more specific learned rule when scopes overlap. No question IDs, test labels, or desk-specific sign defaults were added to the code. The optimizer is asked to resolve overlapping rules using learn examples, and candidates are still kept or rejected on check only.

### Scores from this run

![Retained public validation scores](check_scores.svg)

| Round | Candidate check | Retained check | Kept |
|---:|---:|---:|:---|
| 0 | — | 48% | Baseline |
| 1 | 100.0% | 100.0% | True |

Public test: **100/100**. The learner made 281 calls, followed by 100 test answers. See [results.csv](results.csv) and [the additional convention tests](Generalization.md). Repeated runs can differ.

### What the retained instructions learned

The exact rules are in [best_instructions.txt](best_instructions.txt). They were learned from the public desk's examples; they are not rules hardcoded into the analyst:

- **Change vs. growth:** Ordinary change is signed percentage change using the earlier year as the denominator. Multi-year growth is annualized using compound growth and the number of year intervals.
- **Decrease magnitude vs. signed change:** For a question asking by how much a value decreased, the retained rule subtracts later from earlier and reports the magnitude in the table's units. This is different from an ordinary signed percentage change.
- **Share, ratio, and average:** A change in share is a difference between shares in percentage points, overriding the generic change rule. A ratio is a decimal, and an average is the arithmetic mean in the original units.

No formula, sign, or rounding defect was observed on this run's 100 public test questions. One wording issue remains: the retained text groups share changes with “percentage numbers.” A share change is 100 times the difference of two fractional shares, not a relative percentage change. The more specific share rule resolves that distinction in this run. The learned rules do not specify what to do when the starting value is zero.

### Remaining test errors

The archived revised public run scored 100/100, so there is no remaining error to report from that run. A later independent run from a fresh GitHub download also scored 100/100 in about 3 minutes; the chart and CSVs above describe the archived run, not the later replay.

A real **earlier failure** was T078: the analyst returned −3.6, but the desk expected 3.6, the magnitude of the decrease. T063 showed the same issue (−2,439 instead of 2,439). The model used the order for signed change instead of the learned wording-specific order for a decrease. Both cases were correct on the revised run. These examples are not remaining misses or private-test results.

## Task 3: Guidelines for human–AI collaboration

1. **Set the goal and the limits before asking AI to help.** A person should decide what success means, which data the model may use, and which decisions require human approval.
2. **Ask for reasoning you can check.** For a table question, an answer is easier to audit when it points to the rows, years, units, and operation that produced the number. Check a small set independently before trusting many outputs.
3. **Let feedback improve the process, not just the last answer.** Collect representative mistakes. Compare a proposed change with the current version on separate examples, and keep it only if it helps. Preserve a way back.
4. **Keep a task for yourself.** Write down your own interpretation first, then use AI to challenge it. Try an unfamiliar example without help. This keeps you practicing judgment instead of only approving fluent responses.
5. **Know when to stop and ask.** If evidence is missing or two interpretations are plausible, say so. Avoid inventing facts, and keep private credentials out of the prompt, logs, and submission.

One concrete reminder from this exercise: a valid number can answer the wrong interpretation. The same numbers in L041 support an increase of 27,535 in table units, or about 66.98 percent. The difference came from what the desk meant by “change,” not from the ability to subtract. A good human–AI workflow checks the interpretation as well as the arithmetic.
