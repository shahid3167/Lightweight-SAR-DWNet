# SAR-DWNet Implementation

This directory documents the implementation of the **Scale-Adaptive Residual Depthwise Convolutional Network (SAR-DWNet)** for IoT-enabled wearable fall detection with applications to elderly people and people with disabilities.

The framework combines dual-scale temporal feature extraction, depthwise convolution, channel integration, attention, and residual learning to distinguish falls from activities of daily living (ADLs) while limiting computational requirements.

## 1. Implementation Components

| Component | Description |
|:---|:---|
| Dataset preparation | SisFall recording verification, physical-unit conversion, and preprocessing |
| Sensor analysis | Statistical characterization, channel correlation, and sensor redundancy analysis |
| Temporal segmentation | Resampling, fixed-length windows, and fall-event proxy corroboration |
| SAR-DWNet | Lightweight convolutional architecture and binary classification |
| Experimental evaluation | Multi-seed training and validation performance analysis |
| Baseline comparison | Classification and computational comparison with conventional deep learning models |
| Computational analysis | Parameter count, MACs, FLOPs, and model storage requirements |

The experimental notebooks are maintained in the [Notebook](../../Notebook/) directory. Consult the notebooks for the exact implementation files, dependencies, and execution settings.

## 2. Dataset Preparation and Input Configuration

The framework uses the publicly available SisFall dataset. The dataset is not redistributed through this repository.

