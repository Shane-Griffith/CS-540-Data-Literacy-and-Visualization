Overview

This repository contains graduate-level coursework, programming assignments, data analysis projects, and visualizations completed throughout CS-540: Data Literacy and Visualization.

The primary focus of this course is the application of data science principles to transform raw data into meaningful, actionable insights. Projects demonstrate the integration of statistical analysis, data preprocessing, exploratory data analysis, explanatory data analysis, and effective visual communication.

This repository serves as both an academic record and a technical portfolio demonstrating my ability to analyze complex datasets, identify meaningful relationships, and communicate findings to technical and nontechnical stakeholders.

Core Competencies

Data collection, cleaning, and preprocessing

Exploratory data analysis (EDA)

Explanatory data analysis

Statistical analysis and interpretation

Data normalization and transformation

Data integration and blending

Dimensionality reduction

Clustering and pattern recognition

Static, interactive, and animated visualizations

Data-driven storytelling

Stakeholder-focused communication

Reproducible computational analysis

Ethical and responsible data interpretation

Technologies and Libraries

Technology

Application

Python

Data processing and analysis

Jupyter Notebook

Interactive development and documentation

Pandas

Data manipulation and preprocessing

NumPy

Numerical computation

Matplotlib

Statistical and static visualizations

Seaborn

Exploratory and statistical visualizations

Plotly

Interactive visualizations

Scikit-learn

Data transformation and analytical techniques

Statsmodels

Statistical analysis and datasets

Featured Projects

Higher Education Data Analysis

Module Five — Advanced Data Visualization

Explores higher education field-of-study data using preprocessing, dimensionality reduction, clustering, and advanced visualization techniques.

Key techniques include:

Principal component analysis (PCA)

Hierarchical clustering and dendrograms

Cluster distribution analysis

Feature importance visualization

Trend and relationship analysis

Heatmaps and scatterplots

COVID-19 Data Visualization

Module Six — Interactive and Animated Visualizations

Analyzes publicly available COVID-19 mortality data from Our World in Data to investigate trends and demonstrate different approaches to visual communication.

Key techniques include:

Time-series data analysis

Data cleaning and scaling

Static visualizations

Interactive visualizations using Plotly

Animated visualizations using Matplotlib

Public Transportation Ridership Analysis

Module Seven — Data Storytelling and Stakeholder Communication

Investigates public transportation utilization across three Washington State transportation agencies:

King County

Spokane Transit Authority

City of Longview

The analysis examines annual ridership, transportation modes, population-adjusted utilization, and operational costs.

Transportation Agency

Annual Ridership

Trips per Capita

King County

78.9 million

33.6

Spokane Transit Authority

9.4 million

20.0

City of Longview

274,494

4.5

This project emphasizes the importance of data normalization when comparing organizations of different sizes. Visualizations support informed decision-making among transportation planners, policymakers, nonprofit organizations, and community advocates.

U.S. Economic Performance and Atmospheric CO₂

Module Nine — Final Course Project

Investigates the relationship between United States economic performance and atmospheric carbon dioxide concentrations between 1960 and 2001.

The project integrates real gross domestic product (GDP) data with atmospheric CO₂ measurements from Mauna Loa to explore long-term trends and relationships between economic growth and atmospheric carbon concentrations.

Key components include:

Integration of independent datasets

Temporal alignment and annual aggregation

Data validation

Longitudinal trend analysis

Year-over-year change analysis

Correlation analysis

Audience-specific data storytelling

The analysis encompasses 42 years of historical observations and 41 paired annual changes.

Although both GDP and atmospheric CO₂ increased over the observed period, the correlation between their annual changes was approximately 0.09, indicating a weak linear relationship. This finding demonstrates the importance of distinguishing long-term trends from short-term relationships and avoiding unsupported causal conclusions.

Repository Structure

CS-540-Data-Literacy-and-Visualization/
├── README.md
├── requirements.txt
├── coursework/
│   ├── module-01/
│   ├── module-02/
│   ├── module-03/
│   ├── module-04/
│   ├── module-05/
│   ├── module-06/
│   └── module-07/
├── final-project/
│   ├── notebooks/
│   ├── data/
│   ├── visualizations/
│   └── reports/
├── datasets/
├── visualizations/
└── reflections/

Analytical Methodology

The projects throughout this repository follow a structured data analysis workflow:

flowchart TD
    A[Data Collection] --> B[Data Cleaning and Preprocessing]
    B --> C[Data Integration and Transformation]
    C --> D[Exploratory Data Analysis]
    D --> E[Statistical Analysis]
    E --> F[Data Visualization]
    F --> G[Explanatory Data Analysis]
    G --> H[Data-Driven Storytelling]
    H --> I[Actionable Insights]

This methodology emphasizes data integrity, analytical accuracy, reproducibility, and effective communication.

Getting Started

Prerequisites

Python 3

pip

Jupyter Notebook or JupyterLab

Git

Installation

Clone the repository:

git clone https://github.com/YOUR_USERNAME/CS-540-Data-Literacy-and-Visualization.git

Navigate to the repository:

cd CS-540-Data-Literacy-and-Visualization

Create a virtual environment:

python -m venv .venv

Activate the virtual environment:

Windows

.\.venv\Scripts\Activate.ps1

Linux/macOS

source .venv/bin/activate

Install the required dependencies:

pip install -r requirements.txt

Launch JupyterLab:

jupyter lab

Data Sources

Projects throughout this repository utilize publicly available datasets from reputable sources, including:

Our World in Data

Federal Transit Administration — National Transit Database

U.S. Department of Education — College Scorecard

Statsmodels — Statistical Datasets

Professional Applications

As an embedded systems software engineer working in advanced aerospace research and development, I recognize the importance of transforming complex technical data into meaningful engineering insights.

The analytical techniques developed throughout this course have applications across numerous engineering disciplines, including:

Aircraft telemetry analysis

Embedded system performance evaluation

Hardware and software integration testing

System health monitoring

Anomaly detection

Engineering test data visualization

Requirements verification and validation

Data-driven engineering decision-making

These competencies complement my background in embedded software development, real-time systems, and aerospace engineering.

Key Takeaways

One of the most significant lessons from this course is that effective data analysis extends beyond generating accurate calculations or visually appealing charts. It requires understanding the context of the data, recognizing potential biases, selecting appropriate analytical methods, and communicating findings in a manner that supports informed decision-making.

The projects in this repository demonstrate the importance of balancing technical rigor with accessible communication.

Academic Information

Course: CS-540 — Data Literacy and Visualization

Academic Level: Graduate

Degree Program: Master of Science in Computer Science

Semester: Fall 2026

Disclaimer

This repository contains academic work and independently developed analyses for educational and professional portfolio purposes. All datasets remain subject to their respective ownership and licensing requirements.

The contents of this repository are independent of my employer and do not contain proprietary, classified, or export-controlled information.
