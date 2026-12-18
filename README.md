# Enhancing Vision Models for Fine-Grained Classification

MCA research project exploring deep learning for image classification. The experiments compare convolutional architectures and Vision Transformers, with an exploration of rotary positional embeddings in vision models.

**Research scope:** dog breed classification, food classification and Fashion MNIST. **Status:** original 2024 experiment notebooks; reproducibility cleanup and fresh benchmark evaluation are pending.

## Repository contents

| File | Purpose |
|---|---|
| [Main research notebook](Enhancing%20Vision%20Models%20for%20Fine-Grained%20Classification%20%28part%201%29set%20%283%29.ipynb) | Original classification experiments. GitHub's notebook viewer currently reports invalid widget metadata. |
| [part_2_project.ipynb](part_2_project.ipynb) | Includes Fashion MNIST model training experiments. |
| [part3.ipynb](part3.ipynb) | Additional original experiments. |
| [to run (1).ipynb](to%20run%20%281%29.ipynb) | Experimental image inference and visualisation code. Requires matching checkpoints and label mapping. |

## Models explored

- EfficientNet B0/B2
- MobileNet V2
- Vision Transformer (ViT-B/16)
- ViT with rotary positional embeddings (experimental)

The aim was to investigate accuracy and architectural trade-offs rather than claim that a particular architecture is universally superior. Results across different datasets, split definitions, training schedules and pretrained configurations are not directly comparable.

## Inspecting the work

```bash
git clone https://github.com/mrorobot/Enhancing-Vision-Models-for-Fine-Grained-Classification.git
cd Enhancing-Vision-Models-for-Fine-Grained-Classification
```

Open the notebooks in a local Jupyter environment. The original code uses Python, PyTorch, torchvision, Pillow, Matplotlib and other notebook-specific utilities. The original experiments were run on limited GPU hardware. Exact dependency versions, data preparation, checkpoints and paths need to be established before the full experiments can be reproduced; the current repository does not include model checkpoints or a tested installation manifest.

## Reproducibility roadmap

1. Repair the main notebook's widget metadata without changing original experimental outputs.
2. Verify dataset provenance, class counts, train/test splits and notebook-to-dataset mapping.
3. Extract reusable model training/inference code, replace hardcoded paths, and define a tested environment.
4. Report original metrics as historical observations only; run a common-split comparison with reproducible seeds and fair model settings.
5. Add per-class metrics, confusion analysis, and a lightweight smoke test.

## Limitations

The notebooks are research artifacts, not a production classification service. Some original experiments contain unsuccessful runs or local environment assumptions. No production performance or current state-of-the-art claim is made. The repository is being organized so that the original work remains inspectable and future experiments can be independently evaluated.

**Author:** Mohd Shahvez · MCA research · [GitHub profile](https://github.com/mrorobot)
