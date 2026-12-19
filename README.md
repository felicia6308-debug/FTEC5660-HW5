# FTEC5660 Homework 5

## Homework 5 solution

This records a run on the instructor's public dataset. It is **not** a score on the private desk and does not claim authorship of the student's final submission.

## Learning loop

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

The original direct-answer smoke test returned 27,535 for L041, where the desk expected 66.9837. A one-round pilot of that original version then improved the independent 18-question check sample from 66.7% to 94.4%. These were preliminary results, not the 100-question public test below.

## Scores from this run

![Check scores per round](check_scores.svg)

| Round | Candidate check | Retained check | Kept |
|---:|---:|---:|:---|
| 0 | — | 45.0% | Initial |
| 1 | 100.0% | 100.0% | True |

The final public test score was **100/100 (100.0%)**. It includes 0 blank model answers if any. The full results, learned prompt, and console report are included separately.

## Accuracy by question kind

- average: 10/10
- by how much: 15/15
- change: 25/25
- growth: 20/20
- ratio: 10/10
- share: 20/20

## What the retained instruction learned

- It preserves the table's stated units without adding thousands/millions zeros. For a one-interval "change" it applies a signed percent change using the starting year as the denominator; for "by how much," it uses the magnitude in table units.
- Multi-year "growth" uses annualized compound growth with the number of year intervals. A shift in share is written in percentage points, while a plain ratio is a decimal. The retained prompt asks to apply scaling once and match both the row and year label exactly.
- The wording says "single-interval change" and does not settle every possible multi-year change interpretation. Percentage change at a zero starting value is also not defined by the learned prompt. Neither issue produced an observed error on the public test; both are limits, not assumed results for the private desk.

## Remaining test errors

No error occurred on the 100 final public cases in this run; the CSV has no missing replies. The original direct-answer pilot's L041 mismatch and the synthetic development replay's arithmetic slip are documented as separate diagnostics, not errors from the final public test. See [the generalization check](Generalization.md) for two independently generated alternative desks.

The formula-based run completed in 2.1 minutes. The improve stage used 281 counted calls; the final pass adds 100 one-call answers. The recorded validation round raised the check score from 45% to 100%, triggering the early stop.


## Task 3: Guidelines for human–AI collaboration

1. **Set the goal and the limits before asking AI to help.** A person should decide what success means, which data the model may use, and which decisions require human approval.
2. **Ask for reasoning you can check.** For a table question, an answer is easier to audit when it points to the rows, years, units, and operation that produced the number. Check a small set independently before trusting many outputs.
3. **Let feedback improve the process, not just the last answer.** Collect representative mistakes. Compare a proposed change with the current version on separate examples, and keep it only if it helps. Preserve a way back.
4. **Keep a task for yourself.** Write down your own interpretation first, then use AI to challenge it. Try an unfamiliar example without help. This keeps you practicing judgment instead of only approving fluent responses.
5. **Know when to stop and ask.** If evidence is missing or two interpretations are plausible, say so. Avoid inventing facts, and keep private credentials out of the prompt, logs, and submission.

One concrete reminder from this exercise: a valid number can answer the wrong interpretation. The same numbers in L041 support an increase of 27,535 in table units, or about 66.98 percent. The difference came from what the desk meant by “change,” not from the ability to subtract. A good human–AI workflow checks the interpretation as well as the arithmetic.
