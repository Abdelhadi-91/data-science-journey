# Netflix 1990s Movie Analysis 🎬🍿

What started in 1997 as a DVD rental service has since exploded into one of the largest entertainment and media companies in the world. This repository contains a Jupyter Notebook dedicated to performing an Exploratory Data Analysis (EDA) on Netflix data, specifically focusing on the golden decade of nostalgic cinema: **the 1990s**. 

This analysis was conducted for a fictional production company that specializes in nostalgic styles and wants to better understand movie trends from this iconic decade.

---

## 📊 The Dataset

The project utilizes a dataset named `netflix_data.csv`. Below is a detailed description of the columns included in the dataset:

| Column | Description |
| :--- | :--- |
| `show_id` | The ID of the show |
| `type` | Type of show (e.g., Movie, TV Show) |
| `title` | Title of the show |
| `director` | Director of the show |
| `cast` | Cast of the show |
| `country` | Country of origin |
| `date_added` | Date added to Netflix |
| `release_year` | Year of Netflix release |
| `duration` | Duration of the show in minutes |
| `description` | Description of the show |
| `genre` | Show genre |

---

## 🔍 Objectives & Key Findings

The notebook answers two primary research questions regarding 1990s movies on Netflix:

### 1. What was the most frequent movie duration in the 1990s?
* **Approach:** Filtered the dataset for records where `type` is "Movie" and the `release_year` falls between 1990 and 1999 (inclusive). A histogram was then plotted to visualize the distribution of these movie durations.
* **Finding:** The most frequent movie duration was approximately **100 minutes** (saved as the integer variable `duration`).

### 2. How many short action movies were released in the 1990s?
* **Approach:** A movie is classified as "short" if its duration is strictly less than 90 minutes. The 1990s movies were filtered down to the "Action" genre, and an iterative loop counted how many fell below this 90-minute threshold.
* **Finding:** There are exactly **7** short action movies from the 1990s in this dataset (saved as the integer variable `short_movie_count`).

---

## 🛠️ Requirements & Setup

To run this notebook locally, you need Python along with the following libraries:

* **Pandas** (for data loading and filtering)
* **Matplotlib** (for creating the duration histogram)

### How to Run
1. Clone this repository to your local machine.
2. Place the `netflix_data.csv` file in the same directory as the Jupyter notebook.
3. Open the notebook (`notebook.ipynb`) in your preferred development environment (such as Jupyter Notebook, VS Code, or DataLab) and execute the cells.