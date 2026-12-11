# Bank Transaction Analysis

An exploratory analysis of bank transaction records using pandas, NumPy, Matplotlib, and Seaborn. The notebooks examine transaction activity, money flows, customer and channel patterns, fees, and potential operational risks.

## Project files

| File | Purpose |
| --- | --- |
| [`cleaned_data2.csv`](cleaned_data2.csv) | Cleaned transaction dataset used by the notebooks |
| [`cleaned2visualization.ipynb`](cleaned2visualization.ipynb) | Exploratory summaries and visualizations |
| [`qns&Ans.ipynb`](qns%26Ans.ipynb) | Question-led analysis, including monthly flows, customer segments, and risk checks |

## Dataset

The supplied CSV contains 9,226 transaction records and 16 columns. It includes transaction dates in 2025 and uses multiple currency labels; keep currency-specific calculations separate rather than adding amounts in different currencies together.

The columns are:

`transaction_id`, `customer_id`, `account_number`, `transaction_date`, `transaction_type`, `amount`, `currency`, `balance_after`, `merchant_or_counterparty`, `channel`, `branch`, `transaction_status`, `customer_age`, `gender`, `region`, and `description`.

Account numbers in the sample are masked. Before publishing the dataset in a public repository, confirm that you have permission to share it and that it contains no identifying or confidential financial information. The `.gitignore` intentionally does not exclude `cleaned_data2.csv`, since it is required to reproduce the included analysis.

## Findings in the notebooks

- The question-led notebook reports an overall failed-transaction rate of **24.3%**.
- Daily failure-rate checks flag **2025-02-10** (12 failures of 24 transactions), **2025-08-19** (9 of 18), and **2025-10-10** (13 of 23; **56.5%**). The notebook notes that these are small daily samples; October 10 merits investigation, but the result alone does not establish a system-wide cause. It reports no sustained monthly spike.
- A gender-versus-channel chi-square test reports **χ²(6) = 5.02, p = 0.541**; the analysis found no statistically significant association in this dataset.
- The notebooks include currency-separated monthly inflow/outflow analysis, transaction-type and channel comparisons, customer/region summaries, fee analysis, and data-quality/risk checks.

### Interpretation and validation notes

Treat these as exploratory results, not causal conclusions. In particular, one notebook section reports failure rates around `10^-6` for transaction-size groups, which is inconsistent with the reported overall rate of 24.3%. Validate the status mapping, denominators, and grouping logic before relying on that section. Notebook outputs may also be stale if the code or source data changes.

## Run locally

1. Create and activate a Python environment.
2. Install the libraries used by the notebooks:

   ```bash
   python -m pip install pandas numpy matplotlib seaborn jupyter
   ```

3. Start Jupyter from this project directory:

   ```bash
   jupyter notebook
   ```

4. Open either notebook and run its cells.

**Portability note:** `cleaned2visualization.ipynb` contains a hard-coded `os.chdir(r"E:\BANK_ANALYSIS")`. That path is specific to the original machine; change it to this project directory (or remove the directory change and run Jupyter from the project root) before rerunning the notebook elsewhere.
