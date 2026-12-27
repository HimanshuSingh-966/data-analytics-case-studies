# Data Analytics Case Studies

A collection of practical data analytics projects. Each case study is maintained in its own Git submodule and includes its analysis workflow, findings, and dashboard details.

## Case studies

### US Airline On-Time Performance
Analyzes US domestic flight delays and cancellations to compare carriers, routes, and delay causes, then develops operational recommendations.

- Project: [`Airlines_Delay_CaseStudy/`](Airlines_Delay_CaseStudy/)
- Data: [US Department of Transportation Bureau of Transportation Statistics](https://www.transtats.bts.gov/Tables.asp?QO_VQ=EFD)
- Tools: Python (pandas), SQLite/SQL, and Tableau Public

### Diabetic Patient Readmission Risk
Explores which patient and encounter characteristics are associated with 30-day readmission in hospital diabetes encounters.

- Project: [`diabetic-patient-readmission-analysis/`](diabetic-patient-readmission-analysis/)
- Data: [Diabetes 130-US Hospitals, 1999–2008](https://doi.org/10.24432/C5230J) from the UCI Machine Learning Repository
- Tools: Python, SQLite/SQL, and Tableau Public

See each project’s README for its detailed methodology, findings, limitations, data download instructions, and dashboard link. The source datasets are not included in this repository; download them from the sources described in the project READMEs.

## Get the projects

Clone this repository and initialize its submodules:

```bash
git clone --recurse-submodules https://github.com/HimanshuSingh-966/data-analytics-case-studies.git
cd data-analytics-case-studies
```

If you already cloned the repository without its project files, run:

```bash
git submodule update --init --recursive
```

## Updating the submodules

The **Update submodules** GitHub Actions workflow checks for newer commits every Monday and opens a pull request when it finds updates. To run it yourself, go to the repository’s **Actions** tab, select **Update submodules**, and choose **Run workflow**. Review and merge the pull request to adopt the updates.