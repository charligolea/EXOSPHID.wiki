<table>
<tr>
<td style="vertical-align: top; padding-right: 60px;">

# Validation

The objective of this chapter is to show how the product exothermic velocities of photodestruction products predicted by **`EXOSPHID`** compare to previously reported values in the literature.

</td>
<td style="vertical-align: top;">
<img width="600" alt="validation" src="https://github.com/user-attachments/assets/383ddf90-aa02-462a-af98-05f5b7dd2ef1" />
</td>
</tr> 
</table>

## 1. Assumptions for Validation Tests

As a parent velocity is not provided by a larger framework (exospheric or atmospheric model, etc.), dummy values must be used.  For testing purposes, simulations assume a fixed **lunar surface temperature of 250 K**, based on average surface measurements.  

Parent velocities are estimated using thermal speed considerations derived from **kinetic theory**.  Specifically, the *root-mean-square thermal velocity* formula is used:

$$
v_{\text{rms}} = \sqrt{\frac{3k_B T}{m}}
$$

where $k_B$ is Boltzmann’s constant, $T$ is the surface temperature, and $m$ is the molecular mass of the species.  

A comparative analysis was carried out by computing the thermal velocities for the `EXOSPHID` species across a representative range of lunar surface temperatures (50–400 K). 

<p align="center">
<img width="600" alt="Thermal_vel_python" src="https://github.com/user-attachments/assets/c310b817-ae28-4733-b7f5-550a78a57691" />
</p>

<p align="center"><b>Figure 1:</b> Thermal velocity of <b>EXOSPHID</b> species. </p>

At **250 K**, the typical thermal velocities are approximately:

#### Table 1 — Parent thermal velocities used for `EXOSPHID` tests

| Species                | H₂O   | OH    | H₂    | H     | H⁻    | HO₂   | H₂O₂  | He    | Ne    | Ar    |
|------------------------|-------|-------|-------|-------|-------|-------|-------|-------|-------|-------|
| $v_{\text{rms}}$ [m/s] | 590   | 605   | 1750  | 2500  | 2500  | 425   | 435   | 1250  | 560   | 395   |

---

## 2. Exothermic Velocities of Photodestruction Products

This section compiles available data on the exothermic velocities of the photoproducts resulting from photolysis processes, as compared with the results from `EXOSPHID`. Literature data is only available for $H_2O$, $OH$, and $H_2$ photodestruction processes; therefore, only these are shown here.

---

### 2.1. Photolysis of Water

**Table 2** illustrates the photolysis pathways for water and provides a compilation of exothermic photoproduct velocities derived from the literature, while **Table 2** presents photodestruction rates for water under both active and quiet Sun conditions.  

#### Table 2 — Water photodestruction pathways and product exothermic velocities from existing publications (from [Gómez de Olea B., 2025](https://mediatum.ub.tum.de/node?id=1784196))

