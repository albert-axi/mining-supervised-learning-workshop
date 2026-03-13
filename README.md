
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/albert-axi/mining-supervised-learning-workshop/blob/main/notebooks/participant_supervised_learning_lab.ipynb)

# Mining Crusher Weighted Distance Workshop

This repository contains a workshop-ready lab on custom weighted distance metrics for crusher reliability monitoring.

## Scenario

Participants use crusher vibration and temperature data to compare a new incoming reading against historical readings.  
The goal is to understand how scaling and weighting change similarity behaviour when trying to retrieve readings that resemble early-fault conditions.

## Learning goals

Participants will learn how to:

- load crusher sensor data
- compute Euclidean distance
- explain why feature scaling matters
- implement a custom weighted Euclidean distance
- compare neighbour behaviour across different metric choices
- connect similarity logic to operational maintenance decisions

## Repository structure

mining-crusher-weighted-distance-workshop/
|
|-- notebooks/
|   |-- participant_crusher_weighted_distance_lab.ipynb
|   `-- instructor_crusher_weighted_distance_lab.ipynb
|
|-- data/
|   `-- crusher_sensor_mock_data.csv
|
|-- environment/
|   `-- requirements.txt
|
`-- README.md

## Running the lab

### Option 1: Local Jupyter

1. Install the requirements:

   pip install -r environment/requirements.txt

2. Start Jupyter Notebook:

   jupyter notebook

3. Open the participant notebook from the notebooks folder.

### Option 2: Google Colab

1. Upload the repo contents or notebook plus CSV.
2. Keep the CSV accessible to the notebook.
3. Run the notebook from top to bottom.

## Suggested workshop flow

- 10 min: scenario and distance-metric overview
- 10 min: dataset inspection and baseline Euclidean distance
- 10 min: scaling and fairness in similarity
- 15 min: weighted Euclidean implementation
- 10 min: comparison and discussion

## Teaching notes

- The `state` column is included only for teaching validation.
- Encourage discussion about engineering judgment versus data-driven tuning.
- Emphasise that weighting changes what “similar” means operationally.
