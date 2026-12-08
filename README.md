# PhiUSIIL Phishing Website Detection using Machine Learning

This project evaluates whether pre-extracted URL and webpage characteristics can distinguish phishing websites from legitimate ones. It is a **supervised binary classification** study using the public PhiUSIIL dataset. The notebook compares a majority-class baseline, Logistic Regression, and Random Forest on a held-out set of hostnames. Results describe this historical dataset; they do not establish that a model is ready to block live websites.

## Repository contents

| File | Purpose |
| --- | --- |
| `modeling.ipynb` | Data inspection, preprocessing, hostname-grouped split, model training, evaluation, and visualizations |
| `PhiUSIIL_Phishing_URL_Dataset.csv` | Original dataset used by the notebook |
| `module_summary.pdf` | Machine learning analysis report, interpretation, limitations, and references |
| `requirements.txt` | Pinned packages from the project environment (`pip freeze`) |


## Reproduce the analysis

1. Clone the repository and change into its root directory.
2. Confirm that `PhiUSIIL_Phishing_URL_Dataset.csv` is in the same directory as `modeling.ipynb`. The notebook reads that filename relative to the working directory. If the CSV is absent, obtain the original file from the [UCI PhiUSIIL dataset page](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset) and save it under the exact filename above.
3. Create and activate a virtual environment. The saved notebook was run in a **Windows PowerShell** environment with a PyCharm-configured **Python 3.14.3 virtual environment**. The pinned requirements match that environment. The macOS/Linux commands below are provided for convenience but have not been tested for this project.

   **Windows PowerShell**

   ```powershell
   py -3.14 -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

   **macOS or Linux**

   ```bash
   python3.14 -m venv .venv
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   ```

4. From the repository root, start Jupyter with `python -m jupyter lab`. Open `modeling.ipynb`, select the new environment as its kernel, and run all cells from top to bottom. A CPU is sufficient; the Random Forest is configured to use two workers.

The pinned package versions match the local environment used for the saved results. Package availability can differ by operating system or Python version; record any substitutions before comparing outputs. No live URLs need to be opened or scraped.

## Workflow and findings

The original CSV contains **235,795 records and 56 columns**. The source labels are `0` for phishing and `1` for legitimate; the notebook reverses them so phishing is the positive class for evaluation. It checks data quality, retains 46 numeric predictors, and uses `GroupShuffleSplit` to keep repeated normalized hostnames on one side of an approximately 80/20 train/test split. The test set contains 46,721 records from hostnames absent from training.

On that held-out set, the majority-class baseline missed all 19,798 phishing records. Logistic Regression missed 25 phishing records and flagged 8 legitimate records; Random Forest missed 4 phishing records and flagged none. The notebook reports precision, recall, F1, accuracy, balanced accuracy, ROC-AUC, average precision, confusion matrices, and feature-importance estimates. The [analysis report](module_summary.pdf) explains the modeling choices and results in detail.

## Interpretation limits

The split separates exact normalized hostnames, but related subdomains or organizations may still cross partitions. Also, 9,342 test rows have a retained numeric feature pattern that occurs in training. Several influential predictors describe webpage content, which may be unavailable or extracted differently in a live system. The unusually high scores therefore require recent, independent, time-separated validation before any real-world use; they should not be interpreted as guaranteed future error rates.

## Data source and attribution

Data: [Prasad and Chandra, PhiUSIIL Phishing URL (Website), UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset). UCI lists the dataset under a **CC BY 4.0** license. The report provides full citations for the dataset, its accompanying scholarly paper, and the machine learning methods.
