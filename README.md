# Hi, I'm Hari Nandigam

I run small, reproducible experiments on open LLMs and AI agents, and publish the code, raw results and verdicts.

Most of my work asks one narrow question, fixes the setup before measuring, and reports the result as it came out, including when it is inconclusive.

## What I work on

- **Quantization and fine-tuning:** GPTQ vs AWQ vs HQQ, GGUF ladders, QLoRA vs LoRA, and whether a fine-tune survives quantization
- **Agents:** architecture comparisons under timeouts and crashes, token overhead, prompt caching and cost variance
- **Evaluation:** benchmark noise, judge bias, calibration, structured-output reliability
- **Inference on modest hardware:** Colab and Kaggle GPUs (L4, T4) and CPU-only runs

## Selected experiments

| Repo | Question |
|---|---|
| [finetune-survives-quantization](https://github.com/nankris/finetune-survives-quantization) | How much of a fine-tune's accuracy gain survives GGUF and NF4 quantization? |
| [gptq-awq-hqq](https://github.com/nankris/gptq-awq-hqq) | GPTQ vs AWQ vs HQQ 4-bit quantization of Qwen3-8B on MMLU and ARC |
| [qlora-vs-lora-noninferiority](https://github.com/nankris/qlora-vs-lora-noninferiority) | Is QLoRA within one accuracy point of LoRA at under half the VRAM? |
| [fullft-vs-lora-3seeds](https://github.com/nankris/fullft-vs-lora-3seeds) | Registered three-seed test of full fine-tuning versus LoRA |
| [agent-seven-architectures](https://github.com/nankris/agent-seven-architectures) | One refund agent built seven ways in LangGraph, tested under timeouts and crashes |
| [eval-noise-two-points](https://github.com/nankris/eval-noise-two-points) | Is a two-point benchmark gain real, or test-set sampling noise? |

## Writing

I write up these experiments on **[Tech in General](https://nandigamharikrishna.substack.com)**.

## Find me

- Substack: [Tech in General](https://nandigamharikrishna.substack.com)
- X: [@N__Hari_Krishna](https://x.com/N__Hari_Krishna)
