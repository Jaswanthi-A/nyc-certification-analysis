# Analyzing Certifications of NYC Public Sector Employees

A team project (Group 1, MS Business Analytics) that analyzes New York City civil service certification data to find patterns in certification volume, validity periods, and seasonality, and to forecast certification volume with time-series models.

## Problem

Public-sector hiring and promotion rely on certifications, but gaps in tracking cause problems: vacancies don't match the number of certified candidates, certifications expire, and reissued credentials are delayed. This project looks for trends that could help with workforce planning and hiring.

## Data

- **Source:** NYC Civil Service List Certification dataset (Civil_Service_List_Certification.csv), available from [data.gov](https://catalog.data.gov/dataset/civil-service-list-certification).
- The full CSV isn't included in this repo because it is about 892 MB. Download it from the link above and place it in the same folder as the notebook before running it.
- `data/Civil_Service_List_Sample.csv` contains the first 1,000 rows of the dataset to preview the format. The candidate name columns (First Name, MI, Last Name) were removed. The notebook needs the full dataset, so use the sample only to see the layout.

## Approach

1. **Data understanding:** Reviewed the columns (certification dates, agency, title, candidate counts, salary) and checked missing values. Reissue Date and MI had the most gaps.
2. **Cleaning:**
   - Filled numeric gaps with the median and categorical gaps with the mode.
   - Capped Salary at the 5th and 95th percentiles to limit outliers without dropping rows.
   - Converted numeric and date columns to the correct types.
3. **Exploration:** Compared certifications by agency, job title, and month, and checked how salary relates to certification term length.
4. **Time-series modeling:** Tested stationarity, applied log transforms and differencing, checked ACF and PACF plots, and compared models.
   - ARIMA(1,1,1), chosen by grid search for the lowest RMSE and MAE, captured the general trend but missed the largest peaks.
   - SARIMA(2,1,1)x(1,1,1,12) had the lowest RMSE of the models tested, at 163,732,286.61.

## Key findings

- **Agencies:** The NYPD issued the most certifications, with more than 911,000. The NYC Transit Authority, HRA/Department of Social Services, and the Fire Department followed.
- **Validity:** The average certification validity period was about 32.25 days. Validity varied widely by job title, from 10 to 14 days for Photographer to 163 days for Automobile Body Worker.
- **Seasonality:** Certification volume peaked at certain times of year, especially January. This likely reflects the start of the fiscal year and post-graduation recruiting.
- **Forecasting:** SARIMA beat ARIMA, but both models still struggle with sharp spikes. Forecasts need refinement before they can support planning decisions.

## Files

| Path | Contents |
|---|---|
| `notebooks/NYC_Certification_Analysis.ipynb` | Cleaning, exploration, and ARIMA/SARIMA modeling |
| `report/NYC_Certification_Analysis_Report.docx` | Full written report |
| `data/Civil_Service_List_Sample.csv` | 1,000-row preview of the dataset, without candidate names |
| `presentation/NYC_Certification_Analysis_Slides.pptx` | Final presentation slides |

## Team

Group 1: Jaswanthi Adla, Navya Sanniboina, Aryan Vijay Makavana, Yuvraj Hulsure.
