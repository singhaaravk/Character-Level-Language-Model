# Makemore: Character-Level Language Model

## Project Overview
This project implements a character-level language model inspired by
Andrej Karpathy's Makemore tutorial series.

The model learns patterns from a dataset of names and generates
new name-like sequences character by character.

## Models Implemented

1. Bigram Language Model
2. Multi-Layer Perceptron (MLP)
3. MLP with Batch Normalization

## Dataset
- Dataset: names.txt
- Total names: 32,033
- Vocabulary size: 27 characters
- Characters include a-z and the start/end token.

## Model Evaluation

| Model | Test/Evaluation Loss |
|---|---:|
| Bigram | 2.4546* |
| MLP | 2.4014 |
| MLP with BatchNorm | 2.3951 |

*The Bigram result was calculated on the full dataset, while
the MLP results use a test split. These values are not a
strictly comparable benchmark.

## MLflow Experiments
Two experiments were logged:
- MLP_Baseline
- MLP_With_BatchNorm

The experiments track model training and evaluation results.

## Project Outputs
- Trained model checkpoints
- Generated names
- Loss curves and model comparison graph
- Experiment results in JSON format
- MLflow experiment tracking data

## Technologies Used
- Python
- PyTorch
- NumPy
- Matplotlib
- MLflow
- Google Colab

## How to Run
1. Open the notebook in Google Colab.
2. Install the required Python packages.
3. Run the notebook cells from top to bottom.
4. Review the generated names, model results, graphs, and MLflow runs.

## Submission
This is an individual academic project.