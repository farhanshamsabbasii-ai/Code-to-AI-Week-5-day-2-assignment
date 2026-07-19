# Restaurant Tipping Analysis

An analysis of **244 restaurant bills** to understand who tips better, when customers tip the most, and which days generate the highest revenue.

This project was completed as part of the **Code to AI – Python & Data Science (Week 5, Day 2)** course.

---

## Objective

The restaurant owner wanted answers to one important question:

> **"Who tips well, and when? I want to know where my money actually comes from."**

Using Python and Pandas, this project analyzes customer tipping behavior and restaurant revenue to provide data-driven insights.

---

## Dataset

The project uses the **`tips`** dataset from Seaborn, containing **244 restaurant bills**.

Each record includes:

- Total bill amount
- Tip amount
- Tip percentage (created during analysis)
- Customer sex
- Smoker / Non-smoker
- Day of the week
- Lunch or Dinner
- Party size

Dataset loaded using:

```python
import seaborn as sns
tips = sns.load_dataset("tips")
```

---

## Approach

The analysis was performed using **Pandas** by:

- Exploring the dataset using `.head()`, `.info()`, `.describe()`, and `.isna()`
- Creating a new **`tip_percent`** column to measure customer generosity fairly
- Filtering data using:
  - Boolean indexing
  - `.isin()`
  - `.between()`
- Grouping data with `groupby()`
- Summarizing statistics using `.agg()`
- Finding the highest and lowest tipping customers using:
  - `.nlargest()`
  - `.nsmallest()`

---

## Key Findings

- Weekend (Saturday and Sunday) had **163 bills**, making them the busiest days.
- **Single-person parties (size = 1)** had the highest median tip percentage of approximately **20.27%**.
- **Sunday Dinner** had the highest average total bill.
- **Saturday generated the highest total revenue** among all days.
- Tip percentage was generally similar across different days of the week, showing only small differences.
- Lunch and Dinner customers showed only a slight difference in tipping percentage.

---

## Recommendation

The restaurant should continue focusing on busy weekend service, especially **Saturday**, since it generates the highest revenue.

Maintaining excellent service for both small and large parties can help encourage higher tip percentages and improve overall customer satisfaction.

---

## Limitation

This dataset only contains billing information.

It cannot explain **why** customers tipped a certain amount, such as service quality, customer satisfaction, special occasions, or staff performance.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Seaborn
- Google Colab


---

## How to Run

1. Clone this repository.

```bash
git clone https://github.com/your-username/tips-analysis-pandas.git
```

2. Open the notebook in **Google Colab** or **Jupyter Notebook**.
3. Install the required libraries if needed.

```bash
pip install pandas numpy seaborn
```

4. Run all notebook cells.

---

## Author

**Farhan Ali**
