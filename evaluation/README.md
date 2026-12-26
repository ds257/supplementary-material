# Prompt evaluation

![Diagram of the prompt evaluation](prompt_evaluation.png)

For each of 101 users, the most recent 20% of each type of activity was held out and the description was generated from the oldest 80%. An LLM judge was then given the description and one post at a time and asked whether the person would engage with it. Each user’s test set had 20 of their held-out posts (positives) and 20 posts from randomly selected other users (negatives).

*Edit units* are the sentences or entries that a person can delete or rewrite independently.

| Prompt | F1 on held-out activity | Edit units |
|---|---|---|
| Short paragraph | 0.64 [0.61, 0.67] | 6.0 [6.0, 6.1] |
| Bulleted summary | 0.69 [0.67, 0.72] | 7.8 [7.6, 8.0] |
| **Profile + rewrite (used)** | 0.69 [0.66, 0.72] | 14.7 [14.2, 15.2] |
| Distinguishing interests | 0.63 [0.60, 0.67] | 4.9 [4.8, 4.9] |
| Preference claims | 0.65 [0.61, 0.68] | 12.4 [11.9, 13.0] |

Values are means across users with 95% confidence intervals. Data: [`prompt_selection.csv`](prompt_selection.csv).

![F1 against edit units for the five candidate prompts](f1_vs_edit_units.png)

The hollow marker is the prompt used in both studies.
