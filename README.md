# COMP 551 Mini-Project 1 — Group 18

## Overview
Applying linear regression on the UCI Bike Sharing Dataset (`day.csv`) to predict daily bike rental counts.

## Files
- `Mini_Project_1_Group_18.ipynb` (Main notebook containing all code for Tasks 1–3)
- `requirements.txt` (Python dependencies)
- `README.md` (This file)

## How to Run (Google Colab)

1. Open `Mini_Project_1_Group_18.ipynb` in [Google Colab](https://colab.research.google.com/).

2. Upload `day.csv` to the Colab runtime:
   - Click the **folder icon** (Files) on the left sidebar.
   - Click the **upload button** and select `day.csv`.
   - Download `day.csv` from the [UCI Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset) if needed.

3. Run all cells in order: **Runtime → Run all**.

## How to Run (Local)

1. Place `day.csv` in the same directory as the notebook.
2. Install dependencies: `pip install -r requirements.txt`
3. Run: `jupyter notebook Mini_Project_1_Group_18.ipynb`
4. Run all cells in order.

## Dependencies
- Python 3.8+
- numpy
- pandas
- matplotlib

All dependencies are pre-installed in Google Colab. No external ML libraries (e.g., scikit-learn) are used.

## Notes
- Linear regression is implemented from scratch using `np.linalg.solve`.
- All cells must be run sequentially from top to bottom.
