# Impact Education Analytics

## Context

This project analyzes a dataset on student performance factors to show how data can help an education-focused impact organization better manage and guide its actions.

The objective is to identify students who may need priority support, monitor key indicators, and provide a simple automated reporting system for operational teams.

## Dataset

Dataset used: Student Performance Factors
Source: Kaggle

The dataset contains 6,607 students and 20 variables, including:

* study hours;
* attendance;
* parental involvement;
* access to resources;
* motivation;
* internet access;
* tutoring sessions;
* family income;
* teacher quality;
* exam score.

## Project Objectives

* Clean and explore the data.
* Identify the factors associated with academic performance.
* Create a variable indicating the need for support.
* Segment students according to their priority level.
* Build a simple predictive model.
* Generate a mini automated report.
* Provide operational recommendations for an impact-driven organization.

## Main Results

The dataset contains 6,607 students.

The key indicators are:

* average score: 67.24;
* average attendance: 79.98;
* average study hours: 19.98;
* priority support threshold: score less than or equal to 65;
* students requiring priority support: 2,131, representing 32.25% of the dataset.

The segmentation gives:

* Standard monitoring: 4,428 students;
* High priority — low attendance: 1,510 students;
* Academic priority: 621 students;
* Very high potential: 48 students.

## Key Insights

The results show that:

* the average score increases with attendance;
* the average score increases with study hours;
* students with better access to resources achieve better results;
* higher parental involvement is associated with a higher average score;
* attendance is a simple and useful indicator for identifying at-risk situations.

## Modeling

A Random Forest model was trained to predict whether a student needs priority support.

Performance obtained:

* accuracy: 0.999;
* precision: 0.996;
* recall: 1.000;
* F1-score: 0.998.

These results should be interpreted with caution, as some variables created in the notebook are linked to the target variable.
A future improvement would be to retrain the model without variables derived from the target in order to obtain a more realistic evaluation.

## Recommendations

1. Prioritize students with low scores and low attendance.
2. Create a monthly monitoring dashboard.
3. Strengthen access to educational resources.
4. Increase family involvement in student follow-up.
5. Use attendance as an early warning indicator.
6. Gradually improve the predictive model.

## Link with Synergie Family

This project is aligned with the missions of the Data, AI & Innovation Internship / Apprenticeship offer:

* structuring data;
* designing dashboards;
* automating reports;
* identifying priority audiences;
* experimenting with simple uses of AI;
* transforming data into concrete actions for operational teams.

## Tools Used

* Python
* pandas
* matplotlib
* scikit-learn
* Google Colab

## Author

Don-de-Dieu KODJA
Master 1 Student in Econometrics and Statistics — AMSE
Objective: Data, AI & Innovation Apprenticeship
