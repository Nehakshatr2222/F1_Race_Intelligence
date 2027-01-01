# F1 Race Intelligence | Python Data Analytics & Strategic Insights

### From Racing Data to Data-Driven Decisions

A Python-based data analytics project exploring Formula 1 racing performance through exploratory data analysis, data visualization, and strategic business insights.

This project demonstrates how raw racing data can be transformed into meaningful visualizations, performance observations, and actionable recommendations.

---

## Project Overview

In Formula 1, every second matters.

From qualifying performance and pit stop efficiency to driver consistency and race strategy, multiple factors influence a team's competitive performance.

But analyzing individual statistics is not enough.

The real challenge is understanding how different performance indicators connect and what they reveal about a team's strengths, weaknesses, and opportunities for improvement.

This project explores a fictional Formula 1 racing dataset covering the 2022–2025 seasons.

The analysis focuses on Scuderia Rossa, a fictional racing team, and compares its performance with competing teams.

Using Python, Pandas, and Matplotlib, I explored racing data, identified performance trends, developed visualizations, and translated analytical findings into a strategic performance report.

The objective was to move beyond descriptive analysis and demonstrate how data storytelling can support informed decision-making.

---

## Google Colab Notebook

Explore the F1 Race Intelligence project through its Google Colab notebook.

The notebook provides access to the project's analysis and Python implementation.

