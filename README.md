# AI-Assisted Systematic Review Screening

This repository explores the use of Large Language Models (LLMs) as an additional independent reviewer during the title and abstract screening stage of systematic reviews.

The implementation supports the systematic review:

> **Multi-Turn, Open-Domain, Task-Oriented, and Knowledge-Based Dialogue Systems for Adaptive Workplace Learning and Organisational Knowledge Support: A Systematic Review and Meta-Analysis**

## Motivation

Title and abstract screening is a resource-intensive process that typically requires multiple independent reviewers to minimize selection bias and improve reliability. This project investigates whether an LLM can provide an additional, consistent assessment by applying predefined eligibility criteria to each study.

The LLM is intended to complement—not replace—human reviewers by providing an independent screening decision that can be compared against reviewer judgments to strengthen the rigor and transparency of the study selection process.

## Objectives

* Apply predefined inclusion and exclusion criteria consistently.
* Generate structured inclusion/exclusion decisions based solely on titles and abstracts.
* Provide concise evidence supporting each decision.
* Produce reproducible screening outputs for comparison with human reviewers.
* Enhance the methodological rigor of the screening phase through an additional independent assessment.

## Workflow

1. Read study records from a CSV file.
2. Evaluate each title and abstract using a predefined screening prompt.
3. Generate a structured decision and supporting evidence.
4. Export all screening decisions to a CSV file.
5. Compare AI decisions with those of the human reviewers during the review process.

## Repository Structure

```text
.
├── data/
│   ├── papers.csv
│   └── screening_results.csv
├── prompt.txt
├── screen.py
├── requirements.txt
├── .env.example
└── README.md
```

## Technologies

* Python
* OpenAI API
* pandas
* python-dotenv
* tqdm

## Disclaimer

This project is intended to support evidence synthesis by adding an independent AI-assisted screening layer. Final inclusion and exclusion decisions remain the responsibility of the human review team.
