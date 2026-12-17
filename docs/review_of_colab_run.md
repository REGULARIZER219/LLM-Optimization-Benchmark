# Review of the Colab run (Qwen3-8B, T4, 10 OPRO iterations)

## Verdict
The classical and tool-augmented results are correct. Two of the LLM-direct failures were caused by my settings, not by the model, so the table overstates how badly direct optimization did. Version 2 fixes this.

## Cell by cell

| Part | What the run shows | Correct? |
|---|---|---|
| 1. Problems | All three statements match the PDF; the TSP matrix is symmetric | ✓ |
| 2. Classical | P1 gives (20, 20) = 140; P2 gives (2, 0, 8) = 280; the integer answers match; the simplex pivots are right; all 12 tour lengths are listed, with the optimum at 234 km | ✓ verified by hand and in SciPy |
| 2. Timing | Own tableau simplex is fastest for the LPs (60 µs and 145 µs); enumeration is fastest for the TSP (28 µs) | ✓ (microsecond timings vary a little between runs) |
| 3. Model load | T4, 4-bit, **dtype bfloat16** | ⚠ the T4 has no native bf16 and only emulates it, which is slow (about 9 tokens/s). v2 uses fp16 on the T4 |
| 4a. One-shot P1 | Correct vertex method, 140 | ✓ |
| 4a. One-shot P2, P3 | Both used **exactly 1536 tokens**, the cap I set, so the answers were cut off before `FINAL_ANSWER`. P2 was still trying combinations by hand. | ⚠ shown as "infeasible", but really "ran out of room". v2 raises the cap to 4096 and labels these cases "no answer (token limit)" |
| 4b. OPRO P1 | Infeasible in round 1, then 140 from round 2 on | ✓ solved early; the other 8 rounds added nothing |
| 4b. OPRO P2 | 7 infeasible + 3 unparsable out of 10, so no feasible answer at all | ✓ a real model weakness. The 3 unparsable replies may be fractions such as `8/3`; v2 accepts those and prints any reply it can't read |
| 4b. OPRO P3 | Stuck at 261 km from round 1 to round 10 | ⚠ with only 12 possible tours this almost certainly means it kept proposing tours it had already tried. v1 didn't detect repeats; v2 does |
| 5. Tool-augmented | All 3 optimal on the first attempt, and the claimed values match the checker | ✓ |
| 6. Comparison | Numbers are consistent with the cells above | ✓ apart from the labelling issue in 4a |

## Looping: is more rounds better?
More rounds can help, but on these tiny problems that alone proves nothing:
- The TSP has only 12 tours. A **random guesser** with the same checker finds the optimal tour in about 58% of runs within 10 tries, and in about 91% within 30. If OPRO only finds it at round 25, that is luck, not optimization.
- So v2 measures *how* the loop reaches the optimum instead of only raising the number:
  1. **30 rounds**, with the best-so-far reported at 10, 20 and 30, so one run answers "would 20 or 30 have found it?"
  2. **Random-search baseline**: same checker, same budget, averaged over 200 runs, shown on the same chart.
  3. **Repeat detection**: repeated tours or points are flagged and shown back to the LLM as "already tried". The table reports how many distinct solutions were found.
  4. **Proposal log**: every proposal with its status, saved to `results/opro_all_proposals.csv`.

The slide claim then becomes "OPRO reached the optimum in round k, compared with random search reaching it in x% of runs", which is defensible in front of an OR audience.

## Run time for v2
About 40–60 minutes on a T4. 30 rounds × 3 problems is the main cost; fp16 offsets part of it. To save time, set `OPRO_ITERS = 20`.
