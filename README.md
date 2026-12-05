# Setup
Reproduction requires running 8 billion parameter LLM models. To ensure anyone is free to reproduce, we've provided `run.ipynb` written to run inside of Kaggle rather than local devices. We hope given the circumstances that this is an acceptable alternative to the single command requested in the instructions.

1. Download `run.ipynb` and import to Kaggle.
2. Set notebook to run on GPUs through `Settings > Accelerator > GPU T4 x2`.
3. Paste in **your own** GitHub and Hugging Face tokens into the first cell (if needed accept conditions of gated models on Hugging Face).
4. Run notebook as draft session (save outputs before closing) or saved version (runs in background, free to download results whenever).

To save your time, `run.ipynb` runs on a subset of 50 entries in the dataset. you can run on the full dataset by setting `DATASET` in the first cell to `normad.jsonl`, but be prepared for the notebook to run for over 2 hours.