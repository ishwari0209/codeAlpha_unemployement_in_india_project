# 📊 Unemployment Analysis in India

This project performs an in-depth **analysis of unemployment trends in India** using Python.  
It focuses on **data cleaning, exploratory data analysis (EDA), Covid-19 impact**, and presents results through an **interactive Streamlit dashboard**.

---

## 🎯 Project Objectives
- Analyze unemployment trends over time in India
- Study the impact of **Covid-19** on unemployment rates
- Compare unemployment across different regions and areas
- Identify **seasonal (monthly) patterns**
- Present insights using an interactive dashboard

---

## 🛠 Technologies Used
- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Streamlit**
- **Jupyter Notebook**
- **Git & GitHub**

---

## 📂 Project Structure
codeAlpha_unemployment_in_india_project/
│
├── data.ipynb # Data cleaning & analysis notebook
├── Unemployment_cleaned.csv # Cleaned dataset (permanent output)
├── Unemployment in India.csv # Original dataset
├── dash.py # Streamlit dashboard
└── README.md # Project documentation


---

## 📊 Dataset
- Source: Kaggle – *Unemployment in India*
- Contains data on:
  - Region
  - Date
  - Estimated Unemployment Rate
  - Estimated Employed
  - Labour Participation Rate
  - Area (Urban / Rural)

---

## 🔍 Data Cleaning Steps
- Removed missing values
- Removed duplicate records
- Cleaned column names
- Converted date column to datetime format

The cleaned dataset is saved as:
Unemployment_cleaned.csv


---

## 📈 Analysis Performed
- Overall unemployment trend over time
- Region-wise average unemployment rate
- Covid-19 impact (Before vs During Covid)
- Seasonal (monthly) unemployment trends

---

## 🌐 Streamlit Dashboard
The Streamlit dashboard provides:
- Interactive filters for **Region** and **Area**
- Clean visualizations of unemployment trends
- Covid-19 impact comparison
- Seasonal trend analysis

### ▶ Run the Dashboard
```bash
python -m streamlit run dash.py
Then open:

http://localhost:8501
🧠 Key Insights
Unemployment rates increased significantly during Covid-19

Certain regions consistently show higher unemployment

Seasonal patterns exist in unemployment trends

Urban and rural areas show different unemployment behavior

🗣 Project Explanation (Viva-ready)
“This project analyzes unemployment trends in India using Python. After cleaning the dataset, exploratory analysis and visualizations were performed, and an interactive Streamlit dashboard was created to present insights, including Covid-19 impact and regional differences.”

👩‍💻 Author
Ishwari More

📌 Acknowledgements
Kaggle Dataset
Python Open-source Community
Streamlit Documentation
