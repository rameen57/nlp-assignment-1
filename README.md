# NLP Assignment 1 - Questions 5 & 6

Jupyter notebook for an NLP assignment covering SMS text auditing, normalization, preprocessing pipelines, vectorization, and similarity on a small campus SMS dataset.

## What the notebook covers

- **Question 5**
  - Task 1: audit a campus SMS sample (missing messages, duplicate detection, counts by split and label)
  - Task 2: Pipeline A (lowercase, punctuation removal, tokenization, stop-word removal, rejoin)
  - Task 3: trace the 12 preprocessing stages on `T12` and compare Unicode normalization on `T07` and `T11`
  - Task 4: Pipeline B using NLTK `PorterStemmer` after Pipeline A filtering
- **Question 6**
  - Task 1: Count and TF-IDF matrices fit on the training split only, plus labeled count rows for `T04`, `T06`, and `V03`
  - Task 2: manual TF-IDF calculation for `voucher` in `T04`, checked against scikit-learn
  - Task 3: cosine similarity between `T04` and `T06` using full count vectors
  - Task 4: written answer (answered on paper, not in the notebook)

## Repository contents

```
NLP_Assignment_1_Q5_Q6.ipynb   # Assignment notebook
README.md
```

## Dataset

The notebook reads `AIDC3063_Assignment_01_Data.csv` from the current working directory. The CSV is **not included in this repository**. You need a CSV with these four columns:

| Column | Description |
|---|---|
| `id` | Message identifier (for example `T01`, `V03`) |
| `split` | Dataset split (`train`, `validation`, ...) |
| `label` | Class label (`ham`, `spam`) |
| `message` | SMS message text |

Place your CSV in the repository root (next to the notebook), or update the filename in the first code cell.

## Requirements

- Python 3.10 or newer
- Visual Studio Code with the **Python** and **Jupyter** extensions
- Python packages: `pandas`, `numpy`, `scikit-learn`, `nltk`, `ipykernel`

## How to run in VS Code

1. Clone and open the project:

   ```bash
   git clone https://github.com/rameen57/nlp-assignment-1.git
   cd nlp-assignment-1
   code .
   ```

2. Place `AIDC3063_Assignment_01_Data.csv` in the project folder. Without it the first code cell fails with `FileNotFoundError`.

3. Open the Extensions view (`Ctrl+Shift+X`) and install the **Python** and **Jupyter** extensions if they are not installed.

4. Open the integrated terminal (**Terminal > New Terminal**) and set up the environment:

   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .\.venv\Scripts\Activate.ps1
   # macOS/Linux:
   # source .venv/bin/activate
   python -m pip install pandas numpy scikit-learn nltk ipykernel
   ```

   If PowerShell blocks the activation script, run `.venv\Scripts\activate` in Command Prompt instead, or run the commands with `.venv\Scripts\python.exe` directly.

5. Open `NLP_Assignment_1_Q5_Q6.ipynb`, click **Select Kernel** in the top-right corner, choose the `.venv` Python interpreter, and install `ipykernel` if VS Code asks.

6. Click **Run All** and run the cells from top to bottom. The later cells reuse `pre` and `df` created in the earlier cells, so do not skip cells.

## Notes

- The dataset CSV is required but not part of this repository; add your own copy before running.
- `nltk`'s `PorterStemmer` does not need any NLTK data downloads for this notebook.
- Question 6, Task 4 is a written explanation/preprocessing-evaluation plan (frozen vocabulary, count vs TF-IDF, baseline, positive class, primary metric, error slice, and validation/test boundaries), so it is not coded in the notebook.
- The printed outputs saved in the notebook show the expected results when run against the assignment CSV; output values may differ if you use a different dataset.
