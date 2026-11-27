# Weight-Space Programming vs. Gradient Descent

Can an LLM *write* a neural network's weights directly, the way a programmer writes code, instead of training them?
This repo trains the **same tiny network** two ways and puts them side by side:

- **Gradient descent:** random start, Adam, many small nudges to every weight, learned from 400 labelled examples.
- **Weight-space programming:** Claude (Opus 5.5) starts from all-zero weights and writes every weight itself from a one-sentence description of the task. It gets feedback from running its network, but never sees gradients or training data.

Inspired by [*Sparks of Weight-Space Programming*](https://rikiyat.github.io/blog/weight-space-programming/) (Takehi, Teoh, Zhang, Khattab, MIT CSAIL, 2026).

![Gradient descent vs. Claude on a 4x4 chessboard](images/1_hero_gd_vs_claude.png)

## Results (real runs, test accuracy on 2,000 unseen points)

| Task | Network | Gradient descent | Claude | Claude API cost |
|---|---|---|---|---|
| **4×4 chessboard** | 16 ReLU neurons, 65 weights | 80.0% standard run; **90.8% best of 18 runs** (3 learning rates × 2 training lengths × 3 seeds) | **100.0%, first try** | $0.07 |
| **Ring** (annulus) | 16 ReLU neurons, 65 weights | 87.5% (never learns the hole) | **98.8%** after 3 rounds | $0.26 |

The whole project, including every test run and the "reading" experiments, used **$0.62** of API credit.

**How Claude solved the chessboard:** dark squares are where sin(2πx₁)·sin(2πx₂) > 0, which equals cos(2π(x₁−x₂)) − cos(2π(x₁+x₂)) > 0.
Claude swapped each cosine for a triangle wave and built each one from 8 ReLUs along a diagonal. That gives an exact construction with 16 neurons.

![Claude's program](images/2_claude_program.png)

**Caveats:**
- This is a toy. With more neurons, gradient descent gets much closer.
- Gradient descent learns from examples; Claude is told the rule in words. The demo is about the difference in *mechanism*, not a fair race.
- The reverse direction is harder. Asked to describe the trained gradient-descent chessboard network from its weights alone, Claude got the shape wrong (it saw spirals). On the ring task, it correctly identified that the network had learned a disk.

## Files

| File | What it is |
|---|---|
| `weight_space_programming_chessboard.ipynb` | Chessboard run, with all outputs saved |
| `weight_space_programming_ring.ipynb` | Ring run, with all outputs saved |
| `images/` | Result images |
| `side_by_side_*.gif` | Animations of both methods progressing together |

## Run it yourself

```bash
pip install -r requirements.txt
cp .env.example .env          # then put your Anthropic API key in .env
jupyter notebook weight_space_programming_chessboard.ipynb
```

To try another task, change `TASK` in the config cell to `"circle"`, `"xor"`, `"ring"` or `"chess"` and run all cells.

**Budget safety:** before every API call, the notebook checks the worst-case cost. It refuses the call if that could exceed `RUN_BUDGET_USD` ($3 per run) or `KEY_BUDGET_USD` ($4.50 across all runs, tracked in a local `api_spend.json`).
A chessboard run typically costs about $0.25.
