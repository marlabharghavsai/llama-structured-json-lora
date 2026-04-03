# Structured Output Fine-Tuning: Train Llama 3.2 for Reliable JSON Extraction

[![Model](https://img.shields.io/badge/Model-Llama_3.2_3B-blue.svg)](https://ai.meta.com/llama/)
[![Fine-Tuning Method](https://img.shields.io/badge/Fine--Tuning-LoRA-orange.svg)](https://huggingface.co/docs/peft/conceptual_guides/lora)
[![Framework](https://img.shields.io/badge/Framework-LlamaFactory-green.svg)](https://github.com/hiyouga/LLaMA-Factory)

## Overview

This repository demonstrates the end-to-end methodology, dataset curation, model evaluation, and structural analysis of fine-tuning **Llama 3.2** to reliably parse and extract structured business data (Invoices and Purchase Orders) into strict JSON formats.

Extracting financial data from unstructured text using Large Language Models natively presents a challenge due to "chattiness" (e.g., pre-pending "Here is the extracted JSON:") or inconsistent formatting (e.g., wrapping outputs in \`\`\`json markdown blocks). These behaviors often cause fatal runtime exceptions in automated enterprise pipelines. This project proves how a small, high-quality targeted dataset and LoRA-based fine-tuning can categorically solve these structural output issues, achieving near-perfect parse success rates where traditional prompt engineering falls short.

## Key Highlights

- **Custom Dataset**: A carefully curated dataset of 80 synthetic business documents mapping complex entities into strictly defined JSON.
- **Baseline vs. Fine-Tuning Benchmarks**: A robust comparative evaluation proving fine-tuning’s superiority over sophisticated prompt engineering.
- **Zero-Formatting Failure Goal**: Eliminating implicit context bleed and markdown wrappers to directly emit valid JSON strings that seamlessly pass `json.loads()`.
- **Optimal Hyperparameters**: Thoroughly tested LoRA configurations for a 3B parameter model on domain-specific structural generation tasks.

## Repository Structure

- **`/schema/`**: Markdown definitions specifying the exact structural expectations for the targeted data entities (`po_schema.md` and `invoice_schema.md`).
- **`/data/`**: The customized 80-example training dataset (`curated_train.jsonl`) generated during the data engineering phase and the curation event log (`curation_log.md`).
- **`/eval/`**: Output data, verbose logs, and CSV success tracking representing evaluation stages for the Baseline Llama 3.2 model versus the Fine-Tuned Llama 3.2 model.
- **`/prompts/`**: Prompt templates formulated for baseline instruction testing and structural constraint formatting.
- **`/screenshots/`**: Visual evidence, structural metrics, configuration captures, and results graphs.
- **`build_data.py`**: Python script used to construct and aggregate the structured training data subset.
- **`test_project.py`**: Local validation script ensuring project structural integrity and verification.
- **`report.md`**: Extensive analytical writeup comparing the baseline prompting approach and the structural benefits of full adapter fine-tuning.
- **`training_config.md`**: The exact LoRA hyperparameters, configuration selections, and architectural reasoning applied in LlamaFactory.

## Methodology & Workflow

### 1. Data Curation & Schema Definition
We defined precise JSON schemas for two core business document types: Purchase Orders & Invoices. We synthesized and carefully mapped exactly 80 diverse examples (`curated_train.jsonl`), prioritizing structural coverage over semantic scale. 

### 2. Baseline Model Profiling
We evaluated the base Llama 3.2 model across hold-out sets using sophisticated, heavily constrained few-shot and zero-shot prompts. The base model plateaued at roughly an **80% parse success rate**, primarily failing due to outputting markdown fences or prefacing validation-breaking conversational dialogue.

### 3. LoRA Fine-Tuning Execution
Using the [LlamaFactory](https://github.com/hiyouga/LLaMA-Factory) platform, we performed efficient configuration tuning applying the following properties:
- **Adapter**: LoRA (Low-Rank Adaptation)
- **Rank (r)**: 16 | **Alpha**: 32
- **Epochs**: 3 | **Learning Rate**: 2e-4
*(For comprehensive justifications, read `training_config.md`)*.

### 4. Evaluation and Final Analysis
Upon evaluating the fine-tuned adapter weights, structural validation catapulted. Fine-tuning forcibly eliminated all residual conversational artifacts and markdown fences, causing the model to treat JSON structures as its native grammatical boundaries rather than a stylistic output choice.

Detailed findings are comprehensively aggregated in `report.md`.

## Usage & Navigation

To navigate the artifacts generated in this project:

1. **Review Findings**: Begin with `report.md` to see the analytical outcome of Fine-Tuning vs Prompting.
2. **Examine Parameters**: See `training_config.md` to review how LlamaFactory was configured to build the LoRA adapter.
3. **Verify Integrity**: You can execute the test script to run local verification tests:
   ```bash
   python test_project.py
   ```
4. **Data Inspect**: View the raw curated data located inside the `/data/` directory to see the exact structure utilized for fine-tuning.

---
*This project exemplifies enterprise-ready practices for enforcing explicit programmatic control structures onto contemporary open-weight Foundational Models.*
