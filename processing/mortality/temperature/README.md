# Mortality due to non-optimal temperature

## Data inputs
To run this portion of the example workflow, you will need to have available the following data:

Relative Risk curves and TMREL curves from the [Global Burden of Disease](zenodo link)
- `{mortality_outcome}_curve_samples.csv`
- `tmrel_{location_id}.csv`
- `tmrel_{location_id}_summaries.csv`

[Population](/processing/population/0.25deg) estimates on a 0.25° × 0.25° resolution  

[Baseline Mortality Rate](/processing/bmr)
    - These are given at a country level and can be mapped to the same 0.25° × 0.25° resolution  

[Daily 2m surface temperature](/processing/temperature) projections

## Pre-processing steps

The logRR curve .csv files need to be normalised by the TMREL and formatted into .nc files. 
[0__Save_logRR_curves](/processing/mortality/temperature/0__Save_logRR_curves) includes the following scripts to process the logRR curves:
- `0a__Save_TMREL_GBD.ipynb` and `0b__Save_TMREL_summaries_GBD.ipynb` convert .csv files into .nc and saves corresponding country names
- `0c__Save_logRR_curves_GBD.ipynb` converts `{mortality_outcome}_curve_samples.csv` into .nc
- `0d__Save_tmrelMean_era5_global_map.ipynb` projects country level mean tmrel onto a global (0.25° × 0.25°) grid
- The logRR curves can be normalised (per country) by either the mean TMREL value (`1a__Normalise_mean_logRR.ipynb`) or using all draws of the TMREL (`1b__Normalise_logRR.ipynb`)
- To account for daily temperature values outside the range of the logRR curves, the curves are expanded to the full range using `1c__Expand_mean_logRR.ipynb` and `1c__Expand_logRR.ipynb`. This following the method quoted below in [Burkhart et al. (2023)](https://doi.org/10.1016/s0140-6736(21)01700-1)
  - "For instance, for areas with a mean annual temperature below 6°C or above 28°C, the exposure–response curves for 6°C and 28°C were applied. Similarly, if daily mean temperatures in the extrapolation areas were below or above the daily mean temperatures within the locations with mortality, the RR at the maximum range of the curve was applied." 

## Processing
Three of the components to the mortality calculations include a range of uncertainty, *BMR*, *RR* and *TMREL*. Therefore there are two parts to this processing:

1. Calculating mortality using central estimates
    - Calulating mortality on a gridpoint scale using `1a__Calculate_mortality.ipynb`.
    - Sum these gridpoint estimates to a country level scale using `1b__Country_level_mortality.ipynb`.
    - The country level script can be easily adjusted to calculate regional level mortality using central estimates.

2. Calculating mortality and including uncertainty with parametric bootstrapping
    - First calculate the samples for *BMR*, *RR* and *TMREL* using `2__Save_sample_size.ipynb`.
    - Calculate the global sum mortality for each outcome using parametric bootstrapping with `3a__Global_mortality_samples.ipynb`.
    - Merge yearly global and outcome data files using `3b__Merge_global_mortality.ipynb`.
        - The total mortality is the sum of the six mortality outcomes
     
### Expected file outputs
`tmrel_{location_id}.nc`  
`tmrel_{location_id}_summaries.nc`  
`{mortality_outcome}_logRR_curve_samples.nc`    
`tmrel_mean_0.25_map.nc`   
`{mortality_outcome}_norm_mean_logRR_{location_id}.nc`   
`{mortality_outcome}_norm_logRR_{location_id}.nc`    
`{mortality_outcome}_norm_mean_logRR.nc`   
`{mortality_outcome}_norm_logRR.nc`   
`Monthly_{temperature}_mortality_{GBD_version}_{outcome}_{model}_{scenario}_{ens_num}_{dates-yyyy}.nc`  
`Monthly_{temperature}_mortality_{GBD_version}_{model}_{scenario}_{ens_num}_{dates-yyyy}.nc`  
`Monthly_{temperature}_mortality_Country_sum_{GBD_version}_{model}_{scenario}_{dates-yyyy}.nc`  
`Global_mortality_{GBD_version}_{outcome}_{n_samples}_{model}_{scenario}_{ens_num}_{yyyy}.nc` 
`Global_mortality_{GBD_version}_{outcome}_{n_samples}_{model}_{scenario}_{ens_num}_{dates-yyyy}.nc`  
`Global_mortality_{GBD_version}_{n_samples}_{model}_{scenario}_{ens_num}_{dates-yyyy}.nc`  

## Mortality equations

The following equations have been used to calculate mortality *(M)* due to non-optimal temperatures:  

```math
M(x, y) = POP(x, y) \; \times \; BMR_c \; \times \; AF(x, y)  
```
<br>

where *POP(x, y)* is the population at point (x, y), *BMR<sub>c</sub>* is the [Baseline Mortality Rate](/processing/bmr) for each country and *AF(x, y)* is the Attributable Fraction at point (x, y). 

```math
AF(x, y) = \frac{1 - RR(x, y)}{RR(x, y)}  
```
<br>

where *RR(x,y)* is the Relative Risk at point (x, y) provided by the [Global Burden of Disease (2023)](zenodo link - get citation from Matthew Seymour).
