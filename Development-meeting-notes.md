Thursday 14-03-2024 [@perpemberton](https://www.github.com/perpemberton), [@erik808](https://github.com/erik808)and [@oceandie](https://github.com/oceandie) decided to start having weekly meetings (on Thurdsdays) to speed up the work on vertical coordinates in the Baltic.

In this page we take note of the major topics, actions, comments etc. done in each meeting.

## Thu 14-03-2024

* **results**: impact of TRIADS -> small (slightly worst)
* **action**: generate a map (2D fields) from a climatology of the 3D speed in the Baltic where each i,j grid cells include the maximum value in the vertical -> should be used to justify our threshold for the spurious currents (5 cm/s).
* **question**: is the high variability of MEs at the bottom due to a too large grid Reynolds number (Udx/visc)? ... should be < 2 (see Sec. 3.4 of [Ilicak et al. 2012](https://www.sciencedirect.com/science/article/pii/S1463500311001685?via%3Dihub)). 

  **Per's comment**: we are already using the highest biharmonic viscosity allowed by model stability.
* action: conduct a three months long HPG error test: the MEs configuration was created identifying the spurious currents with the momentum equation in flux form and using the intrinsic diffusivity of the UBS scheme as implicit viscosity. However, we found the this form of the momentum equation was generating too large mixing that was canceling the benefits of MEs terrain-following levels and so we passed to the vector invariant form. Now we want to assess that also with these model's settings spurious currents from HPG errors are still < 5 cm/s (our chosen threshold).

## Mon 01-07-2024
After a longer break due to Per's parental leave we are back on the MEs work again.
* **results 1**: we have an issue with the present bathymetry it is generally offset to reality and perhaps too smooth. This is especially obvious when looking at the BY15 station in the Eastern Gotland basin (EGB). In the model the "true" position of BY15 is not at the deepest point of EGB. It rather sits on the slope down towards the deepest parts. In reality the bottom depth at BY15 should be ~250m, while in the model it is only 200m. When we compare we have interpolated models and obs to 200m. This is way above the bottom boundary layer, meaning that bbl dynamics is not seen in the observations.

* **results 2**: We have also made new tests with new updated bathymetry (based on EMODnet data). Before we ran the 2014 Major Baltic Inflow test case starting from a restart file and simulating 2013-2015. This produced inflows that were too weak at BY15 when comparing to obs and old bathy. However, running a longer simulation (using our spin-up protocol: starting from clim T/S and run 2 or 3 times 1961–1970 forcing) gives much too strong inflows. We belived the latter is a better way to evaluate the new bathymetry and could be the basis for tuning a new bathymetry.

* **discussion**: should we try to update the bathymetry, both for Zps and MEs? How should we average the high-res bathy data? Median is standard, but one could target other percentiles in certain regions; e.g. use depth of 25th percentile in the Sound region to better capture the narrow channels. Should we smooth the data and which method? Per has tried scipy's gaussian_filter and gcm-filter. Diego suggested using a Shapiro filter with one pass to only target small scale roughness. How should we handle the tuned bfr map for the new bathymetry? We might still need the high values in the channel to dampen tidal signal an too strong inflows.

* **action**: 1) Diego will share Shaprio filter code. 2) Per will make new bathymetries: one based on median depth everywhere, and another based on median depth with additional Shapiro filter smoothening. 3) Erik will then make some test runs during summer and make diagnostics. We need to have volume transport through the Sounds as a diagnostics. 

## Fri 30-08-2024
* Per have made a set of four new bathymetries with/without deeper Danish sounds and smoothing. 
* Erik has made 20-year (1961-1980) test runs with the new bathys with/without tuned bottom friction. In total 8 runs.


