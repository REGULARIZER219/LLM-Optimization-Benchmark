# Optimization with Large Language Models

Can an LLM read an optimization problem written in plain English and return the optimal answer? This project compares classical exact solvers with three ways of using an open-source LLM (Qwen3-8B) as an optimizer, on two linear programs and a small travelling salesman problem.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/REGULARIZER219/LLM-Optimization-Benchmark/blob/main/notebooks/LLM_Optimization_Comparison_v2.ipynb)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)

This was a topic-reading project for **CP 320: Operations Research for Mobility Management** (M.Tech, Indian Institute of Science, Bangalore, Aug–Dec 2026), done by Ashish Kumar Verma and U. Sriram Anush.

**Slides:** [view as PDF](presentation/Optimization_using_LLMs_Final.pdf) (opens on GitHub) · [download PowerPoint](presentation/Optimization_using_LLMs_Final.pptx)

## Summary of findings

- **Use the LLM as a translator, not as the solver.** In the tool-augmented setup, the LLM writes a PuLP model and the CBC solver solves it. This was the only LLM approach that reached the optimum on all three problems, and it was also the cheapest in tokens and time.
- **Direct reasoning breaks down quickly.** One-shot reasoning solved the 2-variable LP correctly, but its answer to the 3-variable LP was 25% below the optimum.
- **The OPRO loop stopped exploring.** On the TSP, 27 of its 30 proposals repeated earlier tours. It ended 11.5% above the optimal tour length, a worse result than random search achieves with the same number of evaluations.
- **Every LLM answer needs an independent check.** The checker caught OPRO reporting objective values that no feasible plan can reach. In one run it also caught an LLM-written TSP model that had no subtour-elimination constraints.

## Background

Real optimization problems usually arrive as a paragraph of text, not as equations. Turning that text into decision variables, an objective and constraints is normally the job of an OR analyst. LLMs can take part in this process in three ways:

| Approach | What the LLM does | What produces the answer | Optimality guarantee |
|---|---|---|---|
| Direct (one-shot, OPRO) | Proposes solutions itself | The LLM | None |
| Tool-augmented | Writes the model and the solver code | Exact solver (CBC) | Yes, provided the model is correct |
| Tool-creating (FunSearch, ReEvo) | Designs a heuristic algorithm | The generated heuristic | None |

The first two approaches are implemented and compared here. The third is covered in the presentation but was not run, because it needs far more LLM calls than a free GPU allows.

## Experimental setup

**Problems**

| ID | Problem | Type | Size | Optimal solution |
|---|---|---|---|---|
| P1 | Leather-belt production | LP, maximise profit | 2 variables, 2 constraints | x = (20, 20), profit 140 |
| P2 | Dakota Furniture | LP, maximise revenue | 3 variables, 4 constraints | x = (2, 0, 8), revenue 280 |
| P3 | Delivery route | TSP, minimise distance | depot + 4 customers (12 distinct tours) | Depot–A–B–C–D–Depot, 234 km |

**Methods**

1. **Classical baseline.** A tableau simplex method implemented from scratch for the LPs, cross-checked with SciPy and PuLP, and exhaustive enumeration for the TSP.
2. **LLM direct, one-shot.** The model reasons step by step with greedy decoding and gives a single final answer.
3. **LLM direct, OPRO.** Optimization by PROmpting (Yang et al., 2024), run for 30 rounds per problem. Each prompt contains the earlier proposals with their verified scores. Repeated proposals are detected and flagged.
4. **LLM tool-augmented.** The model writes a PuLP model and CBC solves it. If the code fails, the error message goes back to the model so it can fix the code.

All LLM methods use `Qwen/Qwen3-8B`, quantized to 4-bit NF4 with bitsandbytes and run on a Colab T4 GPU. Each response is limited to 4,096 tokens, and thinking mode is off. The objective value the LLM claims is never used. A separate evaluator checks every constraint and recomputes the objective from the proposed solution. OPRO is also compared with a random-search baseline, averaged over 200 runs, that uses the same evaluator and the same budget.

## Results

