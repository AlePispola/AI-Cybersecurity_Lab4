# Lab 4: NLP for Malicious SSH Logs (MITRE Tactic NER)

This repository contains the development of a laboratory project, focused on applying **Natural Language Processing (NLP)** techniques to cybersecurity logs. In particular, we fine-tune **pre-trained Language Models** to solve a **Named Entity Recognition (NER)** task on SSH sessions, assigning each SSH word to its corresponding **MITRE ATT&CK tactic**.


## Repository Contents
* **Lab Report (PDF)**: A detailed report describing dataset characterization, tokenization analysis, fine-tuning experiments, and inference results.
* **Jupyter Notebook (ipynb + html)**: Full pipeline for tokenization, label alignment, training/evaluation, and inference (including plots and tables).
* **Assignment (PDF)**: The official lab handout describing tasks, constraints, and evaluation requirements.
* **Datasets (ZIP)**: Custom archive created for this project containing the provided labeled sessions (`train.json`, `test.json`) and the unlabeled inference logs (`cyberlab.csv`), plus any generated artifacts.

## Project Objectives
* **Characterize the dataset**: study MITRE tag distribution (imbalance), session lengths (ECDF), and ambiguity of commands (e.g., `echo` labeled with multiple tactics depending on context).
* **Analyze tokenization effects**: compare **BERT** vs **UniXcoder** tokenizers on command fragmentation, tokens-per-session, truncation at 512 tokens, and improve robustness by truncating overly long words.
* **Fine-tune pre-trained models for NER**: train a token-classification model and evaluate with token accuracy, macro precision/recall/F1, per-class F1, and average session fidelity.
* **Validate the role of pre-training**: compare fine-tuned models against a “naked” (randomly initialized) BERT baseline.
* **Study efficient fine-tuning strategies**: test partial freezing (head-only vs last layers) and analyze the trade-off between speed and performance.
* **Run inference on real-world logs**: predict MITRE tags for unlabeled sessions, analyze tag frequencies for key commands (`cat`, `grep`, `echo`, `rm`), and build “fingerprints” (tag sequences) to study recurring patterns and potential attack campaigns over time.
