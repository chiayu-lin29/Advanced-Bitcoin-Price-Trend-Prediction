This project leverages Apache Hadoop HDFS and PySpark to analyze and predict hospital readmission for diabetes patients. By processing large-scale medical data, the system identifies key risk factors to help healthcare providers optimize resources and improve patient care.

📌 Project Overview
The analysis is based on a dataset containing 101,766 clinical records with 47 features. The goal is to predict whether a patient will be readmitted to the hospital within 30 days, using a distributed computing framework to handle the data processing.

🛠 Tech Stack
Big Data Framework: Apache Hadoop (HDFS).

Data Processing: PySpark (Spark SQL & MLlib).

Language: Python.

Environment: Google Colab with Java 8/11 and Hadoop 3.3.x configuration.

📂 Dataset Details
The dataset used is the Diabetes 130-US hospitals for years 1999-2008 Data Set from the UCI Machine Learning Repository.

Target Variable: readmitted (Categorical: <30, >30, No).

Key Features: Number of inpatient stays, emergency visits, outpatient visits, and primary diagnosis (ICD-9 codes).

🚀 Workflow
Environment Setup: Configuring Java and Hadoop environment within a Colab notebook.

Data Ingestion: Uploading the raw diabetic_data.csv to the HDFS file system.

Data Preprocessing: * Handling missing values (marked as ? in the dataset).

Encoding categorical variables using StringIndexer and OneHotEncoder.

Feature grouping (e.g., collapsing diagnosis codes into broader categories).

Machine Learning: Implementing distributed models including Logistic Regression and Random Forest using PySpark MLlib.

📊 Key Findings
Readmission Drivers: Factors like the number of previous emergency visits and inpatient stays showed a strong correlation with higher readmission rates.

Model Performance: The Random Forest Classifier was utilized to handle the complexities of the medical features effectively.

📋 Course Context
This project was developed as part of the COMP47350 Cloud Computing module at University College Dublin (UCD).
