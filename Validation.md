# Validation

The objective of this chapter is to show how the product exothermic velocities of photodestruction products predicted by **`EXOSPHID`** compare to previously reported values in the literature.

## 1. Assumptions for Validation Tests

As a parent velocity is not provided by a larger framework (exospheric or atmospheric model, etc.), dummy values must be used.  For testing purposes, simulations assume a fixed **lunar surface temperature of 250 K**, based on average surface measurements.  

Parent velocities are estimated using thermal speed considerations derived from **kinetic theory**.  Specifically, the *root-mean-square thermal velocity* formula is used:

$$
v_{\text{rms}} = \sqrt{\frac{3k_B T}{m}}
$$

where $k_B$ is Boltzmann’s constant, $T$ is the surface temperature, and $m$ is the molecular mass of the species.  

A comparative analysis was carried out by computing the thermal velocities for the `EXOSPHID` species across a representative range of lunar surface temperatures (50–400 K). 

<p align="center">
<img width="600" alt="thermal_velocities" src="https://github.com/user-attachments/assets/9d173103-8dd0-47f6-8bd6-8a95658c46df" />
</p>

<p align="center"><b>Figure 1:</b> Thermal velocity of <b>EXOSPHID</b> species. </p>

At **250 K**, the typical thermal velocities are approximately:

#### Table 1 — Parent thermal velocities used for `EXOSPHID` tests

| Species | H₂O   | OH    | H₂    | H     | H⁻    | HO₂   | H₂O₂  | He    | Ne    |
|---------|-------|-------|-------|-------|-------|-------|-------|-------|-------|
| $v_{\text{rms}}$ [m/s] | 590   | 605   | 1750  | 2500  | 2500  | 425   | 435   | 1250  | 560   |

---

## 2. Exothermic Velocities of Photodestruction Products

This section compiles available data on the exothermic velocities of the photoproducts resulting from photolysis processes, as compared with the results from `EXOSPHID`. Literature data is only available for $H_2O$, $OH$, and $H_2$ photodestruction processes; therefore, only these are shown here.

---

### 2.1. Photolysis of Water

**Table 2** illustrates the photolysis pathways for water and provides a compilation of exothermic photoproduct velocities derived from the literature, while **Table 2** presents photodestruction rates for water under both active and quiet Sun conditions.  

#### Table 2 — Water photodestruction pathways and product exothermic velocities from existing publications (from [Gómez de Olea B., 2025](url))

<p align="center">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/20e72cd4-7b7c-493b-81fe-851e672ec32b" />
</p>

* [[1]](url): M.C. Festou (1981)
* [[2]](url): Crovisier (1989)
* [[3]](url): M. R. Combi (1996)
* [[4]](url): M. Combi, Harris, and Smyth (2004)
* [[5]](url): Tenishev, M. Combi, and Davidsson (2008)
* [[6]](url): Slanger and Black (1982)


#### 2.1.1. First dissociation pathway: $H_2O + \gamma \rightarrow OH(X^2\Pi) + H$
  
This is the most dominant photodestruction reaction (73.3–78.4 % occurrence), and thus special attention is given to its analysis.

<p align="center">
<img width="1100" alt="H2O1" src="https://github.com/user-attachments/assets/85f16ed4-2377-4f6d-9ce3-930bd5c2be52" />
</p>

<p align="center"><b>Figure 2:</b> Product exothermic velocities for dominant water photodissociation process.</p>

Simulation results are shown with error bars corresponding to half the standard deviation on each side.  Within their uncertainties, these results encompass all previous measurements across the three main dissociation wavelength bands.  Minor modifications have been introduced in how `EXOSPHID` handles these reactions compared to the results reported in [Gómez de Olea B., 2025](url).  As a result, almost no differences are observed between the two datasets.


---

#### 2.1.2. Second dissociation pathway: $H_2O + \gamma \rightarrow O + H + H$  (~5.5–6 % occurrence)

<p align="center">
<img width="1100" alt="H2O2" src="https://github.com/user-attachments/assets/5b92bd3b-de03-4e11-96b3-3d4f5d1b9b66" />
</p>

<p align="center"><b>Figure 3:</b> Product exothermic velocities for second water photodissociation process.</p>

The double dissociation pathway for water is a particularly interesting case study, as it involves the intermediate formation of excited OH, followed by its subsequent dissociation into oxygen and hydrogen.  

The introduction of vibro-rotational energy effects in `EXOSPHID`, together with a more simplified treatment of double photodissociation, has visibly improved the model’s results, especially for the heavier product, oxygen (O).  

Reported oxygen velocities in the Lyman-α range show good agreement with [Slanger & Black, 1982](url), and with [Combi, Harris, & Smyth, 2004](url) for the 984–1357 Å wavelength band.  

For hydrogen, it should be noted that the results from `EXOSPHID` represent the average velocity of both the first hydrogen atom produced during water photodissociation and the second hydrogen atom generated in the subsequent OH destruction. This could lead to slight deviations from the results reported in the literature. Nevertheless, the model’s predictions remain consistent with [Combi, 1996](url) within the 984–1357 Å band.


---

#### 2.1.3. Third dissociation pathway: $H_2O + \gamma \rightarrow O(^1D) + H2$  (~5–5.5 % occurrence)

<p align="center">
<img width="1100" alt="H2O3" src="https://github.com/user-attachments/assets/a65be0c3-6c19-47e8-b654-8be24e2a2eb6" />
</p>

