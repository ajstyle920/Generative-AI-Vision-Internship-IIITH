# Assignment 02 — Logistics Domain Fine-Tuning

## Overview

Fine-tuned **Qwen2.5-7B** for logistics-domain instruction following using **LoRA/PEFT**, **4-bit quantization**, and **Unsloth** for memory-efficient training.

## Workflow

1. Loaded and prepared Qwen2.5-7B using Unsloth with 4-bit quantization.
2. Configured LoRA adapters across attention and MLP projection layers.
3. Prepared a logistics-domain instruction dataset with 50 training examples.
4. Formatted instruction, context, and response pairs with tokenizer-aware preprocessing.
5. Fine-tuned the model using Hugging Face **TRL SFTTrainer**.
6. Monitored training runtime and GPU memory utilization.
7. Ran domain-specific inference and business-scenario tests.
8. Evaluated the model on 10 unseen logistics scenarios using automated keyword/domain-relevance scoring.
9. Built an interactive logistics assistant for inference.
10. Saved the trained LoRA adapter and tokenizer for reuse.

## Training Configuration

| Parameter | Value |
|---|---|
| Base Model | Qwen2.5-7B |
| Fine-Tuning | LoRA / PEFT |
| Quantization | 4-bit |
| LoRA Rank | 16 |
| Max Sequence Length | 2048 |
| Training Examples | 50 |
| Evaluation Examples | 10 |
| Epochs | 5 |
| Max Steps | 30 |
| Learning Rate | 2e-4 |
| Optimizer | AdamW 8-bit |
| GPU | NVIDIA Tesla T4 |

## Evaluation

The fine-tuned model was tested on unseen logistics scenarios covering:

- Shipment delays and customs
- Inventory shortages
- Replenishment and safety stock
- Warehouse bottlenecks
- Carrier performance
- Inventory discrepancies

**Evaluation metric:** Keyword coverage / domain relevance  
**Average keyword coverage:** `45.83%`

## Output

The trained **LoRA adapter and tokenizer** were saved locally in `lora_model/`.

## Tech Stack

`Python` · `PyTorch` · `Hugging Face Transformers` · `TRL` · `PEFT` · `LoRA` · `Unsloth` · `Qwen2.5-7B`
