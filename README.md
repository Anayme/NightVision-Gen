# NightVision Gen

## Retinex-Guided Conditional Diffusion for Low-Light Image Enhancement

NightVision Gen is an academic computer vision project focused on restoring images captured under poor lighting conditions using conditional diffusion models.

Our goal is to improve visibility, recover image details and reduce noise while preserving the structure and colors of the original scene.

## Team

- Fatimaezzahra CHELLIGUI
- Aymane IKRAM
- Ali TAQUAHOUT

EMSI Marrakech - 5th Year Engineering - AI & Data  
Academic year: 2026/2027

## Dataset

We used the LOL-v2 Real dataset, which contains paired low-light and normally exposed images.

- 689 official training pairs
- 100 official test pairs
- 69 validation images selected from the official training partition
- 128 x 128 training patches

The dataset was checked for invalid files, duplicate pairs and possible data leakage before training.

The dataset is not included in this repository.

## Proposed models

| Model | Approach |
|---|---|
| Model A | Conditional diffusion guided by the low-light image |
| Model B | Conditional diffusion with Retinex-inspired illumination guidance |
| Model C | Model B with an additional gradient-based loss to preserve contours |

All three final V3 models learn a residual correction to a gamma-enhanced image.

## Project workflow

1. Dataset exploration and integrity checks
2. Image preprocessing and normalization
3. Retinex illumination estimation
4. Classical baselines: Gamma and CLAHE
5. Single-patch overfitting experiments
6. Conditional DDPM training
7. Full-image reconstruction and inference optimization
8. Residual diffusion training (V3)
9. Ensemble sampling and final evaluation

## PSNR improvement

Following the initial project presentation, we investigated several ways to improve reconstruction accuracy.

The main changes were:

- Better reconstruction of overlapping image patches
- Consensus-based diffusion sampling
- Residual learning from a gamma-enhanced image
- Increased model capacity
- Training each V3 model for 40,000 optimizer updates
- Checkpoint selection using validation PSNR
- Gradient-based structural loss for Model C
- Two-seed ensemble sampling

## Validation results

Results on 53 confirmation images:

| Model | PSNR (dB) | SSIM | LPIPS |
|---|---:|---:|---:|
| A V3 Ensemble | **21.2878** | 0.7777 | 0.2738 |
| B V3 Ensemble | 21.2474 | 0.7725 | 0.2855 |
| C V3 Ensemble | 21.2289 | **0.7924** | **0.2617** |

All three models achieved a mean validation PSNR above 21 dB.

## Official test results

Results on the 100 official LOL-v2 Real test images:

| Method | PSNR (dB) | SSIM | LPIPS |
|---|---:|---:|---:|
| Input | 9.7182 | 0.1960 | 0.5195 |
| Gamma | **18.9900** | 0.6513 | 0.3773 |
| CLAHE | 13.0791 | 0.5152 | 0.4240 |
| A V3 Ensemble | 17.4867 | 0.7880 | **0.2270** |
| B V3 Ensemble | 17.5277 | 0.7850 | 0.2435 |
| C V3 Ensemble | 17.5389 | **0.7904** | 0.2441 |

Although Gamma achieves the highest official test PSNR, the diffusion models provide better structural similarity and perceptual quality.

### Improvement over the initial diffusion models

| Model | Initial PSNR | Final PSNR | Improvement |
|---|---:|---:|---:|
| Model A | 14.3794 | 17.4867 | +3.1073 dB |
| Model B | 14.9554 | 17.5277 | +2.5723 dB |

These improvements were measured on the same 100 official test images.

## Visual results

### V3 training curves

![Training curves](results/psnr_v3/residual_ddpm/validation_curves.png)

### Validation comparison

![Validation results](results/psnr_v3/final_evaluation/confirmation/comparison.png)

### Official test comparison

![Official test results](results/psnr_v3/final_evaluation/official_test/comparison.png)

### Final PSNR and SSIM comparison

![Final metrics](results/psnr_v3/final_evaluation/official_test/model_comparison.png)

## Repository structure

- `notebooks/`: Five consolidated notebooks containing the original experiments.
- `checkpoints/`: Saved model checkpoints.
- `results/`: Selected trained weights, numerical results and visual comparisons.
- `Documents/`: Scientific article and project documentation.
- `requirements.txt`: Python environment dependencies.

## Notebooks

| Notebook | Description |
|---|---|
| 01_Data_Preparation_and_Baselines | Dataset, preprocessing, Retinex and classical methods |
| 02_Model_A | Initial diffusion experiments and Model A |
| 03_Model_B | Illumination-guided diffusion |
| 04_Models_ABC_Improvements | PSNR optimization, Model C and residual diffusion |
| 05_Evaluation_and_Results | Sampling optimization and comparative evaluation |

The notebooks preserve the original experimental code and outputs. They are organized into sections for easier review.

## Installation

Create and activate a Python virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install the CUDA-compatible PyTorch version used in this project:

```powershell
python -m pip install torch==2.7.1 torchvision==0.22.1 --index-url https://download.pytorch.org/whl/cu118
```

Install the remaining dependencies:

```powershell
python -m pip install -r requirements.txt
```

Place the LOL-v2 Real dataset in `datasets/LOL-v2/` and adjust the local project paths in the notebooks if necessary.

The original experiments were performed with a CUDA-enabled GPU with 4 GB of VRAM.

## Reproducibility

The selected trained weights and experimental results are included to support the review of our work.

Some notebook sections launch long training runs. We recommend reviewing the saved outputs and running individual sections when needed, rather than executing all notebooks at once.

## Documentation

The Documents folder contains the scientific article prepared using the IEEE conference format and the report explaining the PSNR improvements.

## Conclusion

NightVision Gen demonstrates how conditional diffusion, residual learning and illumination guidance can improve low-light image restoration.

The final models achieved more than 21 dB PSNR on the confirmation validation set and substantially improved upon our initial diffusion models on the official test set. Differences between validation and test performance remain an important limitation of our experiments.