<p align="center"><b>Figure 4:</b> Product exothermic velocities for third water photodissociation process.</p>

This reaction occurs at lower probability than the double dissociation pathway but across all absorption bands.  `EXOSPHID` results still follow the trends in [Gómez de Olea B., 2025](url), with velocities higher than [Combi, 1996] for the Lyman-α and 984–1357 Å bands but lower for the 1357-1860 Å.  They seem to align with [Festou, 1981] for Lyman-α. 

It remains unknown where further discrepancies for these reaction might be arising from.

---

#### 2.1.4. Fourth dissociation pathway: $H_2O + \gamma \rightarrow OH(A^2\Sigma) + H$  (~3.6–4.1 % occurrence)

<p align="center">
<img width="1100" alt="H2O4" src="https://github.com/user-attachments/assets/d2592eb4-e792-48df-ad1b-3c548f802ab7" />
</p>

<p align="center"><b>Figure 5:</b> Product exothermic velocities for final water photodissociation process.</p>

In the 1357–1860 Å absorption band, the available energy is insufficient to produce electronically excited OH and H.  

The incorporation of vibro-rotational energy effects in `EXOSPHID` already introduces significant improvements in the reported exothermic velocities of the products in both the Lyman-α and the 984–1357 Å bands, compared to [Gómez de Olea B., 2025](url).  

One possible explanation for the remaining discrepancies is that dissociation products were assumed to occupy the first vibrational state, following the calculations presented in the [Photochemistry Theory Chapter](url). This assumption may not fully reflect reality and could explain the excess translational energy observed in the products compared to the results reported by [M. Combi, 1996](url) and [M. Combi, Harris, & Smyth, 2004](url).

---

### 2.2. Photolysis of Hydroxyl

Table 3 illustrates the photolysis pathways for water and provides values of exothermic photoproduct velocities derived from the literature. 

#### Table 3: OH photodestruction pathways and product exothermic velocities from [van Dishoeck, 1984](url)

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

Figure 6 compares simulation results to the widely accepted reference by [van Dishoeck, 1984](url), and previous results from [Gómez de Olea B., 2025](url).

<p align="center">
<img width="1100" alt="OH" src="https://github.com/user-attachments/assets/599f6a54-0a51-4c6e-bb22-200338f44097" />
</p>

<p align="center"><b>Figure 6:</b> Product exothermic velocities for photodissociation of hydroxyl.</p>

In general, the introduction of vibro-rotational energies, and especially the treatment of predissociative states, which applies to all hydroxyl photodissociation pathways, has brought the model results significantly closer to those reported by [van Dishoeck, 1984](url) compared to [Gómez de Olea B., 2025](url). Some discrepancies remain, which may be due to the fact that the predissociated states are not exactly in the vibro-rotational level assumed ($\nu'=0$), unless explicitly stated otherwise.

Additionally, since predissociation theoretically (and numerically) becomes unstable for high vibrational states, the mechanism at 2450 Å, involving predissociated OH in the A²Σ⁺ ($\nu'=3$) state, has been treated energetically as the ground state (X²Π) to avoid numerical complications. Despite this approximation, the results still show good agreement with those of [van Dishoeck, 1984](url).

---

### 2.3. Photolysis of Molecular Hydrogen

Table 4 illustrates the photolysis pathways for \ce{H2} and provides values of exothermic photoproduct velocities and photodestruction rates derived from the literature.

#### Table 4: $H_2$ photodestruction pathways and product exothermic velocities from [Huebner, 1992](url).

| Photodestruction products           | Product Exothermic Velocities (km/s) in Literature |
|-------------------------------------|----------------------------------------------------|
| $H\ (1s)$ + $H\ (1s)$               | $28\ (2H)$                                         |
| $H\ (1s)$ + $H\ (2s,2p)$            | $6.3-6.5\ (2H)$                                    |
| $H_2^++e^-$                         | –                                                  |
| $H+H^++e^-$                         | –                                                  |


Figure 7 compares simulation results to the only existing reference found in the literature [Huebner, 1992](url). 

<p align="center">
<img width="500" alt="H2" src="https://github.com/user-attachments/assets/33811a66-83e8-4a5e-93b2-717070972c02" />
</p>

<p align="center"><b>Figure 6:</b> Product exothermic velocities for photodissociation of molecular hydrogen.</p>

The agreement between [Huebner, 1992](url) and [Gómez de Olea B., 2025](url) was already excellent, and has been furtehr improved by the addition of vibro-rotational energy contributions for `EXOSPHID`.


## 📚 References **to Complete**

1. Gómez de Olea B., 2025 — [insert full reference here]  
2. M.C. Festou, 1981 — [insert full reference here]  
3. Crovisier, 1989 — [insert full reference here]  
4. M.R. Combi, 1996 — [insert full reference here]  
5. M. Combi, Harris, & Smyth, 2004 — [insert full reference here]  
6. Tenishev, M. Combi, & Davidsson, 2008 — [insert full reference here]  
7. Slanger & Black, 1982 — [insert full reference here]  
8. van Dishoeck, 1984 — [insert full reference here]  
9. Huebner et al., 1992 — [insert full reference here]  
10. Huebner & Mukherjee, 2015 — [insert full reference here]  
11. Yoshino et al., 1994 — [insert full reference here]  
12. Makarov et al., 2004 — [insert full reference here]  
13. Photochemistry Theory Chapter — [insert full reference here]  
