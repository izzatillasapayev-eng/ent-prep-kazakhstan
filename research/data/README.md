# Tezzy mock UNT study data, fall 2026

The study sample consists of 12,720 full mock UNTs completed by 9,735 students from September 25 to November 24, 2026. Each attempt included answers to all 120 questions. Data are current as of November 24, 2026. The main analysis uses attempts lasting at least 30 minutes (60.6% of the sample).

| File | Columns and coverage |
| --- | --- |
| [subject_scores.csv](subject_scores.csv) | `subject`, `subject_ru`, `subject_type` (compulsory / profile) and `mean_percent_of_max`, the mean score as a percentage of the subject maximum across 7,716 attempts lasting at least 30 minutes. |
| [profile_subject_pair_scores.csv](profile_subject_pair_scores.csv) | `profile_subject_pair`, `profile_subject_pair_ru`, `mean_score_min`/`mean_score_max` and `median_score_min`/`median_score_max` (out of 140; min = max for single pairs), and `student_count`. The analysis uses the first qualifying attempt per student. Pairs with fewer than 100 students are omitted. The row grouping seven pairs reports the published range: differences between them are smaller than the effect of the counting method, so they are not ranked. |
| [two_point_question_full_credit.csv](two_point_question_full_credit.csv) | `subject`, `subject_ru` and `full_credit_percent`, the percentage of responses to 2-point questions that earned full credit. |
| [exam_duration_scores.csv](exam_duration_scores.csv) | `duration_min_minutes`/`duration_max_minutes` (empty max = open-ended) and `mean_score_out_of_140`. This table covers the 3,000 most recent full mock exams. |

Source: [Tezzy’s original study in Russian](https://www.tezzy.kz/issledovanie-ent-2026).

License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Cite as: Tezzy (2026), [“Пробное ЕНТ, осень 2026: где ученики теряют баллы”](https://www.tezzy.kz/issledovanie-ent-2026), data as of November 24, 2026.
