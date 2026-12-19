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

After the earlier GitHub checkout scored 98/100, the revision separated sign and scale selection from arithmetic. The analyst identifies the applicable learned convention before writing a formula and applies the more specific learned rule when scopes overlap. No question IDs, test labels, or desk-specific sign defaults were added to the code. The optimizer is asked to resolve overlapping rules using learn examples, and candidates are still kept or rejected on check only.

## Scores from this run

![Retained public validation scores](check_scores.svg)

| Round | Candidate check | Retained check | Kept |
|---:|---:|---:|:---|
| 0 | — | 48% | Baseline |
| 1 | 100.0% | 100.0% | True |

Public test: **100/100**. The learner made 281 calls, followed by 100 test answers. See [results.csv](results.csv) and [the additional convention tests](Generalization.md). Repeated runs can differ.

## Learned instruction

See [best_instructions.txt](best_instructions.txt) for the exact learned wording. Its sign and unit conventions are specific to the run, not hardcoded behavior for other desks.

## Remaining test errors

The revised run had no public test misses. In the previous GitHub replay, T063 and T078 returned signed decreases when the desk expected positive magnitudes. These are earlier failures, not errors in this run.

## Task 3: Guidelines for human–AI collaboration

1. **Set the goal and the limits before asking AI to help.** A person should decide what success means, which data the model may use, and which decisions require human approval.
2. **Ask for reasoning you can check.** For a table question, an answer is easier to audit when it points to the rows, years, units, and operation that produced the number. Check a small set independently before trusting many outputs.
3. **Let feedback improve the process, not just the last answer.** Collect representative mistakes. Compare a proposed change with the current version on separate examples, and keep it only if it helps. Preserve a way back.
4. **Keep a task for yourself.** Write down your own interpretation first, then use AI to challenge it. Try an unfamiliar example without help. This keeps you practicing judgment instead of only approving fluent responses.
5. **Know when to stop and ask.** If evidence is missing or two interpretations are plausible, say so. Avoid inventing facts, and keep private credentials out of the prompt, logs, and submission.

One concrete reminder from this exercise: a valid number can answer the wrong interpretation. The same numbers in L041 support an increase of 27,535 in table units, or about 66.98 percent. The difference came from what the desk meant by “change,” not from the ability to subtract. A good human–AI workflow checks the interpretation as well as the arithmetic.
