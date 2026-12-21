# good-latents

Experiments and visualizations for the blog post "How to make good latents for diffusion".

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eddykang06/good-latents/blob/main/notebooks/good_latents.ipynb)

## Layout

- `notebooks/good_latents.ipynb`: the notebook that runs every experiment
- `src/good_latents/`: shared code, installed in the notebook with `pip install`
- `configs/`: experiment configs

## Running locally

```bash
pip install -e .
jupyter notebook notebooks/good_latents.ipynb
```
