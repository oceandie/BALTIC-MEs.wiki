Thursday 14-03-2024 [@perpemberton](https://www.github.com/perpemberton), [@erik808](https://github.com/erik808)and [@oceandie](https://github.com/oceandie) decided to start having weekly meetings (on Thurdsdays) to speed up the work on vertical coordinates in the Baltic.

In this page we take note of the major topics, actions, comments etc. done in each meeting.

### Thu 14-03-2024

* **results**: impact of TRIADS -> small (slightly worst)
* **action**: generate a map (2D fields) from a climatology of the 3D speed in the Baltic where each i,j grid cells include the maximum value in the vertical -> should be used to justify our threshold for the spurious currents (5 cm/s).
* **question**: is the high variability of MEs at the bottom due to a too large grid Reynolds number (Udx/visc)? ... should be < 2 (see Sec. 3.4 of [Ilicak et al. 2012](https://www.sciencedirect.com/science/article/pii/S1463500311001685?via%3Dihub)). 

  **Per's comment**: we are already using the highest biharmonic viscosity allowed by model stability.
* action: conduct a three months long HPG error test: the MEs configuration was created identifying the spurious currents with the momentum equation in flux form and using the intrinsic diffusivity of the UBS scheme as implicit viscosity. However, we found the this form of the momentum equation was generating too large mixing that was canceling the benefits of MEs terrain-following levels and so we passed to the vector invariant form. Now we want to assess that also with these model's settings spurious currents from HPG errors are still < 5 cm/s (our chosen threshold).
