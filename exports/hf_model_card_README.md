---
library_name: peft
base_model: Qwen/Qwen2.5-Coder-1.5B-Instruct
pipeline_tag: text-generation
license: apache-2.0
tags:
  - code
  - code-repair
  - qlora
  - nf4
  - gguf
  - unified-diff
  - repository-intelligence
---

# RepoFix-AI (`repofix-qwen25-coder-1.5b-qlora-v0`)

4-bit NF4 QLoRA adapter and quantized bundle fine-tuned on `Qwen/Qwen2.5-Coder-1.5B-Instruct` for repository-aware bug diagnosis, patch generation, and unified diff formatting.

- **GitHub:** [gopichandkuru/RepoFix-AI](https://github.com/gopichandkuru/RepoFix-AI)
- **Workspace:** Streamlit UI (`Bug Detective`, `PR Reviewer`, `Patch Lab`, `Repository Explorer`, `Bench Lab`, `Model Lab`) + `model/inference.py` unified diff builder.

## Benchmark Comparison
![RepoFix-AI Benchmark Comparison](assets/benchmark_comparison.png)

- **Unit tests:** `pytest -q` — 20 passed (2.08s).
- **Baseline metrics:** `bench_baseline.json`.

## LoRA / QLoRA Configuration
| Parameter | Value |
|---|---|
| `peft_type` | `LORA` (4-bit NF4 QLoRA) |
| `r` (rank) | `16` |
| `lora_alpha` | `32` |
| `lora_dropout` | `0.05` |
| `target_modules` | `q_proj`, `k_proj`, `v_proj`, `o_proj`, `gate_proj`, `up_proj`, `down_proj` |

## Quickstart (Transformers + PEFT)

```python
import torch
from peft import PeftModel
from transformers import AutoModelForCausalLM, AutoTokenizer

base_id = "Qwen/Qwen2.5-Coder-1.5B-Instruct"
adapter_id = "gopichand55k/repofix-qwen25-coder-1.5b-qlora-v0"

tokenizer = AutoTokenizer.from_pretrained(base_id)
model = AutoModelForCausalLM.from_pretrained(
    base_id,
    torch_dtype=torch.bfloat16,
    device_map="auto",
)
model = PeftModel.from_pretrained(model, adapter_id)
model.eval()
```

## GGUF Usage (`llama.cpp` / Ollama)

```bash
llama-cli -hf gopichand55k/repofix-qwen25-coder-1.5b-qlora-v0:Q4_K_M -p "Fix this Python bug:"
```

```dockerfile
FROM ./repofix-qwen25-coder-1.5b-Q4_K_M.gguf
PARAMETER temperature 0.2
```

## Limitations & Safety
- Best suited for localized single-file or small multi-hunk fixes; always review diffs and run tests before merging.
- Verify edge-case imports and patch headers after 4-bit quantization.
