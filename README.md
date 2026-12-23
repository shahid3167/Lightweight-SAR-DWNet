# SAR-DWNet: Lightweight Scale-Adaptive Residual Depthwise Network for Wearable Fall Detection

Research implementation accompanying the manuscript **A Lightweight Scale-Adaptive Residual Network for IoT-Enabled Fall Detection in Elderly People and People with Disabilities**.

## Overview

SAR-DWNet integrates scale-adaptive temporal feature extraction, residual learning and depthwise convolution to distinguish falls from activities of daily living (ADLs). The framework uses three acceleration channels and one-second observation windows to limit input dimensionality, parameter redundancy and computational requirements.

The intended application is IoT-enabled assistive monitoring for elderly people and people with disabilities. The experiments concern offline classification of controlled recordings rather than clinical validation or physical wearable deployment.

## System Architecture

The framework comprises inertial signal acquisition, physical-unit conversion, sensor analysis, temporal segmentation, fall-event proxy corroboration, normalisation and lightweight convolutional classification. The classifier incorporates a convolutional stem, three scale-adaptive residual depthwise blocks, global average pooling and a binary classification head. Dual-scale temporal convolution captures local and extended motion characteristics without recurrent layers.

<p align="center">
  <a href="System_Figures/SAR_DWNet_Architecture_Stepwise.pdf">
    <img src="System_Figures/SAR_DWNet_Architecture_Stepwise.png"
         width="850"
         alt="Proposed SAR-DWNet Architecture">
  </a>
</p>

<p align="center">
  <em>Figure 1. Architecture of the proposed SAR-DWNet framework.</em>
</p>

## Repository Structure

```text
Lightweight-SAR-DWNet/
├── Dataset/          # Dataset access instructions
├── Notebook/         # Experimental notebooks
├── Results/          # Experimental outputs and plots
├── SRC/
│   └── SAR-DWNet/    # Model source directory
├── System_Figures/   # System and architecture illustrations
├── .gitignore
├── LICENSE
└── README.md
```

## Dataset and Input Configuration

The experiments use SisFall, a publicly available wearable inertial dataset containing recordings from 38 participants, including 23 younger and 15 older adults.

| Characteristic | Value |
|:---|:---|
| Eligible recordings | 4,500 |
| ADL recordings | 2,702 |
| Fall recordings | 1,798 |
| ADL categories | 19 |
| Fall categories | 15 |
| Original sensors | ADXL345, MMA8451Q and ITG3200 |
| Original sampling frequency | 200 Hz |
| Original signal channels | 9 |
| Selected classifier input | ADXL345 x, y and z axes |
| Processed sampling frequency | 50 Hz |
| Observation window | 1 second |
| Model input (channels × samples) | 3 × 50 |
| Input configuration | I21 |
| Selected architecture | A00 |

Dataset sources:

