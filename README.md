# Data Science Salary Estimator: Project Overview

* Developed a tool that estimates data science salaries (MAE ~ $ 11K) to assist professionals in negotiating compensation packages.
* Scraped over 1000 job descriptions from Glassdoor using Python and Selenium.
* Engineered features from job description text to quantify the value placed on Python, Excel, AWS, and Spark.
* Optimized Linear, Lasso, and Random Forest Regressors using GridSearchCV to achieve the best model performance.
* Built a client-facing API using Flask for real-time salary estimation.

## Code and Resources Used
**Python Version:** 3.7
**Packages:** pandas, numpy, sklearn, matplotlib, seaborn, selenium, flask, json, pickle
**For Web Framework Requirements:** ```pip install -r requirements.txt```
**Scraper Reference:** https://github.com/arapfaik/scraping-glassdoor-selenium
**Scraper Tutorial:** https://towardsdatascience.com/selenium-tutorial-scraping-glassdoor-com-in-10-minutes-3d0915c6d905
**Flask Productionization:** https://towardsdatascience.com/productionize-a-machine-learning-model-with-flask-and-heroku-8201260503d2

## Project Walk-Through
A detailed video walkthrough of the project logic and implementation can be found here:
https://www.youtube.com/playlist?list=PL2zq7klxX5ASFejJj80ob9ZAnBHdz5O1t

## Web Scraping
The web scraper was configured to extract 1000 job postings from glassdoor.com. For each job, the following data points were collected:
* Job title
* Salary Estimate
* Job Description
* Rating
* Company
* Location
* Company Headquarters
* Company Size
* Company Founded Date
* Type of Ownership
* Industry
* Sector
* Revenue
* Competitors

## Data Cleaning
After scraping the data, I performed cleaning to ensure the dataset was ready for modeling. I implemented the following changes and feature engineering steps:

* Parsed numeric data out of salary strings
* Created columns for employer-provided salary and hourly wages
* Removed rows missing salary information
* Parsed rating out of company text
* Generated a new column for company state
* Added a column indicating if the job was located at the company's headquarters
* Transformed founded date into company age
* Created binary columns for key skills mentioned in descriptions:
    * Python
    * R
    * Excel
    * AWS
    * Spark
* Simplified job titles and categorized seniority
* Added a column for job description length

## EDA
I analyzed the distributions of the data and value counts for categorical variables. Below are highlights from the pivot table analysis.

![alt text](https://github.com/PlayingNumbers/ds_salary_proj/blob/master/salary_by_job_title.PNG "Salary by Position")
![alt text](https://github.com/PlayingNumbers/ds_salary_proj/blob/master/positions_by_state.png "Job Opportunities by State")
![alt text](https://github.com/PlayingNumbers/ds_salary_proj/blob/master/correlation_visual.png "Correlations")

## Model Building

First, I transformed the categorical variables into dummy variables. I also split the data into training and test sets with a test size of 20%.

I evaluated three different models using Mean Absolute Error (MAE). I chose MAE because it is easy to interpret and outliers are not particularly detrimental for this specific application.

The models tested were:
* Multiple Linear Regression - Baseline for the model
* Lasso Regression - Chosen to handle potential sparsity from categorical variables
* Random Forest - Selected for its ability to handle complex interactions and sparse data

## Model Performance
The Random Forest model outperformed the other approaches on the test and validation sets.
* Random Forest: MAE = 11.22
* Linear Regression: MAE = 18.86
* Ridge Regression: MAE = 19.67

## Productionization
In this step, I built a Flask API endpoint hosted on a local webserver. The API endpoint accepts requests containing a list of values from a job listing and returns an estimated salary based on the trained model.

## About the Maintainer
**Yashita Sandhu**
Social Media Analyst
Email: yashi28sandhu@gmail.com

Yashita is a Social Media Analyst with over 4 years of experience in driving data-driven insights, content performance, and audience engagement. With expertise in performance reporting and tools like Google Analytics and Excel, she maintains this project to bridge the gap between raw data and actionable career insights. Her work focuses on translating complex datasets into recommendations that strengthen brand visibility and professional growth.