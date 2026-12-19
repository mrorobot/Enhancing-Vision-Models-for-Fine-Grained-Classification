# Enhancing Vision Models for Fine-Grained Classification

MCA research project exploring deep learning for image classification. The experiments compare convolutional architectures and Vision Transformers, with an exploration of rotary positional embeddings in vision models.

**Research scope:** dog breed classification, food classification and Fashion MNIST. **Status:** original 2024 experiment notebooks; reproducibility cleanup and fresh benchmark evaluation are pending.

## Repository contents

| File | Purpose |
|---|---|
| [Main research notebook](Enhancing%20Vision%20Models%20for%20Fine-Grained%20Classification%20%28part%201%29set%20%283%29.ipynb) | Dog breed classification. The widget metadata has been repaired. All 147 original cells and 88 saved outputs are unchanged. |
| [part_2_project.ipynb](part_2_project.ipynb) | Includes Fashion MNIST model training experiments. |
| [part3.ipynb](part3.ipynb) | Food classification with three classes (pizza, steak and sushi). |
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

The main notebook passed local HTML export with nbconvert 7.16.6 and 7.18.0. Five progress bars have no matching saved widget models, so the static preview uses their original text. The export preserved historical errors and did not rerun training.

## Reproducibility roadmap

1. Reconcile the main notebook's Stanford Dogs citation with the local `dog-breed-identification` paths and label file.
2. Verify class counts and identify which runs used the 5,000-example subset and which used the full labeled set.
3. Extract reusable model training/inference code, replace hardcoded paths, and define a tested environment.
4. Report original metrics as historical observations only; run a common-split comparison with reproducible seeds and fair model settings.
5. Add per-class metrics, confusion analysis, and a lightweight smoke test.

## Limitations

The notebooks are research artifacts, not a production classification service. Some original experiments contain unsuccessful runs or local environment assumptions. No production performance or current state-of-the-art claim is made. The repository is being organized so that the original work remains inspectable and future experiments can be independently evaluated.

**Author:** Mohd Shahvez · MCA research · [GitHub profile](https://github.com/mrorobot)
