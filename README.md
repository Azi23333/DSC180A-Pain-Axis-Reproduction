# DSC180A Pain Axis Reproduction

UC San Diego DSC 180A Capstone project. We are working on a preliminary reproduction of [*The Pain Axis* (Tagliabue et al., 2026)](https://arxiv.org/abs/2609.16247), exploring pain-related representations in language models and how activation steering affects model behavior.

## Repository structure

```
├── README.md
├── requirements.txt          # Python dependencies (pip)
├── environment.yml           # conda environment (installs requirements.txt)
└── notebooks/
    ├── 01_pain_axis.ipynb
    ├── 02_validation.ipynb
    └── 03_steering_and_button.ipynb
```

## Notebooks

- **`notebooks/01_pain_axis.ipynb`** — Load the original dataset, extract activations using Qwen2.5-0.5B, compute an initial pain direction with difference-in-means, and apply PCA denoising.
- **`notebooks/02_validation.ipynb`** — Evaluate pain-direction classification with cross-validation, compare layers, and test against fear, sadness, and other controls.
- **`notebooks/03_steering_and_button.ipynb`** — Explore activation steering and simulated button-choice experiments using Qwen2.5-7B-Instruct.

## Setup

Requires Python 3.12. From the repository root, create the environment with conda:

```bash
conda env create -f environment.yml
conda activate pain-axis
```

or with pip in a virtual environment:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**Hardware.** `01_pain_axis.ipynb` and `03_steering_and_button.ipynb` need an NVIDIA GPU with CUDA (03 loads Qwen2.5-7B-Instruct in 4-bit with `bitsandbytes`; we ran it on a Colab T4). `02_validation.ipynb` runs on CUDA, Apple Silicon (MPS) or CPU.

## Data

No data needs to be downloaded by hand, and nothing is stored in this repository. Each notebook downloads the sentence datasets (`3.1_pain_and_control_datasets.json`, plus `3.1_sadness_dataset.json` in 02) directly from the [authors' Pain Axis repository](https://github.com/valen-research/Pain-axis) when it runs. `02_validation.ipynb` pins the data to commit `213fb6c89c96004dbe93d1704c636ad8c9d801f3` and records each file's SHA-256 hash.

Models (`Qwen/Qwen2.5-0.5B` and `Qwen/Qwen2.5-7B-Instruct`) are downloaded from Hugging Face on first use and cached in `~/.cache/huggingface`.

## Reproducing the results

Run the notebooks in numerical order, each from top to bottom. Interactively, start Jupyter from the repository root and open the `notebooks/` folder:

```bash
jupyter lab
```

or from the command line, executing each notebook and saving its outputs in place:

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/01_pain_axis.ipynb
jupyter nbconvert --to notebook --execute --inplace notebooks/02_validation.ipynb
jupyter nbconvert --to notebook --execute --inplace notebooks/03_steering_and_button.ipynb
```

All tables and figures are produced inside the notebooks. `02_validation.ipynb` also reads two optional environment variables: `PAIN_AXIS_MODEL` (default `Qwen/Qwen2.5-0.5B`) and `PAIN_AXIS_QUICK=1` for a faster run with fewer random directions and bootstrap samples, e.g.

```bash
PAIN_AXIS_QUICK=1 jupyter nbconvert --to notebook --execute --inplace notebooks/02_validation.ipynb
```

These are **preliminary experiments**, not yet a complete reproduction of the paper.

## AI assistance

AI tools, including ChatGPT, Codex, and Claude, were used during the reproduction process to brainstorm approaches, clarify methods, suggest code, help debug issues, and help write documentation (this README and the explanations in `02_validation.ipynb`). The team remains responsible for checking the implementation and interpreting the experimental results.
