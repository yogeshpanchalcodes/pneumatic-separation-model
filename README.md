# Pneumatic Particle Separation in a Variable-Diameter Pulsed-Airflow Separator

A particle-level model of the pulsated pneumatic separator of Zhu et al. (2021), which separates the aluminum and copper foils of crushed lithium-ion batteries. Air flows upward through a column with a variable-diameter section. Aluminum leaves at the top and copper falls to the bottom.

![800 foils of the final model in the separator, in pulsed air flow](separator_animation.gif)

## Final report

The final report of the project (December 2026) is [`Particle_Separator_Final_Report_Collective.pdf`](Particle_Separator_Final_Report_Collective.pdf). The notebook `Particle_Separator_Final_Report_Collective.ipynb` has the same text together with the final model and the calibration code.

## Interactive version

The multi-particle model of the check-in also runs in the browser, written in JavaScript with the same equations as the check-in notebook. It needs no installation.

**[Open the Pulsed Air Separator Lab](https://yogeshpanchalcodes.github.io/pneumatic-separation-model/)**

The page follows the same 200 foils in two columns, one with steady and one with pulsed air flow. The reader can change the air flow rate, the pulse strength and the pulse frequency, see at which settings the separator works, and compare the model with the measurements of Zhu et al. The video of the final model is at the end of the page.

## What is in this repository

| File | Content |
|---|---|
| `Particle_Separator_Final_Report_Collective.pdf` | The final report (8 pages) |
| `Particle_Separator_Final_Report_Collective.ipynb` | The final notebook with the report text, the final model, the calibration code and the separate search for the two smaller size fractions |
| `Separator_Orientation_Animation_Public.html` | Animation of single foils at fixed inclinations of 0°, 45° and 90°, described at the end of the final report. [Open it in the browser](https://yogeshpanchalcodes.github.io/pneumatic-separation-model/Separator_Orientation_Animation_Public.html) |
| `Project_Check_In_Final_Project.ipynb` | The check-in notebook (November 2026) with the earlier multi-particle model, its code and all results |
| `separator_animation.mp4` | Short video (102 s) of the final model. It explains the separator, shows why every foil has its own hover speed, follows 800 foils in pulsed air flow at 90 m³/h, repeats the run at five flow rates, shows the parameter search and compares the model with measurements |
| `separator_animation.gif` | The simulation part of the video, shown above |
| `index.html` | The interactive version of the model, the page linked above |
| `film_poster.jpg` | Still image that the interactive page shows before the video starts |

## The final model in brief

- Reduced-order model of single foils on the centerline of the column, with a prescribed pulsating air flow.
- Drag law for nonspherical particles from Hölzer and Sommerfeld (2008), in the crosswise-sphericity form printed by E et al. (2025).
- Foil populations with sampled width, lognormal thickness and a fixed random inclination for each foil.
- Explicit midpoint (RK2) time stepping, accelerated with Numba.
- Coarse-to-fine grid search over pulse frequency, pulse amplitude and median foil thickness, scored against the recovery and grade curves of Zhu et al.
- A second search over pulse frequency and pulse amplitude for the 1.0–1.5 mm and 0.25–1.0 mm fractions, with the median thickness fixed at 90 µm.

## The check-in model in brief

- Force balance on each foil with drag, gravity, buoyancy, pressure-gradient force and added mass (Li et al., 2023).
- Drag law for foils from the equivalent diameter method of Zhu et al. (2021), checked against their measured suspension velocities.
- Prescribed air flow rate with an optional pulsation, a one-seventh power-law velocity profile across the pipe with the radial velocity required by continuity, and turbulent fluctuations scaled with the friction velocity.
- Multi-particle simulation with hard-sphere collisions and wall reflection, written in JAX.
- Recovery and grade of both products against air flow rate, compared with the measurements of Zhu et al.

## How to run

Open a notebook in Google Colab and choose Runtime > Run all. The check-in notebook needs only NumPy, SciPy, pandas, Matplotlib and JAX, which Colab provides. Its run takes about 11 minutes on Colab's CPU runtime. The final notebook needs NumPy, pandas, Matplotlib and Numba. Set `RUN_FULL_SEARCH = False` and `RUN_CLASS_SEARCH = False` in it for a quick test in place of the full parameter searches.

To use the interactive page offline, download the repository and open `index.html` in a browser. The orientation animation opens the same way.

## References

Zhu, X.; Zhang, C.; Feng, P.; Yang, X.; Yang, X. A Novel Pulsated Pneumatic Separation with Variable-Diameter Structure and Its Application in the Recycling Spent Lithium-Ion Batteries. *Waste Management* 2021, 131, 20–30.

Li, D.; Wang, L.; Wei, L.; Qu, Q.; Wang, J. A Study of the Dynamic Mechanism in Low-Rank Coal Separation with Varying-Diameter Pulsed Airflow Separator. *Coal Preparation Technology* 2023, 51 (2), 9–13.

Hölzer, A.; Sommerfeld, M. New Simple Correlation Formula for the Drag Coefficient of Non-Spherical Particles. *Powder Technology* 2008, 184 (3), 361–365.

E, D.; Xiao, Y.; Fan, Y.; Yin, M.; Liu, S.; Cui, J.; Zou, R.; Huang, F. Numerical Investigation and Optimization of Vertical Pneumatic Separation of Film-Like Particles in Lithium Iron Phosphate Battery Recycling. *Separation and Purification Technology* 2025, 361, 131551.

The full reference lists are in the notebooks.
