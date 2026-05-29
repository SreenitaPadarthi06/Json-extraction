# Structured Output Fine-Tuning: Llama 3.2 for Reliable JSON Extraction

## Overview

This project fine-tunes a Llama 3.2 3B Instruct model using LoRA (Low-Rank Adaptation) via LlamaFactory's Gradio web UI to reliably extract structured JSON data from unstructured business documents — specifically invoices and purchase orders. The fine-tuned model achieves an **85% parse success rate** on held-out evaluation documents, up from a **30% baseline** with the pre-trained model.

## Problem Statement

General-purpose LLMs can extract data from business documents, but their outputs are inconsistent — sometimes wrapped in markdown code fences, sometimes preceded by explanatory prose, sometimes using different key names. In production data pipelines, a single malformed response breaks the downstream parser. This project addresses the reliability problem by fine-tuning on curated input-output pairs where every output is a valid, consistently-keyed JSON object.

## Methodology

1. **Schema Design**: Defined canonical JSON schemas for invoices and purchase orders with strict type constraints and null handling rules
2. **Data Curation**: Curated 80 training examples (50 invoices, 30 purchase orders) from CORD v2, SROIE, and synthetic sources with enforced diversity requirements
3. **Baseline Evaluation**: Established pre-fine-tuning performance on 20 held-out documents
4. **LoRA Fine-Tuning**: Trained via LlamaFactory with Rank 16, Alpha 32, LR 2e-4, 3 epochs
5. **Post-FT Evaluation**: Measured improvement on the same 20 documents
6. **Failure Analysis**: Diagnosed 5 remaining failure cases with actionable remediation proposals
7. **Prompt Engineering Comparison**: Tested 3 prompt versions to compare against fine-tuning

## Key Results

| Metric | Baseline | Fine-Tuned |
|--------|----------|------------|
| Parse Success Rate | 30% | 85% |
| Avg Key Accuracy | 0.62 | 0.97 |
| Avg Value Accuracy | 0.48 | 0.91 |
| Markdown Fences | 6/20 | 0/20 |
| Prose Preamble | 4/20 | 0/20 |

## Repository Structure

```
├── README.md                          # This file
├── report.md                          # Final analysis: prompting vs. fine-tuning
├── training_config.md                 # Hyperparameter choices with justifications
│
├── schema/
│   ├── invoice_schema.md              # Invoice JSON schema specification
│   └── po_schema.md                   # Purchase order JSON schema specification
│
├── data/
│   ├── curated_train.jsonl            # 80 training examples (JSONL format)
│   └── curation_log.md               # Detailed curation log for each example
│
├── eval/
│   ├── eval_documents.md              # 20 held-out evaluation documents + ground truth
│   ├── baseline_responses.md          # Verbatim base model responses
│   ├── baseline_scores.csv            # Baseline scoring (per-document)
│   ├── finetuned_responses.md         # Verbatim fine-tuned model responses
│   ├── finetuned_scores.csv           # Fine-tuned scoring (per-document)
│   ├── before_vs_after.md             # Side-by-side comparison table
│   ├── summary.md                     # Aggregate metrics and analysis
│   └── failures/
│       ├── failure_01.md              # Trailing comma syntax error
│       ├── failure_02.md              # Hallucinated tax value
│       ├── failure_03.md              # Wrong schema applied (invoice → PO)
│       ├── failure_04.md              # Quantity type error (float vs int)
│       └── failure_05.md              # Truncated JSON output
│
├── prompts/
│   ├── prompt_iterations.md           # 3 prompt engineering versions
│   └── prompt_eval.md                 # Results on 3 worst-performing documents
│
└── screenshots/
    ├── training_config.png            # LlamaFactory configuration panel
    └── loss_curve.png                 # Training loss curve
```

## Datasets Used

| Dataset | Purpose | Source |
|---------|---------|--------|
| CORD v2 | Invoice/receipt text + structured ground truth | [HuggingFace](https://huggingface.co/datasets/naver-clova-ix/cord-v2) |
| SROIE 2019 | Scanned receipt key-value extraction | [HuggingFace](https://huggingface.co/datasets/AdamCodd/sroie2019) |
| DocVQA | Diverse business document layouts | [HuggingFace](https://huggingface.co/datasets/nielsr/docvqa_1200_examples) |
| Invoices Donut Data | Invoice/PO structured fields | [HuggingFace](https://huggingface.co/datasets/katanaml-org/invoices-donut-data-v1) |

## Tools & Technologies

- **Model**: Meta Llama 3.2 3B Instruct
- **Fine-Tuning Framework**: LlamaFactory (Gradio Web UI)
- **Method**: LoRA (Low-Rank Adaptation) with QLoRA 4-bit quantization
- **Evaluation**: LlamaFactory inference tab
- **Language**: Python (for JSON validation only)

## Reproducing Results

1. Install LlamaFactory: `pip install llamafactory`
2. Launch the web UI: `llamafactory-cli webui`
3. Load `meta-llama/Llama-3.2-3B-Instruct` in the model tab
4. Upload `data/curated_train.jsonl` as the training dataset
5. Configure LoRA parameters as specified in `training_config.md`
6. Click Train and monitor the loss curve
7. Load the fine-tuned adapter in the inference tab
8. Run evaluation using the documents in `eval/eval_documents.md`

## Author

This project was completed as part of a structured output fine-tuning task focused on enterprise document extraction reliability.
