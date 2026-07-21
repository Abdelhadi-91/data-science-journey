# Analyzing NYC Public School SAT Performance

Every year, American high school students take the SAT, a standardized test intended to measure literacy, numeracy, and writing skills. The test consists of three main sections: **Math**, **Reading**, and **Writing**, each with a maximum score of **800 points**.

Analyzing high school SAT performance provides key insights for educational stakeholders, policymakers, researchers, and families considering high school options.

---

## Dataset Summary

The dataset used for this project is stored in `schools.csv` and contains the following key attributes:

| Column Name | Description |
| :--- | :--- |
| `school_name` | Name of the NYC public high school |
| `borough` | NYC borough where the school is located |
| `building_code` | Code for the physical school building |
| `average_math` | Average math SAT score for the school |
| `average_reading` | Average reading SAT score for the school |
| `average_writing` | Average writing SAT score for the school |
| `percent_tested` | Percentage of graduating seniors who took the SAT |

---

## Project Objectives

This analysis addresses three key questions regarding NYC public school test performance:

### 1. High-Performing Math Schools
* **Goal:** Identify schools with exceptional performance in the Math section.
* **Criteria:** Average math score must be at least **80% of the maximum possible score** (80% of 800 = **640**).
* **Expected Output:** A pandas DataFrame named `best_math_schools` containing:
  * `school_name`
  * `average_math`
  * Ordered by `average_math` in descending order.

---

### 2. Top 10 Performing Schools Overall
* **Goal:** Find the top 10 performing schools across all sections combined.
* **Criteria:** Calculate the total combined SAT score (`total_SAT = average_math + average_reading + average_writing`).
* **Expected Output:** A pandas DataFrame named `top_10_schools` containing:
  * `school_name`
  * `total_SAT`
  * Ordered by `total_SAT` in descending order, displaying only the top 10 schools.

---

### 3. Borough SAT Score Variability
* **Goal:** Determine which single NYC borough displays the highest standard deviation in combined SAT scores.
* **Expected Output:** A pandas DataFrame named `largest_std_dev` containing **one row** with the following metrics (rounded to two decimal places):
  * `borough`: Name of the borough with the highest standard deviation.
  * `num_schools`: Total count of schools in that borough.
  * `average_SAT`: Mean `total_SAT` score across schools in that borough.
  * `std_SAT`: Standard deviation of `total_SAT` scores across schools in that borough.