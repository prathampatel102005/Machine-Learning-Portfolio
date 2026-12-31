# Machine Learning Projects

A collection of 5 end-to-end Machine Learning projects covering regression and classification algorithms implemented in Python using Jupyter Notebooks.

## Projects Included

| Project Folder | Algorithm | Problem Statement | Dataset |
| :--- | :--- | :--- | :--- |
| `01_Linear_Regression_Home_Price_Prediction` | Linear Regression | Predict home prices based on property features & location | Melbourne Housing Dataset |
| `02_Decision_Tree_Airline_Customer_Satisfaction` | Decision Tree Classifier | Predict airline passenger satisfaction levels | Airline Customer Satisfaction |
| `03_KNN_Loan_Credit_Risk_Analysis` | K-Nearest Neighbors (KNN) | Analyze loan applicant credit risk | Loan Applicant Credit Risk |
| `04_Naive_Bayes_Loan_Status_Classification` | Naive Bayes | Classify loan default status | Loan Status Dataset |
| `05_Random_Forest_Hotel_Cancellation_Prediction` | Random Forest Classifier | Predict hotel booking cancellations | Hotel Booking Demand |

## Folder Structure

```text
machine-learning-projects/
├── 01_Linear_Regression_Home_Price_Prediction/
│   ├── ML Project-1.ipynb
│   └── home_price_data.csv
├── 02_Decision_Tree_Airline_Customer_Satisfaction/
│   ├── ML Project-2.ipynb
│   └── airline_satisfaction.csv
├── 03_KNN_Loan_Credit_Risk_Analysis/
│   ├── ML project-3.ipynb
│   └── loan_credit_risk.xlsx
├── 04_Naive_Bayes_Loan_Status_Classification/
│   ├── ML Project-4.ipynb
│   └── loan_status.csv
├── 05_Random_Forest_Hotel_Cancellation_Prediction/
│   ├── ML Project-6.ipynb
│   └── hotel_booking_cancellation.csv
├── .gitignore
├── requirements.txt
└── README.md
```

## Setup & Usage

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/machine-learning-projects.git
   cd machine-learning-projects
   ```
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
   Open any project folder and run the `.ipynb` notebook.

## Technologies Used
- **Python 3**
- **Pandas & NumPy** (Data Manipulation)
- **Matplotlib & Seaborn** (Data Visualization)
- **Scikit-Learn** (Machine Learning Models & Evaluation)
- **OpenPyXL** (Excel file handling)
