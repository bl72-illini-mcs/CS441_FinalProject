# Network Intrusion Detection Dataset

## Project Overview

This repository contains independently collected network-flow
datasets and experimental results for the CS441 Applied Machine
Learning final project at the University of Illinois
Urbana-Champaign.

The project investigates Logistic Regression, Gaussian Mixture
Models (GMMs), and Random Forest for network intrusion detection
and attack classification.

## Independent Collection

| Dataset | Total Flows | BENIGN | PortScan |
|---|---:|---:|---:|
| Training | 280 | 80 | 200 |
| Validation | 297 | 97 | 200 |
| Test | 236 | 70 | 166 |

Files are located in `data/independent_collection/`.

## Independent Evaluation

| Dataset | Total Flows | BENIGN | PortScan |
|---|---:|---:|---:|
| Initial Test | 530 | 330 | 200 |
| Matched-Interface Test | 401 | 201 | 200 |
| Final Targeted Test | 404 | 204 | 200 |

Files are located in `data/independent_evaluation/`.

The two final 404-flow CSV files represent the same observations
in different feature formats.

- final_test_404_labeled.csv: Extracted and labeled flow features.
- final_test_404_model_ready.csv: 76 numerical features and labels,
  excluding Destination Port.

## Data Collection and Annotation

Network traffic was collected using tcpdump and processed using
a Python-CICFlowmeter feature extraction pipeline.

BENIGN and PortScan labels were assigned based on controlled
traffic generation conditions.

The final targeted experiment was conducted following earlier
diagnostic evaluations to investigate feature sensitivity and
distribution shift.

## Privacy

Directly identifying metadata, including source IP addresses,
destination IP addresses, flow identifiers, and timestamps,
was removed from the released datasets.

Session identifiers were replaced with anonymous identifiers
while preserving session groupings.

Raw packet captures are not included.

## Experimental Results

The models/ and results/ directories contain:

- Initial baseline comparisons
- Controlled model comparisons
- Validation-based threshold selection
- GMM feature selection experiments
- Feature compatibility ablation
- Independent evaluation results
- Multiclass classification results
- Unknown-attack detection experiments
- Statistical significance tests

## Benchmark Dataset

The original CICIDS2017 benchmark dataset is not redistributed
in this repository.

It is available from the Canadian Institute for Cybersecurity:

https://www.unb.ca/cic/datasets/ids-2017.html

## Limitations

The independently collected datasets focus on BENIGN and
PortScan traffic under controlled conditions. They do not
represent all real-world network environments or attack types.

The final targeted dataset was collected following diagnostic
experiments and should not be interpreted as an unbiased
evaluation of general real-world deployment performance.

## Author

Beomjong Lee
University of Illinois Urbana-Champaign
CS441 Applied Machine Learning
Fall 2026
