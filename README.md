# Spatial Analysis of Health Infrastructure Inequality and Cold-Chain Logistic Hub Allocation Outside Java

A Tableau Desktop group project for IS402 Data Visualization on hospital capacity inequality between Java and the rest of Indonesia, with a cold-chain hub strategy outside Java.

*IS402 Data Visualization (2 SKS) · Semester 4, Even 2025/2026 · Group 9*

## Storyline

The UAS answer PDF presents the project as a five-point Tableau Story (Gambar 11–15):

<img src="figures/story-01-background.png" width="900" alt="Story Point 1 (UAS Gambar 11): Latar Belakang — why Class A and B referral hospitals and cold-chain logistics matter, and how the Java-centric distribution leaves blind spots outside Java.">

<img src="figures/story-02-hospital-distribution.png" width="900" alt="Story Point 2 (UAS Gambar 12): Sentralisasi Fasilitas — hospital distribution map, province-by-class table, and Java versus outside-Java bars showing Class A and B referral hospitals concentrate in Java.">

<img src="figures/story-03-service-load.png" width="900" alt="Story Point 3 (UAS Gambar 13): Dampak Kritis — beds-versus-services scatter plot, total services by province, workforce capacity by region and class, and a BOR trend line (2021–2024) comparing Java with outside Java.">

<img src="figures/story-04-hub-recommendations.png" width="900" alt="Story Point 4 (UAS Gambar 14): Solusi Strategis — bubble map of provinces outside Java, Top-5 province bar chart, and beds-versus-services scatter plot identifying North Sumatra and South Sulawesi as priority hub sites.">

<img src="figures/story-05-findings.png" width="900" alt="Story Point 5 (UAS Gambar 15): Temuan dan Rekomendasi — key findings on infrastructure inequality, crisis vulnerability, and workforce gaps, with recommendations for cold-chain hubs, distribution efficiency, and supporting infrastructure.">

<sub>All story frames are extracted from <code>report/IS402-UAS-answer.pdf</code> (Gambar 11–15).</sub>

## Overview

Indonesia has 3,155 hospitals across 38 provinces, 50.9% in Java and 49.1% outside. Capacity is uneven: Class A and B referral hospitals concentrate in Java (320 of 520, or 61.5%), while most facilities outside Java are Class C or D. Three Tableau dashboards document this gap and support a hub strategy outside Java.

## Data

Two public datasets feed the analysis:

| Dataset | Size | Content |
|---|---|---|
| `Hospital_Indonesia_datasets.csv` | 3,155 hospitals × 12 columns | 38 provinces; 427,294 beds, 129,662 services, 826,549 workers. Cross-sectional, compiled from SIRS (Kementerian Kesehatan RI) and published on Kaggle. |
| `Dataset Proporsi Ketersediaan Tempat Tidur RS COVID-19.csv` | 5,495 rows × 5 columns | Weekly provincial bed-occupancy proportion (BOR), 2021–2023. |

Class counts: A 77, B 443, C 1,710, D 854, D Pratama 64, other 7. BOR is COVID-19-era data, not live.

## Method

The team prepared the data and built the workbook in Tableau Desktop 2025.3.2:

- Merged Jakarta administrative cities into DKI Jakarta and added the new Papua provinces (DOB) by hand.
- Assigned Geographic Roles and loaded the hospital flat file plus the BOR dataset, with `Propinsi`, `Kab`, and `Kelas` dimensions.
- Derived `Wilayah` (Java vs outside Java) and a Province → Regency → Hospital hierarchy; used SUM for capacity and AVG for BOR, with Top N filters.
- Built 13 worksheets, three dashboards, and a five-point Tableau Story, plus three calculated fields (`Wilayah`, hospitals-per-province ratio, BOR weekly date), nine filter actions, and one highlight action.

## Key results

| Measure | Java | Outside Java | Total |
|---|---:|---:|---:|
| Hospital records | 1,606 (50.9%) | 1,549 (49.1%) | 3,155 |
| Beds | 245,221 (57.4%) | 182,073 (42.6%) | 427,294 |
| Workers | 464,446 (56.2%) | 362,103 (43.8%) | 826,549 |
| Class A + B hospitals | 320 (61.5%) | 200 (38.5%) | 520 |
| Class A hospitals | 49 (63.6%) | 28 (36.4%) | 77 |

- BOR outside Java peaks sharper and stays saturated longer than in Java (2021–2023).
- Priority cold-chain hub sites: North Sumatra (202 hospitals, 23,813 beds, 7,281 services) and South Sulawesi (123 hospitals, 16,710 beds, 4,802 services).

## Repository contents

```
report/IS402-final-report.docx               52-page final report
report/IS402-UAS-answer.pdf                  UAS answers (4 questions) with dashboard screenshots
tableau/indonesian-hospital-dashboard.twbx   packaged Tableau workbook
figures/story-01-background.png
figures/story-02-hospital-distribution.png
figures/story-03-service-load.png
figures/story-04-hub-recommendations.png
figures/story-05-findings.png
data/README.md
```

## How to run and reproduce

Included: the packaged workbook with data extract, report, UAS answers, screenshots, and dataset notes. CSVs are not redistributed because their licences could not be verified (see `data/README.md`); no live Tableau Public version is available.

Open the `.twbx` in Tableau Desktop 2025.3.2 or later to view the dashboards. To rebuild from source, download both Kaggle datasets described in `data/README.md` and reapply the fixes and calculated fields from Method.

## Team and course context

Group 9, IS402 Data Visualization (2 SKS), semester 4, Even 2025/2026: Haris Alfarisi, Rafly Ahmad Julyana, and Wilsen Gomes. Deliverables: three dashboards, a narrative storyline, a 52-page report, and a UAS answer PDF with four answers. The workbook does not map sections to authors. Separate from the IS545 Power BI and IS411 pharmacy projects.

## Limitations

- The hospital table is one cross-sectional SIRS snapshot from Kaggle, not primary or official Kementerian Kesehatan data, and does not update.
- BOR covers 2021–2023 COVID-19 occupancy only; the dashboards are not a real-time monitoring tool.
- The storyline is a five-point Tableau Story (storyboard) built on the three dashboards.
- Hub sites are prioritized from provincial load and referral capacity, not a transport or cost model.
