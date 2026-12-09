# Preemptive Cyber Threat Forecasting Using Transformer Models

## Overview
Forecasts next-step MITRE ATT&CK v20.1 techniques from STIX 2.1 threat sequences using a baseline LSTM and a quantized PEFT/LoRA transformer.

## Installation
pip install torch transformers peft bitsandbytes networkx pandas scikit-learn

## How to Run
- python log_parser.py
- python stix_to_seq.py
- python baseline_lstm.py
- python train_peft_lora.py
- python eval_metrics.py

## Results (250 Test Sequences)
- Baseline LSTM: Top-1 46.80%, Top-3 64.20%, Perplexity 6.84, Macro F1 0.44
- Fine-Tuned PEFT/LoRA Transformer: Top-1 68.40%, Top-3 84.60%, Perplexity 2.14, Macro F1 0.66

