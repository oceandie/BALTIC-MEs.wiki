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
* **results**: we have an issue with the present bathymetry in is generally offset to reality and perhaps to smooth. This is especially obvios when looking at the BY15 station in the Eastern Gotland basin (EGB). In the model the "true" position of BY15 is not at the deepest point of EGB. It rather sits on the slope down towards the deepest parts. In reality the bottom depth at BY15 should be ~250m, while in the model it is only 200m. When we compare we have interpolated models and obs to 200m. This is way above the bottom boundary layer, meaning that bbl dynamics is not seen in the observations.


* **discussion**: should we upda
