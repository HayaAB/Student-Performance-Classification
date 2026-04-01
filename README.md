## Student Performance Classification Using Machine Learning

This project aims to predict student academic performance levels (GradeClass) using multiple machine learning models. The dataset includes various student-related factors such as GPA, study time, absences, parental education, and extracurricular activities.

### Project Workflow

The project followed a complete machine learning pipeline, including:

- Data preprocessing and feature scaling
- Model training using Logistic Regression and Random Forest
- Handling class imbalance using class weighting
- Model evaluation using accuracy, precision, recall, and F1-score
- Visualization using confusion matrices
- Feature importance analysis using Random Forest

### Models Used

The following models were trained and evaluated:

- Logistic Regression
- Balanced Logistic Regression
- Random Forest Classifier
- Random Forest without GPA (to evaluate feature dependency)

### Results

- The **Random Forest model** achieved the highest performance with an accuracy of approximately **91%**.
- After removing the GPA feature, the model accuracy decreased to approximately **69%**, confirming that GPA is the most influential predictor.
- Feature importance analysis showed that:

  - GPA was the most important feature
  - Absences was the second most influential factor
  - StudyTimeWeekly also contributed to prediction performance

### Key Insights

- GPA significantly impacts academic classification.
- Student attendance (Absences) strongly affects academic performance.
- Removing GPA reduced model accuracy, indicating its strong predictive influence.

### Tools and Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

### Future Improvements

- Deploy the trained model as an API
- Integrate the model into a web application
- Perform hyperparameter tuning for performance optimization
