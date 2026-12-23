# Dataset: SisFall

## 1. Dataset Description

The proposed **Scale-Adaptive Residual Depthwise Convolutional Network (SAR-DWNet)** is evaluated using the publicly available SisFall wearable inertial sensor dataset, developed by the SISTEMIC research group at the Universidad de Antioquia, Colombia. It contains recordings of activities of daily living (ADLs) and simulated falls involving younger and older adults.

## 2. Dataset Download

The dataset is not redistributed through this repository.

- **Kaggle:** [Download SisFall](https://www.kaggle.com/datasets/nvnikhil0001/sisfall-enhanced)
- **Original repository:** [SISTEMIC](http://sistemic.udea.edu.co/en/investigacion/proyectos/english-falls/)
- **Alternative mirror:** [Hugging Face](https://huggingface.co/datasets/Trupal7/Sisfall_Dataset)
- **Original publication:** [SisFall: A Fall and Movement Dataset](https://doi.org/10.3390/s17010198)

Verify the recording structure, signal integrity, participant identifiers, and usage conditions before using alternative mirrors.

## 3. Dataset Characteristics

| Characteristic | Description |
|:---|:---|
| Publication year | 2017 |
| Participants | 38 |
| Younger participants | 23 |
| Older participants | 15 |
| Eligible experimental recordings | 4,500 |
| ADL recordings | 2,702 |
| Fall recordings | 1,798 |
| ADL types | 19 |
| Fall types | 15 |
| Sensor placement | Waist |
| Original sampling frequency | 200 Hz |
| Original sensor channels | 9 |
| Experimental sampling frequency | 50 Hz |
| Selected input channels | 3 |
| Observation window | 1 second |
| Model input dimensions | 3 × 50 |
| Classification task | Binary fall and ADL classification |

Recording counts describe the eligible experimental inventory, rather than the original dataset inventory.

## 4. Inertial Sensor Configuration

| Sensor | Type | Axes | Measurement range | Resolution |
|:---|:---|:---|:---|:---|
| ADXL345 | Accelerometer | X, Y, Z | ±16 g | 13 bits |
| ITG3200 | Gyroscope | X, Y, Z | ±2000°/s | 16 bits |
| MMA8451Q | Accelerometer | X, Y, Z | ±8 g | 14 bits |

### Selected Input Configuration (I21)

| Parameter | Configuration |
|:---|:---|
| Selected sensor | ADXL345 |
| Selected axes | X, Y, Z |
| Target sampling frequency | 50 Hz |
| Window duration | 1 second |
| Samples per channel | 50 |
| Input tensor | 3 × 50 |
| Input values per window | 150 |

The MMA8451Q accelerometer supports offline fall-event proxy corroboration but is not included in the classifier input.

## 5. Data Preparation and Preprocessing

1. Load and verify the original recordings and activity identifiers.
2. Convert digital sensor measurements into physical units.
3. Establish experimental partitions before temporal segmentation.
4. Analyze inertial signal characteristics and select the ADXL345 channels.
5. Resample the selected signals from 200 Hz to 50 Hz.
6. Construct one-second observation windows.
7. Extract and corroborate fall-event proxies using both accelerometers.
8. Determine window eligibility and binary labels.
9. Apply channel-wise normalization using training-derived statistics.
10. Generate model-ready input tensors.

[View preprocessing and system figures](../System_Figures/)

### Fall-Event Proxy Extraction

SisFall provides recording-level activity identifiers rather than independently annotated fall-event timestamps. Acceleration peaks from both accelerometers support signal-derived fall-event proxy identification. Ineligible windows from fall recordings are excluded rather than automatically labeled as ADLs.

### Binary Classification Labels

| Label | Class |
|:---:|:---|
| 0 | Activity of daily living (ADL) |
| 1 | Eligible fall-proxy window |

### Normalization

Channel-wise normalization statistics are estimated from training observations and applied to validation and reserved test observations without re-estimation.

## 6. Experimental Partitioning

| Partition | Purpose |
|:---|:---|
| Training | Model parameter estimation |
| Validation | Model selection and preliminary evaluation |
| Reserved test | Independent performance assessment |

Each window inherits its source recording's partition. Consult the implementation notebooks for the exact partitioning protocol and participant-overlap checks. The reported preliminary results are validation results, not final independent test results.

## 7. Statistical Signal Characterization

The analysis includes physical-unit acceleration distributions, percentile statistics, empirical cumulative distribution functions, exceedance probabilities, quantile comparisons, sensor correlation and redundancy, temporal and frequency-domain characteristics, and population-specific comparisons.

[View experimental results](../Results/)

## 8. Experimental Configuration

| Parameter | Configuration |
|:---|:---|
| Model | SAR-DWNet |
| Architecture identifier | A00 |
| Input configuration | I21 |
| Training epochs | 100 |
| Random seeds | 42, 123, 2026 |
| Parameters | 6,447 |
| MACs | 63,568 |
| FLOPs | Approximately 0.127 million |
| Model storage size | 56.8 KiB |

## 9. Suggested Directory Structure

```text
Lightweight-SAR-DWNet/
├── Dataset/
│   ├── README.md
│   └── SisFall/
│       └── Original dataset files (local only)
├── Notebook/
├── Results/
├── SRC/
│   └── SAR-DWNet/
├── System_Figures/
├── LICENSE
└── README.md
```

Download and extract the dataset locally, preserve original participant identifiers and filenames, and update the paths in the implementation notebooks. Do not redistribute original recordings without appropriate permission.

## 10. Implementation and Reproducibility

- [Implementation notebooks](../Notebook/)
- [SAR-DWNet source directory](../SRC/SAR-DWNet/)
- [Experimental results](../Results/)
- [System architecture and figures](../System_Figures/)

Execute the notebook cells sequentially, following the documented preprocessing, partitioning, normalization, model configuration, and random seeds. Retain intermediate artifacts required by subsequent notebooks.

## 11. Original Dataset Publication

Sucerquia, A., López, J. D., and Vargas-Bonilla, J. F. (2017). **SisFall: A Fall and Movement Dataset.** *Sensors*, 17(1), 198.

DOI: [10.3390/s17010198](https://doi.org/10.3390/s17010198)

```bibtex
@article{sucerquia2017sisfall,
  title = {SisFall: A Fall and Movement Dataset},
  author = {Sucerquia, Angela and Lopez, Jose David and Vargas-Bonilla, Jesus Francisco},
  journal = {Sensors},
  volume = {17},
  number = {1},
  pages = {198},
  year = {2017},
  doi = {10.3390/s17010198}
}
```

## 12. Data Usage and Attribution

The dataset belongs to its original creators. Researchers should cite the original publication, preserve attribution, and comply with applicable access, usage, and redistribution conditions. The repository's [MIT License](../LICENSE) applies to the implementation and does not replace the dataset's original usage conditions.

## 13. Dataset Limitations

SisFall primarily contains simulated falls recorded under controlled conditions. Although it includes 15 older participants, only one older participant performed simulated falls. The dataset does not establish performance in a representative population of people with disabilities.

Offline window classification does not establish clinical effectiveness, continuous real-world monitoring performance, or physical wearable deployment. Further evaluation involving representative populations and naturally occurring falls is required.

## Associated Research Manuscript

**SAR-DWNet: Lightweight Scale-Adaptive Residual Depthwise Convolutional Network for IoT-Enabled Fall Detection**

[Lightweight-SAR-DWNet GitHub repository](https://github.com/shahid3167/Lightweight-SAR-DWNet)

Publication details and DOI will be added when available.

