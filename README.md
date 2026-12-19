# The Fall of Icarus: France's AI Leadership & Public Trust Gap

Python data analysis and visualization pipeline behind the data-journalism essay ***"The Fall of Icarus: Why France’s AI Ambitions Fuel Public Anxiety"***.

- **Published Version (*Other Latitudes* on Substack):** [Read the full essay](https://otherlatitudes1.substack.com/p/the-fall-of-icarus-why-frances-ai)
- **Project Origin:** Originally built as a graduate data-journalism coursework project (Erasmus Mundus MA in Journalism, Media and Globalisation, University of Amsterdam / Aarhus University, 2025) and subsequently revised and expanded—including institutional context on Spain's AI supervisory agency (AESIA)—for public publication on Substack.

## Overview

Despite ranking 4th globally in Government AI Readiness and attracting $2.45 billion in AI venture capital investment in 2024, only 45% of French citizens express confidence in their government's ability to oversee AI. Even after controlling for baseline trust in government, France sits in a distinct **"competence–confidence gap"** quadrant.

Using Spain ($0.51B VC investment, higher public acceptance) as a comparative mirror, this project merges four cross-national datasets in Python to examine the divergence between state-led "AI sovereignty" and public trust.

## Data Sources

- **Government AI Readiness:** Oxford Insights & IDRC, *Government AI Readiness Index* (2024).
- **Public Confidence & Perceived Benefits:** Google / Ipsos *Multi-Country AI Survey* (2024).
- **AI Venture Capital Investment:** OECD.AI (2025), powered by Preqin data.
- **Baseline Institutional Trust:** OECD *Trust in Government* survey data.

## Repository Structure

```text
.
├── france_ai_trust_analysis.ipynb   # Main Python notebook (data merging, cleaning & Matplotlib charts)
├── article/                         # Optional PDF backup of the published story
├── data/
│   └── raw/                         # Input Excel datasets (not included if restricted)
├── outputs/
│   └── figures/                     # Exported high-resolution PNG charts
└── README.md
```

## Key Outputs

1. **`chart_scatter_gap.png` / `chart_scatter_gap_adjust.png`** — Cross-national scatter plots of Government AI Readiness vs. Adjusted Public Confidence in AI Regulation (with sensitivity check excluding extreme outliers).
2. **`chart_fra_vs_esp.png`** — Normalized comparison of AI VC investment, broad regulatory confidence, and perceived benefits (government, society, individual) between France and Spain.

## Requirements

```bash
pip install pandas numpy matplotlib openpyxl jupyter
```

## Author

Rong Wang (2025) — Erasmus Mundus Joint Master in Journalism, Media and Globalisation (University of Amsterdam / Aarhus University).
