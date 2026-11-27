# Task Verifiability Index (TVI) Dataset

This repository hosts the working paper and the Task Verifiability Index (TVI) dataset constructed in:

> Zhang, Y. (2026). *Task Verifiability and the Labor Market Impact of Artificial Intelligence*. Working paper. [[PDF](Task_Verifiability_and_AI_Labor_Market.pdf)]

TVI measures how cheaply the quality of a work task's output can be verified in real production settings. It covers all **19,265** O*NET task statements across **923** eight-digit O*NET-SOC occupations. This is the same task inventory used by Eloundou et al. (2024), *"GPTs are GPTs"*.

## Files

| File | Rows | Description |
|---|---|---|
| [`Task_Verifiability_and_AI_Labor_Market.pdf`](Task_Verifiability_and_AI_Labor_Market.pdf) | — | Working paper (PDF) |
| `data/tvi_task_level.csv` | 19,265 | Task-level scores on five dimensions, the composite TVI, and the model's rationale |
| `data/tvi_occupation_level.csv` | 923 | Occupation-level TVI (weighted mean of task scores) |
| `TVI_rubric_prompt.md` | — | Full scoring rubric and prompt |

All data files are UTF-8 CSV.

## Construction

- **Source:** O*NET 30.1 task statements (U.S. Department of Labor/ETA).
- **Scoring:** Each task was scored independently by `gpt-5.2`. The model used low-randomness sampling, a structured JSON output format, and the behaviorally anchored rubric in `TVI_rubric_prompt.md`. Every dimension is scored 1–5, where **higher = lower verification cost = more verifiable**.
- **Task TVI:** the equal-weighted mean of V1–V5, so it ranges from 1 to 5.
- **Occupation TVI:** the weighted mean of task-level scores. Core tasks get weight 1.0 and Supplemental tasks get weight 0.5, following Eloundou et al. (2024). The occupation-level V1–V5 columns are aggregated the same way. Values are rounded to 3 decimals.

## Variables

### `tvi_task_level.csv`

| Variable | Description |
|---|---|
| `onet_soc_code` | O*NET-SOC 2019 occupation code (e.g., `11-1011.00`) |
| `task_id` | O*NET task ID |
| `occupation` | Occupation title |
| `task` | O*NET task statement |
| `task_type` | `Core` or `Supplemental` |
| `V1_objectivity` | Is there an evaluator-independent, consensus quality standard? (1–5) |
| `V2_velocity` | How quickly can quality be verified after completion? (1–5) |
| `V3_scalability` | Can verification be replicated at scale at low marginal cost? (1–5) |
| `V4_signal_noise` | Can output quality be separated from external confounders? (1–5) |
| `V5_feedback_density` | How frequent and fine-grained is quality feedback? (1–5) |
| `TVI` | Composite Task Verifiability Index = mean(V1–V5) |
| `brief_explanation` | The model's short rationale for its scores, kept for auditing |

### `tvi_occupation_level.csv`

| Variable | Description |
|---|---|
| `onet_soc_code` | O*NET-SOC 2019 occupation code |
| `title` | Occupation title |
| `n_tasks` | Number of tasks scored |
| `V1_objectivity` … `V5_feedback_density` | Weighted means of the task-level dimension scores |
| `TVI` | Occupational TVI |

## Summary statistics

| | N | Mean | SD |
|---|---|---|---|
| Task TVI | 19,265 | 3.464 | 0.670 |
| Occupation TVI | 923 | 3.483 | 0.467 |

## Merging with other data

The `onet_soc_code` and `task_id` columns allow direct merging with O*NET and with the exposure measures of Eloundou et al. (2024): https://github.com/openai/GPTs-are-GPTs

## Citation

If you use this dataset, please cite the paper above. Please also cite:

- O*NET 30.1 Database, U.S. Department of Labor, Employment and Training Administration.
- Eloundou, T., Manning, S., Mishkin, P., & Rock, D. (2024). GPTs are GPTs: Labor market impact potential of LLMs. *Science*, 384(6702), 1306–1308.

## License

The data are released under [CC BY 4.0](LICENSE).

The task statements and occupation titles come from the O*NET database. This information is used under the CC BY 4.0 license. O*NET® is a trademark of USDOL/ETA. The modifications and scores are by the authors, and USDOL/ETA has not approved, endorsed, or tested them.