| Water Loss Process | Solar UV Wavelength Range | Reaction Products | Product Exothermic Velocities (H, km/s) | Product Exothermic Velocities (OH/O, km/s) |
|:-----------------:|:-----------------------:|:----------------:|:--------------------------------------:|:-----------------------------------------:|
| **Photodissociation** | 1357 – 1860 Å <br> 6.66 eV < hν < 9.14 eV | H + OH (X²Π) | 20.00¹ <br> 18.50² <br> 17.50³ | 1.15¹ <br> 1.09² <br> 1.05³ |
| | | H₂ + O(¹D) | 12.00³ <br> <13.70⁴ | 1.50³ <br> 1.71⁴ |
| | 1216 Å <br> Lyman-α, hν = 10.20 eV | H + OH (X²Π) | 30.00¹ <br> 28.70⁵ | 1.80¹ <br> 1.70 |
| | | H₂ + O(¹D) | 5.00¹ <br> 0–17.0³ | 0.30¹ <br> 0–1.00³ |
| | | H + OH (X²Σ) | <15.00¹ <br> 12.00³ | <1.80¹ <br> 1.50³ |
| | | 2H + O(³P) | 14.00¹ <br> <7.40⁶ <br> 4.00–6.00³ | 1.60¹ <br> <0.87⁶ <br> 0.25–0.38³ |
| | 984 – 1357 Å <br> Except Lyman-α, 9.14 eV < hν < 12.60 eV | H + OH (X²Π) | 25.00–35.00¹ <br> <37.00–27.00⁴ <br> 28.60⁵ | 1.20–2.00¹ <br> <2.20–1.60⁴ <br> 1.50⁵ |
| | | H₂ + O(¹D) | 5.00³ <br> <25.00–0⁴ | 0.30³ <br> <1.50–0⁴ |
| | | H + OH (X²Σ) | 12.00³ <br> <22.00–14.00⁴ | 1.50³ <br> <2.70–1.70⁴ |
| | | 2H + O(³P) | <5.00³ <br> <17.00–0.00⁴ | <0.30³ <br> <2.00–0.00⁴ |
| **Photoionisation** | 684 – 984 Å <br> 12.60 eV < hν < 18.11 eV | H₂O⁺ + e⁻ | – | – |
| | 662 – 684 Å <br> 18.11 eV < hν < 18.72 eV | H₂O⁺ + e⁻ | – | – |
| | | H + OH⁺ + e⁻ | – | – |
| | <662 Å <br> hν > 18.72 eV | H₂O⁺ + e⁻ | – | – |
| | | H + OH⁺ + e⁻ | – | – |
| | | H₂ + O⁺ + e⁻ | – | – |
| | | H⁺ + OH + e⁻ | – | – |

