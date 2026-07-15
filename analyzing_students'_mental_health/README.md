# International Student Mental Health Analysis 🎓🧠

This repository contains a Jupyter Notebook that explores the impact of studying abroad on students' mental health. Using PostgreSQL, this project analyzes survey data collected in 2018 by a Japanese international university to determine how the length of stay for international students correlates with depression, social connectedness, and acculturative stress.

---

## 📌 Background

A study published in 2019 showed that international students face a higher risk of mental health difficulties compared to the general population. It identified **social connectedness** (belonging to a social group) and **acculturative stress** (stress from adapting to a new culture) as key predictors of depression. 

The goal of this analysis is to explore the dataset using SQL to see if the **length of stay** (`stay`) is a contributing factor to these three mental health indicators.

---

## 📊 The Dataset

The notebook interacts with a `students` database table containing diagnostic scores and demographic information. The key fields utilized in this analysis include:

| Field Name | Description |
| :--- | :--- |
| `inter_dom` | Type of student (International or Domestic) |
| `japanese_cate` | Japanese language proficiency |
| `english_cate` | English language proficiency |
| `academic` | Current academic level (undergraduate or graduate) |
| `age` | Current age of student |
| `stay` | Current length of stay in years |
| `todep` | Total score of depression (measured via the PHQ-9 test) |
| `tosc` | Total score of social connectedness (measured via the SCS test) |
| `toas` | Total score of acculturative stress (measured via the ASISS test) |

---

## 🔍 Objectives & Tasks

The primary objective is to write a SQL query that aggregates the diagnostic scores of international students to examine the effects of their length of stay.

### Tasks to Complete:
1. Filter the dataset to focus exclusively on international students (`inter_dom = 'Inter'`) where the length of stay is known (`stay IS NOT NULL`).
2. Group the results by the length of stay (`stay`) and order them in descending order.
3. Count the number of international students for each specific length of stay.
4. Calculate the average score for depression (`todep`), rounded to 2 decimal places.
5. Calculate the average score for social connectedness (`tosc`), rounded to 2 decimal places.
6. Calculate the average score for acculturative stress (`toas`), rounded to 2 decimal places.

---

## 🛠️ Requirements & Setup

To run this notebook, you need:
* A Jupyter Notebook environment configured with a SQL kernel (such as PostgreSQL).
* Access to the `students` database table.

### How to Run
1. Open the Jupyter Notebook (`notebook.ipynb`) in your preferred development environment (such as VS Code, DataLab, or Jupyter).
2. Ensure your PostgreSQL connection is properly active and linked to the dataset.
3. Complete the required SQL queries to analyze the statistical impact of student stays.