|Expname|domain_cfg|Bottom friction|Smoothing|Comment|  
|---    |---     |---       |---      |---    |
|ZPS_VEC_domcfg_v1_0_bfr_basic|domain_cfg.v1.0.nc|Basic|No|Median depth of EMODnet data|
|ZPS_VEC_domcfg_v1_0_bfr_tuned|domain_cfg.v1.0.nc|Tuned|No|Median depth of EMODnet data|
|ZPS_VEC_domcfg_v1_1_bfr_basic|domain_cfg.v1.1.nc|Basic|Yes (Shapiro one pass)|Median depth of EMODnet data|
|ZPS_VEC_domcfg_v1_1_bfr_tuned|domain_cfg.v1.1.nc|Tuned|Yes (Shapiro one pass)|Median depth of EMODnet data|
|ZPS_VEC_domcfg_v2_0_bfr_basic|domain_cfg.v2.0.nc|Basic|No|Median depth of EMODnet data except in the Sounds where depth=0.25 percentile is used (see Fig. 2)|
|ZPS_VEC_domcfg_v2_0_bfr_tuned|domain_cfg.v2.0.nc|Tuned|No|Median depth of EMODnet data except in the Sounds where depth=0.25 percentile is used (see Fig. 2)|
|ZPS_VEC_domcfg_v2_1_bfr_basic|domain_cfg.v2.1.nc|Basic|Yes (Shapiro one pass)|Median depth of EMODnet data except in the Sounds where depth=0.25 percentile is used|
|ZPS_VEC_domcfg_v2_1_bfr_tuned|domain_cfg.v2.1.nc|Tuned|Yes (Shapiro one pass)|Median depth of EMODnet data except in the Sounds where depth=0.25 percentile is used|  
 
* v1.0_basic experiment was selected to run 21 more years (1961-2001), and show promising results in term of BY15 deepwater salinity.
* Now we have started a proper spinup+hindcast for v1.0_basic.
* Diego reported that according to Gurvan the Hollingsworth correction should be used for regional models (which we dont). 
* **Action:** perform sensitivity test with and without Hollingsworth correction.
* **Discussion:** We should regenerate the MEs domain_cfg.nc with the new v1.0 bathymetry. In this process (and for the paper) it would be good if we had a climatology of currents in the model domain, e.g from reanalysis, one of our hindcast and/or observations. From this we can select a robust value of the maximum value of currents in the HPGE test. Right now we have used 5 cm/s, which might be too high?
* **Action:** Erik and Diego will regenerate the MEs config from the new v1.0 bathy, start working on this after 16th of September when Diego is back from the States.
* **Action:** Erik or Per will make a current climatology. Bottom currents and max current in water column.
* **Next meeting** We could try to have a meeting at the end of September to follow up on the MEs upgrade.

## Fri 27-09-2024
* Per showed ~10 figures compiled for the manuscript and discussed what more will be added.
* **Results**: from a zps-hindcast with the new EMODnet bathymetry (v1.0 basic above) showed quite good results compared to old zps simulations. A new bathymetry and constant bottom roughness length scale give similar performance as old bathymetry and tuned 2d bottom roughness length scale map. Deepwater temperatures unsurprisingly a bit colder.
* **Results**: Hollingsworth test showed some impact (increase) on deepwater salinity at BY15, although it might be within the numerical variability of the model. Hollingsworth correction - gives a proper discretization of the Coriolis term in momentum eqn. We decided it might not be necessary for us to use it.
* **Results**: Erik has done a few more iterations with the HPGE test to create a new bathy. v2.2 was still running away in u_max and another iteration with lower threshold (1 cm/s) is needed.
* Per showed the sea level analysis and problems with removing the harmonics in the North Sea.
* **Actions**: Erik will run another iteration of the HPGE test and discuss results with Diego.
* **Actions**: Once the domain_cfg.nc is done Erik and Per will discuss how to run a test and/or start hindcast.
* **Actions**: Per and/or Sam will adapt Erik's analysis tool to read COPERNICUS INSITU_{BAL,NWS}_PHYBGCWAV_DISCRETE_MYNRT_013_032 datasets for sea level stations.
* **Actions**: Per and/or Sam and/or Erik will adapt Erik's analysis tool to only center (remove mean) in sea level analysis. The harmonics will not be removed before computing error metrics. But we keep the harmonic analysis.
* **Actions**: Per and/or Sam will look for long-term S/T stations in the North Sea to include in Erik's analysis.
* **Next meeting**: in 3-4 weeks (mid October) time when we have a new hindcast with the updated MEs config.