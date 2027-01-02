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
  - unified-diff
  - repository-intelligence
---

# RepoFix-AI (`repofix-qwen25-coder-1.5b-qlora-v0`)

4-bit NF4 QLoRA adapter and quantized bundle built on `Qwen/Qwen2.5-Coder-1.5B-Instruct` for repository-aware bug diagnosis, patch generation, and unified diff formatting.

## Artifacts in This Repository
- **QLoRA adapter:** Fine-tuned PEFT weights (`adapter_config.json`, `adapter_model.safetensors`).
- **Quantized NF4 bundle:** Matches `model/quantized/repofix-qwen25-coder-1.5b-nf4` (keep `int4` artifacts clearly separated if hosted elsewhere).
- **Inference & diff helper:** Paired with `model/inference.py` unified diff builder and the Streamlit workspace (`Bug Detective`, `PR Reviewer`, `Patch Lab`, `Repository Explorer`, `Bench Lab`, `Model Lab`).
- **Source repository:** [gopichandkuru/RepoFix-AI](https://github.com/gopichandkuru/RepoFix-AI)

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

## Verification & Benchmarks
- **Local unit tests:** `pytest -q` — 20 passed (2.08s).
- **Benchmarks:** Add exact base vs. QLoRA vs. NF4 diff-validity scores, latency, and VRAM figures from your `evaluation/` / `reports/` runs before final release.

## Limitations & Safety
- Best suited for localized single-file or small multi-hunk fixes; verify cross-file edits and run CI/tests before merging.
- 4-bit NF4 reduces memory footprint, but patch headers and edge-case imports should still be validated.
