# Final Project Submission Checklist

**Project:** Exploratory Analysis of Residential Energy Consumption and Environmental Conditions  
**Course:** INSY 6500-Modern Tools for Data Analysis and Modeling  
**Team:** Miki Das and Anisur Rahman  
**Repository:** [Residential-Energy-EDA](https://github.com/MikiDas79/Residential-Energy-EDA)

This checklist records the completed project deliverables and the remaining checks required before final submission. Checked items indicate completed deliverables or previously confirmed work; unchecked items require final confirmation by the team.

## 1. Repository and Documentation

- [x] Create the shared GitHub repository and collaborate through Git commits.
- [x] Include contributions from both team members.
- [x] Include the original dataset, processed data, notebooks, figures, statistical results and dashboard source.
- [x] Include the final report in Word and PDF formats and the final PowerPoint presentation.
- [x] Include `requirements.txt`, `.gitignore` and `ruff.toml`.
- [x] Prepare the updated [README.md](README.md) with project objectives, research questions, methodology, findings, repository structure, setup instructions, dashboard instructions, team contributions and references.
- [ ] Confirm the final README and this updated checklist have been committed and pushed to `main`.
- [ ] Confirm dataset reuse terms and retain attribution to the [UCI Appliances Energy Prediction dataset](https://doi.org/10.24432/C5VC8G).
- [ ] Confirm the instructor can access the private repository.

## 2. Data and Analytical Notebooks

### Data quality, cleaning and feature engineering

- [x] Preserve the [original dataset](data/energydata_complete.csv).
- [x] Complete [Notebook 01 — Data Quality and Cleaning](notebooks/01_data_quality_cleaning.ipynb).
- [x] Document quality checks, outlier handling, feature engineering and validation decisions.
- [x] Retain all 19,735 observations and produce the cleaned dataset with 38 columns.
- [x] Save [cleaned CSV](data/cleaned_energy_data.csv), [typed pickle](data/cleaned_energy_data.pkl) and [daily energy summary](data/daily_energy_summary.csv).

### Primary exploratory data analysis

- [x] Complete [Notebook 02 — Statistical and Visual EDA](notebooks/02_statistical_visual_eda.ipynb).
- [x] Explore distributions, temporal patterns, environmental relationships, correlations and high- versus low-consumption groups.
- [x] Address all five research questions through the primary and advanced analyses.
- [x] Save the [primary EDA figures](figures/primary_eda/) and [primary EDA findings](results/primary_eda_findings.md).

### Advanced exploratory data analysis

- [x] Complete [Notebook 03 — Advanced Statistical EDA](notebooks/03_advanced_statistical_eda.ipynb).
- [x] Examine the six exploratory hypotheses, including evening versus night consumption, time-adjusted environmental relationships, predictor overlap and regression performance.
- [x] Use chronological training and test periods and examine model diagnostics and residual dependence.
- [x] Save the [advanced EDA figures](figures/advanced_eda/), [advanced EDA findings](results/advanced_eda_findings.md) and [statistical results](results/).
- [x] Document limitations and distinguish observed associations from causal conclusions.

## 3. Interactive Streamlit Dashboard

- [x] Include the completed [Streamlit application](dashboard/app.py).
- [x] Provide the six analysis sections: Overview, Time patterns, Environment, High vs low, Advanced EDA, and Data & methods.
- [x] Provide date range, day type, time of day and energy level filters.
- [x] Document that descriptive sections respond to filters while advanced results represent the full study.
- [x] Include a local dashboard launch link in the final presentation.
- [x] Deploy the [live dashboard](https://residential-energy-eda.streamlit.app/) on Streamlit Community Cloud and confirm that the overview loads.
- [x] Prepare the README with a clickable Streamlit badge and direct dashboard URL.
- [ ] Push the updated dashboard course label and README to GitHub, and confirm the cloud app reflects the changes.
- [ ] Confirm the instructor can open the cloud dashboard with the intended sharing settings (test in an incognito browser or with an invited account).
- [ ] Verify all six analysis sections and filters on the deployed cloud dashboard.
- [ ] Replace the local-only PowerPoint dashboard hyperlink with the cloud URL if the instructor will use the slides to launch the dashboard.
- [ ] Perform a final launch test using the command below from the repository root in the configured Python environment.

```bash
python -m streamlit run dashboard/app.py
```

- [ ] Verify all six sections, filter changes, empty selections, advanced results and CSV download without errors.

## 4. Report and Presentation

- [x] Include the [final project report (Word)](report/INSY6500_Project_Report_Miki_Das_%26_MD_Anisur_Rahman.docx) and [final project report (PDF)](report/INSY6500_Project_Report_Miki_Das_%26_MD_Anisur_Rahman.pdf).
- [x] Include the [final 14-slide PowerPoint presentation](presentation/INSY%206500_Project%20Presentation_Miki%20Das_Anisur%20Rahman.pptx).
- [x] Include the project objectives, methodology, analytical findings, limitations and references.
- [x] Include the repository URL in the presentation.
- [ ] Confirm the final report meets the required 5–6 page length and formatting (12 pt Times New Roman, double-spaced body).
- [ ] Confirm the report and presentation open correctly and their numerical findings match the final notebook outputs.
- [ ] Confirm both team members can explain the code, analytical decisions, results and limitations.

## 5. Final Reproducibility and Quality Verification

- [x] Include all three notebooks with saved execution outputs.
- [ ] Clone or pull the final repository into a clean local folder and install the packages listed in `requirements.txt`.
- [ ] Run notebooks 01, 02 and 03 in order without errors; verify regenerated data, figures and statistical results.
- [ ] Launch and test the Streamlit dashboard using the regenerated files.
- [ ] Confirm all README links, paths and setup instructions match the final repository.
- [ ] Confirm the repository contains no unnecessary temporary files, credentials or personal information not intended for submission.
- [ ] Verify `git status` shows a clean working tree and all intended changes are pushed.

## 6. Recorded Presentation and Course Submission

- [x] Record both team members' presentation segments.
- [ ] Trim and merge the recordings into a single final video.
- [ ] Verify the final recording is within the course's 5–10 minute range and the team's maximum target of 9 minutes.
- [ ] Confirm both speakers are audible, all necessary slides are readable and the live dashboard demonstration is visible (under one minute).
- [ ] Confirm the final video plays continuously without unwanted sections or blank gaps.
- [ ] Submit the final recording through the designated course activity; avoid committing large video files directly to Git unless explicitly required.
- [ ] Submit the repository URL and any separately required report or presentation files through the instructor's specified submission method.
- [ ] Provide constructive feedback on other teams' presentations as required by the course.
- [ ] Confirm successful submission of all required deliverables.

## Final Sign-off

- [ ] Miki Das — review and confirm final deliverables.
- [ ] Anisur Rahman — review and confirm final deliverables.
- [ ] Both team members confirm the repository, report, presentation and recorded demonstration are ready for submission.
