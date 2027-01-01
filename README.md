# Titanic Exploratory Data Analysis (EDA)

## Project overview
This beginner-friendly project uses Python, Pandas, NumPy, Matplotlib, and Seaborn to explore the classic Titanic passenger dataset.

## Files
- `titanic_eda.ipynb` — complete Jupyter Notebook with code, explanations, tables, charts, and calculated findings.
- `requirements.txt` — Python packages needed to run the notebook.

## Run in VS Code
1. Install Python.
2. In VS Code, install the **Python** and **Jupyter** extensions.
3. Open this project folder in VS Code.
4. Open the terminal and run:

   ```bash
   python -m pip install -r requirements.txt
   ```

5. Open `titanic_eda.ipynb`.
6. Select a Python kernel and run **Run All**.
7. The notebook downloads the public Titanic CSV from the seaborn-data GitHub repository, so an internet connection is needed for the dataset-loading cell.

## Analysis included
- `head()`, `info()`, and `describe()`
- Missing-value and duplicate checks
- Documented data-cleaning decisions
- Grouping and aggregation by passenger class and sex
- Visualizations and numeric correlation analysis
- Three findings calculated from the loaded dataset

## Important note
Correlation does not prove causation. The results describe patterns in this dataset and should not be interpreted as proof that one variable caused survival outcomes.
