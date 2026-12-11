# iSnobal Distributed Snowpack Model 
Julia Lober - 12/10/2026 

## Introduction <!-- 250-500 words -->

iSnobal is a two-layer snowpack model designed for operational use for water forecasting. Major outputs include snow water equivalent (SWE) and surface water input (SWI), which are key parameters for tracking water resources and runoff from the snowpack. The model runs off an energy balance model broken into components coming from shortwave, longwave, turbulent, and sensible fluxes. Snow is added to the snowpack based on precipitation from NOAA’s High-resolution Rapid Refresh (HRRR) weather model. Total energy input/output is either allocated toward changing the temperature of the snowpack, transferred between layers, or goes into melting the snowpack. 

iSnobal is designed to be relatively lightweight and easy to set-up, compared to other physically-based snowpack models. The intent is to produce to be an alternative to the temperature-index SNOW-17 model that has been used at river forecasting centers since 1978. Statistical models have a hard time predicting previously unseen conditions, so physically-based models are becoming more important as climate parameters deviate from historical patterns. iSnobal is currently used operationally to produce SWE products using lidar snow depth maps for Airborne Snow Observatory. iSnobal is also frequently used for research purposes. 

## Model Description <!-- 500-1000 words -->

The primary suggested way to run iSnobal is through the Automated Water Supply Model (AWSM), a tool developed by the USDA. The AWSM uses the Spatial Modeling for Resources Framework (SMRF) and Katana for downscaling the meteorological parameters to the model resolution. It then handles the time stepping and calling iSnobal for the energy balance and mass balance modeling portions.  
Katana is a wrapper to run Wind Ninja, a wind downscaling mechanism. HRRR produces wind on a 3km grid, which very coarse for modeling snow in complex terrain. Wind Ninja takes a file with topography and offers terrain-based estimates for finer-scale wind patterns. This model is frequently used operationally for wildland firefighting, so is relatively lightweight and quick to run. 
SMRF handles the distribution of other meteorological parameters at the model resolution. This was developed to improve speed and computation time for this step, which can be complicated. This step requires a topography file and vegetation input. 
AWSM handles the core model run. Inputs are downscaled, and each parameter is calculated and updated at each time step. The 
## Data Needs <!-- 300-600 words -->

The model requires meteorological forcings, a digital elevation model, and LANDFIRE vegetation data. 

Meteorological forcings should be hourly measurements of precipitation mass, air temperature, soil temperature, relative humidity, wind speed, wind direction, and cloud factor. The HHRRR model is frequently used in research and operational contexts for these inputs. HRRR runs on the Weather Research and Forecasting model, a widely used numerical weather simulation, and produces output on a 3 km grid. The coarse grid is then distributed using SMRF and terrain parameters to the final model resolution. 

## Calibration <!-- 300-600 words -->

The first thing needed to run the model is a digital elevation model (DEM) at the desired resolution for the model run. Following that, initial conditions are set up with snowpack conditions 

## Numerical Experiment Design <!-- 500-1000 words -->

My research aims to understand the impact of snow accumulation on satellite radar interferometric coherence, a measure of spatial similarity between two satellite radar images. One of the major ways that snow accumulation impacts coherence is through small-scale variability in accumulation. For example, wind drifting can cause differences of 10s of centimeters between areas only meters apart. When this variability occurs at scales smaller than the standard satellite pixels size (80 m for the NASA/ISRO Synthetic Aperture Radar, or NISAR), it lowers coherence for that pixel.  

This project looks at the East River Basin near Gunnison, Colorado. 

Goal: Understand spatial variability of snow through coherence. Look at where iSnobal deposits snow, see how that corresponds to coherence (after estimating contribution of vegetation, thermal noise, 
