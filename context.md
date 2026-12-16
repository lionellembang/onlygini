Overview
Student academic performance is influenced by various factors, including demographic characteristics, family background, socioeconomic conditions, access to learning resources, study habits, and school attendance.

In this competition, participants are challenged to develop a Machine Learning classification model to predict students' academic risk levels based on demographic, socioeconomic, educational, and behavioral information.

The dataset contains information about students' academic year, grade level, family background, parental education and occupation, access to technology, financial conditions, study habits, attendance rates, and previous academic performance.

Your task is to explore the dataset, identify meaningful patterns, perform appropriate data preprocessing and feature engineering, and develop a predictive model that can accurately classify students into their corresponding academic risk levels.

The objective is not only to achieve good predictive performance but also to develop a model that can potentially support early identification of students who may need additional academic support.

Goal:
Participants must predict the risk_level of each student using the available features in the training dataset.

The target variable is:

risk_level: The academic risk category assigned to each student.

Participants should use the provided training dataset to develop their models and generate predictions for the unseen test dataset.

Participants are expected to:

Perform exploratory data analysis (EDA).
Identify missing values, outliers, and potential data quality issues.
Conduct data preprocessing and feature engineering.
Apply appropriate encoding and feature scaling techniques.
Develop and compare different classification algorithms.
Optimize model hyperparameters.
Evaluate model performance and improve predictive results.
Expected Outcome
The competition aims to encourage participants to apply their Machine Learning knowledge to a real-world educational prediction problem and understand how demographic, socioeconomic, and behavioral factors can contribute to student academic risk prediction.

Good luck, and may the best predictive model win!

Evaluation
Submissions are evaluated on Accuracy between the predicted and the observed target.

Submission File
For each student_id in the test set, you must predict a risk_level. The file should contain a header and have the following format:

student_id, risk_level
STU00001, B
STU00002, B
STU00003, A
STU00004, C

The dataset includes the following categories of information:

Student Demographics: Student ID, academic year, survey date, year of birth, gender, and grade level.
School and Residential Information: School type, residence type, and distance to school.
Family and Socioeconomic Background: Family size, number of siblings, single-parent household status, family income, and parental education and occupation.
Learning Resources: Internet access, computer or laptop availability, and scholarship status.
Academic Support: Extra tutoring and parental involvement.
Study Habits and Academic Performance: Study days, study hours, study minutes, attendance rate, and previous-year grades.