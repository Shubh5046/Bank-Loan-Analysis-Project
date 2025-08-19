# Bank Loan Analysis Project

## Table of Contents
- [Project Overview](#project-overview)
- [Domain Knowledge: Understanding Bank Loans](#domain-knowledge-understanding-bank-loans)
- [Data Dictionary](#data-dictionary)
- [Objectives of the Analysis](#objectives-of-the-analysis)
- [Methodology](#methodology)
- [Getting Started](#getting-started)
- [License](#license)

## Project Overview

This project involves a comprehensive analysis of bank loan data. The primary goal is to derive actionable insights that can help in risk assessment, decision-making, and portfolio management. By analyzing various borrower attributes and loan characteristics, this project aims to understand the key factors influencing loan status and profitability.

Bank loans are a fundamental financial instrument for individuals and businesses. A thorough understanding of the associated terms and responsibilities is crucial for borrowers. This analysis leverages data collected through loan applications, credit reports, and internal bank records to build a data-driven understanding of lending patterns and risks.

## Domain Knowledge: Understanding Bank Loans

The process of granting a loan involves several key stages, from the initial application to ongoing monitoring. This analysis is grounded in an understanding of this lifecycle.

### The Loan Granting Process
1.  **Loan Application**: A customer submits a loan application.
2.  **Application Review & Document Collection**: The lending institution reviews the application and gathers necessary documents like income statements and credit reports.
3.  **Verification**: This includes identity, income, and employment verification to ensure the applicant's credibility.
4.  **Credit Check**: The applicant's credit history and score are assessed to evaluate their creditworthiness.
5.  **Debt-to-Income (DTI) Ratio Check**: The DTI is calculated to gauge the applicant's capacity to repay the loan.
6.  **Risk Assessment**: An overall risk assessment is conducted based on the applicant's profile and loan purpose.
7.  **Approval/Denial**: A decision is made to approve or deny the loan, along with determining the terms if approved.
8.  **Disbursement & Repayment**: Funds are disbursed upon signing the loan agreement, and the borrower begins repayment.
9.  **Ongoing Monitoring**: The loan is monitored throughout its term for payments and any signs of delinquency.

## Data Dictionary

The dataset used in this analysis contains the following fields:

| Field | Description |
| :--- | :--- |
| **Loan ID** | A unique identifier for each loan. |
| **Address State** | The borrower's state, used for assessing regional risk. |
| **Employee Length** | The borrower's employment duration in years, indicating job stability. |
| **Employee Title** | The borrower's job title, helping to understand their income source. |
| **Grade** | A risk classification assigned to the loan. Higher grades indicate lower risk. |
| **Sub Grade** | A more granular risk classification within a grade. |
| **Home Ownership** | The borrower's housing status (e.g., Own, Rent, Mortgage). |
| **Issue Date** | The date the loan was originated. |
| **Last Credit Pull Date** | The date the borrower's credit report was last accessed. |
| **Last Payment Date** | The date of the most recent loan payment. |
| **Loan Status** | The current status of the loan (e.g., Fully Paid, Current, Default). |
| **Next Payment Date** | The estimated date of the next loan payment. |
| **Purpose** | The stated reason for the loan (e.g., debt consolidation, credit card). |
| **Term** | The duration of the loan in months. |
| **Verification Status** | Indicates if the borrower's financial information has been verified. |
| **Annual Income** | The borrower's total annual income. |
| **DTI (Debt-to-Income Ratio)** | The ratio of the borrower's total monthly debt payments to their gross monthly income. |
| **Instalment** | The fixed monthly payment amount for the loan. |
| **Interest Rate** | The annual interest rate on the loan. |
| **Loan Amount** | The total amount of money borrowed. |

## Objectives of the Analysis

This project aims to answer several key business questions:

* **Risk Assessment**: Identify the key drivers of loan defaults to improve risk prediction models.
* **Portfolio Management**: Analyze the performance of different loan grades and purposes to optimize the loan portfolio.
* **Fraud Detection**: Uncover unusual patterns in the data that could indicate fraudulent applications.
* **Customer Insights**: Understand the characteristics of different borrower segments to tailor financial products.
* **Profitability Analysis**: Assess the profitability of different loan types and interest rate structures.

## Methodology

The analysis will be conducted using Python and popular data science libraries such as Pandas, NumPy, Matplotlib, and Seaborn. The primary steps will include:

1.  **Data Cleaning and Preprocessing**: Handling missing values, correcting data types, and preparing the data for analysis.
2.  **Exploratory Data Analysis (EDA)**: Using summary statistics and visualizations to explore the relationships between different variables and identify initial trends.
3.  **Feature Engineering**: Creating new features from existing ones to improve insights and model performance.
4.  **Data Visualization**: Creating insightful plots and dashboards to communicate findings effectively.
5.  **Conclusion and Recommendations**: Summarizing the key findings and providing actionable recommendations for the business.

## Getting Started

To get a local copy of this project up and running, follow these simple steps.

### Prerequisites

You will need to have Python 3.x installed on your machine. You can install the required packages using pip:
```sh
pip install -r requirements.txt
```

### Installation

1.  Clone the repo
    ```sh
    git clone [https://github.com/your_username/your_project_repository.git](https://github.com/your_username/your_project_repository.git)
    ```
2.  Navigate to the project directory
    ```sh
    cd your_project_repository
    ```
3.  Open the Jupyter Notebooks in the `notebooks/` directory to explore the analysis.

