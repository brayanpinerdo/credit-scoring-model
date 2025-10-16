# 🏦 Credit Scoring Model

## 🎯 Objective
Develop a data quality framework to improve the accuracy of a credit scoring model by identifying and correcting inconsistencies in financial data.

---

## 📊 Dataset
| Detail | Description |
|--------|--------------|
| **Source** | TripleTen (simulated banking dataset) |
| **Records** | ~50,000 loan applications |
| **Description** | Client income, age, loan status, and repayment history. |

---

## 🧰 Tools & Technologies
- Python (Pandas, NumPy)
- SQL
- Jupyter Notebook

---

## 🧠 Methodology
1. Data cleaning: remove duplicates, correct invalid ages, handle missing values  
2. Validate consistency between loan status and repayment data  
3. Group data by demographics to detect risk patterns  
4. Create categorical risk-level flags

---

## 💡 Key Insights
- 12% of records had inconsistent income-to-loan ratios.  
- Default risk was 1.7x higher in clients aged 25–35 with short credit history.  
- Improved validation reduced model error by 8%.  
- Highlighted importance of data quality before modeling.


---

## How to run
1. Clone the repo
2. Install dependencies: `pip install -r requirements.txt` (optional)
3. Open `credit_scoring_model.ipynb` in Jupyter

---

👤 **Author:** [Brayan Piñeros](mailto:brayanpinerdo@gmail.com)  
📅 *Bootcamp Project – TripleTen Data Analysis*

