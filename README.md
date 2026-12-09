# Wavelet-Based Image Compression Engine

A Python project for wavelet-based image compression, reconstruction quality evaluation, and interactive visual inspection.

## Repository Structure

* `compressor.py` — Core wavelet transform, coefficient thresholding/quantization, and inverse reconstruction logic.
* `evaluate.py` — Evaluation script for measuring compression ratios and reconstruction quality metrics.
* `gui.py` — Interactive interface for testing compression settings and viewing reconstructed results.
* `output_15x.png` — Sample compression output comparison (e.g., at 15x compression).

## Installation

Install the required Python packages:

```bash
pip install numpy pillow matplotlib PyWavelets
