# Smartphone Human Activity Recognition

A Jupyter notebook that classifies six daily activities (walking, walking upstairs, walking downstairs, sitting, standing, laying) from smartphone accelerometer and gyroscope features, using a scikit-learn random forest.

## Dataset

The data is the UCI Human Activity Recognition Using Smartphones dataset. It was recorded from 30 participants performing activities of daily living while wearing a waist-mounted smartphone with embedded inertial sensors. Each row holds 561 precomputed time and frequency domain features, a `subject` ID and an `Activity` label.

- Original source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones)
- CSV version used by the notebook: [Kaggle, uciml/human-activity-recognition-with-smartphones](https://www.kaggle.com/datasets/uciml/human-activity-recognition-with-smartphones)

The dataset is not included in this repository.

## Method

1. Load the train and test CSV files.
2. Drop the `subject` column, since the participant ID has little effect on predicting the activity.
3. Scale the features with `StandardScaler` (fitted on the training set only).
4. Train a `RandomForestClassifier` with 200 trees (`random_state=44`).
5. Evaluate on the test set with accuracy, a confusion matrix and a classification report.

The saved notebook output shows a test accuracy of about 0.926. Logistic regression, k-nearest neighbours and decision tree classifiers give similar accuracy on this dataset.

## How to run

1. Install the dependencies:

   ```
   pip install numpy pandas scikit-learn matplotlib seaborn jupyter
   ```

2. Download `train.csv` and `test.csv` from the Kaggle page above and place them next to the notebook. The notebook reads the training file as `train-1.csv`, so rename `train.csv` to `train-1.csv` (or change the file name in the second cell).
3. Start Jupyter and run all cells:

   ```
   jupyter notebook Human-Activity-Recognition.ipynb
   ```
