# Cloud-removal-in-satellite-img

Live demo: (add link or GIF here)

## Overview

Cloud-removal-in-satellite-img is a working web application and research prototype for removing clouds from satellite imagery. The project demonstrates multiple approaches (diffusion models, GANs, and transformer-based models) and includes an interactive demo to compare before/after results with realistic cloud visualization.

Key features

- Interactive web demo with before/after satellite imagery comparison
- Multiple model backends supported: DDPM (Diffusion), Cloud-GAN, Swin-Transformer
- Animated 6-step processing pipeline (visualized in the demo)
- Example scripts to run inference and visualize results

## Demo

Add a short GIF or a link to a hosted demo (GitHub Pages / Streamlit / Replit) here to showcase the before/after results. Visuals help reviewers understand the impact immediately.

Example placeholder:

![before-after](docs/demo.gif)

## Quick start

### Prerequisites

- Python 3.8+
- pip
- (Optional) CUDA-enabled GPU for faster model inference

### Install

```bash
git clone https://github.com/Irreplaceablevk/Cloud-removal-in-satellite-img.git
cd Cloud-removal-in-satellite-img
python -m venv venv
source venv/bin/activate   # macOS / Linux
# venv\Scripts\activate  # Windows
pip install -r requirements.txt
```

### Run the demo locally (example)

If the repo contains a Streamlit or Flask demo app, run it like this:

```bash
streamlit run app.py
# or
python app.py
```

Open http://localhost:8501 (Streamlit) or the address printed by the server.

### Run inference (example)

```bash
python run_inference.py --model ddpm --input data/example_with_clouds.png --output results/cleaned.png
```

Adjust flags according to the script's CLI (run `--help` to see options).

## Model checkpoints

Model checkpoints are large and are not committed to this repository. Please place checkpoints in the `models/` directory with the expected filenames described below, or add download links here if you host them.

Expected layout (example):

```
models/
  ddpm_checkpoint.pth
  cloud_gan_checkpoint.pth
  swin_transformer_checkpoint.pth
```

## Dataset & evaluation

Mention the datasets you've used (Sentinel-2, Landsat, Kaggle datasets, or synthetic datasets). Include preprocessing steps and how to reproduce evaluation metrics (PSNR, SSIM, etc.) if available.

## Troubleshooting & Tips

- If inference is slow, run on a CUDA GPU and confirm PyTorch detects the GPU (`python -c "import torch; print(torch.cuda.is_available())"`).
- For missing dependencies, double-check `requirements.txt` and consider using `pip install -r requirements.txt` inside the virtual environment.

## Contributing

Contributions are welcome. Please open issues to discuss major changes and submit pull requests for fixes or improvements. Consider adding a `CONTRIBUTING.md` for contribution guidelines.

## License

This project is licensed under the MIT License — see the LICENSE file for details.

## Acknowledgements

- Libraries: OpenCV, PyTorch, Hugging Face, scikit-image
- Research and code references that inspired this project

## Contact

Maintainer: Irreplaceablevk — https://github.com/Irreplaceablevk
