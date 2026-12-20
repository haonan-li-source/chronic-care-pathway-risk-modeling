[English](README.md) | [简体中文](README.zh-CN.md)

# Chronic Care Pathway Modeling and Acute-Event Prediction

[Chronic Care Risk Modeling Competition Paper (English translation, PDF)](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/statistical-modeling-competition-paper-en.pdf) · [Chronic Care Risk Modeling Competition Paper (Chinese original, PDF)](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/statistical-modeling-competition-paper-zh-CN.pdf) · [DataFest Chronic Care Pathways Paper (PDF)](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/datafest-team07v-paper.pdf)

This team project developed in two stages on the same de-identified longitudinal healthcare dataset. The first stage identified a small patient group whose long gaps in care were followed by acute returns. The second stage translated that insight into a time-defined prediction task for unplanned emergency or inpatient events.

## Recognition

| Competition | Recognition | Evidence |
|---|---|---|
| Spring 2026 ASA DataFest, University of Arizona | **Best Insight Award** | [DataFest Best Insight Award Certificate](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/datafest-best-insight-award-certificate.pdf) |
| 2026 (12th) National College Student Statistical Modeling Competition | **Beijing Division Second Prize - Undergraduate Category** | [Statistical Modeling Competition Beijing Second Prize Certificate (Chinese original)](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/statistical-modeling-beijing-second-prize-certificate-zh-CN.pdf) |

The Beijing Division certificate is provided in its official Chinese form. For international review, the English table above identifies the competition, year, and award level. The submitted papers and certificates retain the official team attribution.

![Data preparation, sequence encoding, and four care-pathway clusters from the original DataFest analysis](figures/care-pathway-clustering-summary.png)

*The original DataFest phase encoded silence as a measurable pathway event and identified an acute unstable subgroup. The second-stage study expanded the data integration and added prospective prediction, temporal validation, subgroup checks, and calibration.*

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

The model's **PR-AUC of 0.187 was approximately 3.1 times the 0.061 prevalence baseline**, while the highest-risk decile captured 33.7% of later acute events.

## Project materials

- [DataFest Chronic Care Pathways Presentation (PDF)](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/datafest-team07v-slides.pdf)
- [DataFest Best Insight Award Certificate](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/datafest-best-insight-award-certificate.pdf)
- [Statistical Modeling Competition Beijing Second Prize Certificate (Chinese original)](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/statistical-modeling-beijing-second-prize-certificate-zh-CN.pdf)
- [Competition data overview and schema](data/README.md)

The English paper is a complete translation prepared for international review. It preserves the study design, quantitative results, limitations, references, and original team attribution; it is not a separate submission. The Chinese PDF remains the official competition paper.

The repository provides the submitted reports, presentation, award evidence, metric definitions, aggregate results, and a structured overview of the seven-table competition dataset.

## Conclusion and decision relevance

The project found that a long break in chronic-care follow-up is not merely missing time: in this sample it marked a small patient segment with substantially more acute returns. The prospective model then concentrated 33.7% of later acute events in the highest-risk decile while improving calibration over an event-rate baseline. These results support a triage use case—prioritizing outreach and differentiated follow-up—rather than automatic clinical decisions. External validation is required before operational use.

## My role

Project lead and chief data analyst. I worked with the team on data integration, pathway construction, feature design, modeling, validation, interpretation, and presentation. Team authorship is preserved in the submitted materials.

## Interpretation and limits

The project is a retrospective student study on de-identified competition data, not a clinical decision system. Its moderate discrimination, calibration, subgroup behavior, and need for external validation should be considered before any practical use.

