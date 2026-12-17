# d-HyMoLAP

[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.jhydrol.2026.136604-blue)](https://doi.org/10.1016/j.jhydrol.2026.136604)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](#license)

## Overview

**d-HyMoLAP** is a dimensionally consistent reformulation of the Hydrological Model based on the Least Action Principle (HyMoLAP). It introduces discharge and effective precipitation scaling parameters into an ordinary differential equation (ODE)-based rainfall–runoff framework.

This repository provides Python notebooks and supporting data for model calibration, evaluation, benchmarking, sensitivity analysis, interpretability and uncertainty analysis accompanying the following publication:

Gohouede, L. C., Houénafa, S. E., Biao, E. I., Johnson, O., & Sezen, C. (2026). A dimensionally consistent reformulation of the HyMoLAP rainfall–runoff model: interpretability and robustness across CAMELS datasets. *Journal of Hydrology, 681*, 136604. [https://doi.org/10.1016/j.jhydrol.2026.136604](https://doi.org/10.1016/j.jhydrol.2026.136604)

## Model and evaluation

The model uses precipitation and potential evapotranspiration as climatic inputs and has four calibrated parameters:

| Parameter | Description |
| --- | --- |
| $\mu$ | Nonlinearity parameter |
| $\lambda$ | Geomorphological parameter |
| $Q_s$ | Discharge scaling parameter |
| $q_s$ | Effective precipitation scaling parameter |

The published study evaluates daily streamflow simulations across 1,172 catchments, using HyMoLAP and HBV as benchmarks. Mean validation Nash–Sutcliffe efficiency (NSE), reported in Tables 3 and 4 of the paper, is summarized below.

| Dataset | Catchments | HyMoLAP | d-HyMoLAP | HBV |
| --- | ---: | ---: | ---: | ---: |
| CAMELS-FR | 549 | 0.165 | 0.649 | 0.625 |
| CAMELS-GB | 623 | -2.570 | 0.650 | 0.713 |

The reformulation reduces severe underperformance relative to HyMoLAP, although HBV remains stronger in most catchments. The published implementation does not explicitly account for snow processes.

## Repository contents

### Model calibration and evaluation

| Model | CAMELS-FR | CAMELS-GB |
| --- | --- | --- |
| d-HyMoLAP | [Notebook](dHyMoLAP_Model_CAMELS_FR.ipynb) | [Notebook](dHyMoLAP_Model_CAMELS_GB.ipynb) |
| HyMoLAP | [Notebook](HyMoLAP_Model_CAMELS_FR.ipynb) | [Notebook](HyMoLAP_Model_CAMELS_GB.ipynb) |
| HBV | [Notebook](HBV_Model_CAMELS_FR.ipynb) | [Notebook](HBV_Model_CAMELS_GB.ipynb) |

### Analyses and visualization

| Analysis | Notebook |
| --- | --- |
| Descriptive statistics | [Parameters and performance](d_HyMoLAP_Descriptive_Stats_Params_Performance.ipynb) |
| Performance across catchment characteristics | [Performance sensitivity](Performance_Sensitivity_Analysis.ipynb) |
| Comparative performance (SHAP classification) | [Model comparison](Models_Comparison_Feature_Selection.ipynb) |
| d-HyMoLAP performance (SHAP regression) | [Feature selection](d_HyMoLAP_Performance_Based_Feature_Selection.ipynb) |
| Calibration record length | [Calibration period](dHyMoLAP_Calibration_Period_Analysis.ipynb) |
| Morris parameter sensitivity | [Sensitivity analysis](dHyMoLAP_Parameter_Sensitivity_Analysis.ipynb) |
| Parameter–attribute relationships | [Parameter interpretability](dHyMoLAP_Parameters_Analysis_Interpretability.ipynb) |
| GLUE uncertainty analysis | [Uncertainty quantification](d_HyMoLAP_GLUE_Uncertainty_Quantification.ipynb) |
| Scaling parameter ablation | [CAMELS-FR](Ablation_Analysis_dHyMoLAP_Model_CAMELS_FR.ipynb), [CAMELS-GB](Ablation_Analysis_dHyMoLAP_CAMELS_GB.ipynb) |
| Hydrograph visualization | [Simulation plots](d_HyMoLAP_Simulation_Plots_FR_GB_Catchments.ipynb) |

The repository includes a CAMELS-GB ablation notebook in addition to the CAMELS-FR ablation reported in the paper. In the published ablation, fixing both scaling parameters to unity yields unscaled d-HyMoLAP, not the original HyMoLAP.

## Data

The study uses [CAMELS-FR](https://doi.org/10.5194/essd-17-1461-2025) and [CAMELS-GB](https://doi.org/10.5194/essd-12-2459-2020), accessed through the AquaFetch Python library.

- [`Data.zip`](Data.zip): supporting model results and CAMELS-FR catchment attributes, as documented in the repository.
- [Additional CAMELS-GB data](https://drive.google.com/drive/folders/1B1WY5IIUp6aAWx_UeQOMXc9eEGBNzfFC?usp=sharing): meteorological forcing, discharge observations and catchment attributes hosted separately.

The published evaluation uses the following periods:

| Dataset | Calibration | Validation |
| --- | --- | --- |
| CAMELS-FR | 2000-01-01 to 2015-05-26 | 2015-05-27 to 2021-12-31 |
| CAMELS-GB | 1990-01-01 to 2007-07-01 | 2007-07-02 to 2014-12-31 |

## Installation and usage

Clone the repository, extract the data archive and install the listed dependencies:

```bash
git clone https://github.com/IngGOHOUEDE/d-HyMoLAP.git
cd d-HyMoLAP
unzip Data.zip
python -m pip install -r requirements.txt
jupyter notebook
```

Download the additional CAMELS-GB data when needed. Check the data paths in each notebook before execution. For new simulations, start with the model calibration notebooks; for subsequent analyses, use the corresponding model results and catchment attributes.

## Citation

If you use d-HyMoLAP or this repository in your research, please cite:

```bibtex
@article{Gohouede2026dHyMoLAP,
  author  = {Gohouede, Lionel Cédric and Houénafa, Sianou Ezéckiel and Biao, Eliézer Iboukoun and Johnson, Olatunji and Sezen, Cenk},
  title   = {A dimensionally consistent reformulation of the {HyMoLAP} rainfall–runoff model: interpretability and robustness across {CAMELS} datasets},
  journal = {Journal of Hydrology},
  year    = {2026},
  volume  = {681},
  pages   = {136604},
  doi     = {10.1016/j.jhydrol.2026.136604}
}
```

Please also cite the original CAMELS datasets when using their data:

- Delaigue et al. (2025). *CAMELS-FR dataset: a large-sample hydroclimatic dataset for France to explore hydrological diversity and support model benchmarking*. Earth System Science Data, 17, 1461–1479. https://doi.org/10.5194/essd-17-1461-2025
- Coxon et al. (2020). *CAMELS-GB: hydrometeorological time series and landscape attributes for 671 catchments in Great Britain*. Earth System Science Data, 12, 2459–2483. https://doi.org/10.5194/essd-12-2459-2020

## Contact

Lionel Cédric Gohouede — [gohouedecedric@gmail.com](mailto:gohouedecedric@gmail.com)

## License

The repository's existing README specifies the MIT License for the software (Copyright © 2025 Lionel Cédric Gohouede). The source datasets remain subject to their respective terms.
