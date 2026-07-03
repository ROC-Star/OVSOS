# Towards Open-Vocabulary Salient Object Segmentation

> **A large-scale benchmark and training-free baseline for Open-Vocabulary Salient Object Segmentation (OVSOS).**  
> This repository is currently a preview page for dataset examples and project updates. The full dataset/code will be released after the paper is accepted.



## Overview

Salient Object Segmentation (SOS) aims to segment the most visually attractive object regions in an image. Existing SOS methods are mostly designed under a closed-set setting and typically output category-agnostic binary masks.

We introduce **Open-Vocabulary Salient Object Segmentation (OVSOS)**, where a model is expected to:

1. segment salient objects from unseen categories,
2. recognize their semantic categories using text prompts,
3. support a flexible vocabulary at inference time.

This project contains the **OVSOS22K** benchmark and the **TFOVSOS** training-free baseline.

## News

- `[Coming soon]` Dataset examples and metadata samples.
- `[Coming soon]` OVSOS22K benchmark release.
- `[Coming soon]` TFOVSOS code release after paper acceptance.

## OVSOS22K Benchmark

**OVSOS22K** is a large-scale benchmark designed for open-vocabulary salient object segmentation.

| Item | Description |
| --- | --- |
| Images | 22,329 |
| Categories | 246 |
| Train split | 14,731 samples from 66 base classes |
| Test split | 7,598 samples from 180 novel classes |
| Annotation | Image, saliency mask, and class-name text |
| Scenarios | Single-object, multi-object, and small-object scenes |
| Category coverage | Animals, vehicles, fruits, buildings, daily objects, natural scenes, etc. |

The benchmark is built to evaluate generalization to **novel categories**. The base and novel category spaces are disjoint.

## Dataset Examples

Below are several example cases from OVSOS22K. The current repository only includes a small number of illustrative samples.


![alt text](/assets/image.png)

![alt text](/assets/image-1.png)

![alt text](/assets/image-2.png)


Example categories include:

```text
sandpiper, sparrow, dog, duck, panda, butterfly, airplane, lizard,
grouse, human, chili, golf ball, mushroom, bottle, bus, fish,
signal light, ladybug, whale, squirrel, ant, nail, snake, horse
```

## Example Data Format

A minimal released example can be organized as follows:

```text
examples/
├── images/
│   ├── 000001.jpg
│   ├── 000002.jpg
│   └── ...
├── masks/
│   ├── 000001.png
│   ├── 000002.png
│   └── ...
└── annotations.json
```


## TFOVSOS Baseline

We propose **TFOVSOS**, a training-free baseline based on CLIP and SAM. It contains two key components:

- **Structure-Aware Adaptive Propagation (SAAP)**  
  Reactivates missing object regions in CLIP patch-text similarity maps.

- **Semantic-Guided Prompt Generation (SGPG)**  
  Generates point and box prompts to guide SAM for accurate salient object segmentation.

The full implementation will be released after the paper is accepted.


- **Results**: The test results of the model are plotted [here](https://github.com/ROC-Star/OVSOS/releases/download/results/pre.zip).


## Evaluate Code

``python evaluate.py --pre /path/results ``   