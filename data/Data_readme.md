# Data README

## Dataset Overview

This repository contains data and code associated with the manuscript:

> Smith, J.T., Landis, D.A., and Bahlai, C.A. *Environmental niche differentiation enables coexistence between native species in a diverse lady beetle community.*

The data originate from long-term monitoring conducted at the Kellogg Biological Station Long-Term Ecological Research (KBS LTER) site in southwestern Michigan, USA. The study examines patterns of spatiotemporal niche differentiation among native aphidophagous lady beetles across multiple habitat types and environmental conditions from 1989–2024.

## Geographic Location

Kellogg Biological Station Long-Term Ecological Research Site (KBS LTER)  
Southwestern Michigan, USA

## Temporal Coverage

1989–2024

## Study Design

This study uses long-term monitoring data to evaluate factors associated with variation in native lady beetle abundance.

Analyses focused on four broad drivers:

- Within-season phenology
- Habitat associations
- Long-term temporal trends
- Environmental variables related to climate

Generalized additive models (GAMs) were used to evaluate species-specific responses to these factors.

## Sampling Methods

Lady beetles were sampled as part of a long-term ecological monitoring program conducted at KBS LTER. Sampling protocols were standardized through time to permit comparison across years and habitats.

Observations include species identity, abundance, sampling location, habitat classification, sampling date, and associated environmental variables.

Rows in the primary dataset represent individual sampling observations. Environmental data are associated with observations through date, location, or both, depending on the dataset.

## Habitat Types

Sampling occurred across multiple agricultural and non-agricultural plant communities present within the KBS landscape. Habitat classifications are included as variables within the data files and were used to evaluate spatial niche differentiation among species.

## Taxonomic Scope

The analyses focus on native aphidophagous (aphid-feeding) lady beetles (Coleoptera: Coccinellidae) monitored at KBS LTER.

Species names are provided using standardized taxonomic nomenclature.

If species abbreviations are used within the datasets, they should be defined in the metadata table below.

## Data Files

### kbsweather2025
Daily weather observations from the Kellogg Biological Station Long-Term Ecological Research (KBS LTER) program.

Source dataset:

> KBS LTER Daily Weather Data  
> DOI: 10.6073/pasta/80b1c1e006a213114e9597d83e865727

These data are subject to KBS LTER terms of use:

https://lter.kbs.msu.edu/data/terms-of-use/

#### Variables

| Variable | Description | Units |
|-----------|-------------|-------|
| date | Date of observation | YYYY-MM-DD |
| precipitation | Liquid-equivalent precipitation | mm |
| flag_precip | Data quality flag for precipitation (G = Good, Q = Questionable, M = Missing, E = Estimated, T = Trace) | categorical |
| air_temp_mean | Mean daily air temperature | °C |
| flag_air_temp_mean | Data quality flag for mean air temperature | categorical |
| air_temp_max | Maximum daily air temperature | °C |
| flag_air_temp_max | Data quality flag for maximum air temperature | categorical |
| air_temp_min | Minimum daily air temperature | °C |
| flag_air_temp_min | Data quality flag for minimum air temperature | categorical |
| year | Calendar year | year |
---

### LTER2024_working_alldata1.csv

Long-term monitoring records of aphidophagous lady beetles collected at the Kellogg Biological Station Long-Term Ecological Research (KBS LTER) site between 1989 and 2024.

Each row represents a species-specific observation from a single sampling event and location.

#### Variables

| Variable | Description | Units |
|-----------|-------------|-------|
| Date | Date of sample collection | YYYY-MM-DD |
| TREAT | Experimental treatment identifier associated with the sampling location | categorical |
| HABITAT | Habitat or plant community in which the sample was collected | categorical |
| Replicate | Replicate plot identifier within a treatment | integer |
| STATION | Sampling station identifier within a replicate plot | integer |
| SPID | Species code identifying the observed lady beetle species | categorical |
| ADULTS | Number of adult individuals observed or collected during the sampling event | individuals |
---

## Missing Data

Missing values are represented as:

- `NA` = missing or unavailable data

unless otherwise indicated within individual datasets.

## Data Use and Citation

If these data are used in published work, please cite:

Smith, J.T., Landis, D.A., and Bahlai, C.A. *Environmental niche differentiation enables coexistence between native species in a diverse lady beetle community*. Ecosphere.

Please also cite the archived repository DOI once available.
