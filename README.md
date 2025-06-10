# LoRA Fine-tuning Notebooks (Beginner Friendly)

This workspace contains two notebooks that share the same Python environment:

1. `01_lora_text_classification.ipynb` - Fine-tunes a LLaMA-family model for text classification.
2. `02_lora_sentence_completion.ipynb` - Fine-tunes a LLaMA-family model for sentence completion (causal language modeling).

## Environment setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Then open the notebooks in VS Code and select the `.venv` kernel.

## Notes

- The notebooks use `TinyLlama/TinyLlama-1.1B-Chat-v1.0` so you can learn LoRA with a LLaMA-style architecture.
- If you have a GPU, training is much faster.
- For quick learning runs, each notebook uses a small dataset subset by default.
