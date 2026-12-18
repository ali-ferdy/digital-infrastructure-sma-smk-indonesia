# Digital Infrastructure in Indonesian Secondary Schools

A descriptive analysis of **internet access and computer availability for learning** across Senior High Schools (SMA) and Vocational High Schools (SMK) in Indonesia during the 2025/2026 academic year.

The project examines the distribution of basic digital infrastructure across 38 provinces, comparing education levels (SMA and SMK) and school ownership (public and private).

## Project Overview

Digital infrastructure plays an important role in supporting technology-assisted learning. However, access to the internet does not necessarily indicate that schools have sufficient computing devices to support digital learning activities.

This project aims to:

- Measure internet access and computer availability across Indonesian SMA and SMK.
- Compare infrastructure conditions between SMA and SMK.
- Examine differences between public and private schools.
- Identify provincial disparities in the availability of basic digital infrastructure.

The analysis focuses exclusively on two indicators: **internet access** and **computer availability for learning**. It does not attempt to measure overall digital readiness, internet quality, or the actual utilization of technology in classrooms.

## Key Highlights

The analysis covers **28,995 schools across 38 provinces**.

| Key Performance Indicator     |                  Result |
| ----------------------------- | ----------------------: |
| Total schools                 |                  28,995 |
| Schools with internet access  |         26,982 (93.06%) |
| Schools with computers        |         15,550 (53.63%) |
| Difference between indicators | 39.43 percentage points |

### Key Findings

**1. Internet access is more widespread than computer availability.**

While 93.06% of schools have internet access, only 53.63% are recorded as having computers for learning. This represents a difference of 39.43 percentage points between the two indicators.

**2. SMK records higher rates than SMA.**

SMK has a higher rate of internet access (93.99%) than SMA (92.16%). The difference is more pronounced in computer availability, with SMK at 57.55% and SMA at 49.87%.

**3. Infrastructure patterns differ by school ownership.**

Private schools have a higher internet access rate (94.87%) than public schools (90.08%). However, public schools have a higher computer availability rate (63.59%) than private schools (47.56%).

**4. Significant disparities exist across provinces.**

DI Yogyakarta records the highest rates for both internet access (99.22%) and computer availability (72.21%). In contrast, Papua Pegunungan records the lowest rates, at 50.52% and 16.49%, respectively.

## Data Sources

The analysis uses data from the following official publications by Indonesia's Ministry of Primary and Secondary Education (Kemendikdasmen):

| Dataset                  | Source                                                                                                                                                              |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SMA Statistics 2025/2026 | [Official publication](https://data.kemendikdasmen.go.id/publikasi/p/buku-statistik/statistik-sekolah-menengah-atas-sma-tahun-2025-2026-2026-sma-ma-sederajat)      |
| SMK Statistics 2025/2026 | [Official publication](https://data.kemendikdasmen.go.id/publikasi/p/buku-statistik/statistik-sekolah-menengah-kejuruan-smk-tahun-2025-2026-2026-smk-mak-sederajat) |

The statistics are based on verified and validated Dapodik data as of **30 November 2025**.

The datasets contain provincial-level school counts, separated by education level and ownership status (public and private).

## Methodology

### Indicators

Two indicators are used in this analysis:

**1. Internet Access Rate**

Measures the proportion of schools with internet access.

[
\text{Internet Access Rate} =
\frac{\text{Schools with Internet Access}}
{\text{Total Schools}} \times 100%
]

**2. Computer Availability Rate**

Measures the proportion of schools with computers for learning.

[
\text{Computer Availability Rate} =
\frac{\text{Schools with Computers}}
{\text{Total Schools}} \times 100%
]

For combined SMA and SMK comparisons, rates are calculated using aggregated school counts rather than taking a simple average of the two education-level percentages.

### Data Processing

The analysis follows these general steps:

1. Extract relevant provincial statistics from the official SMA and SMK publications.
2. Organize the data by province, education level, and school ownership.
3. Validate school counts by checking whether the number of schools with and without each facility reconciles with the total number of schools.
4. Calculate internet access and computer availability rates.
5. Use PivotTables to compare infrastructure indicators across provinces, education levels, and school ownership.
6. Create charts to communicate the main findings and regional disparities.

### Tools Used

- **Microsoft Excel 2019** — Data processing, validation, calculations, PivotTables, and visualizations.
- **LaTeX** — Preparation of the executive summary and final report.

## Visualizations

### Infrastructure by Education Level

Compares internet access and computer availability between SMA and SMK.



### Infrastructure by School Ownership

Compares the two infrastructure indicators between public and private schools.



## Project Structure

```text
digital-infrastructure-sma-smk-analysis/
│
├── assets/
│   ├── infrastructure-by-level.png
│   └── infrastructure-by-status.png
│
├── data/
│   ├── SMA.xlsx
│   └── SMK.xlsx
│
├── README.md
│
├── report/
│   ├── executive-summary.pdf
│   └── executive-summary.tex
│
└── workbook/
    └── digital-infrastructure-analysis.xlsx
```

## Limitations

This analysis focuses on the availability of basic digital infrastructure and has several limitations:

- Internet access data does not describe connection speed, quality, or stability.
- Computer availability data does not specify the number of computer units or their adequacy relative to student enrollment.
- The two indicators are provided as separate aggregate counts. Therefore, the number of schools that have both internet access and computers cannot be determined.
- The analysis is descriptive and does not establish causal relationships or measure the actual use of digital infrastructure in teaching and learning.

## Conclusion

The findings indicate that internet access is relatively widespread among Indonesian secondary schools, while computer availability remains considerably lower.

Differences across education levels, school ownership, and provinces highlight the uneven distribution of basic digital infrastructure. These findings emphasize the importance of considering both connectivity and device availability when examining infrastructure conditions in schools.

---

**Project Scope:** SMA and SMK | 38 Provinces | Academic Year 2025/2026
**Author:** Ferdy Aliansyah Hasyim
