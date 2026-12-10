# Spending to Survive: How Cash and R&D Evolved in America's Biggest Biotech Hub

**BA777 · Boston University Questrom School of Business · Team B03 · Fall 2026**

Massachusetts is home to the largest biotech cluster in the US. Most of these companies have no product revenue yet, so they fund research from the cash they raised. This project asks how long that cash can last.

We use SEC financial statement data for public Massachusetts biotech companies from 2016 to 2025 to answer two questions:

1. **Market:** Did cash keep pace with R&D spending, and how many companies can fund a full year of research from cash?
2. **Flagship Pioneering:** Do companies founded by Flagship Pioneering hold more cash, spend more on R&D, and have a longer runway than their peers?

**R&D runway** = unrestricted cash ÷ R&D spending: how long a company could keep paying for research at its current pace using cash alone.

## Key findings

- **The cash cushion shrank after the boom.** R&D spending tripled from $7.1B in 2016 to a peak of $24.4B in 2023. Cash rose faster, to $39.6B in 2021, and then fell by about half by 2024.
- **About half of companies have under a year of runway.** The median company held 2.01 years of R&D in cash in 2020. Since 2022 the median has been below one year (0.84 to 0.97), and 51% to 58% of companies could not fund a year of research from cash.
- **Funding status does not steadily worsen over time.** After a well-funded first year (66% funded), roughly half of each cohort sits below one year of coverage, with no clear trend.
- **Flagship companies hold more cash but have less runway.** Median cash is $81.8M vs $63.9M for peers, but runway is 4.1 vs 4.8 quarters, because Flagship companies spend more on R&D in every size group.

These results are descriptive. We do not test for causes.

## Data

| Source | Use |
|---|---|
| [SEC Financial Statement Data Sets](https://www.sec.gov/data-research/sec-markets-data/financial-statement-data-sets), 2016 Q1 – 2026 Q3 | Cash, restricted cash and R&D from 10-K and 10-Q filings |
| [SEC EDGAR API](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) | Public float, used for company size (Small / Mid / Large) |
| Flagship Pioneering, SEC EDGAR, press coverage | List of 20 public Flagship-founded companies (17 found in our data) |

## Method

All cleaning and analysis is done in **Google BigQuery (SQL)**, run from the notebook.

1. **Cleaning (Section 4):** filter the SUB, TAG and NUM tables to Massachusetts biotech filers and the cash and R&D tags we need, then join them into `final_master_table`.
2. **Company-year view (4.7):** one row per company and fiscal year, keeping a single tag per category so values are never double counted.
3. **Analysis (Section 5):** yearly totals and runway (5.1), company funding status over time (5.2), and the Flagship vs peers comparison of cash, runway, size and R&D (5.3–5.6).

## Repository contents

```
B03_Spending_to_Survive_How_Cash_and_R_D_Evolved_in_America_s_Biggest_Biotech_Hub.ipynb   Full notebook: cleaning, analysis, findings
README.md
```

## Dashboard and website

- **Interactive Tableau dashboard:** *[add your Tableau Public link]*
- **Project website:** https://spending-to-survive.vercel.app/

## Limitations

- Runway compares unrestricted cash with R&D only. Short-term investments, revenue and other operating costs are excluded, so runway is a conservative estimate.
- "Years in data" counts from a company's first year in our dataset, not its founding year.
- The Flagship group is small (17 companies), so the comparison shows a pattern, not proof.

## How to run

The notebook queries BigQuery tables in the project `ba777-b03`. To run it yourself, load the SEC data sets into your own BigQuery project and update the table paths. The saved outputs in the notebook show all results without running anything.

## Team

 Pakaporn Leetrairong · Adrian Marcell · Alicia Mora · Alejandra Hurtado Burghardt · Sharanya Srinivas

BU Questrom BA777, Team B03: *[add team member names]*

Generative AI use is disclosed in Section 9 of the notebook.
