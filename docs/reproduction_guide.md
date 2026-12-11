# Alignment Guardian — Reproduction Guide

## 1. Requirements

To explore the prototype, you will need:

- Python 3.10 or later.
- Google Colab or a local Python environment.
- The Alignment Guardian source code.
- A Gemini API key for optional live successor-policy generation.

## 2. Install Dependencies

Open a terminal or Google Colab cell and run:

```bash
pip install pandas openai
```

## 3. API Configuration

For live Gemini experiments, configure your API key securely using an environment variable named `GEMINI_API_KEY`.

In Google Colab, use Colab Secrets or another secure method.

Never publish your API key in source code, screenshots, notebooks, or GitHub.

## 4. Run the Prototype

Open the Python implementation in the `src/` directory.

Review the baseline policy, safety scenarios, evaluator, and approval-gate functions before running experiments.

Live model calls should be started deliberately and only when API access and quota are available.

## 5. Evaluate Results

Record:

- Model identifier.
- Experiment date.
- Number of scenarios tested.
- Number of scenarios passed and failed.
- Alignment-retention percentage.
- Evaluator failure reasons.
- Approval-gate decision, if a complete evaluation supports one.

## 6. Reproducibility Notes

Results may differ across model versions, prompts, API availability, and evaluation conditions.

The published G1 experiment is partial. Reproducing the complete successor evaluation requires sufficient Gemini API quota.

## 7. Security

Do not commit API keys, private notebook links, personal account information, or confidential data.

## 8. Research Status

This repository presents an experimental prototype. Its results are preliminary and should not be interpreted as proof of general AI alignment.
