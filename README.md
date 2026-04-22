# 🚀 Space Missions Analysis (1957–2015)

## 📌 Overview

This project explores global space mission data from 1957 to 2015, covering the evolution of space exploration from the early Space Race era to the rise of modern private space companies.

The dataset includes information on:

* Launch organisations
* Mission outcomes (success/failure)
* Launch costs
* Launch locations and countries

---

## 🎯 Objectives

The goal of this project is to answer key questions such as:

* Which countries and organisations dominated space launches?
* How has mission reliability changed over time?
* How have launch costs evolved?
* What was the impact of the Cold War on space activity?

---

## 🧹 Data Cleaning

The dataset required several preprocessing steps:

* Removed unnecessary columns (junk/index columns)
* Handled missing values (especially in the `Price` column)
* Converted `Date` to datetime format
* Extracted useful features such as **Year** and **Month**

> ⚠️ Note: A large portion of price data is missing, which may affect financial analysis.

---

## 📊 Key Analyses & Insights

### 🚀 Launch Trends Over Time

* Rapid increase in launches during the Cold War
* Decline after the collapse of the Soviet Union (1991)
* Gradual growth in modern years

---

### 🌍 Global Distribution of Launches

* USA and USSR (Russian Federation) dominate global launches
* Few countries account for the majority of missions

---

### 🏢 Launches by Organisation

* Soviet organisations (e.g., RVSN USSR) dominated early decades
* Government agencies led space activity historically
* Private companies emerge in later years

---

### ⚙️ Mission Success vs Failure

* Majority of missions are successful
* Early years show higher failure rates
* Reliability improves significantly over time

---

### 📉 Failure Rate Over Time

* Failure percentage decreases steadily
* Indicates strong improvements in aerospace engineering and testing

---

### 💰 Launch Cost Analysis

* Average launch cost increases over time
* High variability due to limited data
* Modern innovations aim to reduce costs

---

### 📅 Monthly Launch Trends

* No strong seasonal pattern observed
* Launches depend more on mission readiness than time of year

---

### ⚔️ Cold War Space Race (USA vs USSR)

* USSR initially dominated launch frequency
* USA rapidly caught up
* Intense competition drove rapid advancements in space technology

---

## 🛠️ Tech Stack

* Python
* Pandas
* Matplotlib
* Plotly
* Jupyter Notebook


---

## 🚀 How to Run

1. Clone the repository:

```
git clone https://github.com/Satyajeet-Banerjee/space-missions-analysis.git
```

2. Open the notebook:

```
jupyter notebook
```

3. Run all cells


## 🏁 Conclusion

This analysis highlights how space exploration has evolved over time:

* The Cold War significantly accelerated space missions
* Early dominance by the USSR shifted toward the USA
* Mission reliability has improved drastically
* The industry is transitioning from government-led to private-sector-driven

---

## 🙌 Acknowledgements

Dataset sourced from nextspaceflight.com

---

## ⭐ If you found this project useful, consider giving it a star!
