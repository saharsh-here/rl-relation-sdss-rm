# rl-relation-sdss-rm
Linear regression on the Hβ radius-luminosity relation using 80 SDSS-RM quasars, compared with Bentz et al. (2013). Source from Shen, Yue, et al. (2024).

**Question**
    Do SDSS-RM quasars follow the same radius-luminosity relation as nearby galaxies?
![R-L relation](https://github.com/user-attachments/assets/59180ad6-459c-435e-96a7-86ae3557f2c8)

**Method**
    1. Selected 80 quasars with detected Hβ lags.
    2. Converted lags to rest frame by dividing by 1 + z.
    3. Subtracted respective galaxy starlights from L5100 to calculate light from accretion disk from that galaxy.
    4. Fit a line (log on x and y axes) with manually coded gradient descent written with NumPy. 
    5. Checked line against NumPy's least-squares polynomial fit (np.polyfit).
    \# All data sourced from Shen, Y., et al. (2024). The Sloan Digital Sky Survey Reverberation Mapping Project.

**Sources**
    1. Shen, Y., Grier, C. J., Horne, K., et al. (2024). The Sloan Digital Sky Survey Reverberation Mapping Project: Key Results. The Astrophysical Journal Supplement Series, 272(2), 26. https://doi.org/10.3847/1538-4365/ad3936.
    2. Bentz, M. C., Denney, K. D., Grier, C. J., et al. (2013). The Low-luminosity End of the Radius-Luminosity Relationship for Active Galactic Nuclei. The Astrophysical Journal, 767(2), 149. https://doi.org/10.1088/0004-637X/767/2/149
    3. SDSS-RM data: https://ariel.astro.illinois.edu/sdssrm/final_result/.


**Results**
    1. w = 0.3968728731298474; w is the weight which describes how quickly the Hβ lag (the gas's distance from the black hole) grows as the accretion disk gets brighter. 
    2. b = 1.4468212935909324; b is the intercept which describes the predicted logarithmic lag for a disk brightness of 10^44 erg/s; 10^b is the quasar's lag in days.

**Limitations**
    1. The data only includes detected lags, which may bias the result.
