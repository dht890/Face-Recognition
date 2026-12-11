# Face-Recognition

This project classifies facial expressions into 7 classes (angry, disgust, fear, happy, neutral, sad, surprise) using the FER-2013 dataset. It compares a CNN trained from scratch with a ResNet transfer learning model, both with a frozen backbone and fine-tuned.

## Project structure

```
456 project/
├── data/fer2013/          # dataset (not included, see below)
│   ├── train/
│   └── test/
├── results/               # saved outputs from my run
│   ├── cnn/
│   ├── transfer/
│   ├── transfer_finetuned/
│   ├── transfer_results/
│   └── per_class_f1_comparison.png
├── fer_setup.ipynb        # setup, data loading and preprocessing
├── fer_models.ipynb       # model training and evaluation
└── requirements.txt
```

## Setup

Requires Python 3.10 to 3.12.

### 1. Create and activate a virtual environment

**Windows**
```
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux**
```
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install the packages
```
pip install -r requirements.txt
```

### 3. Optional: GPU support

The code automatically uses a GPU if one is available (NVIDIA, AMD ROCm, Intel Arc, or Apple Silicon) and otherwise runs on the CPU. The default install works on any machine. For faster training, replace PyTorch with the build for your GPU:

- **NVIDIA:**
```
  pip install torch torchvision --index-url https://download.pytorch.org/whl/cu132
```
- **Intel Arc:**
  ```
  pip uninstall -y torch torchvision
  pip install torch torchvision --index-url https://download.pytorch.org/whl/xpu
  ```

## Running

1. Open the project folder in VS Code or Jupyter and select the `.venv` interpreter as the kernel.
2. Run `fer_setup.ipynb`, then `fer_models.ipynb`.
3. Outputs are written to `results/`, overwriting the saved ones.

If you install or change packages while a notebook is open, restart the kernel.