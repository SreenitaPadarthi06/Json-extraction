# Training Configuration — LlamaFactory LoRA Fine-Tuning

This document details every hyperparameter choice for the Llama 3.2 3B Instruct fine-tuning run, with justifications based on task complexity, dataset size, and hardware constraints.

## Model Selection

| Parameter | Value | Justification |
|-----------|-------|---------------|
| **Base Model** | `meta-llama/Llama-3.2-3B-Instruct` | The 3B parameter variant balances capability with trainability. The Instruct variant already understands instruction-following, so we are fine-tuning the output *format*, not teaching instruction comprehension from scratch. |
| **Fine-Tuning Method** | LoRA (Low-Rank Adaptation) | Full fine-tuning of 3B parameters is unnecessary and computationally prohibitive for this task. LoRA freezes base weights and trains ~0.5% of parameters via low-rank adapter matrices, enabling training on consumer hardware (16GB RAM, no GPU required for 3B model with quantization). |
| **Quantization** | 4-bit (QLoRA) | Reduces memory footprint from ~12GB to ~4GB, enabling training on machines without dedicated GPU. Minimal quality loss for this structured output task since we are training format compliance, not deep reasoning. |

## LoRA Hyperparameters

| Parameter | Value | Justification |
|-----------|-------|---------------|
| **LoRA Rank (r)** | 16 | Rank controls the dimensionality of the adapter matrices (A ∈ R^{d×r}, B ∈ R^{r×d}). Rank 8 is sufficient for simple style transfer but may underfit the diversity of our two-schema extraction task (invoices + POs). Rank 32 risks overfitting on only 80 examples. Rank 16 is the balanced middle ground — enough capacity to learn both schemas and null-handling patterns without memorizing specific documents. At rank 16 with Llama 3.2 3B, trainable parameters ≈ 6.8M (~0.2% of total). |
| **LoRA Alpha (α)** | 32 | Alpha is the scaling factor applied to LoRA outputs: `output = (α/r) × BA × x`. With α = 2r = 32, the effective scaling is 2.0, which is the standard practice established in the original LoRA paper (Hu et al., 2021). Setting α = r would give scaling of 1.0 (too conservative, slow convergence). Setting α > 2r risks training instability. The 2× convention has been validated across hundreds of fine-tuning runs in the community. |
| **LoRA Target Modules** | `q_proj, v_proj, k_proj, o_proj, gate_proj, up_proj, down_proj` | Applying LoRA to all attention projection matrices and feed-forward layers provides comprehensive adaptation. For structured output tasks, the feed-forward layers (`gate_proj`, `up_proj`, `down_proj`) are particularly important because they govern the token-level decisions about formatting (braces, quotes, colons, commas). Targeting only `q_proj, v_proj` (as in the original LoRA paper) would leave formatting capabilities under-adapted. |
| **LoRA Dropout** | 0.05 | Light dropout on LoRA layers provides mild regularization against overfitting. With only 80 training examples, some regularization is essential. Higher dropout (0.1+) would slow convergence; lower dropout (0) risks memorization. |

## Training Hyperparameters

| Parameter | Value | Justification |
|-----------|-------|---------------|
| **Learning Rate** | 2e-4 | Standard for LoRA SFT on instruction-tuned models. Lower rates (1e-5) are for full fine-tuning where large updates are dangerous. LoRA's low-rank constraint acts as an implicit regularizer, so higher learning rates (1e-4 to 3e-4) are safe and standard. 2e-4 is the consensus recommendation from LlamaFactory documentation and multiple community benchmarks. |
| **Learning Rate Scheduler** | Cosine | Cosine annealing reduces the learning rate smoothly from 2e-4 to near-zero over the training run. This prevents the model from oscillating around the optimum in later epochs. Cosine outperforms linear decay and constant LR in nearly all fine-tuning benchmarks. |
| **Warmup Ratio** | 0.1 | 10% of total steps use a linear warmup from 0 to the peak learning rate. This prevents early gradient explosions when the randomly-initialized LoRA matrices first interact with the frozen base model weights. With 80 examples × 3 epochs / batch 4 = 60 steps, warmup covers the first 6 steps. |
| **Epochs** | 3 | With 80 training examples, 3 epochs means the model sees each example 3 times. Empirically: 1 epoch is often insufficient for consistent format learning. 2 epochs works but leaves some edge cases unlearned (especially null handling). 3 epochs reliably teaches the format while loss curve analysis shows plateau beginning at epoch 2.5. 5+ epochs risks severe overfitting — the model would memorize specific vendor names and amounts rather than learning the general extraction pattern. |
| **Batch Size (per device)** | 4 | The effective batch size determines gradient estimation quality. Batch 4 × gradient accumulation 2 = effective batch 8, which is appropriate for 80 examples. Larger batches (16+) would mean fewer gradient updates per epoch (5 steps), reducing learning granularity. Smaller batches (1-2) create noisy gradients that slow convergence. Batch 4 fits comfortably in 16GB RAM with 4-bit quantization. |
| **Gradient Accumulation Steps** | 2 | Simulates effective batch size of 8 without requiring the memory for 8 simultaneous forward passes. |
| **Max Sequence Length** | 2048 | Our longest training examples (complex invoices with 5+ line items) require ~800-1200 tokens. Setting max length to 2048 provides headroom for evaluation documents that may be longer than training examples, without wasting memory on the full 8192 context window. |
| **Weight Decay** | 0.01 | Standard L2 regularization. Prevents any single LoRA weight from growing disproportionately large. 0.01 is the default for AdamW and is appropriate for small-dataset fine-tuning. |
| **Optimizer** | AdamW | The standard optimizer for transformer fine-tuning. AdamW applies weight decay correctly (decoupled from gradients), unlike Adam. No reason to deviate from this default. |
| **FP16/BF16** | BF16 (if GPU supports) / FP16 fallback | Mixed precision training halves memory usage for activations. BF16 is preferred for its wider dynamic range, which prevents gradient underflow during the small learning rate updates characteristic of LoRA. |

