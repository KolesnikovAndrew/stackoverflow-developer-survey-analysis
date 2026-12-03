# Stack Overflow Developer Survey Analysis

A portfolio analysis of the Stack Overflow Developer Survey using Python, Pandas, SQL and SQLite.

## Dataset
- 18,845 survey responses
- 114 columns
- File: `data/survey_data.csv`

The analysis focuses on respondent demographics, education, programming languages, databases, AI-tool adoption, work arrangements, cloud platforms and web frameworks.

## Key results reproduced from this CSV
Percentages use non-missing responses for the relevant question:
- AISelect = `Yes`: 69.2% (13,000/18,787)
- Age 25–34: 41.3% (7,788/18,845)
- Remote or hybrid work: 84.8% (15,982/18,839)
- Bachelor's or Master's degree: 72.3% (13,629/18,845)

## Methods
- Data inspection and missing-value profiling
- Duplicate checks
- Multi-select field parsing
- Frequency analysis and comparisons of currently used vs desired technologies
- SQLite queries using `GROUP BY` and aggregate functions
- Pandas/SQL result comparison
- Visualizations using Matplotlib

## Reproduce
From the repository root:

```bash
pip install -r requirements.txt
```

Open `notebooks/stackoverflow_survey_analysis_final.ipynb` and run all cells.

## Data sources and scope
The main analysis uses the Stack Overflow Developer Survey CSV included in `data/survey_data.csv`.

Two presentation slides contain separate IBM Data Analyst Capstone course material:
- **Job postings by city:** sourced from the IBM Data Analyst Capstone Project Data Collection module and limited to three selected US cities. It is not a representative estimate of the entire US job market.
- **Average annual salary by programming language:** sourced from the IBM Data Analyst Capstone Project web-scraping exercise. These salary figures are not calculated from the Stack Overflow survey.

These course datasets are kept distinct from the Stack Overflow survey results. The presentation identifies their separate sources to avoid implying that all charts come from one dataset.

## Important interpretation notes
- Survey results describe respondents in this dataset, not every developer worldwide.
- Optional questions have different valid-response denominators.
- Multi-select answers are split into individual selections; totals can exceed the number of respondents.
- Desired technologies are stated preferences, not a forecast of future adoption or job-market demand.
- No job-posting analysis or salary-by-language conclusion is derived from the Stack Overflow survey itself.

## Project structure
```text
stackoverflow-developer-survey/
├── data/
│   └── survey_data.csv
├── notebooks/
│   └── stackoverflow_survey_analysis_final.ipynb
├── presentation/
│   └── Stack_Overflow_Developer_Analysis_Final.pptx
├── README.md
└── requirements.txt
```

## Tools
Python, pandas, SQLite, Matplotlib, Jupyter Notebook and PowerPoint.
