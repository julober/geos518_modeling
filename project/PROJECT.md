# iSnobal Distributed Snowpack Model 
Julia Lober - 12/10/2026 

## Introduction <!-- 250-500 words -->

In the Western U.S., 70-80% of water resources comes from seasonal snow (Li et al. 2018). Water managerss have historically used statistical relationships between point measurements of snow water equivalent (SWE) and streamflow. However, statistical models have a hard time predicting previously unseen conditions, so physically-based models are becoming more important as climate parameters deviate from historical patterns (Havens et al. 2017). iSnobal is a distributed snowpack model that captures spatial variability, designed to be lightweight enough for operational use (Marks et al. 1999). 

The major outputs include snowpack thickness, density, and surface water input (SWI), which are key parameters for tracking water resources and runoff from the snowpack. The model runs off an energy balance model broken into components coming from shortwave, longwave, and turbulent fluxes. Snow is added to the snowpack based on precipitation from NOAA’s High-resolution Rapid Refresh (HRRR) weather model. Total energy input/output is either allocated toward changing the temperature of the snowpack, transferred between layers, or goes into melting the snowpack. 

iSnobal is designed to be relatively lightweight and easy to set-up, compared to other physically-based snowpack models. It is open source and continually improved to run faster and easier. iSnobal is currently used operationally to produce SWE products using lidar snow depth maps for Airborne Snow Observatory and is used in many research environments. 

## Model Description <!-- 500-1000 words -->

iSnobal turns a point-based energy balance and mass model into a gridded model that can run over a landscape. The model does not attempt to correct for limitations in the forcing data, nor does it need site-specific calibration to get up and running (Hedrick et al. 2018).  

The model divides the snowpack into two layers: an active layer and a lower layer. Each layer has it's own temperature and mass (Marks et al. 1999). The thickness of the active layer is determined at model set-up. The temperature and mass determines the cold content of the snowpack; once enough heat has been added, melt occurs. Melt becomes runoff once a certain threshold is reached. Hydrology and streamflows are not included in the model. 

The energy balance model includes solar radiation, longwave radiation, senisble hear, latent heat, ground heat, and advected heat. Solar radiation comes in from the sun and some portion is reflected based on albedo. Longwave radiation radiates into the snowpack from clouds, trees, or other objects, and also radiates out of the snowpack. Turbulent fluxes depend primarily on wind speed. Ground heat depends on soil temperature, while advected heat comes from precipitation that is warmer than the snow (i.e., rain). 

For the mass balance model, mass is added from precipitation. New snow includes a density and temperature based on meterological forcings. Mass is lost through evaporation, sublimation, melt, and runoff (Marks et al. 1999). 

The most straightforward way to run iSnobal is through the Automated Water Supply Model (AWSM), a tool developed by the USDA (Havens et al, 2020). The AWSM uses the Spatial Modeling for Resources Framework (SMRF) and Katana for downscaling the meteorological parameters to the model resolution. It then handles the time stepping and calling iSnobal for the energy balance and mass balance modeling portions.  

Katana is a wrapper to run Wind Ninja, a wind downscaling mechanism. HRRR produces wind on a 3km grid, which is very coarse for modeling snow in complex terrain. Wind Ninja takes a file with topography and offers terrain-based estimates for finer-scale wind patterns.SMRF handles the distribution of other meteorological parameters at the model resolution. AWSM handles the core model run. 

A major limitation of the model is that it does not include wind redistribution. Wind scour and deposition is a substantial factor affecting snow distribution, particularly in alpine regions with continental snow climates like the East River Basin.  

## Data Needs <!-- 300-600 words -->

The model requires meteorological forcings, a digital elevation model, and vegetation data. The model is frequently initiated snow-free on October 1, the beginning of the water year, but this is not required. Initial conditions needed are elevation, snow roughness length (an input to turbulent fluxes) and snowpack conditions. Constants set at start-up are active layer thickness, measurement height for wind, air temperature, and soil tempoearture. 

Meteorological forcings should be hourly measurements of precipitation mass, air temperature, soil temperature, relative humidity, wind speed, wind direction, and cloud factor. The HHRRR model is frequently used in research and operational contexts for these inputs. HRRR runs on the Weather Research and Forecasting model, a widely used numerical weather simulation, and produces output on a 3 km grid. The coarse grid is then distributed using SMRF and terrain parameters to the final model resolution. 


## Calibration <!-- 300-600 words -->

As described, the model solves the energy and mass balance equations without a need for site-specific calibration. When there is a mismatch between modeled outputs and observations, corrections should be applied to the forcing data (Hedrick et al. 2018). That said, the constants set at run time could be tunable parameters, but are generally set to established values in the literature. 

For comparison and evaluation, iSnobal can be compared to dense timeseries data, like SNOTEL point measurements. These capture temporal patterns well but are generally sparse spatially. Another option is to compare against a lidar distributed snow depth map. These can be very high resolution, but typically a basin will have 0-2 of these maps per season. 

iSnobal reports root mean squared error (RMSe), mean bias , and the Nash-Sutcliffe model efficiency (Marks et al. 1999). Another common metric for evaluating the model is melt-out date, which is of particular interest to water managers interested in timing of water resource availability. 

## Numerical Experiment Design <!-- 500-1000 words -->

My research aims to understand the impact of snow accumulation on satellite radar interferometric coherence, a measure of spatial similarity between two satellite radar images. One of the major ways that snow accumulation impacts coherence is through small-scale variability in accumulation. For example, wind drifting can cause differences of 10s of centimeters between areas only meters apart. When this variability occurs at scales smaller than the standard satellite pixels size (80 m for the NASA/ISRO Synthetic Aperture Radar, or NISAR), it lowers coherence for that pixel. Coherence is also lowered when SWE accumulates more evenly. 

This offers a opportunity to evaluate where iSnobal is underperforming with respect to variability in snow accumulation. If iSnobal was accurately representing SWE change, we would expect to see decreasing coherence with increasing SWE accumulation. Where coherence is lower than expected, there may be effects from unmodeled components. If these differences occur on wind-exposed slopes, we propose that wind redistribution is a major missing piece in the model. 

The study area is the East River Basin in Colorado. I will run the model at 50 m resolution for the WY 2026 season using standard recommended parameters, and evaluate the uncertainty using SNOTEL and a lidar snow depth map from March 18, 2026. NISAR repeats the same orbit every 12 days. For each 12-day interval associated with a NISAR interferometric pair, I will calculate change in SWE using the model. 

Observed coherence from NISAR is a combination of many sources of decorrelation. Coherence loss due to other sources (thermal noise, spatial decorrelation) will be estimated using available parameters. Non-snow temporal decorrelation will be estimated using snow-free pairs. This will account for impacts like vegetation. The result will be an estimate of snow-driven decorrelation. 

The wind-exposure index will be calculated using the method from Winstral et al. (2002). This relies on a DEM and calculates the exposure for a given pixel based on the average wind direction and the shape of the upwind terrain. 

The analysis will start by comparing estimated snow-driven decorrelation with modeled iSnobal SWE. If there is no relation, we will consider whether there is a correlation with wind exposure on the slopes. 

