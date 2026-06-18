# NeRF — Neural Radiance Fields for Novel View Synthesis

A from-scratch PyTorch implementation of Neural Radiance Fields (NeRF) that optimizes a continuous neural scene representation from a set of input 2D images to render high-fidelity novel viewpoints.

## Tech Stack

- **Core Framework:** PyTorch
- **Environment:** Google Colab / Jupyter Notebook
- **Visualization:** Matplotlib, NumPy

## Key Features

- **Positional Encoding:** Maps continuous input coordinates to a higher-dimensional space to help the network learn high-frequency details.
- **Stratified Ray Sampling:** Samples query points along camera rays to effectively capture depth and structure.
- **Differentiable Volume Rendering:** Uses numerical integration to map predicted colors and volume densities into a final 2D image output.

## Setup and Installation

### 1. Install dependencies

Run this command in your terminal or notebook environment:

<pre><code>pip install torch torchvision numpy matplotlib</code></pre>

### 2. Open the project

Launch your workspace environment to view and modify the execution pipeline:

<pre><code>jupyter notebook NovelViewSynthesis_NeRF_Colab_Fixed.ipynb</code></pre>

### 3. Run the training loop

Execute the notebook cells sequentially to load the synthetic scene dataset, initialize the MLP architecture, and begin optimization.
