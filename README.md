[English](README.md) | [简体中文](README.zh-CN.md)

# Chronic Care Pathway Modeling and Acute-Event Prediction

This team project developed in two stages on the same de-identified longitudinal healthcare dataset. The first stage identified a small patient group whose long gaps in care were followed by acute returns. The second stage translated that insight into a time-defined prediction task for unplanned emergency or inpatient events.

## Recognition

| Competition | Recognition | Award recipients | Evidence |
|---|---|---|---|
| Spring 2026 ASA DataFest, University of Arizona | **Best Insight Award** | Team 07V: Duli Lei, Haoyang Liu, Haonan Li, Jiawei Guo, and Chaoran Chen | [Award certificate](reports/datafest-best-insight-award-certificate.pdf) |
| 2026 (12th) National College Student Statistical Modeling Competition | **Beijing Division Second Prize - Undergraduate Category** | Haonan Li, Chaoran Chen, and Jiawei Guo; faculty adviser: Jing Ruan | [Original Chinese certificate and English translation](reports/beijing-division-second-prize-certificate-bilingual.pdf) |

The Beijing Division award file presents the unchanged official Chinese certificate first, followed by a clearly marked unofficial English translation for international reviewers.

## Stage 1: finding a high-risk care pattern

We represented encounters as routine, specialist, and acute-care sequences and treated a gap longer than 90 days as a meaningful interruption signal. K-means and PCA separated four pathway patterns. The acutely unstable group represented 4.7% of patients, and 59.2% of its post-interruption return visits involved emergency or inpatient care.

A 180-day retrospective description found a 10.1% acute-event rate among patients with interrupted follow-up, compared with 1.0% among patients with stable follow-up. This comparison describes pathway history; it is separate from the prospective model below.

## Stage 2: prospective risk modeling

| Design element | Value |
|---|---:|
| Source tables integrated | 7 |
| Encounter records processed | approximately 7.68 million |
| Disease-specific pathways | 65,705 |
| Patients | 52,851 |
| Observation window | pathway days 1-30 |
| Prediction window | pathway days 31-90 |
| Test-set outcome prevalence | 6.1% |

The final workflow used LightGBM with temporal validation, incremental feature blocks, bootstrap analysis, subgroup checks, Platt calibration, and feature interpretation.

| Evaluation measure | Result |
|---|---:|
| PR-AUC | 0.187 |
| Prevalence baseline | 0.061 |
| ROC-AUC | 0.752 |
| Events captured in highest-risk decile | 33.7% |
| Calibrated Brier score | 0.054 |
| Event-rate Brier baseline | 0.058 |

## Project materials

- [DataFest one-page paper](reports/datafest-team07v-paper.pdf)
- [DataFest presentation](reports/datafest-team07v-slides.pdf)
- [DataFest Best Insight Award certificate](reports/datafest-best-insight-award-certificate.pdf)
- [Beijing Division Second Prize certificate - original Chinese certificate followed by an English translation](reports/beijing-division-second-prize-certificate-bilingual.pdf)
- [Statistical modeling competition paper - Chinese-language submission](reports/statistical-modeling-competition-paper-zh-CN.docx)

The statistical modeling paper is the original Chinese-language competition submission. The English sections in this README summarize its study design, sample, evaluation measures, principal results, and limitations.

The competition data are not redistributed. The current public package documents the research through the submitted reports, presentation, award record, and metric definitions; it does not include the end-to-end training pipeline.

## My role

Project lead and chief data analyst. I worked with the team on data integration, pathway construction, feature design, modeling, validation, interpretation, and presentation. Team authorship is preserved in the submitted materials.

## Interpretation and limits

The project is a retrospective student study on de-identified competition data, not a clinical decision system. Its moderate discrimination, calibration, subgroup behavior, and need for external validation should be considered before any practical use.

