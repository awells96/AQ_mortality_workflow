# Mask files

> In version 2.0.0 of this repo, scripts `0a__GBD_country_masks.ipynb` and `0b__GBD_region_masks.ipynb` were found in `/processing/bmr/`.

## Data inputs

To run this portion of the example workflow, you will need to have available the following data: 

From [Duffey et al. (2021)](https://doi.org/10.5281/zenodo.4642700)
- `GBD_Country_Masks_0.10.mat`
- `GBD_Region_Masks_0.10.mat`

From [Global Burden of Disease (2023)](https://doi.org/10.6069/KMAH-ET96)
- `IHME_GBD_2023_HIERARCHIES_Y2025M10D23.XLSX`

Future versions of the GBD may use different versions of the location hierarchies and may require some changes to preprocessing (e.g. `0c__GBD_location_IDs.ipynb`). 

## Pre-processing steps

First, you will need to convert country and region masks into a different file format, so they can be integrated with other data. You will also want to convert the `.xlsx` file into a coheasive `.csv` file, and match country ids to country names.

- Country and region masks (0.1°x0.1° resolution) from [Duffey et al. (2021)](https://doi.org/10.5281/zenodo.4642700) can be converted from .mat to .nc using `0a__GBD_country_masks.ipynb` and `0b__GBD_region_masks.ipynb`
- Location ids can be extracted from `IHME_GBD_2023_HIERARCHIES_Y2025M10D23.XLSX` with country name alignment using `0c__GBD_location_IDs.ipynb`
- `0d__Save_locationID_to_countryname.ipynb` creates a `.json` file of country ids and country names. 

## Processing

- `1__Create_countryID_mask.ipynb` converts the `GBD_Country_Masks_0.10.nc` (country, lat, lon) mask into a (lat, lon) mask where each gridpoint holds the country's integer ID (matching the JSON created in `0d__Save_locationID_to_countryname.ipynb`).
- `2__Regrid_country_masks_to_ERA5.ipynb` converts the 0.1°x0.1° resolution mask to a 0.25°x0.25° resolution to match ERA5 resolution.

### Expected file outputs
`GBD_Country_Masks_0.10.nc`  
`GBD_Region_Masks_0.10.nc`  
`country_ids.csv`.  
`country_location_ids.json`     
`country_id_mask.nc`    
`GBD_Country_Masks_0.25.nc`    
`country_id_mask_0.25.nc`    

## Data citations

### Country masks 
Available through the zenodo link associated with McDuffie et al. (2021).  
  
McDuffie, E. E., Martin, R. V., Spadaro, J. V., Burnett, R., Smith, S. J., O'Rourke, P., Hammer, M., van Donkelaar, A., Bindle, L., Shah, V., Jaegle, L., Luo, G., Yu, F., Adeniran, J., Lin, J., Brauer, M. Source Sector and Fuel Contributions to Ambient PM2.5 Attributable Mortality Across Multiple Spatial Scales, Nature Communications, 12, 3594 (2021). https://doi.org/10.1038/s41467-021-23853-y
  
McDuffie, E., Brauer, M., Martin, R., Spadaro, J., Burnett, R., Hammer, M., & van Donkelaar, A. (2021). GBD-MAPS-Global: Analysis Input Dataset [Data set]. Zenodo. https://doi.org/10.5281/zenodo.4642700  
  
“Country and Region masks are derived from country shapefiles from the GBD, as well as the GBD country and region classifications”  

### Location Heirarchies

Institute for Health Metrics and Evaluation (IHME).    
Global Burden of Disease Study 2023 (GBD 2023) Cause, REI, and Location Hierarchies.   
Seattle, United States of America: Institute for Health Metrics and Evaluation (IHME), 2025. <https://doi.org/10.6069/KMAH-ET96>
