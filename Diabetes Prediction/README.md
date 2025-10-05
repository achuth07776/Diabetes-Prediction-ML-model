# Diabetes Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.7%2B-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0.2-orange)
![pandas](https://img.shields.io/badge/pandas-1.3.4-brightgreen)
![numpy](https://img.shields.io/badge/numpy-1.21.4-yellowgreen)

## Overview
This project implements a machine learning model to predict the likelihood of diabetes in patients based on various diagnostic measurements. The model is built using Support Vector Machine (SVM) algorithm from scikit-learn library.

## Dataset

The dataset used in this project is the Pima Indians Diabetes Database, which contains the following features:

- **Pregnancies**: Number of times pregnant
- **Glucose**: Plasma glucose concentration (2 hours in an oral glucose tolerance test)
- **BloodPressure**: Diastolic blood pressure (mm Hg)
- **SkinThickness**: Triceps skinfold thickness (mm)
- **Insulin**: 2-Hour serum insulin (mu U/ml)
- **BMI**: Body mass index (weight in kg/(height in m)^2)
- **DiabetesPedigreeFunction**: Diabetes pedigree function
- **Age**: Age in years
- **Outcome**: Target variable (0 = no diabetes, 1 = diabetes)

## Requirements

To run this project, you'll need the following Python libraries:

- Python 3.7+
- NumPy
- pandas
- scikit-learn

You can install the required packages using:

```bash
pip install numpy pandas scikit-learn
```

## Project Structure

```
diabetes-prediction/
├── Diabetes_Prediction.ipynb  # Jupyter notebook containing the complete code
├── diabetes.csv               # Dataset file
└── README.md                  # This file
```

## Implementation Details

1. **Data Preprocessing**:
   - Loaded and explored the dataset
   - Handled missing values (if any)
   - Performed feature scaling using StandardScaler
   - Split the data into training and testing sets (80-20 split)

2. **Model Building**:
   - Implemented a Support Vector Machine (SVM) classifier with a linear kernel
   - Trained the model on the training data

3. **Model Evaluation**:
   - Made predictions on the test set
   - Calculated accuracy score to evaluate model performance

## How to Run

1. Clone this repository:
   ```bash
   git clone <repository-url>
   cd diabetes-prediction
   ```

2. Open and run the Jupyter notebook:
   ```bash
   jupyter notebook Diabetes_Prediction.ipynb
   ```

## Results

The model's performance can be evaluated using accuracy score. The current implementation achieves an accuracy of approximately 77-80% on the test set.

## Future Improvements

- Experiment with other machine learning algorithms (Random Forest, XGBoost, etc.)
- Perform hyperparameter tuning to improve model performance
- Implement feature engineering to create new meaningful features
- Develop a web application for real-time predictions
- Add cross-validation for more robust model evaluation

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Dataset sourced from [Kaggle](https://www.kaggle.com/uciml/pima-indians-diabetes-database)
- Built with ❤️ using Python and scikit-learn
