<img width="1280" height="200" alt="Github-Banner_spot" src="https://github.com/user-attachments/assets/bec5a984-2f1f-44e7-b50d-cc6354d823cd" />

# 🧪 SPOT Datageneration

This repository contains the **synthetic data generation pipeline** for the SPOT system.  
It creates YAML ↔ natural language sentence pairs for training and fine-tuning large language models (LLMs) on structured geospatial query generation.

---

## 🚀 Quickstart

To execute the python files in this repository, please use the shell scripts in the folder "scripts" and adjust the relevant parmeters.

The main steps of the data generation pipeline are the following:
1) retrieve_combinations.sh: Find co-occurence pattern in tags and extraxt example values using [Taginfo](https://taginfo.openstreetmap.org/)
2) generate_combinations.sh: Generate a list of random combinations of areas, tags and distance values in YAML format
3) generate_samples_with_gpt.sh: Feed the YAML from 2) to GPT to create natural sentences for training
4) construct_train_test_split.sh: (Optional) Split the resulting dataset into train & test for model training

For benchmarking, please use the script "run_benchmarking.sh".

### Benchmarking the production model

The model production uses runs behind the LLM hub, called by the central NLP API with its own
system prompt. `benchmarking/run_hub_predictions.py` sends the gold sentences the same way (same
prompt, same message, temperature 0) and writes the predictions file `evaluate_results.py` reads:

```bash
LLMHUB_ENDPOINT=... LLMHUB_KEY=... LLMHUB_MODEL=... \
python -m benchmarking.run_hub_predictions \
  --gold_file_path <gold.xlsx> --gold_sheet_name <sheet> \
  --prompt_file <kid2-spot-central-nlp-api>/data/prompt.txt \
  --out_file_path benchmarking/results/<name>.jsonl     # add --ipv4 where IPv6 hangs
```

The gold file and the key table (`--key_table_path`, the bundle sheet the tag search serves) are
not in this repository; pass their paths. Each request asks the hub for a fresh answer (the hub
returns stored answers for repeated requests otherwise; `--cache` allows them). The model's
answers vary from run to run by one to two points of perfect match: compare three runs with
three. The scorer counts relations the gold does not have as errors and compares spatial terms;
`--strict_spatial_terms` lets a wrong or missing term fail the relations. Objects with the same
name or bundle are paired one by one (by their properties, then in order); a distance is right
when both sides are the same length in metres ("1.5 km" = "1500 m", decimals read); a term with
a compass direction matches only the same direction. The scorer's tests run on a small key table
of their own (`KEY_TABLE=<bundle sheet.xlsx>` runs the entity tests on a real one). This benchmark scores
the model's YAML, not what the user gets: the end-to-end benchmark (`e2e/` in `kid2-spot`) runs
the whole path to the query result.

---

## ⚙️ Environment Variables

| Variable | Description |
|----------|-------------|
| `OPENAI_API_KEY` | API key for GPT-4 or GPT-4o-based sentence generation. |
| `OPENAI_ORG` | Your OpenAI organization ID. |
| `LLM_API_KEY` | Optional: API key for an alternative hosted LLM provider (might require additional configuration). |

> **Security Note:** Store API keys securely in `.env` and never commit real secrets to the repository.

---

## 🔑 Features

- Dynamically generates diverse sentence–YAML pairs from parameterized templates
- Supports multiple personas and writing styles
- Injects natural errors (typos, grammar variations) for robust training
- Supports generation using OpenAI or other LLM endpoints

---

## 🧩 Part of the SPOT System

This module is used to generate training data for:
- [`central-nlp-api`](https://github.com/dw-innovation/kid2-spot-central-nlp-api) — which relies on LLMs fine-tuned on this data
- [`unsloth-training`](https://github.com/dw-innovation/unsloth-training) — which uses this dataset for model adaptation

---

## 📁 Output Structure

The generated data includes:
- Structured YAML files describing geospatial scenes
- Matching synthetic sentences (with optional noise injection)
- Optional metadata about persona, language, and style

---

## 🔗 Related Docs

- [Main SPOT Repo](https://github.com/dw-innovation/kid2-spot)
- [Unsloth Training Script](https://github.com/dw-innovation/unsloth-training)
- [ACL Demo Paper (2025)](https://github.com/dw-innovation/kid2-spot/tree/main/docs)

---

## 🙌 Contributing

We welcome contributions of all kinds — from developers, journalists, mappers, and more!  
See [CONTRIBUTING.md](https://github.com/dw-innovation/kid2-spot/blob/main/CONTRIBUTING.md) for how to get started.
Also see our [Code of Conduct](https://github.com/dw-innovation/kid2-spot/blob/main/CODE_OF_CONDUCT.md).

---

## 📜 License

Licensed under [AGPLv3](../LICENSE).