* [[1]](https://ui.adsabs.harvard.edu/abs/1981A&A....95...69F/abstract): M.C. Festou (1981)
* [[2]](https://ui.adsabs.harvard.edu/abs/1989A%26A...213..459C/abstract): Crovisier (1989)
* [[3]](https://www.sciencedirect.com/science/article/pii/S0019103596901505): M. R. Combi (1996)
* [[4]](https://ui.adsabs.harvard.edu/abs/2004ApJ...327.1026C/abstract): M. Combi, Harris, and Smyth (2004)
* [[5]](https://ui.adsabs.harvard.edu/abs/2008ApJ...685..659T/abstract): Tenishev, M. Combi, and Davidsson (2008)
* [[6]](https://pubs.aip.org/aip/jcp/article-abstract/77/5/2432/771490/Photodissociative-channels-at-1216-A-for-H2O-NH3?redirectedFrom=fulltext): Slanger and Black (1982)


#### 2.1.1. First dissociation pathway: $H_2O + \gamma \rightarrow OH(X^2\Pi) + H$
  
This is the most dominant photodestruction reaction (73.3–78.4 % occurrence), and thus special attention is given to its analysis.

<p align="center">
<img width="1100" alt="H2O1" src="https://github.com/user-attachments/assets/85f16ed4-2377-4f6d-9ce3-930bd5c2be52" />
</p>

<p align="center"><b>Figure 2:</b> Product exothermic velocities for dominant water photodissociation process.</p>

Simulation results are shown with error bars corresponding to half the standard deviation on each side.  Within their uncertainties, these results encompass all previous measurements across the three main dissociation wavelength bands.  Minor modifications have been introduced in how `EXOSPHID` handles these reactions compared to the results reported in [Gómez de Olea B., 2025](https://mediatum.ub.tum.de/node?id=1784196).  As a result, almost no differences are observed between the two datasets.


---

#### 2.1.2. Second dissociation pathway: $H_2O + \gamma \rightarrow O + H + H$  (~5.5–6 % occurrence)
<img width="1100" alt="H2O_results_2viridis" src="https://github.com/user-attachments/assets/973509b2-7a3e-4dc6-bcb8-c4c76861cfd1" />
<p align="center">

</p>

<p align="center"><b>Figure 3:</b> Product exothermic velocities for second water photodissociation process.</p>

The double dissociation pathway for water is a particularly interesting case study, as it involves the intermediate formation of excited OH, followed by its subsequent dissociation into oxygen and hydrogen.  

The introduction of vibro-rotational energy effects in `EXOSPHID`, together with a more simplified treatment of double photodissociation, has visibly improved the model’s results, especially for the heavier product, oxygen (O).  

Reported oxygen velocities in the Lyman-α range show good agreement with [Slanger & Black, 1982](https://pubs.aip.org/aip/jcp/article-abstract/77/5/2432/771490/Photodissociative-channels-at-1216-A-for-H2O-NH3?redirectedFrom=fulltext), and with [Combi, Harris, & Smyth, 2004](https://ui.adsabs.harvard.edu/abs/2004ApJ...327.1026C/abstract) for the 984–1357 Å wavelength band.  

For hydrogen, it should be noted that the results from `EXOSPHID` represent the average velocity of both the first hydrogen atom produced during water photodissociation and the second hydrogen atom generated in the subsequent OH destruction. This could lead to slight deviations from the results reported in the literature. Nevertheless, the model’s predictions remain consistent with [Combi, 1996](https://www.sciencedirect.com/science/article/pii/S0019103596901505) within the 984–1357 Å band.


---

#### 2.1.3. Third dissociation pathway: $H_2O + \gamma \rightarrow O(^1D) + H2$  (~5–5.5 % occurrence)

<p align="center">
<img width="1100" alt="H2O3" src="https://github.com/user-attachments/assets/a65be0c3-6c19-47e8-b654-8be24e2a2eb6" />
</p>

<p align="center"><b>Figure 4:</b> Product exothermic velocities for third water photodissociation process.</p>

This reaction occurs at lower probability than the double dissociation pathway but across all absorption bands.  `EXOSPHID` results still follow the trends in [Gómez de Olea B., 2025](https://mediatum.ub.tum.de/node?id=1784196), with velocities higher than [Combi, 1996](https://www.sciencedirect.com/science/article/pii/S0019103596901505) for the Lyman-α and 984–1357 Å bands but lower for the 1357-1860 Å.  They seem to align with [Festou, 1981](https://ui.adsabs.harvard.edu/abs/1981A&A....95...69F/abstract) for Lyman-α. 

It remains unknown where further discrepancies for these reaction might be arising from.

---

#### 2.1.4. Fourth dissociation pathway: $H_2O + \gamma \rightarrow OH(A^2\Sigma) + H$  (~3.6–4.1 % occurrence)

<p align="center">
<img width="1100" alt="H2O_results_4viridis" src="https://github.com/user-attachments/assets/1455cf07-15db-482c-b566-44544b0f562f" />
</p>

<p align="center"><b>Figure 5:</b> Product exothermic velocities for final water photodissociation process.</p>

In the 1357–1860 Å absorption band, the available energy is insufficient to produce electronically excited OH and H.  

The incorporation of vibro-rotational energy effects in `EXOSPHID` already introduces significant improvements in the reported exothermic velocities of the products in both the Lyman-α and the 984–1357 Å bands, compared to [Gómez de Olea B., 2025](https://mediatum.ub.tum.de/node?id=1784196).  

One possible explanation for the remaining discrepancies is that dissociation products were assumed to occupy the first vibrational state, following the calculations presented in the [Photochemistry Theory Chapter](url). This assumption may not fully reflect reality and could explain the excess translational energy observed in the products compared to the results reported by [M. Combi, 1996](https://www.sciencedirect.com/science/article/pii/S0019103596901505) and [M. Combi, Harris, & Smyth, 2004](https://www.researchgate.net/publication/268274165_Gas_Dynamics_and_Kinetics_in_the_Cometary_Coma_Theory_and_Observations).

---

### 2.2. Photolysis of Hydroxyl

Table 3 illustrates the photolysis pathways for water and provides values of exothermic photoproduct velocities derived from the literature. 

#### Table 3: OH photodestruction pathways and product exothermic velocities from [van Dishoeck, 1984](https://ui.adsabs.harvard.edu/abs/1984ApJ...277..576V/abstract)

| Solar UV Wavelength Range | OH Predissociation State | Photodestruction Products | Product Velocities (H) [km/s] | Product Velocities (O) [km/s] |
|----------------------------|---------------------------|----------------------------|--------------------------------------------|--------------------------------------------|
| 2160 Å                     | A²Σ⁺ (v'=2)              | O(³P) + H                  | 8.0                                        | 0.5                                        |
| 2450 Å                     | A²Σ⁺ (v'=3)              | O(³P) + H                  | 11.0                                       | 0.7                                        |
| 1400–1800 Å               | 1²Σ                       | O(³P) + H                  | 22.0–26.0                                 | 1.4–1.6                                    |
| **1216 Å** <br> Lyman-α   | 1²Δ                       | O(¹D) + H                  | 26.3                                       | 1.6                                        |
| **1216 Å** <br> Lyman-α   | B²Σ                       | O(¹S) + H                  | 17.1                                       | 1.1                                        |
| **1216 Å** <br> Lyman-α   | 2²Π – 3²Π                | O(¹D) + H                  | 26.3                                       | 1.6                                        |
| <1200 Å                   | D²Σ                       | O(³P) + H                  | 22.0                                       | 1.4                                        |
| <958 Å                    | Any                       | OH⁺ + e⁻                  | –                                          | –                                          |

Figure 6 compares simulation results to the widely accepted reference by [van Dishoeck, 1984](https://ui.adsabs.harvard.edu/abs/1984ApJ...277..576V/abstract), and previous results from [Gómez de Olea B., 2025](https://mediatum.ub.tum.de/node?id=1784196).

<p align="center">
<img width="1100" alt="OH" src="https://github.com/user-attachments/assets/599f6a54-0a51-4c6e-bb22-200338f44097" />
</p>

<p align="center"><b>Figure 6:</b> Product exothermic velocities for photodissociation of hydroxyl.</p>

In general, the introduction of vibro-rotational energies, and especially the treatment of predissociative states, which applies to all hydroxyl photodissociation pathways, has brought the model results significantly closer to those reported by [van Dishoeck, 1984](https://ui.adsabs.harvard.edu/abs/1984ApJ...277..576V/abstract) compared to [Gómez de Olea B., 2025](https://mediatum.ub.tum.de/node?id=1784196). Some discrepancies remain, which may be due to the fact that the predissociated states are not exactly in the vibro-rotational level assumed ($\nu'=0$), unless explicitly stated otherwise.

Additionally, since predissociation theoretically (and numerically) becomes unstable for high vibrational states, the mechanism at 2450 Å, involving predissociated OH in the A²Σ⁺ ($\nu'=3$) state, has been treated energetically as the ground state (X²Π) to avoid numerical complications. Despite this approximation, the results still show good agreement with those of [van Dishoeck, 1984](https://ui.adsabs.harvard.edu/abs/1984ApJ...277..576V/abstract).

---

### 2.3. Photolysis of Molecular Hydrogen

Table 4 illustrates the photolysis pathways for \ce{H2} and provides values of exothermic photoproduct velocities and photodestruction rates derived from the literature.

#### Table 4: $H_2$ photodestruction pathways and product exothermic velocities from [Huebner, 1992](https://www.researchgate.net/publication/234519282_Solar_Photo_Rates_for_Planetary_Atmospheres_and_Atmospheric_Pollutants).

| Photodestruction products           | Product Exothermic Velocities (km/s) in Literature |
|-------------------------------------|----------------------------------------------------|
| $H\ (1s)$ + $H\ (1s)$               | $28\ (2H)$                                         |
| $H\ (1s)$ + $H\ (2s,2p)$            | $6.3-6.5\ (2H)$                                    |
| $H_2^++e^-$                         | –                                                  |
| $H+H^++e^-$                         | –                                                  |


Figure 7 compares simulation results to the only existing reference found in the literature [Huebner, 1992](https://www.researchgate.net/publication/234519282_Solar_Photo_Rates_for_Planetary_Atmospheres_and_Atmospheric_Pollutants). 

<p align="center">
<img width="500" alt="H2" src="https://github.com/user-attachments/assets/33811a66-83e8-4a5e-93b2-717070972c02" />
</p>

<p align="center"><b>Figure 6:</b> Product exothermic velocities for photodissociation of molecular hydrogen.</p>

The agreement between [Huebner, 1992](https://www.researchgate.net/publication/234519282_Solar_Photo_Rates_for_Planetary_Atmospheres_and_Atmospheric_Pollutants) and [Gómez de Olea B., 2025](https://mediatum.ub.tum.de/node?id=1784196) was already excellent, and has been furtehr improved by the addition of vibro-rotational energy contributions for `EXOSPHID`.


## 📚 References

- **Gómez de Olea Ballester, C.** (2025). *Photolysis of Lunar Water in the Exosphere and on the Surface*. Master’s Thesis, Technische Universität München, 65 pp.  
[URL](https://mediatum.ub.tum.de/node?id=1784196)

- **Festou, M. C.** (1981). The density distribution of neutral compounds in cometary atmospheres. I – Models and equations; II – Production rates and lifetimes of OH radicals. *Astronomy & Astrophysics*, 95, 69–79; 96, 52–57.  
[URL](https://ui.adsabs.harvard.edu/abs/1981A&A....95...69F/abstract)

- **Crovisier, J.** (1989). The photodissociation of water in cometary atmospheres. *Astronomy & Astrophysics*, 213, 459–464.  
[URL](https://ui.adsabs.harvard.edu/abs/1989A%26A...213..459C/abstract)

- **Combi, M. R.** (1996). Time‐dependent gas kinetics in tenuous planetary atmospheres: the cometary coma. *Icarus*, 123, 207–226.  
[URL](https://www.sciencedirect.com/science/article/pii/S0019103596901505)

- **Combi, M. R., Harris, W. M., & Smyth, W. H.** (2004). Monte Carlo particle‐trajectory models for neutral cometary gases. *Astrophysical Journal*, 327, 1026–1043.  
[URL](https://www.researchgate.net/publication/268274165_Gas_Dynamics_and_Kinetics_in_the_Cometary_Coma_Theory_and_Observations)

- **Tenishev, V., Combi, M. R., & Davidsson, B. J. R.** (2008). A global kinetic model for cometary comae: The evolution of the coma of the Rosetta target comet Churyumov–Gerasimenko. *Astrophysical Journal*, 685, 659–677.  
[URL](https://ui.adsabs.harvard.edu/abs/2008ApJ...685..659T/abstract)

- **Slanger, T. G., & Black, G. (1982).** Photodissociation of molecules and upper‐atmosphere emissions: A review. *Annual Review of Physical Chemistry*, 33, 323–357.  
[URL](https://pubs.aip.org/aip/jcp/article-abstract/77/5/2432/771490/Photodissociative-channels-at-1216-A-for-H2O-NH3?redirectedFrom=fulltext)

- **van Dishoeck, E. F.** (1984). Photodissociation and photoionization of molecules in astrophysical environments. *Proceedings of the Royal Society A*, 392, 47–66.  
[URL](https://ui.adsabs.harvard.edu/abs/1984ApJ...277..576V/abstract)

- **Huebner, W. F., Keady, J. J., & Lyon, S. P.** (1992). Solar photo rates for planetary atmospheres and atmospheric pollutants. *Astrophysics and Space Science*, 195, 1–294.  
[DOI](https://doi.org/10.1007/BF00644558) | [URL](https://www.researchgate.net/publication/234519282_Solar_Photo_Rates_for_Planetary_Atmospheres_and_Atmospheric_Pollutants)

- **Huebner, W., & Mukherjee, J.** (2015). Photoionization and photodissociation rates in solar and blackbody radiation fields. *Planetary and Space Science*, 106, 11–45.  
[DOI](https://doi.org/10.1016/J.PSS.2014.11.022) | [URL](https://www.sciencedirect.com/science/article/pii/S003206331400381X)
