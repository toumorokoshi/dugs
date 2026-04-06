# DUGS — Data Uniqueness via Gradient Similarity

This repository tests data uniqueness via gradient similarity (DVGS), using AlexNet trained on Imagenette.

## Approach

After training (or with a pretrained model), gradients are captured per data point at the second-to-last linear layer. Cosine similarity is then used to filter out redundant data points, yielding a maximally representative subset.

See [`alexnet_dvgs/DESIGN.md`](alexnet_dvgs/DESIGN.md) for full details.

## Structure

- `alexnet_core/` — AlexNet model definition and data transforms/training utilities
- `alexnet_dvgs/` — DVGS selection script

## Usage

```bash
bazel run //alexnet_dvgs:main -- --threshold 0.3 --samples 1000
```

Optional flags:
- `--model-path` — path to pretrained weights
- `--output-dir` — directory to save selected images
