<div align="center">

<img src="assets/banner.png" alt="Checkout Recovery Pipeline" width="100%">

<br>

<img src="https://img.shields.io/badge/Microsoft%20Fabric-0F6CBD" alt="Microsoft Fabric"> <img src="https://img.shields.io/badge/PySpark-E25A1C?logo=apachespark&logoColor=white" alt="PySpark"> <img src="https://img.shields.io/badge/Delta%20Lake-00ADD4?logo=delta&logoColor=white" alt="Delta Lake"> <img src="https://img.shields.io/badge/Power%20Automate-0066FF?logo=powerautomate&logoColor=white" alt="Power Automate">

<sub>Case study 01 of 06 · Built by me · by <a href="https://github.com/Data2Subhash">Subhash B</a></sub>

</div>

---

## The problem

> Learners reached checkout and did not pay. The team called them from spreadsheets, with no call history and no link to whether the learner paid afterwards. Revenue credit was self-reported.

## What I built

1. Joins 7 sources every hour through the Bronze, Silver, Gold lakehouse.
2. Scores each learner 0 to 100 so the likeliest buyers are called first.
3. Pushes the ranked list to a call portal and copies call logs back for Power BI.
4. Credits revenue only when a real, unrefunded payment follows a real call.

## Architecture

<p align="center"><img src="assets/architecture.png" alt="Architecture sketch of Checkout Recovery Pipeline" width="100%"></p>

<details>
<summary><b>Text version of the flow</b></summary>

```mermaid
flowchart LR
  S[7 sources] --> B[(Bronze)] --> SV[(Silver)] --> G[(Gold)]
  G --> SC[Score 0 to 100] --> CP[Call portal]
  CP -->|call logs| G
  G --> PBI[Power BI]
```

</details>

## Key decisions

| Decision | Why |
|:---|:---|
| **Identity resolution** | One learner across ids, emails and phones, joined with union-find. |
| **Forms without Excel** | Power Automate writes JSON to OneLake. MERGE on response id. |
| **Optional steps never fail the run** | Only the list push can fail it. |
| **Safe deploys** | Git and CI, then a backup and drift check before each notebook deploy. |

## What I learned

> 💡 Rules beat buttons. Moving revenue credit from a manual tag to a rule computed from data made the numbers provable, and the change was approved on real side-by-side totals before switching.

## Read the full case study

📄 [Two-page case study (PDF)](case-study.pdf)

---

### About this repo

This pipeline runs in production at work, so **the code and data stay private**. This repo shares the design: the problem, the architecture, the decisions and what I learned. Details are simplified and no company data is shown.

**More pipelines:** [Learner Lakehouse](https://github.com/Data2Subhash/learner-lakehouse) · [Hourly Payments Pipeline](https://github.com/Data2Subhash/hourly-payments-pipeline) · [Ad Spend: Meta + Google](https://github.com/Data2Subhash/ad-spend-meta-google) · [Website Visits to Email Queue](https://github.com/Data2Subhash/ga4-email-queue) · [Sales Calls to Call-back List](https://github.com/Data2Subhash/sales-call-insights)

<div align="center">

<br>

<a href="https://www.linkedin.com/in/subhash-bala/"><img src="https://img.shields.io/badge/LinkedIn-Subhash%20B-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://github.com/Data2Subhash"><img src="https://img.shields.io/badge/GitHub-Data2Subhash-181717?logo=github&logoColor=white" alt="GitHub"></a>

<sub>Write-up and diagrams © 2026 Subhash B</sub>

</div>
