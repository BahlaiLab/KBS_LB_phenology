# Environmental niche differentiation enables coexistence between native species in a diverse lady beetle community

This repository contains the data and analysis code associated with the manuscript:

> Smith, J.T., Landis, D.A., and Bahlai, C.A. *Environmental niche differentiation enables coexistence between native species in a diverse lady beetle community.*

The manuscript has been accepted for publication in *Ecosphere*.

## Overview

Understanding how ecologically similar species coexist is a central challenge in community ecology. This project uses a 36-year dataset (1989–2024) from the Kellogg Biological Station Long-Term Ecological Research (KBS LTER) site in southwestern Michigan to investigate temporal and spatial niche differentiation among native aphidophagous lady beetles in agricultural landscapes.

Using generalized additive models (GAMs), we examined how native lady beetle abundance varied in response to:

- Within-season phenology
- Habitat associations across plant communities
- Long-term temporal trends
- Climate-related environmental variables

The analysis evaluates how niche differentiation may promote coexistence among native species despite long-term environmental change and the establishment of exotic competitors.

## Repository Contents

```text
KBS_LB_phenology/
├── data/               # Input datasets used in analyses
├── plots/              # Figures generated during analysis
├── Main_analysis.R     # Primary analysis workflow
├── LICENSE             # Repository license
└── README.md           # Project documentation
```

## Study Site

Data were collected at the Kellogg Biological Station Long-Term Ecological Research (KBS LTER) site in southwestern Michigan, USA. Sampling spanned 1989–2024 across nine managed and semi-natural plant community types. These data represent one of the longest continuous records of native aphidophagous lady beetles available from an agricultural landscape in North America.

## Focal Species

The analyses focus on native aphidophagous lady beetles monitored at KBS over the duration of the study. Species included in the analyses are represented in the datasets contained within the `data/` directory.

## Data

The dataset consists of long-term monitoring records of native aphidophagous lady beetles collected through standardized sampling at KBS. Data include species observations, temporal information, habitat classifications, and environmental covariates used in model development. Details of the data file contents are in the [data readme.] (https://github.com/BahlaiLab/KBS_LB_phenology/blob/main/data/Data_readme.md) 

"Living" data associated with the ongoing experiment can be obtained from the [Kellogg Biological Station LTER data repository](https://lter.kbs.msu.edu/data/)

## Analysis

All analyses were conducted in R.

The primary workflow is contained in:

```r
Main_analysis.R
```

This script:

1. Imports and prepares monitoring and environmental datasets.
2. Fits species-specific generalized additive models (GAMs).
3. Evaluates the effects of phenology, habitat use, long-term temporal trends, and environmental drivers.
4. Generates figures and summary outputs used in the manuscript.

Generated figures are saved in the `plots/` directory.

## Software Requirements

Analyses were performed in R.

Major package dependencies include:

- tidyverse
- mgcv
- ggplot2

Additional package requirements can be identified directly from the library calls in `Main_analysis.R`.


## Reproducing the Analysis

Clone the repository:

```bash
git clone https://github.com/BahlaiLab/KBS_LB_phenology.git
```

Open the project:

```text
KBS_LB_phenology.Rproj
```

Then run:

```r
source("Main_analysis.R")
```

The script will read data from the `data/` directory and generate figures and outputs in the appropriate project folders.


## Data Availability

All data and code necessary to reproduce the analyses presented in the manuscript are included in this repository.

This repository represents the version of the code and data associated with the accepted manuscript.

## Associated Publication

Smith, J.T., Landis, D.A., and Bahlai, C.A.

*Environmental niche differentiation enables coexistence between native species in a diverse lady beetle community.*

Accepted for publication in **Ecosphere**.

DOI: *to be added upon publication*

## Citation

If you use these data or code, please cite:

```text
Smith, J.T., Landis, D.A., and Bahlai, C.A.
Environmental niche differentiation enables coexistence between native species in a diverse lady beetle community.
Ecosphere.
```

and cite this repository:

```text
Bahlai Lab.
KBS_LB_phenology.
https://github.com/BahlaiLab/KBS_LB_phenology
https://doi.org/10.5281/zenodo.25072101
```

## Archived Version

A permanent archived version of this repository is available through Zenodo:

```text
DOI: https://doi.org/10.5281/zenodo.25072101
```

## Contact

For questions regarding the analysis, code, or data:

**Christie A. Bahlai**  
Department of Biological Sciences  
Kent State University  
cbahlai@kent.edu

## License

This repository is distributed under the terms of the MPL-2.0 License. See `LICENSE` for details.

## Acknowledgments

This work uses data collected through long-term monitoring conducted at the Kellogg Biological Station Long-Term Ecological Research (KBS LTER) site. We thank the many researchers, staff, students, and technicians whose sustained efforts made these long-term observations possible. Long-term ecological datasets provide unique opportunities to understand ecological dynamics that cannot be resolved through short-term studies and are foundational resources for ecological synthesis and forecasting.
