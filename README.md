# Mobile Phone Price Tiers

Predicts entry, middle, and premium categories from a generated phone catalog.

## How it works

1. Generate specifications such as memory, storage, display refresh, battery, and chip score.
2. Create the tier labels from a noisy quality score and split the catalog for testing.
3. Compare histogram gradient boosting with a most-frequent-class baseline using balanced accuracy and confusion counts.

## Run locally

**Stack:** Python, Jupyter Notebook, NumPy, pandas, scikit-learn.

1. Download or clone this repository and open its folder in a terminal.
2. Install dependencies, then open the notebook:

   ```bash
   python -m pip install notebook numpy pandas scikit-learn
   jupyter notebook mobile-phone-price-tiers-reimplementation.ipynb
   ```

3. Run the cells from top to bottom. No separate dataset is required.

## Repository layout

- [`mobile-phone-price-tiers-reimplementation.ipynb`](mobile-phone-price-tiers-reimplementation.ipynb): Project notebook.

## Scope

The catalog and labels are synthetic. The output is not an estimate of real products or their prices.

This notebook is a fresh educational reimplementation of the project idea. It does not include copied tutorial code, credentials, or saved results.
