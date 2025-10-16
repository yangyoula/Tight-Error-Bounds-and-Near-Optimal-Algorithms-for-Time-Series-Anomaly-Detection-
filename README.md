README — Code and Supplementary Material for

“Tight Error Bounds and Near-Optimal Algorithms for Time Series Anomaly Detection under Noisy and Limited Data”

1. Overview

This repository contains the source code, experiments, and data processing scripts accompanying the paper
“Tight Error Bounds and Near-Optimal Algorithms for Time Series Anomaly Detection under Noisy and Limited Data”.

The notebook Untitled6.ipynb reproduces the core numerical experiments and visualizations reported in the paper, including:

Training and evaluation of the proposed NR-TAD model;

Ablation analysis under noise and limited data regimes;

Comparative results on representative UCR/UEA benchmarks (e.g., ItalyPowerDemand, GunPoint, Wafer).

2. File Structure
├── Untitled6.ipynb           # Main Jupyter Notebook for experiments and figures
├── tsad_artifacts.zip        # (Optional) Pre-trained results, logs, and figures
├── figures/                  # PNG/JPEG plots used in the paper (if extracted)
└── data/                     # Example datasets or scripts to download them

3. Environment

Experiments were conducted in a Python 3.10+ environment.
Recommended dependencies:

pip install torch torchvision torchaudio
pip install numpy pandas scikit-learn matplotlib seaborn


(Exact versions are not critical for reproducing qualitative results.)

4. How to Run

Open the notebook:

jupyter notebook Untitled6.ipynb


Then execute all cells sequentially to:

Load or download UCR/UEA benchmark datasets;

Train and evaluate NR-TAD;

Generate tables and plots corresponding to the main paper results.

5. Data Availability

All datasets used are publicly available from the UCR/UEA Time Series Classification Repository
.
The notebook includes helper scripts for automatic downloading and preprocessing.

6. Citation

If you use this code or reproduce results, please cite:

Yang, Y. (2025). Tight Error Bounds and Near-Optimal Algorithms for Time Series 
Anomaly Detection under Noisy and Limited Data. Neural Computing and Applications.

7. Contact

For academic correspondence, please contact:
✉ Youla Yang — yangyoul@iu.edu
