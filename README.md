# 🧹 Python Module End Assessment – 1
## 📊 Data Cleaning Pipeline for SaaS Dataset

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Data Cleaning](https://img.shields.io/badge/Focus-Data%20Cleaning-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

> A Python-based SaaS customer data cleaning pipeline that demonstrates data handling, validation, OOP concepts, duplicate removal, date standardization, summary statistics, customer analysis, and file generation.

---

## 📌 Table of Contents

- [🎯 Project Overview](#-project-overview)
- [📂 Dataset](#-dataset)
- [🛠️ Technologies Used](#️-technologies-used)
- [🚀 Tasks Implemented](#-tasks-implemented)
- [🧹 Data Cleaning Operations](#-data-cleaning-operations)
- [📈 Summary Results](#-summary-results)
- [📁 Output Files](#-output-files)
- [▶️ How to Run](#️-how-to-run)
- [🎓 Learning Outcomes](#-learning-outcomes)

---

## 🎯 Project Overview

This project is part of the **Python Module End Assessment – 1**. It uses a SaaS customer dataset containing customer IDs, names, signup dates, subscription plans, monthly fees, and usage hours.

The project builds a simple data cleaning pipeline using core Python concepts and demonstrates how raw customer records can be processed into more usable data.

---

## 📂 Dataset

The initial SaaS dataset contains the following fields:

| Field | Description |
|---|---|
| 🆔 `customer_id` | Unique customer identifier |
| 👤 `name` | Customer name |
| 📅 `signup_date` | Customer signup date |
| 💳 `plan` | SaaS subscription plan |
| 💰 `monthly_fee` | Monthly subscription fee |
| ⏱️ `usage_hours` | Customer product usage in hours |

The original dataset also contains examples of missing values, inconsistent date formats, invalid numeric values, and duplicate customer records.

---

## 🛠️ Technologies Used

- 🐍 **Python 3**
- 📓 **Jupyter Notebook / Google Colab**
- 🗓️ `datetime` module
- 🔢 `collections.Counter`
- 🧩 Python functions
- 🏗️ Object-Oriented Programming (OOP)
- 📁 CSV and TXT file handling

---

## 🚀 Tasks Implemented

### 1️⃣ Display the Dataset
Uses a `for` loop to display each customer record in a readable format.

### 2️⃣ Add New Customer Records
Allows users to:
- ➕ Add multiple customers
- 🆔 Automatically generate customer IDs
- 👤 Enter customer details
- 💰 Convert monthly fees when possible
- ⏱️ Convert usage hours when possible

### 3️⃣ Create `SaaSCustomer` Class
Implements an OOP-based customer class with:
- `customer_id`
- `name`
- `signup_date`
- `plan`
- `monthly_fee`
- `usage_hours`

Methods include:
- ✅ `validate_data()`
- 🖥️ `display_customer()`

### 4️⃣ Data Cleaning Pipeline
Implements cleaning operations for:
- 🧹 Missing values
- 🔁 Duplicate records
- 📅 Date standardization
- 💵 Invalid monthly fee values
- ⏱️ Usage-hour values

### 5️⃣ Summary Statistics
Calculates:
- 👥 Total number of customers
- 💰 Average monthly fee
- ⏱️ Total usage hours
- 📊 Number of customers per plan

### 6️⃣ Identify Low-Usage Customers
Customers with:

**`usage_hours < 50`**

are identified and displayed.

### 7️⃣ Identify Unique Plan Types
Uses Python `set` and `sorted()` to extract and order plan types.

### 8️⃣ Save Cleaned Data
Creates:
- 📄 `saas_customers_cleaned.csv`
- 📝 `plan_summary.txt`

---

## 🧹 Data Cleaning Operations

The pipeline demonstrates handling of common data-quality problems:

| Problem | Example | Handling |
|---|---|---|
| ❌ Missing name | `None` | `Unknown Customer` |
| ❌ Missing usage | `None` / `NULL` | Replace/handle as required |
| ❌ Invalid fee | `forty-nine` | Convert or mark invalid |
| 📅 Mixed dates | `2023/02/15`, `03-01-2023` | Standardize to `YYYY-MM-DD` |
| 🔁 Duplicate record | Repeated customer record | Remove duplicate |
| ✏️ Inconsistent plan text | `Pro`, `Pro ` | Process/standardize |

---

## 📈 Summary Results

Based on the notebook execution:

| Metric | Result |
|---|---:|
| 👥 Total customers | **8** |
| 💰 Average monthly fee | **48.74** |
| ⏱️ Total usage hours | **598** |
| 🟦 Pro customers | **4** |
| 🟩 Basic customers | **2** |
| 🟪 Enterprise customers | **1** |

### 💤 Low-Usage Customer

The notebook identifies customers with fewer than **50 usage hours**.

Example result:

```text
ID: 102 | Name: Meena Nair | Plan: Basic | Usage Hours: 45
```

---

## 📁 Output Files

The project generates the following files:

```text
📦 SaaS Data Cleaning Pipeline
│
├── 📓 Python Module End Assessment-1 Data Cleaning Pipeline for SaaS Dataset.ipynb
├── 📄 saas_customers_cleaned.csv
├── 📝 plan_summary.txt
└── 📖 README.md
```

---

## ▶️ How to Run

### Option 1 — Google Colab ☁️

1. Open **Google Colab**.
2. Upload the `.ipynb` notebook.
3. Run the cells from top to bottom.
4. Provide customer details when prompted.
5. Check the generated CSV and TXT files.

### Option 2 — Jupyter Notebook 💻

```bash
jupyter notebook
```

Open the notebook and execute the cells sequentially.

---

## 🎓 Learning Outcomes

By completing this project, the following Python concepts are demonstrated:

- 🐍 Python dictionaries and lists
- 🔄 `for` loops
- 🧩 Functions
- 🏗️ Classes and objects
- 🛡️ Basic validation and exception handling
- 🧹 Data cleaning techniques
- 📅 Date parsing with `datetime`
- 🔢 Counting with `Counter`
- 🗂️ Set operations
- 📄 File handling
- 📊 Basic data analysis

---

## ⭐ Project Highlights

✨ Practical SaaS customer dataset  
✨ Real-world data cleaning scenarios  
✨ Python OOP implementation  
✨ Duplicate and missing-value handling  
✨ Date-format standardization  
✨ Customer usage analysis  
✨ CSV and TXT file generation  

---

## 👨‍💻 Author

**Harish Raj**

📌 Python Data Cleaning Project  
🎓 Python Module End Assessment – 1

---

⭐ **If you find this project useful, consider giving the repository a star!**
