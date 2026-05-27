# Embedding Drift in Sentence Embedding Models for Plain Language Simplification

This repository contains the code, data, and analysis accompanying our paper on **embedding drift in sentence embedding models**, studied through the analysis of **plain language simplification pairs**.

---

## Paper

The full paper is available here:

- `main.pdf`

---

## Repository Structure

- `2-3-hd.ipynb`  
  Main notebook for **fine-tuning sentence embedding models** on simplification pairs. This includes training setup, model configuration, and evaluation logic.

- `eval_results_*.csv`  
  Validation dataset consisting of **plain language simplification pairs** used for evaluation.

- `additional-baselines.ipynb`  
  Script to compute **additional baseline metrics** on the validation set for comparison against fine-tuned models.

- `semantic_drift_*.json`  
  JSON file containing **analysis metadata**, including intermediate statistics and drift-related measurements.

- `main.pdf`  
  The paper describing methodology, experiments, and findings.

- `README.md`  
  This file.

---

## Overview

Sentence embedding models (e.g., SBERT-style architectures) typically assume symmetric semantic similarity between sentence pairs. While these models aim to produce stable semantic representations, **controlled transformations such as simplification can introduce measurable embedding drift**.

This project explores:

- How embeddings shift under simplification
- Whether semantic similarity is preserved geometrically
- The extent to which fine-tuning mitigates this drift

---

## Getting Started

1. Open the main notebook:
   ```
   2-3-hd.ipynb
   ```

2. Run the cells to:
   - Load the dataset 
   - Initialize or load a sentence embedding model
   - Fine-tune on simplification pairs
   - Evaluate embedding drift metrics

3. (Optional) Run:
   ```
   additional-baselines.ipynb
   ```
   to compute baseline comparisons.

---

## Data

The validation set consists of **sentence pairs where one sentence is a simplified version of the other** sampled from the Wiki-Auto dataset. These pairs enable controlled analysis of semantic preservation versus embedding movement.

---

## Analysis

The repository includes tools to:

- Measure **embedding drift** between complex and simplified sentences
- Compare **pre-trained vs fine-tuned models**
- Evaluate **basic similarity metrics**

---

## Notes

- The project is designed for experimentation and analysis rather than production deployment.
- Paths and filenames assume the repository structure shown above.
- The notebooks are self-contained and can be run sequentially.

---

## Citation

If you use this work, please cite the paper in `main.pdf`.