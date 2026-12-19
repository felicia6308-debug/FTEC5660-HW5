# Transfer tests beyond the instructor's public desk

These are results on **simulated alternative desks**, not on the instructor's private test set. They test whether the same frozen code can learn new desk instructions from learn/check feedback. They do not establish a lower bound or a guarantee on real future data.

| Set | Direct numeric answer | Formula + calculator |
|---|---:|---:|
| Development replay (not blind) | 23/24 | 24/24 |
| East blind test | Not run | 36/36 |
| West blind test | Not run | 36/36 |
| Instructor's public test | 100/100 (original run) | 100/100 |

The development replay exposed a numerical slip: going from 316.97 to 736.16 implies about 132.2491%, but a direct model answer returned 32.2491%. The formula-based candidate allowed a single call to select values and propose the calculation, then let the supplied calculator evaluate it. It does not enforce any one desk's percentage or amount convention. If the formula is unusable, it uses a finite backup number from the same response.

The selection rule and exact candidate were frozen before the two blind tests. Each simulated desk had its own 24 learning cases, 24 validation cases and 36 test cases (six per question type). Tables were generated separately, with independent random seeds, shuffled year order, a similarly named distractor line, and some accounting negatives. The desks differed in such conventions as amount vs. percentage, cumulative vs. annualized growth, relative vs. percentage-point changes in share and the treatment of direction. Neither blind test's answers entered its learning loop or decide which implementation was frozen. No official private material was accessed.

Instructor public check retained scores: 45.0 → 100.0. The tested candidate's SHA-256 is `a8500cd9fcabe059c2506a8fb7054c4f6cac0c2001d8103675bd3fdeda56d3eb`. The extra synthetic datasets are deliberately not bundled in the submission files. The comparison changes both the answer format and the model's generated learned instructions, and is a small test, so it is not a statistical estimate of the formula method's benefit on the official private desk.
