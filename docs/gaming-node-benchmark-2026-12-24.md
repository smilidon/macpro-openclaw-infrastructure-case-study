# Gaming node: local inference benchmark, 2026-12-24

These measurements are from a separate Windows PC (Ryzen 5 1600, Radeon RX 6600 8 GB, 16 GiB DDR4-2400), **not** the 2013 Mac Pro that hosts Thumbo. This was a benchmark, not a deployment.

| Model (Q4_K_M) | ARC-Challenge | GSM8K | Generation (tg128, tokens/s) | Prompt (pp512, tokens/s) |
|---|---:|---:|---:|---:|
| Qwen3.5-9B | 47/50 | 20/20 | 35.32 ± 0.10 | 461.85 ± 0.19 |
| Qwen3.5-4B | 47/50 | 17/20 | 57.69 ± 0.42 | 865.43 ± 7.63 |

The 9B model answered three more math questions correctly on this sample. The 4B model generated tokens faster and used less dedicated GPU memory (sampled peak 3,001 MiB versus 5,284 MiB). Windows committed memory reached 94% of the system commit limit during the 9B run.

**Method.** llama.cpp b13706, Vulkan, Unsloth GGUF weights. Each model completed 80 single-stream requests with prompt caching disabled: the first 50 ARC-Challenge test questions, first 20 GSM8K test questions, then the first 10 ARC questions repeated. Both reproduced 10/10 repeated labels. Zero-shot, temperature 0, seed 42, reasoning off; ARC scored by option label and GSM8K by last numeric answer. Speeds above are separate synthetic llama-bench measurements (mean ± SD over three runs), not application response rates. Median decode speeds on the GSM8K requests were 30.17 tokens/s (9B) and 52.47 (4B).

**Scope.** Small fixed subsets, not full-suite scores. An earlier cached 4B attempt was stopped under memory pressure and excluded. Concurrent gaming, long contexts, sustained reliability and autonomous tool use were not validated. No model routing or service changes were made.
