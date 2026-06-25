# Bellabeat Fitbit Data Analysis

## Project Overview

This project analyzes Fitbit fitness tracker data to uncover user activity, sleep, and lifestyle patterns. The analysis was conducted as a case study for Bellabeat, a wellness technology company, with the objective of generating actionable business insights that can support product development and marketing strategies.

---

## Business Task

Analyze Fitbit smart device usage data to identify trends in user behavior and provide data-driven recommendations that can help Bellabeat better understand customer habits and improve user engagement.

---

## Dataset

- Source: Fitbit Fitness Tracker Data (Kaggle)
- Records include:
  - Daily Activity
  - Sleep Activity
  - Minute-level Activity

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Workflow

### 1. Data Cleaning
- Checked for duplicate records
- Converted date columns into datetime format
- Merged datasets using user ID and date
- Checked for missing values and inconsistencies

### 2. Exploratory Data Analysis
- Daily step trends
- Sleep duration analysis
- Active vs sedentary behavior
- Weekday vs weekend activity
- User-level and day-level comparisons

### 3. Statistical Analysis
- Correlation between sleep duration and daily steps
- Correlation between sedentary time and activity
- User-level behavioral analysis
- Distribution analysis

### 4. Business Insights
- Identified differences in activity among users
- Examined relationship between sleep and physical activity
- Generated recommendations for improving user engagement

---

## Key Findings

- User activity levels varied widely, showing different levels of engagement across Fitbit users.
- There was only a weak relationship between physical activity and sleep duration, both at the user level and day level.
- Most users spent more time in light-intensity activities than in moderate or vigorous activities.
- Users followed similar activity patterns on weekdays and weekends with a slight dip in weekends.
- Fewer users tracked their sleep than their daily activity, suggesting sleep tracking was less consistent.

---

## Business Recommendations

- Personalize activity goals so they match each user's fitness level.
- Keep less active users engaged with reminders and fun challenges.
- Encourage consistent sleep tracking by providing useful sleep insights.
- Reward consistency to help users build long-term healthy habits.
- Run weekend activity challenges to keep users engaged throughout the week.

---

## Repository Structure

bellabeat-fitbit-data-analysis/
│
├── data/
├── notebooks/
├── presentation/
├── images/
├── README.md
├── requirements.txt
└── .gitignore


---

## Future Improvements

- Build an interactive dashboard using Power BI or Tableau.
- Apply clustering techniques to segment users.
- Develop predictive models for activity behavior.
- Create automated reports for business stakeholders.

---

## Author

Trinita John
