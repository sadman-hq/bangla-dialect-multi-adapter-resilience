# Fault Injection and Cost Evaluation of Resilience-by-Design Multi-Adapter LLM Serving for Dialect-Aware Bangla Sentiment Analysis

Code accompanying the paper. The study fine-tunes QLoRA adapters for Bangla regional-dialect sentiment analysis, serves them with a multi-adapter vLLM server behind a resilient gateway, injects faults under load and reports availability, recovery time, latency against a 2 s target, worst-dialect quality and cost, combined in the Resilience-aware Dialect Fairness (RDF) score.

## Repository layout

| Path | Purpose |
|---|---|
| `notebooks/01_finetune_dialect_adapters_colab.ipynb` | Adapter training and offline evaluation (Google Colab, A100 recommended) |
| `notebooks/02_cloud_fault_injection_serving_kaggle.ipynb` | Serving stack, fault injection, cost and RDF (Kaggle, 2x T4) |
| `data/` | Instructions for obtaining the corpora |
| `requirements.txt` | Python dependencies |

## Pipeline

1. **Notebook 01.** Fine-tunes QLoRA adapters (pooled and per-dialect, Tasks A, B and X) on Llama-3.2-3B-Instruct, BanglaLLama-3.2-3B and Gemma-3-4B-it, trains the TF-IDF dialect router and TF-IDF baseline, and runs the offline analyses (macro-F1 with bootstrap CIs, McNemar tests, calibration, transfer, consistency, tokenizer fragmentation and Integrated Gradients). It writes the bundle that notebook 02 needs, namely the five Llama adapter folders, `router.joblib`, `routing.json`, `prompt_config.json`, `cloud_test_set.csv`, `strategy_offline_metrics.csv` and the merged dataset.
2. **Notebook 02.** Starts vLLM with the pooled and four dialect adapters and runs the gateway, supervisor, load generator and fault scenarios E0 to E7, the ablations and the two-replica variant V3. It then builds all tables and figures and zips them into `cloud_resilience_results.zip`.

## Running

**Notebook 01.** Mount Google Drive, set `DATA_PATH` and `OUT_ROOT` in Block 3, and accept the Hugging Face licences for `meta-llama/Llama-3.2-3B-Instruct` and `google/gemma-3-4b-it` with the account whose token you add as a Colab secret. Seed 42 is used throughout.

**Notebook 02.** Create a Kaggle notebook with GPU T4 x2 and Internet on, add the Hugging Face token as the secret `HF_TOKEN`, attach the bundle from notebook 01 as an input, and set `PRICE_PER_HOUR` (0.526 USD/h for AWS g4dn.xlarge) and `PRICE_CHECKED_ON` in the first cell. Use Save & Run All. A full run takes about 8 to 9 GPU hours, and `STATUS.txt` in the output reports COMPLETE or INCOMPLETE.

## Notes

* The notebooks are kept exactly as they were run, including paths such as `/content/drive/MyDrive/...` and `/kaggle/...`, which you need to adapt to your own environment.
* Model weights, adapters and result files are not stored in this repository.
* Base models are subject to their own licences on Hugging Face.

## Licence and citation

Add a licence file and the final citation once the paper is published.
