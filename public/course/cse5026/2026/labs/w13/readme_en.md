# Week 13 lab · Syllogistic reasoning

Does a believable conclusion make an LLM more likely to judge an argument valid? Explore this question using English syllogisms from SemEval-2026 Task 11. [Lab notebook](lab_syllogism.ipynb) · [中文说明](readme_zh.md)

## Setup

Open the notebook from this directory in Jupyter or VS Code and select the Week 12 `cogsci` kernel. If needed, install `pandas`, `matplotlib`, and `ipykernel` in that environment.

The default model is `deepseek-flash`. Enter your key at the hidden prompt in section 3 or set `LAB_API_KEY` before starting Jupyter or VS Code. To use another Chat Completions endpoint, set `LAB_BASE_URL` and `LAB_MODEL`.

## Lab tasks

1. Judge the validity of two arguments and the plausibility of their conclusions. Inspect the [16 training examples](train_subtask1_sampled.csv) and predict which conditions will produce the most errors.
2. Complete the request body in `ask_validity()` and disable the model’s thinking mode.
3. Complete the call to `ask_validity()`. With `RUN_LLM = True`, query each item in a fresh chat for a `VALID` or `INVALID` judgment. The notebook saves the trial table in `outputs/`.
4. Tally the four conditions by hand. Plot their accuracies and calculate overall accuracy (ACC), total content effect (TCE), and combined score (CS).
5. Run the same model and prompt on the [191 test items](test_subtask_1.json) and report ACC, TCE, and CS.