| Method | P1 (opt. 140) | P2 (opt. 280) | P3 (opt. 234 km) | LLM calls | Total time | Tokens |
|---|---|---|---|---|---|---|
| Classical | 140 | 280 | 234 | 0 | < 1 ms | 0 |
| LLM one-shot | 140 | 210 (−25%) | 234* | 3 | 738 s | 5,861 |
| LLM OPRO (30 rounds) | 140 | no feasible solution | 261 (+11.5%) | 90 | 2,357 s | 16,171 |
| LLM tool-augmented | 140 | 280 | 234 | 3 | 148 s | 1,291 |

\* The one-shot model found the optimal TSP tour by writing out all 12 tours and adding up their lengths. That works for 5 nodes but not for realistic sizes.

Times are wall-clock times on a Colab T4 and include LLM text generation. The tool-augmented approach was about 5 times faster than one-shot and 16 times faster than OPRO.

<p align="center"><img src="assets/optimality_gap.png" width="85%" alt="Optimality gap by method"></p>
<p align="center"><img src="assets/time_to_solution.png" width="85%" alt="Time to solution by method (log scale)"></p>

### OPRO compared with random search

P3 has only 12 possible tours, so random search finds the optimum in about 58% of runs within 10 tries and about 91% within 30. OPRO never found it. Its prompt is dominated by the best tour so far, and the model kept proposing that same tour. Its best result was the same after 10, 20 and 30 rounds.

<p align="center"><img src="assets/opro_convergence.png" width="100%" alt="OPRO convergence compared with random search"></p>

### TSP tours found by each method

<p align="center"><img src="assets/tsp_routes.png" width="100%" alt="TSP tours found by each method"></p>

## Limitations

- Only one model was tested, an 8B model quantized to 4-bit. Larger models are likely to do better at direct reasoning.
- Each method was run once. LLM output varies between runs, so the results show a pattern, not success rates.
- The problems are deliberately small. They show the trend, not the problem size at which each method fails.

## Repository structure

```
notebooks/
  LLM_Optimization_Comparison_v2.ipynb            main notebook, ready to run
  LLM_Optimization_Comparison_v2_executed.ipynb   the same notebook with outputs from the T4 run
  archive/LLM_Optimization_Comparison_v1.ipynb    first version
presentation/
  Optimization_using_LLMs_Final.pdf               final slides (PDF, viewable on GitHub)
  Optimization_using_LLMs_Final.pptx              final slides (PowerPoint)
  drafts/                                         earlier version of the slides
docs/
  review_of_colab_run.md                          issues found in the v1 run and the fixes made in v2
assets/                                           figures exported from the executed notebook
```

## Running the notebook

**Colab:** open the notebook with the badge above and select a T4 GPU runtime (*Runtime → Change runtime type*). Then run all cells. A full run takes 40–60 minutes. To make it shorter, reduce `OPRO_ITERS` from 30 to 20.

**Local:** you need an NVIDIA GPU with at least 8 GB of VRAM.

```bash
git clone https://github.com/REGULARIZER219/LLM-Optimization-Benchmark.git
cd LLM-Optimization-Benchmark
pip install -r requirements.txt
jupyter notebook notebooks/LLM_Optimization_Comparison_v2.ipynb
```

To test a different model, change `MODEL_ID` in the configuration cell. Gated models such as Llama 3.1 need a Hugging Face token. Set it as `HF_TOKEN`, for example through Colab secrets.

## Tools

Python, PyTorch, Hugging Face Transformers, bitsandbytes, PuLP/CBC, SciPy, NumPy, pandas, Matplotlib

## References

1. C. Yang et al., "Large Language Models as Optimizers," ICLR 2024. [arXiv:2309.03409](https://arxiv.org/abs/2309.03409)
2. "Large Language Models as Optimizers: A Survey of Direct vs. Tool-Augmented Approaches and Their Performance Frontiers," 49th MIPRO ICT and Electronics Convention, 2026. [doi:10.1109/MIPRO70003.2026.11591581](https://doi.org/10.1109/MIPRO70003.2026.11591581)
3. B. Romera-Paredes et al., "Mathematical discoveries from program search with large language models," Nature, 2024.
4. H. Ye et al., "ReEvo: Large Language Models as Hyper-Heuristics with Reflective Evolution," NeurIPS 2024.
5. Qwen Team, "Qwen3 Technical Report," 2025.

## License

The code is released under the MIT License. See [LICENSE](LICENSE).
