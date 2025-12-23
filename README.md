# Apple SHARP - 3D Gaussian Splat from Single Image

A workspace for experimenting with [Apple's ml-sharp](https://github.com/apple/ml-sharp) - a model that converts a single 2D photo into a 3D Gaussian Splat in under 1 second.

## What is SHARP?

**SHARP** (Sharp Monocular View Synthesis) is a neural network that:
- Takes a **single image** as input
- Outputs a **3D Gaussian Splat** (.ply file)
- Runs in **< 1 second** on Apple Silicon (MPS)
- Enables **real-time 3D view synthesis** from one photo

## Setup

### Prerequisites

- macOS with Apple Silicon (M1/M2/M3/M4)
- [Miniforge](https://github.com/conda-forge/miniforge) (Conda)

### Installation

```bash
# 1. Clone this workspace
git clone https://github.com/YOUR_USERNAME/AppleAISharp.git
cd AppleAISharp

# 2. Clone Apple's ml-sharp
git clone https://github.com/apple/ml-sharp.git

# 3. Create conda environment
conda create -n sharp python=3.13 -y
conda activate sharp

# 4. Install dependencies
cd ml-sharp
pip install -r requirements.txt
cd ..

# 5. Verify installation
sharp --help
```

## Usage

### Generate 3D Gaussian Splat from Image

```bash
# Put your images in inputs/
cp your_photo.jpg inputs/

# Run prediction
sharp predict -i inputs/ -o outputs/

# First run will download the model (~2.6GB) - cached for future use
```

### View the Output

1. Open [SuperSplat Editor](https://superspl.at/editor)
2. Drag your `.ply` file from `outputs/` into the browser
3. Rotate, zoom, and explore your 3D scene!

## Project Structure

```
AppleAISharp/
├── ml-sharp/          # Apple's ml-sharp repo (clone separately)
├── inputs/            # Your input images
├── outputs/           # Generated .ply files
└── README.md
```

## Notes

- **MPS acceleration**: Works on Apple Silicon Macs
- **Model cache**: Weights are cached at `~/.cache/torch/hub/checkpoints/`
- **CUDA rendering**: The `--render` flag requires NVIDIA GPU (use SuperSplat viewer instead on Mac)

## References

- [ml-sharp GitHub](https://github.com/apple/ml-sharp)
- [Paper: Sharp Monocular View Synthesis in Less Than a Second](https://arxiv.org/abs/2512.10685)
- [SuperSplat Viewer](https://superspl.at/editor)

