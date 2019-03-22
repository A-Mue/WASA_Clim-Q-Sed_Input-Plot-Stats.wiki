Welcome to the WASA_Clim-Qobs wiki!

# General information
## Please run the code of each script line-by-line.

## Climate time series (ClimTS) scripts 
Can be used to generate WASA-SED input climate data, analyse & plot data:
 download globald gridded climate data (NCEP), reformat, analyse statistics & plot.

## Observed and modelled river discharge (Qobs & Qmod) scripts 
Scripts to create discharge time series, analyse & plot observed & modelled data (for WASA-SED input/output validation); reformat, analyse statistics/NA & plot.

**Qobs_read_discharge.R** can "collect" single discharge text files for each subbasin and combine them by date into one file, create continuous time series of observation data, and save data as "discharge_obs_24.txt", as needed for validation of model results.

**Stats&Plot-Qobs-mod-P-NA** can be used to calculate summary and NA statistics. It also includes a collection of plotting scripts for observed discharge (Q obs) with NA, as well as joint plots with precipitation, Q obs and Q modelled; you can also create continous time series of observation data or only plot for certain time intervals. 

