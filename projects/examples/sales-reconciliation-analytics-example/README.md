# Sales and Reconciliation Analytics project

This project contains two independent, read-only SQL contracts. The default contract compares Stripe transactions with a QuickBooks ledger. You can also select the regional sales summary for a separate run. Neither contract changes source files or accounting records.

The project was exported from the **Sales and Reconciliation Analytics Demo** in Explorer. Its account-specific file ARNs have been replaced with placeholders. The CSV files below are synthetic examples, not an export of the source project's data.

## Files

```text
sales-reconciliation-analytics-example/
├── README.md
├── sample-data/
│   ├── stripe_transactions.csv
│   └── quickbooks_ledger.csv
└── sales-reconciliation-analytics-demo/     import this folder
    ├── project.json
    ├── skills/sales-and-reconciliation-guide/SKILL.md
    └── supercontracts/
        ├── regional-sales-summary.yaml
        └── stripe-quickbooks-reconciliation.yaml  default
```

The regional sales contract can use the shared [sales.csv](../../sample-data/sales.csv) example. The reconciliation contract can use the two synthetic CSV files in this folder. You can use your own CSV files with the same columns instead.

## Set up and import

1. Upload the three CSV files to **Explorer** as separate files: `sales.csv`, `stripe_transactions.csv`, and `quickbooks_ledger.csv`. Copy each uploaded file's `arn:apilabs:file:...` ARN. The CSV files are data sources, so they are not part of the imported project folder.
2. In `regional-sales-summary.yaml`, replace `arn:apilabs:file:REPLACE_WITH_SALES_FILE_ID` with the sales file ARN.
3. In `stripe-quickbooks-reconciliation.yaml`, replace every `REPLACE_WITH_STRIPE_FILE_ID` with the Stripe file ID and every `REPLACE_WITH_QUICKBOOKS_FILE_ID` with the QuickBooks file ID. Keep the `arn:apilabs:file:` prefix, or replace each whole placeholder ARN with the copied ARN.
4. Open **SuperContracts → Run Project → Import project**, choose the inner `sales-reconciliation-analytics-demo` folder, and confirm that `stripe-quickbooks-reconciliation.yaml` is the default contract.
5. Run the default contract, or select `regional-sales-summary.yaml` to run only the sales summary. Each contract has its own test. A project marked **runnable** confirms the package and default YAML are valid; it does not check access to the CSV files until a run.

The importing account must have access to all three uploaded files. No Auth Vault credential is needed for these `run_sql` contracts.

## Read the results

The regional sales query counts rows per region and sums `amount`. The reconciliation queries report Stripe transactions missing from QuickBooks, gross amount differences, fee differences, and a combined list of differences. Each query returns at most 100 rows. The included [guide](./sales-reconciliation-analytics-demo/skills/sales-and-reconciliation-guide/SKILL.md) explains how to interpret these results and their limits, including duplicate order IDs and null comparisons.

The contracts assert HTTP 200 for their SQL steps. A passing run confirms the queries completed against the chosen files; review the returned rows before drawing a financial conclusion. The reconciliation contract does not post or correct ledger entries.
