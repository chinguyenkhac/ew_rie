# EW-RIE

Code and data for the paper *Exponential Weighting and Random Matrix Cleaning for
Minimum Variance Portfolios* (Khac Chi Nguyen, Anh Tu Tran).

## Contents

- `ew_rie.ipynb`: all code, with saved outputs. Section headings refer to the tables and figures of the paper.
- `data/`: HOSE daily panel, 5 January 2015 to 10 November 2026.
- `requirements.txt`: Python packages.

## Run

    pip install -r requirements.txt
    jupyter notebook ew_rie.ipynb      # run all cells from the top

A full run takes a few hours on a 4-core machine. Intermediate results are cached in `cache/`.

## Data

Adjusted closing prices and volumes come from the VCI data source, retrieved with
vnstock 5.2.2. Listing and delisting records were compiled from HOSE and Vietstock.
All were accessed on 10 November 2026. Use and redistribution of these records are
subject to the terms of the respective providers.
