# Small-Business Loan Credit Risk (SBA 7(a))

A bank-style credit risk study of US small-business loans: which loans default, how much is lost, how much a lender should set aside in normal years and in a recession, and what that means for approval cutoffs, pricing and portfolio mix.

**Status:** in progress (December 2026). Data preparation is complete; the default model is next.

## Business questions

1. Which loans are likely to default?
2. How much is lost when a loan defaults?
3. How much should a lender set aside for losses, in a normal year and in a recession?
4. Where should the approval cutoff be to balance growth and losses?
5. Does each industry's interest rate cover its risk?
6. Which loan products and industry mix give the best return for the risk?

## Data

- **Source:** [SBA 7(a) FOIA loan-level data](https://data.sba.gov/dataset/7a-504-foia), files FY2000-FY2009 and FY2010-FY2019, version as of 2026-09-30.
- **Scope:** loans approved FY2000-FY2014. FY2014 is the last approval year whose five-year window ends before the 2020 pandemic payment relief, so no loan's window includes the period when SBA made borrowers' payments.
- **Default:** charged off within five years of approval. Removed from the sample: cancelled and undisbursed loans, amounts under USD 1,000 (entry errors) and 7 charged-off loans with no charge-off date.
- The raw files are not stored here (they are over GitHub's file size limit and include borrower names and addresses). Download them from the link above into `Data_raw/`.

## Findings so far (checked in the data)

| Finding | Evidence |
|---|---|
| Clean sample | 818,796 loans; 97,233 defaults (11.88%) |
| Default rate swings with the economy | 3.1% of FY2013 loans vs 27.6% of FY2007 loans |
| Losses concentrate in pre-crisis vintages | FY2005-08 loans: 27.7% of dollars approved, 57.0% of all charge-offs (63.6% of charge-offs within 5 years) |
| Early defaults flag weak vintages | 2-year default rates rank approval years like 5-year rates (correlation 0.96); FY2006-08 loans were 3.1 to 5.3 times the FY2000-04 average within 2 years, 3 years before their 5-year results |
| Interest rate cannot be a main model input | Blank for 100% of FY2000-FY2008 loans, so it is used only in the pricing step |
| Business age was coded as a catch-all in early years | 69-77% of FY2000-FY2004 loans coded "3-4 years old" |
| Zero-month terms leak the outcome | 909 loans in the FY2000-2009 file; 77% charged off vs 20.9% of all loans, so term is not a model input (the loans stay in the sample) |
| Lender fields show the current bank, not the original one | SBA data dictionary: "currently assigned"; left out as a leakage risk |
| Many charge-offs come late | 39% of dated charge-offs happen after year 5 and count as non-defaults under the 5-year rule; other windows are tested in validation |
| Repeated rows barely affect the default rate | 393 loans repeat another on every column kept (no loan number exists to tell records apart); 1 defaulted, so removing them moves the rate from 11.875% to 11.881% |

Every decision, with its row count and reason, is recorded in `Decision_log.xlsx`.

## Method

| Step | What | Status |
|---|---|---|
| 1 | Data selection, column map (42 fields sorted into inputs, outcome, leakage, ID, drop), loading and type checks | Done |
| 2 | Impossible-value checks against SBA loan rules | Done |
| 3 | Cleaning and default flag (`02_Clean`) | Done |
| 3b | Vintage analysis by approval year, with a 2-year early-warning check (`03_Vintage`) | Done |
| 4 | Default model: logistic regression scorecard, with an XGBoost challenger | Next |
| 5 | Validation on later years and the 2008-2010 recession (AUC/Gini, KS, PSI, calibration) | Planned |
| 6 | Loss given default and expected loss, with US and Canadian recession scenarios | Planned |
| 7 | Approval cutoff, price grid and portfolio mix | Planned |
| 8 | Model document following OSFI Guideline E-23 expectations | Planned |

## Repository

```
Notebook/            Jupyter notebooks, in step order: 01_Explore (load and checks), 02_Clean (clean sample and default flag), 03_Vintage (default rates and losses by approval year)
Decision_log.xlsx    Every data decision, the column map and the evidence for each input
requirements.txt     Python packages needed to run the notebooks
Output/              Charts and tables
Data_raw/            Raw SBA files (not in the repository; download from the link above)
Data_Clean/          Cleaned data (not in the repository; rebuilt by the notebooks)
```

## How to run

1. Install Python 3, then the packages: `pip install -r requirements.txt`
2. Download the two 7(a) files (FY2000-FY2009 and FY2010-FY2019, version as of 2026-09-30) from the link in **Data** into `Data_raw/`. Keep the file names, for example `FOIA_7a_FY2000_FY2009_asof_260930.csv`.
3. Start Jupyter (`jupyter notebook`), open the notebooks in `Notebook/` and run them in number order with **Kernel -> Restart & Run All**.

## Tools

Python (pandas), SQL (DuckDB), Excel.

## Author

Sahil Harish Gala, Master of Management Analytics, Smith School of Business, Queen's University. [LinkedIn](https://ca.linkedin.com/in/sahil-gala)