- [Dataset access and preparation instructions](../../Dataset/README.md)
- [SisFall download on Kaggle](https://www.kaggle.com/datasets/nvnikhil0001/sisfall-enhanced)

| Parameter | Configuration |
|:---|:---|
| Selected input configuration | I21 |
| Selected sensor | ADXL345 accelerometer |
| Input axes | X, Y, Z |
| Original sampling frequency | 200 Hz |
| Experimental sampling frequency | 50 Hz |
| Observation window | 1 second |
| Input tensor | 3 × 50 |
| Classification task | Binary fall and ADL classification |

The preprocessing workflow includes recording verification, physical-unit conversion, sensor selection, resampling, temporal segmentation, fall-event proxy corroboration, and training-derived normalization. The MMA8451Q accelerometer supports offline event corroboration but is not part of the classifier input. Signal-derived event proxies are not independently annotated fall timestamps.

## 3. Proposed SAR-DWNet Architecture

The proposed architecture incorporates:

- A convolutional input stem.
- Three scale-adaptive residual depthwise convolutional blocks.
- Dual-scale temporal feature extraction and complementary scale fusion.
- Pointwise channel integration and channel attention.
- Residual feature learning.
- Global average pooling and a binary classification head.

These mechanisms capture local and extended motion characteristics without recurrent layers.

**Architecture:** [View SAR-DWNet architecture (PDF)](../../System_Figures/SAR_DWNet_Architecture_Stepwise.pdf)

## 4. Model Training and Experimental Evaluation

| Parameter | Configuration |
|:---|:---|
| Architecture identifier | A00 |
| Training epochs | 100 |
| Random seeds | 42, 123, 2026 |
| Computing environment | CPU-based experimental workflow |

The experimental analysis includes training and validation accuracy and loss, confusion matrices, precision, sensitivity, specificity, F1-score, Matthews correlation coefficient (MCC), ROC curves, and precision-recall analysis.

### Reported Validation Performance

| Metric | Mean across three seeds |
|:---|---:|
| Accuracy | 99.92% |
| Precision | 96.80% |
| Sensitivity | 98.95% |
| Specificity | 99.94% |
| F1-score | 97.86% |
| MCC | 0.978 |
| ROC-AUC | 99.98% |
| Average precision | 99.60% |

These are preliminary validation results, not final independent test results. Average precision is reported separately from trapezoidal PR-AUC. Accuracy should be interpreted alongside fall-class metrics because of class imbalance.

## 5. Comparative Evaluation

The manuscript includes comparisons with the following architectures:

- MobileNet-1D
- GRU
- LSTM
- ResNet-1D
- 1D-CNN
- CNN-LSTM

Comparisons examine classification metrics and computational requirements. Consult the experimental notebooks and manuscript for the evaluation conditions of each model. Comparisons with published studies should account for differences in data partitioning, preprocessing, and evaluation protocols.

## 6. Computational Efficiency

| Metric | SAR-DWNet |
|:---|---:|
| Parameters | 6,447 |
| MACs per window | 63,568 |
| FLOPs per window | Approximately 0.127 million |
| Reported model storage size | 56.8 KiB |

The FLOP estimate uses approximately two operations per MAC. Parameter counts and analytical operation counts characterize computational requirements but do not establish measured wearable-device latency, energy consumption, or physical IoT deployment performance.

## 7. Recommended Execution Order

| Order | Experimental stage |
|:---:|:---|
| 1 | Environment setup and reproducibility configuration |
| 2 | Dataset acquisition, inventory, and integrity verification |
| 3 | Exploratory sensor and signal analysis |
| 4 | Data partitioning, preprocessing, and temporal window generation |
| 5 | SAR-DWNet architecture configuration and training |
| 6 | Multi-seed validation and classification evaluation |
| 7 | Baseline comparisons and computational complexity assessment |
| 8 | Generation of experimental tables and figures |

## 8. Execution Instructions

The notebooks can be executed in Google Colab or Jupyter Notebook.

1. Clone the repository using `git clone https://github.com/shahid3167/Lightweight-SAR-DWNet.git`.
2. Download SisFall from its authorized source and extract the recordings.
3. Open the relevant notebook in the [Notebook](../../Notebook/) directory.
4. Install the dependencies specified in the notebook environment setup. The implementation uses Python and PyTorch, with numerical and scientific analysis libraries including NumPy, pandas, SciPy, scikit-learn, and Matplotlib.
5. Configure dataset, workspace, and output paths.
6. Execute the cells sequentially, preserving intermediate artifacts required by later stages.
7. Verify saved configurations and checkpoints before reusing previous results.
8. Review the generated metrics, tables, and figures.

Use the documented CPU configuration when reproducing computational measurements. Exact dependency versions and notebook filenames should be taken from the implementation notebooks.

## 9. Reproducibility

The experimental workflow incorporates controlled random seeds, deterministic execution settings where supported, recording integrity checks, training-derived normalization, multi-seed validation, and documented model configurations.

Partition assignments should be preserved throughout preprocessing. Consult the notebooks for the exact partitioning protocol and verify participant separation before interpreting results as subject-independent. Reserved test data should not be used for model selection or threshold calibration.

Valid saved checkpoints and intermediate artifacts may be reused when the data, model configuration, and experimental settings remain unchanged. Plot generation should use saved experimental outputs rather than retraining models unnecessarily.

## 10. Experimental Outputs

- [Experimental results and publication-quality plots](../../Results/)
- [System architecture and preprocessing figures](../../System_Figures/)
- [Implementation notebooks](../../Notebook/)
- [Dataset documentation](../../Dataset/)

## 11. Research Scope and Limitations

The framework is intended for resource-constrained wearable fall detection. SisFall contains predominantly simulated falls recorded under controlled conditions. The reported offline validation results do not establish clinical effectiveness, continuous real-world monitoring performance, or physical wearable deployment feasibility. Further evaluation on representative elderly and disabled populations and actual wearable hardware is required.

## 12. License and Attribution

The implementation is distributed under the [MIT License](../../LICENSE). The SisFall dataset remains subject to its original access and usage conditions.

Original dataset publication: Sucerquia, A., López, J. D., and Vargas-Bonilla, J. F. (2017). SisFall: A Fall and Movement Dataset. *Sensors*, 17(1), 198. [DOI: 10.3390/s17010198](https://doi.org/10.3390/s17010198).

For manuscript citation information, see the [main repository README](../../README.md).

