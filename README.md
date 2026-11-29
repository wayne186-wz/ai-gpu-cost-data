# AI GPU cost data

GPU rental price snapshots and VRAM sizing tables for local LLMs.

## VRAM sizing (weights + KV cache + 10% overhead)

| Model | Q4 | Q8 | FP16 |
|---|---|---|---|
| 7B  | ~5 GB  | ~8 GB  | ~15 GB |
| 13B | ~9 GB  | ~14 GB | ~27 GB |
| 30B | ~18 GB | ~31 GB | ~61 GB |
| 70B | ~43 GB | ~75 GB | ~145 GB |

24 GB runs up to 32B at Q4 with short context. 70B needs 48-80 GB.

## Cloud GPU hourly (snapshot, Nov 2026)

| GPU | VRAM | Typical hourly |
|---|---|---|
| RTX 4090 | 24 GB | .30-0.70 |
| A100 40GB | 40 GB | .90-1.80 |
| A100 80GB | 80 GB | .20-2.50 |
| H100 80GB | 80 GB | .70-4.60 |

## Tools

- VRAM calculator: https://priorbuy.com/vram-calculator/?utm_source=github&utm_medium=readme
- Cloud GPU cost: https://cloudpick.dev/cloud-gpu-cost-guide/?utm_source=github&utm_medium=readme
- Providers compared: https://cloudpick.dev/cloud-gpu-providers-compared/?utm_source=github&utm_medium=readme

Price corrections welcome - open an issue with provider, GPU, region, date.
