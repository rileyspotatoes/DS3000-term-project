# Dataset Information and Setup

## Dataset Source

This project uses the Fatality Analysis Reporting System (FARS) dataset accessed through OpenML.

- Source: National Highway Traffic Safety Administration (NHTSA)
- OpenML Dataset ID: 45066
- Download URL: https://www.openml.org/d/45066
- Original observations: 100,959
- Observations after duplicate removal: 92,995
- Target: Seven injury severity categories

## Download and Placement

1. Navigate to the OpenML dataset URL above.
2. Download the dataset in the format required by the project notebook.
3. Place the downloaded dataset inside the `data/` directory.
4. Ensure the filename matches the relative dataset path specified in the notebook.
5. Execute the notebook in the order specified in the root `README.md`.

## Data Preprocessing

All data cleaning, duplicate removal, missing value handling, feature engineering, encoding, and dataset splitting are performed within the project Jupyter notebook. No external preprocessing scripts are required.

The original stratified training, validation, and testing split uses a random seed of 42.

## Data Storage

The raw dataset is not distributed directly through this repository. It can be obtained independently from the OpenML source listed above.
