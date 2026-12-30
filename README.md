# good-latents

Experiments and visualizations for my blog post "How to make good latents for diffusion".

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eddykang06/good-latents/blob/main/notebooks/good_latents.ipynb)

## How it works

```
configs/default.yaml -> src/good_latents -> notebooks/good_latents.ipynb -> figures
     settings             shared code           runs each experiment
```

## Layout

- `notebooks/good_latents.ipynb`: the notebook that runs every experiment
- `src/good_latents/`: shared code, installed in the notebook with `pip install`
- `configs/`: experiment configs

## Quick start

Requires Python 3.10 or newer. The experiments run on CPU or any GPU supported by PyTorch.

```bash
git clone https://github.com/eddykang06/good-latents.git
cd good-latents
python -m venv .venv && source .venv/bin/activate
pip install -e .
jupyter notebook notebooks/good_latents.ipynb
```
