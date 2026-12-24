# Hotel Booking Cancellation Prediction

A machine learning project that compares Logistic Regression, Decision Tree, and Random Forest models for classifying whether a hotel booking is cancelled.

## Project objective

The project analyzes the Hotel Booking Demand dataset and compares three classification algorithms using the target variable `is_canceled`.

This is a retrospective classification experiment using recorded booking information. It should not be interpreted as a fully validated real-time prediction system for use at the moment a booking is made.

## Dataset

- **Dataset:** Hotel Booking Demand
- **Source:** Kaggle – https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand
- **File required:** `hotel_bookings.csv`
- **Size:** 119,390 records and 32 columns
- **Target:** `is_canceled`

The dataset is not included in this repository. Download it from Kaggle and upload `hotel_bookings.csv` when the notebook prompts you.

## Models compared

1. Logistic Regression
2. Decision Tree
3. Random Forest

The experiment uses 13 selected predictors. Outcome-related reservation status fields are excluded. Preprocessing is performed within scikit-learn pipelines, and the data is divided using a stratified 80:20 train-test split. Five-fold stratified cross-validation is also applied to the training data.

No hyperparameter search or tuning is claimed in this experiment.

## Test-set results

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 79.99% | 85.08% | 55.75% | 67.36% | 83.02% |
| Decision Tree | 80.60% | 73.90% | 73.62% | 73.76% | 79.88% |
| Random Forest | 83.54% | 80.58% | 73.22% | 76.72% | 89.81% |

Random Forest achieved the strongest overall test-set accuracy, F1-score, and ROC-AUC among the three models in this experiment. Model selection should still consider the business cost of false positives and false negatives.

## Repository contents

- `revised_hotel_cancellation_experiment.ipynb` – notebook containing data loading, preprocessing, model training, evaluation, and feature-importance analysis.
- `README.md` – project overview and instructions.

## How to run

1. Download `hotel_bookings.csv` from the Kaggle dataset page.
2. Open `revised_hotel_cancellation_experiment.ipynb` in Google Colab or Jupyter Notebook.
3. Run the notebook cells in order.
4. When prompted, upload `hotel_bookings.csv`.
5. Review the evaluation metrics and feature-importance outputs.

## Tools and libraries

- Python
- Pandas
- NumPy
- scikit-learn
- Google Colab / Jupyter Notebook

## Important limitations

- The analysis uses one historical dataset and has not been validated on a separate hotel's live booking data.
- Some selected fields may be recorded or updated after the original booking. Therefore, the current experiment does not establish that every predictor is available at the initial booking stage.
- Feature importance indicates model associations and does not establish causation.
- The models should be treated as research decision-support tools, not automatic systems for rejecting or penalizing customers.

## Author

Allanki Divya Kamala

## Citation

If you use the dataset, cite the original Hotel Booking Demand dataset and its associated research publication as appropriate. Follow the dataset page's attribution and usage terms.
