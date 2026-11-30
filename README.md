# Road Casualty Severity Prediction – 2025

## About this project

For this project, I am using the Department for Transport's 2025 road safety data to explore whether machine-learning models can predict how seriously a person was injured in a road collision.

The model predicts one of three casualty-severity categories:

- **1 – Fatal**
- **2 – Serious**
- **3 – Slight**

The project brings together information about casualties, vehicles and the circumstances of collisions in Great Britain. It is aimed at people working in road safety, such as road-safety analysts and transport professionals.

## Where the data comes from

The data was downloaded from the Department for Transport's [Road Safety Open Data page](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data). The project uses the five-year CSV files and focuses on records from 2025.

The data is available under the **Open Government Licence v3.0 (OGL 3.0)**. The licence can be read [here](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

### Files used

There are four files in the download used for this project:

1. `dft-road-casualty-statistics-casualty-last-5-years.csv` – information about people injured in collisions.
2. `dft-road-casualty-statistics-collision-last-5-years.csv` – information about the collisions, including road and weather conditions.
3. `dft-road-casualty-statistics-vehicle-last-5-years.csv` – information about the vehicles involved.
4. `dft-road-casualty-statistics-road-safety-open-dataset-data-guide-2025.xlsx` – the DfT guide explaining the dataset fields and their coded values.

**Keep all four files together when running the notebooks in Google Colab.** The code reads the three CSV files as data. The Excel guide is included because it is part of the upload workflow and is useful for checking what the dataset's variables and codes mean; it is not used as a modelling dataset.

## What's in the repository

The repository is organised around the two notebooks used for the project:

```text
.
├── README.md
├── 01_data_preparation_and_eda.ipynb
├── 02_machine_learning_models.ipynb
├── data/       # Source data files, if included in the repository
├── figures/    # Charts produced during the analysis
├── results/    # Saved model results
└── report/     # Final coursework report
```

Some folders may only appear once the related files have been added. If the notebooks are run directly in Colab, the source files can be uploaded when the upload cells ask for them. Keep the filenames unchanged so the code can find them.

## Running the notebooks

The notebooks are intended to be run in **Google Colab**.

1. Download the four files listed above from the DfT website.
2. Open `01_data_preparation_and_eda.ipynb` in Google Colab.
3. Run the notebook from the beginning. When prompted, upload the casualty, collision and vehicle CSV files, as well as the Excel data guide.
4. This notebook prepares the data, looks at the 2025 records, explores patterns in casualty severity and creates the EDA charts.
5. Open `02_machine_learning_models.ipynb` in Colab and run it from the beginning. Upload the same four files when prompted.
6. If XGBoost is not already available in the Colab runtime, run this in a separate code cell:

   ```python
   !pip install xgboost
   ```

7. Run the modelling notebook from top to bottom to carry out the preprocessing, model training, cross-validation, tuning and model comparisons.

The notebooks use fixed random states for the documented splits and model procedures to help make the results reproducible. Colab storage is temporary, so download any figures or result files you want to keep before ending the session.

## Models and evaluation

The project compares three classification models:

- **Random Forest**
- **Multinomial Logistic Regression**
- **XGBoost**

The severity categories are not evenly represented in the data, so accuracy on its own would not give a fair picture of how well the models perform. The evaluation therefore also looks at macro F1, balanced accuracy, precision and recall for each class, and confusion matrices. The data is split by collision identifier so that casualties from the same collision are kept in the same split.

## Saved results

The notebooks can produce files such as:

- `cross_validation_results.csv`
- `model_comparison_results.csv`
- `final_model_comparison.csv`
- `tuned_xgboost_confusion_matrix.png`
- EDA charts saved in the `figures/` folder

These are created during the notebook sessions. If you want them to be part of the GitHub project, download them from Colab and add them to the relevant folders in the repository.

## Data source and licence

Department for Transport (2026), *Road Safety Open Data*. Available from: https://www.gov.uk/government/statistical-data-sets/road-safety-open-data.

The data is made available under the Open Government Licence v3.0: https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/.
