# Data Mining Assignment 3

This repository contains the code and outputs for Data Mining Assignment 3: Clustering and Anomaly Detection.

## Structure

- `data/articles.csv`: input article dataset
- `data/clusters.csv`: final cluster labels for all documents
- `data/anomalies.csv`: final selected anomaly document IDs
- `src/01_exploration_preprocessing.ipynb`: data inspection and preprocessing
- `src/02_clustering.ipynb`: clustering experiments and final cluster output
- `src/03_anomaly_detection.ipynb`: anomaly detection experiments and final anomaly output
- `output/`: saved preprocessing objects

## Running the notebooks

Install requirements:

```bash
pip install -r requirements.txt
```

Run notebooks in order:
1. `src/01_exploration_preprocessing.ipynb`
2. `src/02_clustering.ipynb`
3. `src/03_anomaly_detection.ipynb`