# Insight Banker Analytics

An end-to-end data engineering and analytics project built around a **simulated retail bank**. Synthetic banking data is generated with Python, loaded into a SQL Server star-schema data warehouse through SSIS, analysed with T-SQL and Python, and visualised in a Power BI dashboard. The repository also contains two exploratory machine-learning notebooks for credit-score classification.

> **Note:** All data in this repository is synthetic (generated with the Faker library). Names, SSNs, emails and phone numbers do not belong to real people.

## Key Features

- **Synthetic data generation** – a Python script (`Faker`, `random`, `numpy`) produces customer, account, loan, transaction, balance, investment, interaction and location data, 30,000 records per main table.
- **Exploratory data analysis** – a Jupyter notebook inspects data types, nulls, duplicates, distributions and relationships (customers, accounts, transactions, loans, investments), with `matplotlib`/`seaborn` charts.
- **Star-schema data warehouse** – 9 dimension tables and 5 fact tables (see [schema](#data-warehouse-schema)), delivered as a SQL Server `.bacpac` export.
- **SSIS ETL project** – 14 packages that load the CSV files into the warehouse tables. The customer, location, account and currency packages include an SSIS *Slowly Changing Dimension* component; the customer and location tables carry `startDate`/`endDate`/`IsCurrent` tracking columns.
- **SQL analysis** – T-SQL queries covering transactions, loans, investments, currencies, channels and account balances.
- **Manager report export** – a Python script runs four SQL queries against the warehouse and writes them to an Excel workbook (one sheet each for Customers, Accounts, Loans, Transactions).
- **Power BI dashboard** – a 5-page report (Home, Customer, Transaction, Loan & Payment, Investment) with cards, gauges, line/area/column/bar charts, donut/pie charts, a funnel and a treemap.
- **Credit-score ML experiments** – a Random Forest and a Gaussian Naive Bayes notebook that classify credit score as Good / Standard / Poor.
- **Azure screenshots** – the `Azure/` folder documents the warehouse database being hosted on Azure SQL Database.

## Dashboard Preview

Screenshots of the Power BI report in `PowerBi.pbix`, one per page.

**Home** – headline KPIs (customers, total balance, loan amount, transaction amount), customers by loan type, closing-balance and credit-score gauges, and transactions per month.

![Home page](images/dashboard/01-home.png)

**Customer** – accounts by account type, customers by city, and average monthly salary by occupation.

![Customer page](images/dashboard/02-customer.png)

**Transaction** – monthly transaction counts split by currency, transactions by status (Failed / Completed / Pending), and completed transaction amount by month.

![Transaction page](images/dashboard/03-transaction.png)

**Loan & Payment** – loans by type and gender, loan amount, payment amount and interest rate by loan type.

![Loan and Payment page](images/dashboard/04-loan-payment.png)

**Investment** – average interaction rating by channel and by interaction type, investment return by account type, and average investment return by investment type. (This page also contains customer-interaction visuals.)

![Investment page](images/dashboard/05-investment.png)

## Tech Stack

| Area | Tools |
|---|---|
| Data generation | Python, Faker, pandas, NumPy |
| EDA | Jupyter, pandas, matplotlib, seaborn |
| Data warehouse | Microsoft SQL Server (bacpac exported from SQL Server 2022), Azure SQL Database |
| ETL | SQL Server Integration Services (SSIS), Visual Studio 2022 solution |
| Analysis | T-SQL, Python (pandas, SQLAlchemy, pyodbc), Excel output |
| Visualisation | Power BI (`.pbix`) |
| Machine learning | scikit-learn (RandomForestClassifier, GaussianNB, LabelEncoder, SimpleImputer) |

> The repository has no `requirements.txt` or lock file. The Python packages above are inferred from the `import` statements in the scripts and notebooks.

## Project Architecture

The pipeline follows the five steps shown in `steps.png`: data generation → warehouse creation → ETL → SQL querying → visualisation.

```mermaid
flowchart LR
    A["generate_script.py<br/>(Faker + pandas)"] --> B[("CSV files<br/>Generated_Data/")]
    B --> C["EDA.ipynb<br/>(pandas, seaborn)"]
    B --> D["SSIS packages<br/>ssis/bank/*.dtsx"]
    D --> E[("SQL Server star schema<br/>bank.bacpac / Azure SQL")]
    E --> F["Analysis for Bank.sql<br/>(T-SQL queries)"]
    E --> G["ReportManger.py<br/>(SQLAlchemy + pandas)"]
    G --> H["bank_report.xlsx"]
    E --> I["PowerBi.pbix<br/>(dashboard)"]

    J[("train.rar → train.csv<br/>(separate credit dataset)")] --> K["model1.ipynb<br/>Random Forest"]
    J --> L["model2.ipynb<br/>Gaussian Naive Bayes"]
```

The machine-learning notebooks are **not** connected to the warehouse: they train on a separate `train.csv` (100,000 rows, 28 columns, credit-score data) packaged in `Machine-learning/train.rar`. The origin of that dataset is not documented in the repository.

## Data Warehouse Schema

![Star schema](schema.jpg)

**Fact tables:** `FactTransactions`, `FactDailyBalances`, `FactCustomerInteractions`, `FactLoanPayments`, `FactInvestments`

**Dimension tables:** `DimCustomers`, `DimAccount`, `DimDate`, `DimChannel`, `DimLoan`, `DimLocation`, `Dimcurrency`, `DimTransactionType`, `DimInvestmentType`

The `.bacpac` contains these 14 tables, primary keys and 20 foreign-key constraints. A few column names in the deployed database differ from `schema.jpg` and from the CSV headers (for example `txn_ammount`, `payment_ammount`, `loan_amout`, `is3_code`, `monthly_salary`); the SQL and Python analysis scripts use the deployed names. See [Known Issues](#known-issues--inconsistencies).

## Project Structure

```text
Insight_Banker_Analytics/
├── DataScript&EDA/
│   ├── generate_script.py        # Synthetic data generator (writes CSVs to the current directory)
│   ├── EDA.ipynb                 # Exploratory data analysis
│   └── Generated_Data/           # Pre-generated CSV files used by the SSIS packages and EDA
├── ssis/
│   ├── bank.sln                  # Visual Studio solution
│   └── bank/                     # SSIS project: 14 .dtsx packages, bank.dtproj, bank.ispac (bin/)
├── Analysis/
│   ├── Analysis for Bank.sql     # Analytical T-SQL queries
│   ├── ReportManger.py           # Runs SQL queries and exports an Excel report
│   └── bank_report.xlsx          # Sample output (Customers, Accounts, Loans, Transactions sheets)
├── Machine-learning/
│   ├── model1.ipynb              # Random Forest credit-score classifier
│   ├── model2.ipynb              # Gaussian Naive Bayes credit-score classifier
│   └── train.rar                 # Archive containing train.csv
├── Azure/                        # Screenshots of the Azure SQL server/database setup
├── images/dashboard/             # Power BI dashboard screenshots used in this README
├── bank.bacpac                   # SQL Server data-tier export of the warehouse (schema + data)
├── PowerBi.pbix                  # Power BI report
├── Insight-Banker-Analytics.pptx # Project presentation
├── schema.jpg                    # Star-schema diagram
└── steps.png                     # Project workflow diagram
```

`ssis/.vs/`, `ssis/bank/obj/` and `ssis/bank/bin/` are Visual Studio build/IDE artifacts.

### SSIS packages → target tables

Each package reads one CSV with a Flat File source, converts data types, and writes to one table with an OLE DB destination.

| Package | Target table |
|---|---|
| `CustomerDim.dtsx` | `DimCustomers` (SCD) |
| `LocationDim2.dtsx` | `DimLocation` (SCD) |
| `AccountsDim.dtsx` | `DimAccount` (SCD) |
| `CurrencyDim.dtsx` | `Dimcurrency` (SCD) |
| `DateDim.dtsx`, `channelDim.dtsx`, `loanDim.dtsx`, `InvestmentType.dtsx`, `TransactionTypeDim.dtsx` | `DimDate`, `DimChannel`, `DimLoan`, `DimInvestmentType`, `DimTransactionType` |
| `TransactionFact.dtsx`, `DailyBalancedFact.dtsx`, `CustomerInteractionsFact.dtsx`, `LoanPaymentsDim.dtsx`, `InvestFact.dtsx` | `FactTransactions`, `FactDailyBalances`, `FactCustomerInteractions`, `FactLoanPayments`, `FactInvestments` |

## Prerequisites

| Component | Needed for | Notes |
|---|---|---|
| Python 3 | Data generation, EDA, report export, ML notebooks | No version is pinned in the repository. |
| Python packages | See below | Inferred from imports. |
| Jupyter | Notebooks | |
| SQL Server (or Azure SQL Database) | Hosting the warehouse | The `.bacpac` was exported from SQL Server 2022. |
| SSMS or `sqlpackage` | Importing `bank.bacpac` | |
| ODBC driver for SQL Server | `ReportManger.py` | The script requests the driver named `SQL Server` with Windows authentication. |
| Visual Studio 2022 + SSIS extension (SQL Server Integration Services Projects) | Opening/running the SSIS project | The solution is saved by Visual Studio 17.x. |
| Power BI Desktop | Opening `PowerBi.pbix` | |
| WinRAR / 7-Zip / `unrar` | Extracting `train.rar` | |

Python packages used across the project:

```text
pandas  numpy  faker  matplotlib  seaborn  scikit-learn  sqlalchemy  pyodbc  openpyxl  jupyter
```

(`openpyxl` is not imported directly; pandas uses it to write `.xlsx` files.)

## Installation & Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/safinaz27/Insight_Banker_Analytics.git
   cd Insight_Banker_Analytics
   ```

2. **Create a virtual environment and install the Python packages**

   ```bash
   python -m venv .venv
   # Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
   pip install pandas numpy faker matplotlib seaborn scikit-learn sqlalchemy pyodbc openpyxl jupyter
   ```

3. **Restore the data warehouse** (needed for the SQL analysis, report export and Power BI)

   Import `bank.bacpac` into SQL Server, either:
   - **SSMS:** right-click *Databases* → *Import Data-tier Application…* → select `bank.bacpac`; or
   - **sqlpackage** (standard Microsoft tool; this command is not defined in the repository):

     ```bash
     sqlpackage /Action:Import /SourceFile:"bank.bacpac" /TargetServerName:"<server>" /TargetDatabaseName:"<database>"
     ```

   Alternatively, create an empty database with the schema from `schema.jpg` and populate it by running the SSIS packages (see [How to Run](#how-to-run)). The repository does not include a standalone `CREATE TABLE` script.

4. **Extract the ML dataset** (only for the ML notebooks)

   ```bash
   cd Machine-learning
   unrar x train.rar   # or extract with 7-Zip/WinRAR; produces train.csv
   ```

## Configuration (Environment Variables)

The project **does not read any environment variables** and has no `.env` file, so no `.env.example` is provided. Connection settings are hard-coded and must be edited locally before running:

| File | Hard-coded value | What to change |
|---|---|---|
| `Analysis/ReportManger.py` | `SERVER_NAME = r'YaraMohamed\SQLEXPRESS09'`<br>`DATABASE_NAME = 'Bankfinal'`<br>`DRIVER_NAME = 'SQL Server'` (Windows auth via `trusted_connection=yes`) | Your SQL Server instance and the database name you restored the bacpac into. |
| `ssis/bank/*.dtsx` (OLE DB connection) | `Data Source=.;Initial Catalog=Final2;Integrated Security=SSPI` | Point to your server/database (SSIS connection manager). |
| `ssis/bank/*.dtsx` (flat-file connections) | `C:\Users\Ajyal\OneDrive\Desktop\bank2\<file>.csv` | Point each flat-file connection to `DataScript&EDA/Generated_Data/`. |

If you move to SQL authentication or a cloud server, keep credentials out of source control.

## How to Run

### 1. Generate the data (optional – generated CSVs are already included)

```bash
cd "DataScript&EDA"
python generate_script.py
```

CSV files are written to the current working directory. The script uses no random seed, so each run produces different data. See [Known Issues](#known-issues--inconsistencies) for how its output differs from the committed CSVs.

### 2. Run the EDA notebook

`EDA.ipynb` reads the CSVs by relative path (e.g. `pd.read_csv('DimCustomers.csv')`), so copy the files from `Generated_Data/` next to the notebook (or copy the notebook into `Generated_Data/`), then:

```bash
cd "DataScript&EDA"
jupyter notebook EDA.ipynb
```

### 3. Load the warehouse with SSIS (alternative to the bacpac)

1. Open `ssis/bank.sln` in Visual Studio 2022.
2. Update the OLE DB and flat-file connection managers (see [Configuration](#configuration-environment-variables)).
3. Run the packages. Load dimension tables before fact tables, since the facts reference them through foreign keys (execution order is not defined in the repository; there is no master package).

### 4. Run the SQL analysis

Open `Analysis/Analysis for Bank.sql` in SSMS/Azure Data Studio, connect to the restored database and run the queries one section at a time.

### 5. Export the Excel report

```bash
cd Analysis
python ReportManger.py
```

This writes `bank_report.xlsx` to the current directory.

### 6. Open the Power BI dashboard

Open `PowerBi.pbix` in Power BI Desktop. The file's data-source connection could not be inspected from the repository, so you may need to repoint it to your own SQL Server database via *Transform data → Data source settings*.

### 7. Run the ML notebooks

```bash
cd Machine-learning
jupyter notebook model1.ipynb   # Random Forest
jupyter notebook model2.ipynb   # Gaussian Naive Bayes
```

Both read `train.csv` from the notebook's directory. `model1.ipynb` also reads a `test.csv` that is **not** included in the repository (the loaded `test_data` is not used afterwards); skip or remove that line, or supply your own file.

## Usage

### SQL analysis (`Analysis/Analysis for Bank.sql`)

| Section | Queries |
|---|---|
| Transaction | Monthly transaction count, total and average amount; transactions per type; top 10 customers by total amount |
| Loan | Loan count and payment total by loan type; pending loan payments |
| Investment | Count and total invested by type; total return by fiscal year/month; investment risk factor (top 50 losing investments) |
| Currency | Average closing balance by currency (flagged in the script as having a data problem) |
| Channel | Transactions per channel; average interaction rating per channel; interactions per channel per fiscal year |
| Account balance | Average daily balance per account; total closing balance by account type |

### Excel report (`ReportManger.py`)

Produces `bank_report.xlsx` with four sheets: **Customers**, **Accounts**, **Loans**, **Transactions**. A sample output is committed in `Analysis/`.

### Power BI dashboard (`PowerBi.pbix`)

| Page | Visual types present |
|---|---|
| Home | Cards, gauges, line chart, funnel, navigation buttons |
| Customer | Column charts |
| Transaction | Area, donut and line charts |
| Loan & Payment | Pie, donut, clustered bar and clustered column charts |
| Investment | Clustered column, pie, donut charts and treemap |

### Machine-learning notebooks

Both notebooks predict `Credit_Score` (Good / Standard / Poor) with an 80/20 train/test split, using the results recorded in the committed notebooks:

| Notebook | Model | Preprocessing (as implemented) | Accuracy (saved output) |
|---|---|---|---|
| `model1.ipynb` | `RandomForestClassifier(n_estimators=100, random_state=42)` | Numeric coercion, mean/mode imputation, `LabelEncoder` on text columns | 0.79 (20,000 test rows) |
| `model2.ipynb` | `GaussianNB` | Drops identifier columns, cleans malformed values, converts credit-history age to days, mean imputation, label encoding | 0.54 (18,480 test rows) |

## Testing

The repository contains **no automated tests** and no test configuration.

## Known Issues & Inconsistencies

Documented here so that new users are not surprised; none of these were modified.

- **Database name is not consistent.** The Python script uses `Bankfinal`, the SSIS packages use `Final2`, and the Azure screenshot shows a database named `bank`. Use whichever name you choose and update the configuration points above.
- **Column-name spelling differs between layers.** The deployed database uses `txn_ammount`, `payment_ammount`, `loan_amout` and `is3_code`, while the CSVs and `schema.jpg` use `txn_amount`, `payment_amount`, `loan_amount` and `iso3_code`.
- **Generator output vs. committed CSVs.** `generate_script.py` writes `DimCustomers.csv` twice (the second version has an `address` column and no `gender`/`age`/`occupation`) and writes `DimDate.csv` with a different layout from the committed `dimdates.csv` (`Id, Date, DayLongName, MonthLongName, FiscalMonth, FiscalQuarter, FiscalYear`, 1,097 rows starting 2022-01-01). The committed CSVs were evidently produced by a different or later version of the script.
- **`DateDim.dtsx` source columns.** The package maps `date_id`, `day`, `month`, `year`, `quarter`, `weekday` from `DimDate.csv`, which matches the generator's output rather than the committed `dimdates.csv`.
- **Currency query.** In `Analysis for Bank.sql`, the currency query joins `Dimcurrency.currency_id` to `FactDailyBalances.Balance_id`; the script comment notes the currency analysis is "miss in data".
- **Hard-coded paths and servers** in the SSIS packages and `ReportManger.py` (see [Configuration](#configuration-environment-variables)).
- **Windows-oriented tooling.** SSIS, the `SQL Server` ODBC driver with Windows authentication, and Power BI Desktop are Windows-based.

## Future Improvements

The project presentation (`Insight-Banker-Analytics.pptx`, "Machine Learning (Future Step)") lists these planned ML use cases trained on the data warehouse. They are **not** implemented in the repository; the existing notebooks use a separate credit-score dataset.

- Credit-risk / loan-default prediction
- Fraud detection
- Customer churn analysis

## Contributing

No contribution guidelines or license file exist in the repository. If you would like to contribute:

1. Fork the repository and create a feature branch.
2. Keep changes focused and describe them in the pull request.
3. Do not commit credentials or connection strings containing secrets.

A license has not been specified; contact the authors before reusing the code or data.

## Team

Listed in the project presentation: Safinaz Ahmed, Yara Mohamed, Mohamed Sayed, Abd Elrahman Hussein.