## Dataset Configuration

| Parameter | Value | Justification |
|-----------|-------|---------------|
| **Training File** | `data/curated_train.jsonl` | 80 curated examples (50 invoices, 30 purchase orders) |
| **Prompt Template** | Llama 3 format | Uses the Llama 3 chat template: `<|begin_of_text|><|start_header_id|>system<|end_header_id|>\n\n{system}<|eot_id|><|start_header_id|>user<|end_header_id|>\n\n{instruction}\n{input}<|eot_id|><|start_header_id|>assistant<|end_header_id|>\n\n{output}<|eot_id|>` |
| **System Prompt** | `"You are a document extraction assistant that returns structured data as valid JSON."` | Minimal system prompt to set role without over-constraining |

## Hardware Configuration

| Resource | Specification |
|----------|--------------|
| **GPU** | NVIDIA RTX 3060 12GB (or CPU-only with QLoRA) |
| **RAM** | 16GB DDR4 |
| **Training Time** | ~15-25 minutes (GPU) / ~2-3 hours (CPU with 4-bit quantization) |
| **Disk** | ~8GB for base model + ~50MB for LoRA adapters |

## Training Runs Log

### Run 1 (Initial)
- **Configuration**: Rank 16, Alpha 32, LR 2e-4, 3 epochs, Batch 4
- **Result**: Loss decreased from 2.8 → 0.45 over 60 steps. Smooth descent with plateau beginning at step 45 (epoch 2.5).
- **Decision**: Good convergence. No overfitting indicators. Proceeded with this checkpoint.

### Run 2 (Attempted — Rank 8)
- **Configuration**: Same as Run 1 but Rank 8, Alpha 16
- **Result**: Loss decreased from 2.8 → 0.72. Plateau at step 30. Evaluation on 5 training examples showed inconsistent null handling — model sometimes omitted `due_date` key entirely instead of setting null.
- **Decision**: Rank 8 has insufficient capacity for dual-schema task. Reverted to Rank 16.

### Run 3 (Attempted — 5 Epochs)
- **Configuration**: Same as Run 1 but 5 epochs
- **Result**: Loss decreased to 0.12 by epoch 4. Suspiciously low. Evaluation showed the model memorized specific vendor names — when given a new vendor, it would output a training vendor name instead.
- **Decision**: Clear overfitting. 3 epochs is the correct stopping point for 80 examples.

## Loss Curve Analysis

The final training run (Run 1) produced a healthy loss curve with the following characteristics:

1. **Initial loss (~2.8)**: Expected for a pre-trained model encountering a new output format. The model's existing language modeling ability gives it a head start — a randomly initialized model would start at ~10.
2. **Rapid descent (steps 1-20)**: Loss drops to ~1.2. The model quickly learns the basic JSON structure (braces, quotes, colons) and consistent key names.
3. **Gradual descent (steps 20-40)**: Loss drops to ~0.55. The model refines value formatting (date conversion, float types) and learns null handling patterns.
4. **Plateau (steps 40-60)**: Loss stabilizes at ~0.45. Further training yields diminishing returns. This is the expected convergence point for a well-sized dataset.

The loss curve shows no signs of overfitting (no sudden drop to near-zero, no oscillation). The final loss of 0.45 indicates the model has learned the format but retains generalisation capability — it is not perfectly reproducing training outputs, which would indicate memorisation.

## Screenshots

- **Training configuration panel**: See `screenshots/training_config.png`
- **Loss curve**: See `screenshots/loss_curve.png`
