# Ad Campaign Performance Analysis

Analysis of ~1,800 digital ad campaigns to answer one question: **does ad platform or industry vertical explain more of the variation in return on ad spend (ROAS)?**

## Why this project
Built to practice the kind of campaign-performance analysis used in marketing/brand measurement roles — cleaning raw campaign data, comparing channel effectiveness, and backing findings with a statistical significance check rather than eyeballed averages.

## Dataset
[Global Ads Performance (Google, Meta, TikTok)](https://www.kaggle.com/datasets/nudratabbas/global-ads-performance-google-meta-tiktok) — Kaggle. Campaign-level data across 3 ad platforms and 5 industries, including impressions, clicks, spend, conversions, revenue, and pre-computed CTR/CPC/CPA/ROAS.

## Methodology
1. **Clean & validate** — checked nulls, duplicates, and logically impossible rows (e.g. clicks exceeding impressions).
2. **Sanity-check derived metrics** — recomputed CTR from raw clicks/impressions and confirmed it matched the dataset's own CTR column.
3. **Group and compare** — mean ROAS by platform and by industry.
4. **Test significance** — one-way ANOVA on ROAS by platform, to confirm the gap wasn't just sampling noise.
5. **Visualize** — bar charts for headline comparisons, a boxplot for distribution spread, a count plot to make sample-size differences visible rather than hidden.

## Key findings
- TikTok Ads returned **$9.54** per dollar spent vs **$6.92** (Meta Ads) and **$4.11** (Google Ads) — more than double Google's return.
- One-way ANOVA confirmed the platform gap is statistically significant (**F = 107.65, p < 0.001**).
- Industry vertical explained far less variation (ROAS **6.03–6.83** across 5 industries) than platform choice (**4.11–9.54**) — a 13% spread vs a 132% spread.

## Visuals
See `figures/` for the full chart set — platform comparison, industry comparison, ROAS distribution by platform, and campaign count by platform.

## Interactive dashboard
🔗 [View on Tableau Public](https://public.tableau.com/app/profile/tanusnigdha.biswas/viz/AdPlatformROASAnalysis/ROASOverview)

## Tech stack
Python (Pandas, SciPy, Seaborn, Matplotlib) · Jupyter Notebook · Tableau Public · `uv` for environment/dependency management

## Project structure
```
ad-campaign-performance/
├── data/
│   ├── raw/            # original Kaggle CSV (gitignored — see dataset link above)
│   └── processed/      # cleaned data + summary tables used by Tableau
├── notebooks/           # full analysis notebook
├── figures/              # exported chart images
├── dashboard/            # Tableau workbook + dashboard README
├── sql/                  # (optional) reconciliation queries
└── README.md
```

## Run it yourself
```bash
git clone https://github.com/YOUR_USERNAME/ad-campaign-performance.git
cd ad-campaign-performance
uv venv
.venv\Scripts\activate        # or source .venv/bin/activate on Mac/Linux
uv sync
jupyter notebook notebooks/ad_campaign_analysis.ipynb
```
Download the dataset from the Kaggle link above into `data/raw/` first — it's excluded from version control.

## Limitations
This is an observational comparison, not a randomized experiment. Platform wasn't randomly assigned to campaigns, so the results show platforms **are associated with** different ROAS — not that switching platforms would **cause** the same lift for any specific advertiser.

## Author
Tanusnigdha Biswas — [LinkedIn](linkedin.com/in/tanusnigdhabiswas) · [Tableau Public](https://public.tableau.com/app/profile/tanusnigdha.biswas)
