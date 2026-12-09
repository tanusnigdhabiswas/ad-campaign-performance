# Ad Campaign Performance Analysis

Analysis of 1,800 digital ad campaigns to answer one question: **does ad platform or industry vertical explain more of the variation in return on ad spend (ROAS)?**

ROAS = revenue ÷ ad spend. A ROAS of 5 means $5 of revenue for every $1 spent.

## Why this project

Built to practise the kind of campaign-performance analysis used in marketing and brand measurement roles: cleaning raw campaign data, comparing channel effectiveness, and backing findings with statistical tests rather than eyeballed averages.

## Dataset

[Global Ads Performance (Google, Meta, TikTok)](https://www.kaggle.com/datasets/nudratabbas/global-ads-performance-google-meta-tiktok) (Kaggle). Campaign-level data across 3 ad platforms, 5 industries, several campaign types and countries, including impressions, clicks, spend, conversions, revenue and pre-computed CTR, CPC, CPA and ROAS.

## Methodology

1. **Clean and validate:** checked for missing values, duplicates and logically impossible rows (zero impressions, clicks exceeding impressions, zero spend, negative revenue).
2. **Re-check derived metrics:** recalculated CTR, CPC, CPA and ROAS from the raw columns and compared them with the dataset's own values.
3. **Compare groups:** ROAS by platform and by industry, both as a simple average and weighted by spend (total revenue ÷ total spend).
4. **Test significance:** one-way ANOVA on ROAS by platform and by industry.
5. **Check robustness:** Levene's test for equal spreads, plus Welch's ANOVA and Kruskal-Wallis, which don't rely on ANOVA's assumptions.
6. **Pairwise comparisons:** Tukey HSD to find which platforms differ from which.
7. **Effect size:** eta-squared (η²) to measure how much ROAS variation each factor explains, plus a two-factor model and an interaction test.
8. **Confounder checks:** whether campaign type, country or time could explain the platform gap, using a regression that controls for them.

## Key findings

- **Platform matters far more than industry.** TikTok Ads returned **\$9.54** per dollar spent, against **\$6.92** for Meta Ads and **\$4.11** for Google Ads (a 132% spread). Industries ranged only from **6.03 to 6.83** (a 13% spread).
- **Platform explains 10.7% of ROAS variation; industry explains 0.2%**, and industry's effect is not statistically significant (p = 0.41).
- **The gap is statistically real.** One-way ANOVA: **F = 107.65, p < 0.001**, confirmed by Welch's ANOVA and Kruskal-Wallis, which don't rely on ANOVA's assumptions.
- **All three platforms differ from each other** (Tukey HSD): TikTok > Meta > Google.
- **The ranking holds up** when weighted by spend, in every industry, in every month of 2024, and after controlling for campaign type and country.
- **Most variation is unexplained.** Platform and industry together explain about 11% of ROAS variation; the rest comes from campaign-level factors not in this dataset.

## Visuals

![Average ROAS by platform](figures/roas_by_platform.png)
![Average ROAS by industry](figures/roas_by_industry.png)
![ROAS distribution by platform](figures/roas_boxplot_platform.png)
![Campaign count by platform](figures/campaign_count_by_platform.png)
![Mean ROAS by industry and platform](figures/roas_heatmap_industry_platform.png)

## Interactive dashboard

🔗 [View on Tableau Public](https://public.tableau.com/app/profile/tanusnigdha.biswas/viz/AdPlatformROASAnalysis/ROASOverview)

## Tech stack

Python (Pandas, NumPy, SciPy, statsmodels, Seaborn, Matplotlib) · Jupyter Notebook · Tableau Public · `uv` for environment and dependency management

## Project structure

```
ad-campaign-performance/
├── data/
│   ├── raw/            # original Kaggle CSV (gitignored, see dataset link above)
│   └── processed/      # cleaned data and summary tables used by Tableau
├── notebooks/          # full analysis notebook
├── figures/            # exported chart images
├── dashboard/          # Tableau workbook and dashboard README
└── README.md
```

## Run it yourself

```
git clone https://github.com/tanusnigdhabiswas/ad-campaign-performance.git
cd ad-campaign-performance
uv sync
uv run jupyter notebook notebooks/ad_campaign_analysis.ipynb
```

Download the dataset from the Kaggle link above into `data/raw/` first. It's excluded from version control.

## Limitations

- **Observational, not experimental.** Platform wasn't randomly assigned to campaigns, so the results show platforms are **associated with** different ROAS, not that switching platforms would **cause** the same lift for a given advertiser.
- **Average, not marginal, returns.** Average ROAS doesn't show what the next dollar would earn; returns usually shrink as spend on one platform grows.
- **Likely synthetic data.** The dataset is unusually clean (exactly 1,800 rows, no missing values, platform shares of exactly 25/35/40%), and its results differ from published industry benchmarks, so the findings apply to this dataset.
- **Next step:** a controlled experiment, such as a geo-holdout or lift test, before reallocating real budget.
- **Campaign size.** Google's campaigns are the largest on average, and bigger campaigns tend to earn less per dollar, so part of Google's lower ROAS may reflect campaign size rather than the platform itself.

## Author

Tanusnigdha Biswas · [LinkedIn](https://www.linkedin.com/in/tanusnigdhabiswas) · [Tableau Public](https://public.tableau.com/app/profile/tanusnigdha.biswas)