# Predicting Singapore HDB Resale Prices

A university group project, shared with my teammates' agreement. It predicts public-housing resale prices from 2012-2016 transactions and tests how well models transfer to a town they have not seen.

## Contents
- `HDB_complete_analysis.ipynb`: the team's full analysis.
- `notebooks/`: data checks and feature building.
- `outputs/`: figures and result tables.

## My part: data and features
- Merged and checked two datasets with different columns.
- Split by time, assigned before any preprocessing to prevent leakage.
- Built features such as flat age and recent market price per square metre from past data only.

## Data
Not included. The HDB resale flat price files for Mar 2012 - Dec 2014 and Jan 2015 - Dec 2016 are published on data.gov.sg.
