---
license: apache-2.0
base_model:
  - Qwen/Qwen4-35B-A3B
---

# 🦴 **Shani** — by Kalarislabs

**Shani** is an open post-training release from **Kalaris Labs** (Kalarislabs), built on **Qwen/Qwen4-35B-A3B** (Qwen4-35B-A3B) and released under the **Apache 2.0** license.

This repository hosts part 1 of the **Shani release chain**: full fine-tune → LoRA adapter → quantized GGUF.

## Release chain

1. **Full fine-tuned model — [Kalarislabs/Shani](https://huggingface.co/Kalarislabs/Shani)**
2. **LoRA adapter — [Kalarislabs/Shani-LoRA](https://huggingface.co/Kalarislabs/Shani-LoRA)**
3. **Quantized GGUF — [Kalarislabs/Shani-GGUF](https://huggingface.co/Kalarislabs/Shani-GGUF)**

## Base model — Qwen/Qwen4-35B-A3B

- Multimodal MoE (~57B total params / ~3B active; 35B + 20.5B PLE + 2B MTP), 256 experts (8 routed + 1 shared).
- Native context: **1,048,576 tokens**.
- Thinking modes via reasoning_effort (xhigh / high / low / off).
- Built-in MTP multi-step drafter (+1.2–1.4x decode speed).
- License: Apache 2.0.

## Training pipeline

1. **SFT (full FT / release-grade competence):** Unsloth FastLanguageModel SFT or TRL SFTTrainer (bf16, gradient checkpointing, assistant-only/completion-only loss, packing).
2. **Online RL:** **Halo** online GRPO / RLVR with verifiable coding reward (+ White Circle policy score); continual-learning substrate **Trajectory AI** (trajectories → rewards → GRPO → evals → inference).
3. **Final full FT for release.**

## Evaluation / release gate

- Terminal Bench 4.1, SWE-bench Verified, SWE-bench Pro (hard), DeepSWE, FrontierCode-AA, NL2Repo, APEX Agents; secondary: BFCL v3 tool calling, RULER long context, GSM8K / MATH-500 / MMLU-Pro.

## Artifacts

| Repo | Contents |
|---|---|
| Kalarislabs/Shani | Full fine-tuned (merged / full-precision) checkpoint |
| Kalarislabs/Shani-LoRA | bf16 LoRA adapter (r=64, α=128, all-linear over attn + MoE gate/up/down) |
| Kalarislabs/Shani-GGUF | Unsloth Dynamic v3.x GGUF (e.g. UD-Q4_K_XL / UD-IQ4_XS; UD-Q8_K_XL max quality) |

## License

Apache 2.0.
