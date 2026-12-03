# LiveBench in Inspect Evals: category scores average samples, not tasks

Date: 2026-12-03. Repository: [UKGovernmentBEIS/inspect_evals](https://github.com/UKGovernmentBEIS/inspect_evals), eval `livebench`, read from `main`.

The repository currently limits new issues and comments to collaborators, so this note is published here and sent to the maintainers through their contact form.

## Summary

The `livebench` eval in Inspect Evals computes each category score as the mean over all samples in the category. LiveBench computes it as the mean of the per-task means, and the eval's own README describes it that way ("Each category is scored by averaging the scores of its subtasks"). The two agree only when every task in a category has the same number of questions. In the math category they do not, so the reported `math` and `livebench` values differ from what LiveBench would report for the same per-question scores.

This concerns the metric only. It is separate from the per-question scoring questions in inspect_evals issues #2020 and #2060.

## Where

Inspect Evals, `src/inspect_evals/livebench/utils.py`, `grouped_mean`:

```python
scores_dict[group_name].append(sample_score.score.as_float())
...
grouped_scores = {
    group_name: np.mean([val for val in values]).item()
    for group_name, values in scores_dict.items()
}
all_score = np.mean([val for val in grouped_scores.values()]).item()
```

LiveBench at the commit Inspect Evals pins (`1c4c655`), `livebench/show_livebench_result.py`:

```python
df_1 = df[["model", "score", "category", "task"]]
df_1 = df_1.groupby(["model", "task", "category"]).mean().groupby(["model","category"]).mean()
```

## Effect on the math category

Questions in `livebench/math` at the pinned revision `bb66571` that have no removal date, which is what the task loads by default:

| Task | Questions | Weight in LiveBench | Weight in Inspect Evals |
|---|---|---|---|
| olympiad | 36 | 33.3% | 19.8% |
| AMPS_Hard | 100 | 33.3% | 54.9% |
| math_comp | 46 | 33.3% | 25.3% |

Example: a model with per-task accuracy 0.20 / 0.80 / 0.50 gets `math = 0.500` from LiveBench and `math = 0.605` from Inspect Evals. The overall `livebench` score moves by a sixth of that difference. The example is illustrative; it is not a measured model result.

Other categories at the pinned revisions with the default date filter:

- data_analysis (50 / 50 / 50), reasoning (50 / 50) and instruction_following (50 x 4) have equal task sizes, so there is no difference.
- language has one task left (connections, 50), so there is no difference.
- coding: not checked.

Older releases selected with `livebench_release_date` have different task sizes, so the size of the effect depends on the date.

## Reproduce

No model calls are needed. This applies both aggregations to the same per-question scores:

```python
counts = {"olympiad": 36, "AMPS_Hard": 100, "math_comp": 46}
accuracy = {"olympiad": 0.20, "AMPS_Hard": 0.80, "math_comp": 0.50}

# Inspect Evals: mean over samples in the category
total = sum(counts.values())
sample_mean = sum(counts[t] * accuracy[t] for t in counts) / total

# LiveBench: mean of per-task means
task_mean = sum(accuracy.values()) / len(accuracy)

print(f"sample mean (inspect_evals): {sample_mean:.3f}")  # 0.605
print(f"task mean (LiveBench):       {task_mean:.3f}")    # 0.500
```

## Two related details

1. `record_to_sample` stores `subtask` in `metadata["task"]` for math records, so the parent task (olympiad / AMPS_Hard / math_comp) is not kept. A task-level mean needs that field.
2. `tests/livebench/validation.py` applies the same `grouped_mean` to both the Inspect log and the `livebench/model_judgment` rows. Both sides are sample means, so the comparison tables in the README cannot show this difference, and the "model_judgment" rows there are not the LiveBench leaderboard's category scores.

## Suggested fix

Compute the category score as the mean of per-task means within the category, as LiveBench does and as the README states. If the sample mean is intended, the README should say so and note that category scores are not comparable with the LiveBench leaderboard.

## Checked and ruled out

Two other differences between the wrapper and LiveBench's `gen_ground_truth_judgment.py` do not affect scores with the pinned public datasets:

- `table_process_results` is called without the `version` argument that LiveBench sets to `"v2"` for questions released on or after 2025-04-25. All 50 public `tablereformat` questions are dated 2024-06-24.
- `web_of_lies_v3` has no scorer mapping. The public `livebench/reasoning` dataset contains no such questions.

## How this was done

By reading the two code paths and counting questions in the public Hugging Face datasets. Nothing was run against a model. I used an AI assistant to help compare the code and draft this note, and checked the code references and counts myself.
