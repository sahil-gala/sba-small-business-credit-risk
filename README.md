# Small-Business Loan Credit Risk (SBA 7(a))

This is a bank-style credit risk study of US small-business loans. I want to know which loans default, how much is lost, and how much a lender should set aside in normal years and in a recession. Then I look at what that means for approval cutoffs, pricing and portfolio mix.

The project is in progress (December 2026).

## Business questions

1. Which loans are likely to default?
2. How much is lost when a loan defaults?
3. How much should a lender set aside for losses, in a normal year and in a recession?
4. Where should the approval cutoff be to balance growth and losses?
5. Does each industry's interest rate cover its risk?
6. Which loan products and industry mix give the best return for the risk?

## Data

I use the [SBA 7(a) FOIA loan-level data](https://data.sba.gov/dataset/7a-504-foia), files FY2000-2009 and FY2010-2019, version as of 2026-09-30.

I keep loans approved in FY2000-2014. FY2014 is the last approval year whose five-year window ends before the 2020 pandemic payment relief, so no loan's window includes the period when SBA made borrowers' payments.

A loan counts as a default if it was charged off within five years of approval. I removed cancelled and undisbursed loans, amounts under USD 1,000 (entry errors) and 7 charged-off loans with no charge-off date. That leaves 818,796 loans, and 97,233 of them defaulted (11.88%).

Five years is a balance. Of the charge-offs on FY2000-2009 loans, 28% happen within three years, 62% within five and 81% within seven. A seven-year window would run into the 2020 payment relief for FY2013-2014 loans.

The raw files are not stored here because they are over GitHub's file size limit and include borrower names and addresses. Download them from the link above into Data_raw.

## Findings so far

![Share of loans charged off by years since approval, one line for each approval year. FY2006, FY2007 and FY2008 are above every other year from year 2.](Output/vintage_curves.png)

- Losses concentrate in loans approved in FY2005-2008. They were 27.7% of the USD 179.4B approved but 57.0% of all charge-offs, and 63.6% of charge-offs within 5 years, which is 2.30 times their share of lending.
- Early defaults flag weak vintages. The 2-year default rate moves closely with the 5-year rate (correlation 0.96 over 15 approval years, and 0.84 without FY2005-2008). FY2006-2008 loans were already 3.1 to 5.3 times the FY2000-2004 average within 2 years, which is 3 years before their 5-year results.
- The early signal is not exact. FY2005 and FY2009 loans looked the same after 2 years, both at 1.8 times the FY2000-2004 average, but they ended at 13.2% and 8.4%.
- The default rate swings with the economy. It was 3.1% for FY2013 loans and 27.6% for FY2007 loans.
- The SBA program separates risk in every year. In the training loans, Community Express loans defaulted at 1.5 to 3.5 times the average of their own approval year, in each year from FY2000 to FY2010.

## Data problems and how I handled them

- The collateral flag appears to leak the outcome. Among training loans approved in FY2000-2004, only 3.3% carry the flag, and 87.9% of those were charged off, against 13.2% of the rest. It looks filled in after the loan went bad, so I removed it.
- Loan term appears to leak the outcome too. In the FY2000-2009 file, 59.2% of loans whose term is not a full number of years were charged off, against 2.7% of all other loans. The 909 loans with a term of zero months were charged off at 77.2%, against 20.9% of all loans. The term looks changed after a loan gets into trouble. I do not use term in the model, but these loans stay in the sample.
- Credit line and franchise do not point the same way every year. Their link with default changes direction between approval years, including in FY2010, the latest year used for training, so I removed both.
- Business age is not reliable in the early years. 69-77% of FY2000-2004 loans are coded as "3-4 years old", so that code was a catch-all and not a real age. I treat it as unknown for those years and do not use it in the model.
- I could not use the interest rate in the main model. It is blank for every FY2000-2008 loan, so I use it only in the pricing step.
- Lender fields show the bank the loan is "currently assigned" to, according to SBA's data dictionary. That can differ from the original lender, so I left them out as a leakage risk.
- Large loans appear only in the later years. SBA's cap on a 7(a) loan rose from USD 2 million to USD 5 million in September 2010. Only 42 loans approved in FY2000-2010 are above USD 2 million, against 5,296 in FY2011-2014. The model learns from the earlier years, so I will check its results on large loans separately.
- Many charge-offs come late. 39% of dated charge-offs happen after year 5, and under my 5-year rule they count as non-defaults. I will test other windows in validation.
- Repeated rows barely affect the default rate. 393 loans repeat another loan on every column I kept, and 313 still do when the borrower's name is added. There is no loan number to tell them apart. Only 1 of the 393 defaulted, so removing them would move the default rate from 11.875% to 11.881%.

Every decision is recorded in Decision_log.xlsx with its reason and, where it applies, the number of loans affected.

## Model setup

The model uses only what a lender knew on the approval day. A bank always uses a model on future loans, so I hold out the latest approval years for the final test.

| Part | Approval years | Loans | Used for |
|---|---|---|---|
| Train | FY2000-2010, random 70% | 453,531 | Building the model |
| Test | FY2000-2010, the other 30% | 194,371 | Comparing versions. Its 70,940 loans from FY2006-2008 are also checked on their own, because they went through the 2008 recession |
| Holdout | FY2011-2014 | 170,894 | Final test on later years, opened once at the end |

The model has 7 inputs: loan amount, guarantee share, SBA program, sector, jobs, business type and state. After dropping loan term I had 11 candidates, and I tested each one within the same approval year, using the training loans only. The first test finds groups whose default rate is far above that year's average. The second finds inputs whose link with default changes direction between years. Collateral, credit line, franchise and business age were removed after these tests.

## Method

These are the stages of the whole project. Each notebook has its own step numbers.

| Stage | What | Status |
|---|---|---|
| 1 | Data selection, column map (42 fields sorted into inputs, outcome, time, pricing, leakage, ID and drop), loading and type checks (01_Explore) | Done |
| 2 | Impossible-value checks using SBA loan rules, basic logic and two limits set from the data (amounts under USD 1,000 and jobs above 500) (01_Explore) | Done |
| 3 | Cleaning and default flag (02_Clean) | Done |
| 4 | Vintage analysis by approval year, with a 2-year early-warning check (03_Vintage) | Done |
| 5 | Default model: logistic regression scorecard, with an XGBoost challenger (04_Model) | In progress |
| 6 | Validation on the held-out later years (FY2011-2014) and on recession loans (FY2006-2008) the model has not seen (AUC/Gini, KS, PSI, calibration, other default windows) | Planned |
| 7 | Loss given default and expected loss, with US and Canadian recession scenarios | Planned |
| 8 | Approval cutoff, price grid and portfolio mix | Planned |
| 9 | Model document following OSFI Guideline E-23 expectations | Planned |

## Repository

```
Notebook/            Jupyter notebooks, run in number order
  01_Explore         Load the raw file and check for impossible values
  02_Clean           Build the clean sample and the default flag
  03_Vintage         Default rates and losses by approval year
  04_Model           Default model (in progress)
Decision_log.xlsx    Every data decision, the column map and the evidence for each input
Output/              Charts and tables (vintage_curves.png is saved by 03_Vintage)
requirements.txt     Python packages needed to run the notebooks
Data_raw/            Raw SBA files (not in the repository, download from the link above)
Data_Clean/          Cleaned data (not in the repository, rebuilt by 02_Clean)
```

## How to run

1. Install Python 3.11 or later, then the packages: `pip install -r requirements.txt`
2. Create a folder called Data_raw next to the Notebook folder. Download the two 7(a) files (FY2000-2009 and FY2010-2019, version as of 2026-09-30) from the link under Data into it. Keep the file names, for example FOIA_7a_FY2000_FY2009_asof_260930.csv.
3. Start Jupyter (`jupyter notebook`), open the notebooks in the Notebook folder and run them in number order. For each one, use the Kernel menu to restart and run all cells. The order matters, because 02_Clean creates the file that 03_Vintage and 04_Model read.

## Tools

Python (pandas, matplotlib), SQL (DuckDB), Excel.

## Author

Sahil Harish Gala, Master of Management Analytics, Smith School of Business, Queen's University. [LinkedIn](https://ca.linkedin.com/in/sahil-gala)
