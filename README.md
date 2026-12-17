# NetLearn Analytics

**An academic dashboard for exploring the relationship between reported internet
facility quality and students' online learning experiences.**

NetLearn Analytics provides dataset previews, variable selection, descriptive
statistics, Spearman correlation, linear regression, hypothesis testing,
interactive charts, and PDF reports. It is designed for transparent
cross-sectional survey analysis rather than real-time network measurement.

## Key features

- Load the verified included dataset or upload a CSV of up to 5 MB
- Preview rows, column types, missing values, and duplicate records
- Select connectivity and learning-outcome variables
- Calculate means, medians, sample standard deviations, Spearman correlation,
  linear regression, and a two-sided hypothesis test
- Encode documented ordinal text scales such as `Bad`, `Average`, and `Good`
- Export the active analysis as an in-memory PDF report
- Process uploaded files in memory without persistent storage
- Use locally vendored Chart.js assets with no CDN dependency

## Research scope

The included survey data contains a **five-level reported internet-facility
rating**, not measured download/upload speed, latency, reliability, or
interruptions.

The application is intended to answer:

> Is a student's reported internet-facility quality associated with selected
> online learning, participation, performance, or satisfaction measures?

Association does not imply causation. Survey values may contain reporting
bias, and cross-sectional data cannot establish that internet quality caused
any observed learning outcome.

## Technology

| Area | Technology |
|---|---|
| Frontend | HTML5, CSS3, vanilla JavaScript |
| Charts | Chart.js 4.5.1, vendored locally |
| Backend | Python 3.11+, Flask |
| Data processing | Pandas, NumPy |
| PDF reports | ReportLab |
| Data format | CSV |
| Storage | In-memory processing; no database |

## Getting started

### Prerequisites

- Python 3.11 or newer
- `pip`

### Installation

```bash
git clone https://github.com/Atharva2007create/MDM.git
cd MDM

python -m venv .venv
```

Activate the virtual environment:

**macOS/Linux**

```bash
source .venv/bin/activate
```

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies and start the app:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python app.py
```

Open <http://127.0.0.1:5000>.

For Flask's development command:

```bash
flask --app app run --debug
```

## Using the application

1. Open the **Overview** page and verify that the backend is connected.
2. Choose the included dataset or upload a compatible CSV.
3. Preview the detected columns and data quality.
4. Select a connectivity variable for **X** and a learning-outcome variable for
   **Y**.
5. Run the analysis to view descriptive statistics, results, charts, findings,
   and PDF export options.

CSV files must use a header row. Numeric or documented ordered-text columns can
be analyzed. Unordered categories such as gender or device type are not assigned
arbitrary numeric values.

## API

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/health` | Check backend availability |
| `POST` | `/api/preview` | Preview an uploaded or default CSV |
| `POST` | `/api/analyze` | Run statistics for selected columns |
| `POST` | `/api/report/pdf` | Download a generated PDF report |

Analyze the included dataset:

```bash
curl -X POST http://127.0.0.1:5000/api/analyze \
  -F "source=default" \
  -F "connectivity_column=Internet facility in your locality" \
  -F "learning_column=Your interaction in online mode"
```

The API returns JSON containing dataset metadata, missing-data counts,
descriptive statistics, Spearman correlation, regression, hypothesis-test
results, warnings, and chart-ready visualization data.

## Included dataset

The project includes the **Online Education System – Review** survey dataset:

- 1,033 records
- 23 columns
- No missing values in the original source
- No exact duplicate rows
- Source: Mendeley Data DOI
  [10.17632/bzk9zbyvv7.1](https://doi.org/10.17632/bzk9zbyvv7.1)
- Licence: **Creative Commons Attribution 4.0 (CC BY 4.0)**

See [`docs/dataset_notes.md`](docs/dataset_notes.md) for the verified schema,
field mappings, transformations, and analytical assumptions.

## Statistical behavior

- Missing and invalid paired values are excluded and reported
- Infinite values are converted to missing values
- Exact duplicate rows are retained and counted
- Paired analyses require at least three observations and two non-constant
  variables
- Spearman correlation is the primary association measure
- The hypothesis test uses `alpha = 0.05`
- Simple linear regression treats selected ordinal levels as approximately
  equally spaced
- Visualization payloads are limited to 500 points without changing the
  underlying statistical calculations

## Example CSVs

The `samples/` directory contains datasets demonstrating positive and mixed
relationships, missing values, and contextual scenarios:

- `01_strong_positive_connectivity.csv`
- `02_network_interruptions.csv`
- `03_rural_mobile_learning.csv`
- `04_mixed_learning_factors.csv`
- `05_missing_values_practice.csv`

## Project structure

```text
MDM/
├── app.py                  # Flask routes and request handling
├── statistics_engine.py    # Data validation and statistical calculations
├── pdf_report.py           # In-memory PDF report generation
├── requirements.txt        # Python dependencies
├── data/                   # Included verified survey dataset
├── docs/                   # Dataset notes and processing documentation
├── samples/                # Example CSV files
├── static/                 # CSS, JavaScript, and vendored Chart.js
├── templates/              # Jinja HTML templates
└── tests/                  # API and statistical-engine tests
```

## Limitations

- Internet-facility ratings are subjective and ordinal
- The data does not contain measured internet speed or interruption frequency
- Numeric directions and category spacing require cautious interpretation
- Spearman p-values may be less reliable with small samples or tied ranks
- Regression describes exploratory association, not causation
- Results from this sample should not be generalized to all students

## Acknowledgements

- Dataset contributor: **Sujatha Radhakrishnan**
- Original host:
  [Mendeley Data](https://data.mendeley.com/datasets/bzk9zbyvv7/1)
- Chart rendering:
  [Chart.js](https://www.chartjs.org/)
- PDF generation:
  [ReportLab](https://www.reportlab.com/)
