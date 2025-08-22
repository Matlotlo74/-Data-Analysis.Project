\# Predictive Analytics: Salary and Ads Analysis



This project demonstrates \*\*data cleaning\*\*, \*\*exploratory data analysis (EDA)\*\*, and \*\*machine learning\*\* using two datasets:



\- \*\*Salary\_data.csv\*\* → explores the relationship between \*Years of Experience\* and \*Salary\*.

\- \*\*Social\_Network\_Ads.csv\*\* → analyises user behaviour related to advertisements.



---



\## 📊 Project Workflow



\### 1. Data Cleaning

\- Handled missing values (replaced with column mean).

\- Removed duplicates.

\- Detected and visualized outliers using boxplots.



\### 2. Exploratory Data Analysis (EDA)

\- Generated summary statistics (mean, median, standard deviation).

\- Visualized data distributions and relationships using:

  - Boxplots

  - Histograms

  - Scatter plots



\### 3. Models and Algorithms Used

The following models, algorithms, and evaluation techniques were applied:



1\. \*\*Linear Regression (Supervised Learning - Regression)\*\*

   - Applied to the Salary dataset to model the relationship between years of experience and salary.



2\. \*\*Model Evaluation Metrics\*\*

   - \*\*Mean Squared Error (MSE)\*\* → measures prediction error.

   - \*\*R² Score (Coefficient of Determination)\*\* → measures model fit.

   - \*\*Pearson Correlation Coefficient\*\* → measures linear correlation between experience and salary.



3\. \*\*Cross-Validation (Manual train/test splits)\*\*

   - Tested model generalization using different training set sizes.

   - Compared Train MSE vs Test MSE for performance stability.



---



\# Results

\- Years of experience is strongly correlated with salary.

\- The Linear Regression model achieved a \*\*high R² score\*\*, showing strong predictive performance.

\- Cross-validation demonstrated that the model generalizes well across different train/test splits.



---



\# Requirements

Install dependencies using:



```bash

pip install -r requirements.txt





Dependencies



-pandas



-numpy



-matplotlib



-seaborn



-scikit-learn



-scipy


📂 Project Structure

├── project.ipynb          # Main Jupyter notebook

├── requirements.txt       # Python dependencies

├── README.md              # Project documentation

├── Salary\_data.csv        # Dataset 1

└── Social\_Network\_Ads.csv 



🚀 How to Run



Clone the repository:



git clone <your-repo-url>

cd <your-repo-name>





Launch Jupyter Notebook:



jupyter notebook project.ipynb



👤 Author



Matlotlo Ngoako