**[Open F1 Race Intelligence in Google Colab](https://colab.research.google.com/drive/1E-m_JtZfpdShpBpMK13TStTKhmhk3PTh)**


## Project Objectives

The primary objectives of this project were to:

1. Analyze constructors' championship performance across seasons.
2. Evaluate improvements in pit stop efficiency.
3. Compare qualifying performance with race wins.
4. Identify circuit types where the team performs best.
5. Examine driver performance in wet-weather conditions.
6. Investigate race retirements and reliability concerns.
7. Evaluate racecraft through positions gained.
8. Compare individual driver contributions.
9. Translate analytical observations into business insights.
10. Develop strategic recommendations based on the findings.

---

## Tools & Technologies

| Technology | Purpose |
|------------|---------|
| Python | Data analysis and processing |
| Pandas | Data manipulation and aggregation |
| Matplotlib | Data visualization |
| Google Colab | Python notebook environment |
| Excel | Dataset storage |
| PDF | Reporting and documentation |

---

## Dataset Overview

The project uses a fictional Formula 1 racing dataset covering four seasons:

**2022, 2023, 2024, and 2025**

The dataset contains race-level information related to:

- Teams and drivers
- Race results
- Championship points
- Starting and finishing positions
- Pit stop performance
- Circuit characteristics
- Weather conditions
- Driver performance
- Race retirements
- Overtaking and position recovery

### Important Dataset Disclaimer

This project uses fictional racing teams, drivers, and performance data.

Names such as Scuderia Rossa, Azure Bull Racing, Luca Moretti, and Adrian Costa are used within the fictional dataset.

The analysis is intended exclusively for educational purposes, analytical practice, and portfolio demonstration.

The results should not be interpreted as actual Formula 1 championship statistics or official team performance records.

---

## Analytical Workflow

The project followed five major stages.

### 1. Data Exploration

The initial stage focused on understanding the dataset.

Activities included:

- Inspecting dataset dimensions
- Reviewing column names and data types
- Exploring summary statistics
- Identifying categorical variables
- Understanding race and driver performance indicators

### 2. Data Preparation

The dataset was reviewed for consistency and suitability for analysis.

Relevant fields included:

- Season
- Team
- Driver
- Points
- Grid_Position
- Finish_Position
- Avg_Pit_Stop_Sec
- Circuit_Type
- Weather
- Positions_Gained
- Status

### 3. Exploratory Data Analysis

Using Pandas, the dataset was grouped and aggregated to identify trends across seasons, teams, drivers, and race conditions.

### 4. Data Visualization

Matplotlib was used to develop racing-themed visualizations.

A consistent visual style was maintained using:

- Red for Scuderia Rossa
- Yellow for secondary driver comparisons
- Grey for competing teams
- Dark chart backgrounds

### 5. Strategic Reporting

The final stage focused on translating analytical observations into business insights.

The findings were organized into a Strategic Performance Report containing:

- Business insights and observations
- Potential explanations
- Suggested analytical tests
- Executive briefing
- Strategic recommendations

---

# Key Analysis & Findings

## 1. Constructors' Championship Performance

### Business Question

How has Scuderia Rossa's championship performance changed across seasons?

### Key Finding

Scuderia Rossa improved from 440 championship points in 2023 to 652 points in 2025.

### Business Insight

The improvement indicates stronger competitive performance across the analyzed period.

However, further investigation is required to determine which factors contributed most significantly to this improvement.

---

## 2. Pit Stop Efficiency

### Business Question

Has the team's pit stop performance improved over time?

### Key Finding

Median pit stop times decreased consistently:

| Season | Median Pit Stop |
|--------|-----------------|
| 2022 | 3.06 seconds |
| 2023 | 2.89 seconds |
| 2024 | 2.58 seconds |
| 2025 | 2.36 seconds |

### Business Insight

The improvement of 0.70 seconds between 2022 and 2025 demonstrates a positive operational performance trend.

Faster pit stops may help protect track position and improve race strategy execution.

---

## 3. Qualifying Performance vs Race Wins

### Business Question

How effectively does Scuderia Rossa translate qualifying performance into race victories?

### Key Finding

In 2025, the team recorded:

- 12 pole positions
- 8 race wins

### Business Insight

The difference between qualifying results and race wins suggests an opportunity to investigate race-day performance.

Potential areas for further analysis include:

- Tyre degradation
- Race strategy
- Race pace
- Reliability
- Track conditions

Note: Pole and win totals alone do not establish the actual pole-to-win conversion rate. Race-level matching is required.

---

## 4. Circuit Performance Analysis

### Business Question

Which circuit characteristics are associated with stronger team performance?

### Key Finding

Average points by circuit group:

| Circuit Group | Average Points |
|---------------|----------------|
| High-speed | 15.19 |
| Street | 10.33 |

### Business Insight

Scuderia Rossa demonstrated stronger average scoring performance on high-speed circuits.

This difference suggests that circuit characteristics may influence competitive performance.

Further analysis could examine aerodynamic configurations, top speed, and low-speed corner performance.

---

## 5. Wet-Weather Driver Performance

### Business Question

Which drivers perform most effectively in wet or mixed weather conditions?

### Key Finding

Luca Moretti ranked second in the analyzed wet-weather driver comparison.

His average was:

**14.08 points per race**

### Business Insight

Wet-weather performance may provide a competitive advantage when changing conditions increase the importance of driver adaptability.

---

## 6. Reliability Analysis

### Business Question

What factors contributed to race retirements?

### Key Finding

Scuderia Rossa recorded nine retirements between 2022 and 2025.

| Retirement Reason | Count |
|-------------------|-------|
| Collision | 4 |
| Hydraulics | 2 |
| Mechanical | 1 |
| Power Unit | 2 |

### Business Insight

Reliability-related retirements represent potential opportunities for operational and engineering improvements.

---

## 7. Racecraft & Position Recovery

### Business Question

Does Scuderia Rossa gain or lose positions during races?

### Key Finding

In 2025, the team recorded an average position gain of:

**+0.10 positions per finished race**

This represented an improvement after three seasons of negative averages.

### Business Insight

The positive result suggests improved race-position recovery.

However, comparisons with competing teams indicate that further improvement remains possible.

---

## 8. Driver Performance Comparison

### Business Question

How do the team's two drivers contribute to overall performance?

### Key Finding

In 2025:

| Metric | Luca Moretti | Adrian Costa |
|--------|--------------|--------------|
| Championship Points | 373 | 279 |
| Podiums | 16 | 11 |

### Business Insight

Luca Moretti demonstrated stronger overall results.

The 94-point difference highlights an opportunity to investigate performance consistency and identify areas where additional driver support may improve team results.

---

# Strategic Recommendations

Based on the analysis, three recommendations were developed.

### 1. Improve Street-Circuit Performance

Investigate high-downforce aerodynamic configurations and low-speed handling characteristics.

### 2. Strengthen Race-Day Performance

Analyze tyre management, race strategy, and race-trim setups to understand the difference between qualifying results and race outcomes.

### 3. Support Driver Development

Use simulator sessions, race reviews, and performance comparisons to identify opportunities for improving driver consistency.

These recommendations are analytical proposals rather than confirmed solutions.

---

## Project Deliverables

This repository contains the following project materials:

### Python Notebook

`F1_Race_Intelligence_Data_Story.ipynb`

Contains the Python-based data exploration, analysis, and visualizations.

### Data Visualization PDF

`F1_Race_Intelligence_Charts.pdf`

Contains selected visualizations illustrating key performance trends.

### Strategic Performance Report

`Scuderia_Rossa_Strategic_Performance_Report.pdf`

Contains business insights, potential explanations, an executive briefing, and recommendations.

### Dataset

`data/F1_Race_Intelligence_Dataset.xlsx`

Contains the fictional racing dataset used for the analysis.

---

## Key Learnings

This project strengthened my understanding of:

- Exploratory data analysis using Python
- Data manipulation with Pandas
- Data visualization using Matplotlib
- Identifying trends across multiple variables
- Comparing performance indicators
- Translating observations into business insights
- Developing evidence-based hypotheses
- Communicating analytical findings
- Preparing strategic recommendations

Most importantly, it reinforced that effective data analysis extends beyond creating charts.

The real value comes from understanding what the data reveals, identifying meaningful questions, and communicating insights that support decisions.

---

## Future Improvements

Potential future enhancements include:

- Interactive dashboards using Power BI
- Advanced driver performance comparisons
- Race strategy analysis
- Statistical evaluation of performance differences
- Predictive modeling for race outcomes
- Automated reporting workflows

---

## About Me

**Neha Kshatriya**

Aspiring Data Analyst | Electronics & Telecommunication Engineering

Interested in transforming data into meaningful insights through Python, SQL, Excel, Power BI, and data visualization.

I enjoy exploring datasets, solving analytical problems, and documenting my learning through practical projects.

### Connect With Me

**Linkedin:** https://linkedin.com/in/neha-kshatriya-872183317

---

## Disclaimer

This is an independent educational and portfolio project based on fictional Formula 1 racing data.

All team names, driver names, championship results, and performance figures belong to the fictional dataset.

This project is not affiliated with, endorsed by, or associated with Formula 1, the FIA, or any official racing team.

---

**From Data to Decisions: Exploring the Story Behind Racing Performance.**
