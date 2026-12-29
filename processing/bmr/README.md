# Baseline Mortality Rate (BMR)

> In version 2.0.0 of this repo, scripts 0a__GBD_country_masks.ipynb and 0b__GBD_region_masks.ipynb were found here, they are now found in [masks](/processing/masks/).

## Data inputs

To run this portion of the example workflow, you will need to have available the following data: 

From [VizHub data search](#search-terms)
- `IHME-GBD_2023_DATA-{mortality_outcome}.csv`  

Previous downloads may be tagged `GBD_2021`. When using these, adjust variable `GBD_version` to `"GBD21"`.

Country masks from [masks](/processing/masks/).

To follow the example in the [paper](https://doi.org/10.3389/fclim.2026.1847091), data can be found [here](https://doi.org/10.5281/zenodo.18436834)  

## Processing

Next, you will need to download data on baseline mortality rates and prepare them to integrate with other country-level data in the pipeline. 

- [GBD Results VizHub](https://vizhub.healthdata.org/gbd-results/) download saves as a csv file - see [Search terms](#search-terms) for more information regarding the data download used in this example.  
- Calculate the BMR for the years 1990-2009 for each country (lower, mean, upper) and each health variable using `1__GBD_BMR_to_netcdf.ipynb`  
  - The average mortality rate across 1990-2009 is calculated and applied to all future mortality estimates.  
  - Runs for all given health variables  
- Country labels do not always match between datasets. Use `2__Relabel_countries.ipynb` to correct the mismatching labels and apply to BMR dataset(s).
- To save a (lat, lon) map with countries BMR projected onto a global 0.1°x0.1° resolution use `3a__Save_0.1_BMR_global_country_map.ipynb`.
- To save a (lat, lon) map with countries BMR projected onto a global 0.25°x0.25° resolution use `3b_Save_BMR_era5_global_map.ipynb`.

### Expected file outputs
`{GBD_version}_BMR_Country_{health_var}_1990-2009.nc`  
`{GBD_version}_BMR_Country_{health_var}_newlabels_1990-2009.nc`  
`{GBD_version}_BMR_Global_Country_Map_{health_VAR}_1990-2009.nc`    
`{GBD_version}_BMR_Global_Country_Map_era5_{health_VAR}_1990-2009.nc`   

## Data citations

### Mortality rates
Global Burden of Disease Collaborative Network.  
Global Burden of Disease Study 2023 (GBD 2023) Air Pollution Exposure Estimates and Risk Curves 1990-2023.  
Seattle, United States of America: Institute for Health Metrics and Evaluation (IHME), 2026.

## Search terms
The following search terms were used for the example provided here.  

You can download all causes at once, but it is easier to download one cause at a time. The file name type will download in this format `IHME-GBD_2023_DATA-{number/letter code}.csv`, you can rename these to be `IHME-GBD_2023_DATA-{mortality_outcome}.csv` using the bracketed values in the following list. If you give them different names you will need to adjust the `health_vars_in` in `1__GBD_BMR_to_netcdf.ipynb`.  

GBD Estimate: Cause of death or injury  
Measure: Deaths  
Metric: Number, Percent, Rate (use rate to calculate BMR - rate is given as x per 100K)  
Cause(s):  
- Chronic obstructive pulmonary disease (COPD)  
- Lower Respiratory Infection (LOWER_RESPIRATORY_INFECTIONS)  
- Type II Diabetes (T2DIABETES)  
- Ischemic Heart Disease (ISCHEMIC_HEART_DISEASE)  
- Stroke (STROKE)  
- Tracheal, bronchus, and lung cancer (LUNG_CANCER)
- Alzheimer's disease and other dementias (DEMENTIA)
- Chronic kidney disease (CHRONIC_KIDNEY_DISEASE)
- Cardiomyopathy and myocarditis (CARDIOMYOPATHY_MYOCARDITIS)
- Hypertensive heart disease (HYPERTENSIVE_HEART_DISEASE)
- Diabetes (both type 1 and 2) (DIABETES)
- Animal contact (INJ_ANIMAL)
- Exposure to forces of nature (INJ_DISASTER)
- Drowning (DROWNING)
- Interpersonal violence (HOMICIDE)
- Exposure to mechanical forces (MECHANICAL_INJ)
- Other unintentional injuries (OTHER_UNINTENTIONAL_INJ)
- Self-harm (SUICIDE)
- Other transport injuries (OTHER_TRANSPORT_INJ)
- Road injuries (ROAD_TRANSPORT_INJ)
  
Location: Select all countries and territories  
Age: All ages  
Sex: Both  
Year: 1990-2009  



