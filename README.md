# Bitcoin Market Sentiment vs Trader Performance Analysis

## 📌 Project Overview
This project analyzes the relationship between **Bitcoin market sentiment (Fear & Greed Index)** and **historical trader performance**.  
The goal is to understand how market emotions impact trading behavior and profitability using real-world datasets.

---

## 📂 Datasets Used

### 1️⃣ Bitcoin Market Sentiment (Fear / Greed Index)
- **Description:** Represents overall market sentiment as either *Fear* or *Greed* on a daily basis.
- **Download Link:**  
  https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view?usp=sharing
- **Columns:**
  - `Date` – Date of sentiment record
  - `Classification` – Market sentiment (Fear / Greed)


---

### 2️⃣ Historical Trader Data (Hyperliquid)
- **Description:** Contains historical trading activity and performance metrics of traders.
- **Download Link:**  
  https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view?usp=sharing
- **Key Columns:**
  - `Account`
  - `Coin`
  - `Execution Price`
  - `Size Tokens`
  - `Size USD`
  - `Side`
  - `Timestamp`
  - `Start Position`
  - `Direction`
  - `Closed PnL`
  - `Fee`
  - `Trade ID`


⚠️ **Note:** Use the **download icon on the left side** of the Google Drive page to download the datasets.

---

## 🛠️ Project Workflow

### Step 1: Data Loading
- Both datasets are loaded into a Jupyter Notebook using **Pandas**.
- Date and timestamp columns are parsed into proper datetime format.

### Step 2: Data Quality Check
- Dataset dimensions were reviewed.
- Missing values were checked and handled.
- Column names were verified for consistency.

### Step 3: Data Preprocessing
- Dates from both datasets were standardized.
- Required columns were selected.
- Market sentiment data was prepared for merging.

### Step 4: Data Integration
- Trader data was merged with sentiment data using the **date field**.
- Each trade was mapped to the corresponding market sentiment (Fear or Greed).

### Step 5: Analysis
- Trader performance was analyzed under different sentiment conditions.
- Profitability (`Closed PnL`) was compared across Fear and Greed periods.
- Behavioral patterns were observed based on market emotion.

---

## 🧪 Tools & Libraries Used
- Python
- Pandas
- NumPy
- Jupyter Notebook
- Matplotlib / Seaborn (for visualization)

---

## ▶️ How to Run the Project

1. Download both datasets from the links provided above.
2. Place the datasets in the same directory as the Jupyter Notebook.
3. Open the notebook in Jupyter or VS Code.
4. Run the cells sequentially from top to bottom.
5. Review the outputs and visualizations for insights.

---

## 📊 Outcome
This project provides insights into how **market sentiment influences trader behavior and performance**, helping understand risk-taking patterns during Fear and Greed phases in the crypto market.

---

## 📎 Author
**Ayushi Sahu**  
Data Analyst | Data Science Enthusiast
ayushi123sa@gmail.com
