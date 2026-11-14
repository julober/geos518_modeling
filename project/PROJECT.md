# iSnobal Distributed Snowpack Model 
Julia Lober - 12/10/2026 

## Introduction <!-- 250-500 words -->

iSnobal is a two-layer snowpack model designed for operational use for water forecasting. The major outputs include snow water equivalent (SWE) and surface water input (SWI), which are key parameters for tracking water resources and runoff from the snowpack. 

This model was intended to improve upon the temperature-index SNOW-17 model that has been used at river forecasting centers since 1978. 

## Model Description <!-- 500-1000 words -->

The model has 3 major components: Katana, which handles wind downscaling; Spatial Modeling for Resources Framework (SMRF), which downscales other meterological parameters; and the Automated Water Supply Model (AWSM), which handles the core model run and time stepping. 



## Data Needs <!-- 300-600 words -->

The model requires meterological forcings, a digital elevation model, and LANDFIRE vegetation data. 

Meterological forcings are pulled from the High-Resolution Rapid Refresh (HRRR) model from NOAA which produced on a 3 km grid. 

## Calibration <!-- 300-600 words -->

## Numerical Experiment Design <!-- 500-1000 words -->