- [SisFall enhanced dataset on Kaggle](https://www.kaggle.com/datasets/nvnikhil0001/sisfall-enhanced)
- [Original SisFall publication](https://doi.org/10.3390/s17010198)
- [Dataset access instructions](Dataset/README.md)

The dataset is not redistributed through this repository. Obtain it separately and comply with the applicable dataset access, citation and redistribution conditions.

## Methodology

1. Examine recording eligibility, activity metadata and signal integrity, and convert raw measurements into physical units.
2. Analyse sensor correlations, acceleration distributions and frequency characteristics to inform input selection.
3. Establish experimental partitions before window extraction. Verify recording and participant separation using the actual notebook split artifacts.
4. Retain the three ADXL345 acceleration axes, resample to 50 Hz and construct one-second windows.
5. Corroborate candidate fall-event locations using acceleration magnitude peaks from ADXL345 and MMA8451Q. The second accelerometer supports offline labelling and is not a classifier input.
6. Assign binary labels using recording metadata and contextual coverage of the corroborated fall-event proxy. These proxies are not independently annotated fall timestamps.
7. Apply normalisation using training-derived statistics and train SAR-DWNet using binary cross-entropy.
8. Evaluate training and validation performance over 100 epochs using random seeds 42, 123 and 2026.
9. Compare classification metrics and computational requirements with baseline architectures and selected published frameworks.

## Implementation Notebooks

The [Notebook](Notebook/) directory contains the experimental notebooks. Consult their individual setup cells, configuration settings and saved artifacts for execution order and dependencies. The [SRC/SAR-DWNet](SRC/SAR-DWNet/) directory is designated for model source material.

## Experimental Results

### Multi-Seed Validation Performance

| Metric | Seed 42 | Seed 123 | Seed 2026 | Mean ± SD |
|:---|---:|---:|---:|---:|
| Accuracy (%) | 99.900 | 99.925 | 99.944 | 99.923 ± 0.022 |
| Precision (%) | 95.904 | 96.587 | 97.917 | 96.803 ± 1.023 |
| Sensitivity (%) | 98.596 | 99.298 | 98.947 | 98.947 ± 0.351 |
| Specificity (%) | 99.924 | 99.936 | 99.962 | 99.941 ± 0.019 |
| F1-score (%) | 97.232 | 97.924 | 98.429 | 97.862 ± 0.601 |
| MCC | 0.97191 | 0.97895 | 0.98402 | 0.97829 ± 0.00608 |
| ROC-AUC | 0.99968 | 0.99994 | 0.99990 | 0.99984 ± 0.00014 |
| Average precision (AP) | 0.99430 | 0.99688 | 0.99695 | 0.99604 ± 0.00151 |

Each reported validation run contains 15,738 ADL windows and 285 fall-proxy windows. Because the classes are imbalanced, accuracy should be interpreted alongside sensitivity, precision, F1-score, MCC and AP. These are validation results, not independent test results. AP is reported separately from trapezoidal PR-AUC.

### Baseline Classification Comparison

| Model | Accuracy (%) | Precision (%) | Recall (%) | F1-score (%) | MCC |
|:---|---:|---:|---:|---:|---:|
| MobileNet-1D | 78.00 | 79.79 | 75.00 | 77.32 | 0.561 |
| GRU | 81.00 | 79.81 | 83.00 | 81.37 | 0.620 |
| LSTM | 84.00 | 85.79 | 81.50 | 83.59 | 0.681 |
| ResNet-1D | 86.00 | 84.62 | 88.00 | 86.27 | 0.721 |
| 1D-CNN | 87.00 | 88.14 | 85.50 | 86.80 | 0.740 |
| CNN-LSTM | 89.00 | 87.86 | 90.50 | 89.16 | 0.780 |
| **SAR-DWNet** | **99.92** | **96.80** | **98.95** | **97.86** | **0.978** |

Values are as reported in the manuscript. Direct performance claims require confirmation that the baseline models use equivalent data partitions, window labels and evaluation protocols. Published literature comparisons are also subject to differences in experimental design.

### Computational Efficiency

| Metric | SAR-DWNet |
|:---|---:|
| Trainable parameters | 6,447 |
| MACs per window | 63,568 |
| MAC-equivalent FLOPs per window | 127,136 |
| Frozen weight file size | 56.8 KiB |

The operation count covers convolutional and fully connected operations, using two FLOPs per MAC. It is not a complete runtime operation count. The weight file size is not a measurement of peak runtime memory. Neither metric establishes embedded-device latency or energy consumption.

## Figures and Experimental Outputs

The [Results](Results/) and [System_Figures](System_Figures/) directories provide supporting material for the manuscript, including sensor acceleration comparisons, population cumulative distributions, training and validation accuracy and loss, ROC and precision-recall curves, confusion matrices, computational complexity comparisons and architecture illustrations. Consult the directory listings for the available files.

## Reproducing the Experiments

1. Clone the repository:

   ```bash
   git clone https://github.com/shahid3167/Lightweight-SAR-DWNet.git
   cd Lightweight-SAR-DWNet
   ```

2. Download SisFall from the dataset source listed above and follow the instructions in the Dataset directory.
3. Open the experimental notebooks in Google Colab or Jupyter.
4. Configure dataset, workspace and output paths. Install dependencies according to the notebook environment setup.
5. Run the preprocessing and sensor analysis stages before model training and evaluation. Retain intermediate artifacts required by subsequent notebooks.
6. Use the documented input configuration, architecture and random seeds. Check the split artifacts and label definitions before comparing results.
7. Generate the evaluation outputs and publication figures from the saved experimental results.

## Limitations

The dataset primarily contains simulated falls. The positive window labels depend on signal-derived event proxies rather than independently annotated fall timestamps. The reported results are validation-based and do not establish independent test performance, generalisation to unseen participants or cross-dataset performance. Dedicated evaluation involving people with disabilities, continuous real-world monitoring, embedded hardware benchmarking, energy consumption analysis and wireless alert delivery remain future work.

## Citation

Abdulrahman A. Alzahrani, Shahid Hussain and Sahbi Boubaker. **A Lightweight Scale-Adaptive Residual Network for IoT-Enabled Fall Detection in Elderly People and People with Disabilities.** Research manuscript.

Publication details and DOI will be added when available.

## Authors

- **Abdulrahman A. Alzahrani**, University of Jeddah and King Salman Center for Disability Research, Saudi Arabia. Email: aasalzahrani1@uj.edu.sa
- **Shahid Hussain**, Atlantic Technological University (ATU), Galway, Ireland. Email: shahid.hussain@atu.ie
- **Sahbi Boubaker**, University of Jeddah, Saudi Arabia. Email: sboubaker@uj.edu.sa

## License and Data Availability

The repository uses the MIT License. See [LICENSE](LICENSE) for details. The license applies to the implementation, not to third-party datasets or other material subject to separate usage conditions.
