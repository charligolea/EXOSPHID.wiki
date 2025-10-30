<table>
<tr>
<td style="vertical-align: top; padding-right: 60px;">

# General Theory of Photodestruction Processes

This chapter delves into the primary photodestruction processes that govern the dynamics of photon-induced interactions in exospheres of airless solar system bodies, with a particular focus on the role of solar radiation.  

</td>
<td style="vertical-align: top;">
<img width="600" alt="Photochemistry Theory" src="https://github.com/user-attachments/assets/dc31d1cb-424b-4a8f-9727-935cdf6fd7ba" />
</td>
</tr> 
</table>


## 1. Solar Radiation

Solar radiation is the primary energy source driving photochemical processes in space environments. It spans a broad range of wavelengths, from *IR* to *EUV* and X-rays. Of particular importance to photochemistry are the *UV* and *EUV* regions, where photons have enough energy to initiate **photodissociation** and **photoionisation** processes.

### 1.1. Solar Activity

The intensity and spectral distribution of solar radiation are not constant but vary over the ~11-year solar cycle.  During **solar maximum** (*active Sun*), the Sun exhibits increased sunspot numbers, more frequent solar flares, and enhanced emission in the *UV* and *EUV* ranges.  Conversely, during **solar minimum** (*quiet Sun*), solar activity and high-energy photon fluxes are significantly reduced ([Richardson, Wang, & Paularena, 2001](https://www.sciencedirect.com/science/article/pii/S0273117701000746)).  

These variations directly influence photochemical reaction rates, which are proportional to the local photon flux at specific wavelengths. Therefore, accurately modeling exospheric chemistry across airless solar system bodies requires accounting for changes in solar spectrum activity ([W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X)).

As suggested in [M. Combi, Harris, & Smyth, 2004](https://www.researchgate.net/publication/268274165_Gas_Dynamics_and_Kinetics_in_the_Cometary_Coma_Theory_and_Observations), the distribution of sunspots on the solar disk could additionally produce short-term modulations of the solar flux on timescales of ~27 days, which may be significant compared to Quiet Sun conditions and therefore influence short-term variability in photodestruction rates.  

An even more comprehensive treatment of solar activity is presented by [Budzien, M.Festou, & Feldman, 1994](https://www.sciencedirect.com/science/article/pii/S0019103584710141), where photodestruction rates are parameterized as functions of several solar activity indices, including:  

- the 10.7-cm flux $F_{10.7}$,  
- its 81-day average $\langle F_{10.7}\rangle$,  
- the solar He I $\lambda 10830$ equivalent width (in mÅ),  
- the solar wind flux $\langle nv \rangle_{\mathrm{sw}}$ (in $cm^{-2} s^{-1}$),  
- heliocentric velocity-dependent predissociation rates.  

Such an approach enables a more accurate representation of the temporal and spectral variability of solar radiation and its impact photodestruction processes. 

### 1.2. Solar Photon Flux vs. Wavelength

The solar photon flux $\Phi(\lambda)$ is defined as the wavelength ($\lambda$) dependent number of photons striking each unit of area per unit of time at a given distance to the sun. It varies significantly across the spectrum, with higher fluxes in the visible and near-UV regions.  

However, although the *EUV* and far-UV regions exhibit lower photon fluxes, they are still crucial to photochemistry due to their high photon energies. 

A typical spectrum of the solar photon flux at 1 A.U. (Astronomical Units) from the Sun is shown below. It includes two representative cases: one for the **quiet Sun** (solar minimum) and another for the **active Sun** (solar maximum), illustrating how $\Phi(\lambda)$ varies with solar activity.  

Each wavelength range contributes differently to photochemical pathways. For instance, photons with wavelengths shorter than 242 nm (corresponding to energies above 5.11 eV) are particularly important for the ionisation and dissociation of water. Below this wavelength threshold, photons possess enough energy to be absorbed by water molecules, triggering photodestruction processes.

---

<p align="center">
<img width="600" alt="SolarFlux1" src="https://github.com/user-attachments/assets/4cab2d40-05b5-459a-ae2a-7ec95c486746" />
</p>

<p align="center"><b>Figure 1:</b> Solar photon fluxes for quiet and active Sun at 1 A.U. </p>

---

Unlike the smooth curve of an ideal blackbody radiator, the solar photon flux spectrum exhibits significant fine structure, particularly at shorter wavelengths. These spectral fluctuations arise from atomic and molecular emission and absorption lines in the solar atmosphere, especially in the chromosphere and corona, where high-energy processes dominate ([Rottman, 1998](http://www2.lowell.edu/users/jch/workshop/gjr/gjr.html)).

---
---

## 2. Photochemistry in Space Environments

Photochemistry encompasses the set of chemical processes initiated by the absorption of photons, particularly in the ultraviolet and extreme ultraviolet range ([Rohatgi-Mukherjee, 1978](http://www.nupeg.ufrn.br/downloads/fotoquimica/fundamentals_photochemistry.pdf)).  In space environments such as exospheres and surfaces of airless bodies (e.g., the Moon), photochemical reactions drive the creation, modification, and loss of atomic and molecular species.  Three primary mechanisms of interest are **photodissociation**, **photoionisation**, and **dissociative ionisation** ([Heays, Bosman, & Dishoeck, 2017 ](https://www.aanda.org/articles/aa/abs/2017/06/aa28742-16/aa28742-16.html), [W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X)).

---

### 2.1. Photon–Particle Interaction: Energy Threshold and Partitioning

The absorption of a photon ($\gamma$) by a molecule or atom initiates a reaction only if the photon energy $h\nu$ exceeds the relevant threshold energy $E_{\text{th}}$ ([Rohatgi-Mukherjee, 1978](http://www.nupeg.ufrn.br/downloads/fotoquimica/fundamentals_photochemistry.pdf)):

$$
h\nu \geq E_{\text{th}}
$$

Where:
- $h$ is Planck’s constant (J·s)  
- $\nu$ is the frequency of the incident photon (Hz)  
- $E_{\text{th}}$ is the threshold energy required for dissociation or ionisation (J)  

The threshold energy corresponds to:
- bond dissociation energy ($D_0$) for photodissociation  
- ionisation potential ($IP$) for photoionisation  
- a combination of both in the case of dissociative ionisation  

If the photon energy exceeds this threshold, the excess energy $\Delta E$ is distributed among the products ([Rohatgi-Mukherjee, 1978](http://www.nupeg.ufrn.br/downloads/fotoquimica/fundamentals_photochemistry.pdf); [Wu & Chen, 1993](https://ui.adsabs.harvard.edu/abs/1993JGR....98.7415W/abstract)), mainly as:

$$
\Delta E = h\nu - E_{\text{th}} = E_{\text{trans}} + E_{\text{vib}} + E_{\text{rot}} + E_{\text{elec}}
$$

where:
- $E_{\text{trans}}$: kinetic translational energy  
- $E_{\text{vib}}$: kinetic vibrational energy  
- $E_{\text{rot}}$: kinetic rotational energy  
- $E_{\text{elec}}$: electronic excitation energy  

While in many processes the photofragments remain in their electronic ground states, excitation of the products can occur if the photon energy is significantly above the dissociation threshold. In such cases, part of the excess energy promotes one or more products to an excited electronic and vibro-rotational states, which reduces the kinetic energy available for translational motion ([Rohatgi-Mukherjee, 1978](http://www.nupeg.ufrn.br/downloads/fotoquimica/fundamentals_photochemistry.pdf); [Wu & Chen, 1993](https://ui.adsabs.harvard.edu/abs/1993JGR....98.7415W/abstract); [Crovisier, 1989](https://ui.adsabs.harvard.edu/abs/1989A%26A...213..459C/abstract)).  

This influences the velocity distribution of the photoproducts, their ability to escape a planetary body's gravity, and their likelihood to engage in further chemical or collisional processes. In order to correctly model photochemical loss processes, it is therefore essential to first establish the fundamental energetic contributions that atoms and molecules can possess. Unless stated otherwise, the theoretical information that follows was collected from [Mortimer, 2008](https://cetiquimica2.wordpress.com/wp-content/uploads/2015/02/phy51k4l_k3m15try_m0rt1m3r.pdf).

---

### 2.2. Energy Contributions in Atoms and Molecules

For **atomic species**, the total energy is composed of translational and electronic contributions. The electronic energy can usually be neglected, and the translational energy can be explained either in terms of the center-of-mass kinetic energy, or by considering the motion of a fictitious particle with a mass equal to the reduced mass of the electron and the nucleus.  

In contrast, **molecules** have four fundamental energy contributions:  
- translational energy  
- rotational energy  
- vibrational energy  
- electronic energy (often neglected at low temperatures)  

With the exception of water ($\ce{H2O}$), `EXOSPHID` mostly focuses on atomic or diatomic species, for which simplified energetic analyses exist.  

---

### 2.3. Translational Energy

In the framework of kinetic gas theory, the average translational energy of an atomic or diatomic species can be expressed as:

$$
E_{\text{tr}} = \tfrac{3}{2} k_{\text{B}} T
$$

where $k_{\text{B}}$ is Boltzmann’s constant and $T$ the absolute temperature.  

Alternatively, a classical mechanical approximation can be used:

$$
E_{\text{tr}} = \tfrac{1}{2} m v^2
$$

where $m$ is the mass of the species and $v$ its velocity.  

---

### 2.4. Electronic Energy

In the previous model, the electronic energy can be expressed as:

$$
E_{\text{el}} = V_e = E_{\text{BO}}(r_e)
$$

where $V_e$ is a constant known as the Born–Oppenheimer energy, evaluated at the equilibrium bond distance $r_e$.  

In the context of simulating photodissociation, we may identify the ground state of a parent atom or molecule as having zero electronic energy. The difference in electronic energy between ground and excited states is then taken into account as part of the threshold energy for photodissociation.  

**Example:** Consider the photodissociation mechanisms of molecular hydrogen (see [Gómez de Olea Ballester, 2025](https://mediatum.ub.tum.de/node?id=1784196)):

$$
\ce{H2} \;\rightarrow\; \ce{H(1s)} + \ce{H(1s)}, \quad E_{\text{th}} = 4.48~\text{eV}
$$

$$
\ce{H2} \;\rightarrow\; \ce{H(1s)} + \ce{H(2s/2p)}, \quad E_{\text{th}} = 14.68~\text{eV}
$$

Note that the energy of a certain electronic state $n$ for the hydrogen atom may be calculated as:

$$
E_n = -\frac{13.6 eV}{n^2}
$$

The difference between the ground state ($1s \rightarrow n=1$) and the first excited electronic level ($2s/2p  \rightarrow  n=2$) of the hydrogen atom is 10.2 eV, which exactly corresponds to the gap between the two threshold energies.

---

### 2.5. Rotational Energy of Diatomic Molecules

The quantum-mechanical solution of the Schrödinger equation for diatomic molecules yields rotational and vibrational energy levels.  

The rotational energy of a rigid diatomic molecule is given by:

$$
E_{\text{rot}} = \frac{h^2}{2 I_e} J(J+1)
$$

where $h$ is Planck’s constant, $J$ is the rotational quantum number, and:

$$
I_e = \mu r_e^2
$$

is the equilibrium moment of inertia, with $\mu$ the reduced mass and $r_e$ the equilibrium bond length.  

A more refined expression accounting for centrifugal distortion is:

$$
E_J = h B_e J(J+1) - h \mathcal{D} J^2(J+1)^2
$$

where $B_e$ is the rotational constant, and $\mathcal{D}$ is a constant accounting for centrifugal distortion (both in $cm^{-1}$). The latter is generally small and often neglected.  

The population of energy levels follows the Boltzmann distribution. For rotational states (rigid rotor approximation), each level $J$ has a degeneracy:

$$
g_J = 2J + 1
$$

and its relative population is:

$$
N_J \propto (2J+1)\exp\left(-\frac{E_J}{k_{\text{B}} T}\right)
$$

---

### 2.6. Vibrational Energy of Diatomic Molecules

The vibrational levels of a diatomic molecule can be approximated by a quantum harmonic oscillator:

$$
E_{\text{vib}} = h \nu_e \left( \nu + \tfrac{1}{2} \right)
$$

where $\nu$ is the vibrational quantum number, and the harmonic frequency $\nu_e$ is:

$$
\nu_e = \frac{1}{2\pi}\sqrt{\frac{k}{\mu}}
$$

with $k$ the bond force constant.  

Corrections for anharmonicity yield:

$$
E_v = h \nu_e \left( \nu + \tfrac{1}{2} \right) - h \nu_e x_e \left( \nu + \tfrac{1}{2} \right)^2
$$

where $x_e$ is the anharmonicity constant. This expression is also known as Dunham's expansion and is presented in various works including [Angelova, Dobrev, & Frank, 2004](https://arxiv.org/abs/cond-mat/0312326); [Molski and Konarski, 1992](https://www.researchgate.net/publication/270394881_Expansion_of_the_Rotational_Energy_of_Diatomic_Molecules_into_a_Continued_Fraction).  

Vibrational levels of a diatomic molecule are non-degenerate, and their relative population is:

$$
N_\nu \propto \exp\left(-\frac{E_v}{k_{\text{B}} T}\right)
$$

---

### 2.7. Coupled Vibro-Rotational Energy

The interaction between vibration and rotation introduces an additional correction:

$$
E_{\text{coupled}} = h \alpha \left( \nu + \tfrac{1}{2} \right) J(J+1)
$$

where $\alpha$ is a positive parameter describing the coupling strength.  

Thus, the total vibro-rotational energy can be expressed as:

$$
E_{\nu,J} = E_v + E_J + E_{\text{coupled}}
$$


### 2.8. Application to OH and H₂

In the following section, these expressions will be applied to the OH radical and molecular hydrogen (H₂), using their respective spectroscopic constants.  The goal is to compute the population distribution of rotational and vibrational levels for typical exospheric temperatures.  

Using spectroscopic constants from the [NIST Chemistry WebBook](https://webbook.nist.gov/chemistry/) (National Institute of Standards and Technology), the vibro-rotational energies of the OH radical in several electronic states and of molecular hydrogen ($H_2$) in its ground state have been calculated.  The results are given in wavenumbers ($cm^{-1}$) and converted to electronvolts (eV).  

Note that the rotational quantum number $J$ takes half-integer values (e.g., $J=\tfrac{1}{2},\tfrac{3}{2},\dots$) for OH because it is a radical with unpaired electronic spin, leading to spin–orbit coupling and splitting of rotational levels.

---

### Vibro-Rotational Energies of OH and H₂

<table style="margin: 0 auto; border-collapse: collapse;">
<tr>
<td style="vertical-align: top; padding: 10px;">

**Table 1.** Calculated vibro-rotational energies in cm⁻¹ for ground state OH ($X\^2\Pi$).

| v | J        | $E_\mathrm{vib}$ | $E_\mathrm{rot}$ | $E_\mathrm{coupled}$ | $E_\mathrm{tot}$ (eV) |
|---|----------|------------------|------------------|----------------------|------------------------|
| 0 | 1/2      | 1613             | 13.02            | 0.00                 | 0.20 |
| 0 | 3/2      | 1613             | 65.08            | 0.00                 | 0.21 |
| 0 | 5/2      | 1613             | 151.81           | 0.00                 | 0.22 |
| 1 | 1/2      | 4977             | 13.02            | 0.00                 | 0.62 |
| 1 | 3/2      | 4977             | 65.08            | 0.00                 | 0.63 |
| 1 | 5/2      | 4977             | 151.81           | 0.00                 | 0.64 |
| 2 | 1/2      | 8528             | 13.02            | 0.00                 | 1.06 |
| 2 | 3/2      | 8528             | 65.08            | 0.00                 | 1.07 |
| … | …        | …                | …                | …                    | … |

</td>
<td style="vertical-align: top; padding: 10px;">

**Table 2.** Calculated vibro-rotational energies in cm⁻¹ for excited OH ($A\^2\Sigma^+$).  

| v | J        | $E_\mathrm{vib}$ | $E_\mathrm{rot}$ | $E_\mathrm{coupled}$ | $E_\mathrm{tot}$ (eV) |
|---|----------|------------------|------------------|----------------------|------------------------|
| 0 | 1/2      | 1890             | 14.18            | 0.27                 | 0.24 |
| 0 | 3/2      | 1890             | 70.89            | 1.36                 | 0.24 |
| 0 | 5/2      | 1890             | 165.31           | 3.17                 | 0.26 |
| 1 | 1/2      | 5798             | 14.18            | 0.27                 | 0.72 |
| 1 | 3/2      | 5798             | 70.89            | 1.36                 | 0.73 |
| 1 | 5/2      | 5798             | 165.31           | 3.17                 | 0.74 |
| 2 | 1/2      | 9875             | 14.18            | 0.27                 | 1.23 |
| 2 | 3/2      | 9875             | 70.89            | 1.36                 | 1.23 |
| … | …        | …                | …                | …                    | … |


</td>
</tr>
<tr>
<td  style="vertical-align: top; padding: 10px;">

**Table 3.** Calculated vibro-rotational energies in cm⁻¹ for excited OH ($D\^2\Sigma$).  

| v | J        | $E_\mathrm{vib}$ | $E_\mathrm{rot}$ | $E_\mathrm{coupled}$ | $E_\mathrm{tot}$ (eV) |
|---|-----|---------------|---------------|------------------|------------|
| 0 | 1/2 | 1477          | 11.41         | 0.00             | 0.18       |
| 0 | 3/2 | 1477          | 57.04         | 0.00             | 0.19       |
| 0 | 5/2 | 1477          | 133.03        | 0.00             | 0.20       |
| 1 | 1/2 | 4431          | 11.41         | 0.00             | 0.55       |
| 1 | 3/2 | 4431          | 57.04         | 0.00             | 0.56       |
| 1 | 5/2 | 4431          | 133.03        | 0.00             | 0.57       |
| 2 | 1/2 | 7385          | 11.41         | 0.00             | 0.92       |
| 2 | 3/2 | 7385          | 57.04         | 0.00             | 0.92       |
| … | …   | …             | …             | …                | … |

</td>
<td  style="vertical-align: top; padding: 10px;">

**Table 4.** Calculated vibro-rotational energies in cm⁻¹ for excited OH ($B\^2\Sigma$).  

| v | J        | $E_\mathrm{vib}$ | $E_\mathrm{rot}$ | $E_\mathrm{coupled}$ | $E_\mathrm{tot}$ (eV) |
|---|-----|---------------|---------------|------------------|------------|
| 0 | 1/2 | 330           | 3.81          | 0.00             | 0.04       |
| 0 | 3/2 | 330           | 19.06         | 0.00             | 0.04       |
| 0 | 5/2 | 330           | 44.43         | 0.00             | 0.05       |
| 1 | 1/2 | 990           | 3.81          | 0.00             | 0.12       |
| 1 | 3/2 | 990           | 19.06         | 0.00             | 0.13       |
| 1 | 5/2 | 990           | 44.43         | 0.00             | 0.13       |
| 2 | 1/2 | 1650          | 3.81          | 0.00             | 0.21       |
| 2 | 3/2 | 1650          | 19.06         | 0.00             | 0.21       |
| … | …   | …             | …             | …                | … |

</td>
</tr>
</table>

<div align="center">

**Table 5.** Calculated vibro-rotational energies for H₂ in the ground electronic state.  

| v | J        | $E_\mathrm{vib}$ | $E_\mathrm{rot}$ | $E_\mathrm{coupled}$ | $E_\mathrm{tot}$ (eV) |
|---|---|---------------|---------------|------------------|------------|
| 0 | 0 | 2231          | 0.00          | 0.00             | 0.28       |
| 0 | 1 | 2231          | 121.52        | 3.06             | 0.29       |
| 0 | 2 | 2231          | 363.42        | 9.19             | 0.32       |
| 1 | 0 | 6875          | 0.00          | 0.00             | 0.85       |
| 1 | 1 | 6875          | 121.52        | 9.19             | 0.87       |
| 1 | 2 | 6875          | 363.42        | 27.56            | 0.90       |
| 2 | 0 | 11761         | 0.00          | 0.00             | 1.46       |
| 2 | 1 | 11761         | 121.52        | 15.31            | 1.48       |
| 2 | 2 | 11761         | 363.42        | 45.93            | 1.51       |
| … | … | …             | …             | …                | … |

</div>

---

As vibrational contributions seem to dominate over rotational kinetic energies, we shall assess which excited vibrational level should be included in the model. For that, we compare the thermal populations of the vibrational levels $v=0$ and $v=1$ using the Boltzmann factor:

$$
\frac{N_{v=1}}{N_{v=0}} = \exp\ \left(-\frac{\Delta E}{k_\mathrm{B}T}\right)
$$

where $\Delta E = E_{v=1}-E_{v=0}$ is the vibrational energy gap, $k_\mathrm{B}$ is Boltzmann’s constant and $T$ the absolute temperature.

For example, using the spectroscopic values:

- OH ($X\^2\Pi$): $\Delta E_\mathrm{OH} \approx 3364 \ \text{cm}^{-1} \approx 0.417 \ \text{eV}$  
- H₂: $\Delta E_\mathrm{H_2} \approx 4644 \ \text{cm}^{-1} \approx 0.576 \ \text{eV}$  

The resulting ratios are:

$$
\frac{N_{v=1}}{N_{v=0}} =
\begin{cases}
\text{OH: } 9.6 \times 10^{-22}, \quad \text{H₂: } 9.6 \times 10^{-30} & (T=100\ \mathrm{K}) \\
\text{OH: } 3.9 \times 10^{-9}, \quad \text{H₂: } 1.1 \times 10^{-12} & (T=250\ \mathrm{K}) \\
\text{OH: } 5.6 \times 10^{-6},  \quad \text{H₂: } 4.8 \times 10^{-8}  & (T=400\ \mathrm{K})
\end{cases}
$$

Since $N_{v=1}/N_{v=0}\ll 1$, we assume $OH$ and $H_2$ populations to be overwhelmingly in $v=0$. The following values of vibrorotational energy are thus used in the model:

**Table 6.** Simplified vibro-rotational energy values for the photodissociation model.

| Species / State | Vibrorotational Energy (eV) |
|-----------------|------------------------------|
| H₂              | 0.30 |
| OH (X²Π)        | 0.20 |
| OH (B²Σ)        | 0.05 |
| OH (D²Σ)        | 0.20 |
| OH (A²Σ⁺)       | 0.25 |

---

### 2.10. Vibro-Rotational Energy Approximation for $H_2O$, $HO_2$, $H_2O_2$

For water (H₂O), three vibrational modes exist ([Shimanouchi, 1972](https://apps.dtic.mil/sti/citations/ADD095224)):  

- Symmetric stretch (a₁): 3657 cm⁻¹ (0.45 eV)  
- Bending mode (a₂): 1595 cm⁻¹ (0.20 eV)  
- Asymmetric stretch (b₁): 3756 cm⁻¹ (0.47 eV)  

→ Average vibrational contribution: ≈ 0.37 eV  

In addition to vibrations, water also exhibits rotational excitation. The rotational constants for the ground vibrational state ($v_1=v_2=v_3=0$) are ([Herzberg, 1945](https://archive.org/details/in.ernet.dli.2015.177114/page/n1/mode/2up))  
$A = 27.88\ \text{cm}^{-1}$,  
$B = 14.52\ \text{cm}^{-1}$, and  
$C = 9.28\ \text{cm}^{-1}$ .  

These constants are used to calculate rotational energies according to the general expression:

$$
E_{\text{rot}}(J,K_a,K_c) = A K_a^2 + B J(J+1) - (A+B)K_a^2
$$

where $K_a$ is taken to be 2 for water ([Barber, 2006](https://arxiv.org/abs/astro-ph/0601236)).  

For low $J$ values, the resulting rotational energies are relatively small compared to the vibrational contribution, e.g.  

- $E_{\text{rot}}(J=1) \approx 29\ \text{cm}^{-1}$ ($\sim 0.001$ eV)  
- $E_{\text{rot}}(J=2) \approx 29\ \text{cm}^{-1}$ ($\sim 0.001$ eV)  
- $E_{\text{rot}}(J=3) \approx 116\ \text{cm}^{-1}$ ($\sim 0.01$ eV)  

Thus, as for $OH$ and $H_2$, the vibrational energy dominates the internal excitation of $H_2O$, and rotational contributions can often be treated as second-order corrections.

To determine the vibrational energy levels of HO₂ and H₂O₂, we relied on experimental spectroscopic data for the fundamental modes of each molecule (see [NIST Chemistry WebBook](https://webbook.nist.gov/chemistry/)). For HO₂, the bending and O–O stretching modes were considered, while for H₂O₂ we included the O–O stretch, H–O–O bending, and low-frequency torsional motion. In both cases, the OH stretching modes were retained as the most relevant high-energy vibrations, as they dominate the bond dissociation processes (HO₂ → OH + O, H₂O₂ → 2 OH). The final vibrational energies used for `EXOSPHID` are **0.43 eV for HO₂** and **0.45 eV for H₂O₂**.

The rotational contribution to the total energy was estimated using the rotational constants and considering the lowest rotational excitation (J=1). For both HO₂ and H₂O₂, this contribution is negligible compared to the vibrational energies, particularly the OH stretch. Therefore, for the purposes of our analysis and discussion of bond dissociation energies, the rotational energy can be safely ignored.

---

## 3. Types of Photon-Induced Loss Mechanisms

### 3.1. Photodissociation

Photodissociation involves breaking a molecular bond via photon absorption:

$$
AB + h\nu \rightarrow A + B
$$

For water, this is a key process on the Moon and other airless bodies. The products may exhibit high translational energy, possibly exceeding the local escape velocity. The momentum of the fragments is conserved and often anisotropic due to the initial orientation and energy absorption process.

<p align="center">
<img width="600" alt="PD" src="https://github.com/user-attachments/assets/36f5e221-7b51-4795-95ae-6b20f2c8db9a" />
</p>

<p align="center"><b>Figure 2:</b> Most prevalent photodissocation reaction for water</p>

---

### 3.2. Photoionisation

Direct or simple photoionisation, most commonly referred to simply as photoionisation, entails the ejection of an electron after photon absorption:

$$
AB + h\nu \rightarrow AB^+ + e^-
$$

The threshold energy here is the ionisation potential, and excess energy is shared between the kinetic energy of the photoelectron and the ion.

<p align="center">
<img width="600" alt="PI" src="https://github.com/user-attachments/assets/3909c62d-6435-4d01-b6aa-8db1166abfa0" />
</p>

<p align="center"><b>Figure 3:</b> Direct photoionisation reaction for water</p>

---

### 3.3. Dissociative Ionisation

Dissociative ionisation is a hybrid process where a photon simultaneously ionizes and dissociates a molecule:

$$
AB + h\nu \rightarrow A^+ + B + e^-
$$

This process is especially relevant under \gls{euv} radiation and in low-pressure conditions where collisions are rare. The energy balance becomes:

$$
h\nu = D_0 + IP + E_{\text{trans}} + E_{\text{vib}} + E_{\text{rot}} + E_{e^-}
$$

where $E_{e^-}$ is the kinetic energy of the ejected electron.

<p align="center">
<img width="600" alt="DPI" src="https://github.com/user-attachments/assets/caa61184-190e-4184-bda7-d2d57526642c" />
</p>

<p align="center"><b>Figure 4:</b> Example of dissociative photoionisation reaction for water</p>

---

### 3.4. Predissociation and its treatment in `EXOSPHID`

When a molecule absorbs energy and transitions into a state whose total energy exceeds that of its separated components, **dissociation** occurs.  Above this **dissociation limit**, energy is no longer quantized, forming a **continuum** instead of discrete energy levels. In this **dissociative state**, the molecule becomes unstable and breaks apart into its constituent atoms or fragments almost instantaneously (typically within the duration of a single vibrational cycle) [(TU Braunschweig)](http://www.pci.tu-bs.de/aggericke/PC4e/Kap_III/Praediss.htm).

Predissociation involves an internal conversion process between an excited bound state (A) and a dissociative state (B). When these states intersect energetically, a coupling between them allows the molecule to transition from state A to state B. The vibrational states near this intersection region are partially coupled to translational motion, enabling the molecule to dissociate **without requiring the full dissociation energy** of state A.

Beyond the energy range affected by predissociation, discrete spectral lines reappear. This suggests that at higher vibrational levels, the coupling between states A and B is no longer effective.

In some cases, external factors, such as photon interactions, can induce predissociation. This is explicitly considered in the `EXOSPHID` model (photon-induced predissociation). Within `EXOSPHID`, the only species where predissociation must be accounted for is the hydroxyl radical (OH). To model this effect, energy partitioning is handled differently, as shown below:

$$
\Delta E_{\text{trans}} = E_{\text{parent}} + (E_{\text{photon}} - E_{\text{electronic, prediss. state}} - E_{\text{vibro-rotational, prediss. state}})
$$

where:  
- $\Delta E_{\text{trans}}$ = translational energy available to the dissociation products  
- $E_{\text{parent}}$ = energy of the parent molecule  
- $E_{\text{photon}}$ = energy of the incoming photon  
- $E_{\text{electronic, prediss. state}}$ = energy of the electronically excited (predissociative) state  
- $E_{\text{vibro-rotational, prediss. state}}$ = vibrational and rotational energy of the excited molecule  

In `EXOSPHID`, the photon excites the OH radical to a higher electronic state, which may also include elevated vibro-rotational energy levels.  
The predissociated state is inherently unstable; thus, `EXOSPHID` assumes that the molecule dissociates almost immediately after excitation, **without requiring additional bond-breaking energy**. The excitation already promotes the molecule into the energy continuum, where dissociation is effectively spontaneous.

The following table summarizes the electronic energies of relevant OH states used in `EXOSPHID`. These values are obtained from the [NIST Chemistry WebBook](https://webbook.nist.gov/chemistry/) and additional referenced data.

| Species Label | Electronic State | Energy (eV) × Conversion Factor |
|----------------|------------------|---------------------------------|
| OH(X²Π) or OH | Ground state | 0.00|
| OH(A²Σ⁺), OH(A²Σ⁺, v′=3), OH(A²Σ⁺, v′=2) | Excited state | 4.05|
| OH(¹Σ⁺) | Excited state | 4.05|
| OH(¹²Δ / ²²Π) | Excited state | 6.50|
| OH(B²Σ) | Excited state | 8.65|
| OH(D²Σ) | Excited state | 10.18|

**TO DO**: comment on vibrational level $v'=3$

---
---

## 4. Photodestruction Rates

An essential component in the modeling of planetary and exospheric environments is the rate at which neutral atoms and molecules are destroyed by solar photons. The likelihood of these reactions is characterized by the photoabsorption cross section $\sigma(\lambda)$, which quantifies the wavelength-dependent probability of absorption by an isolated molecule or atom in a photon-intensity normalized radiation field ([Heays, Bosman, & Dishoeck, 2017 ](https://www.aanda.org/articles/aa/abs/2017/06/aa28742-16/aa28742-16.html)).

### 4.1. Photodestruction Rate Coefficient

The photodestruction rate coefficient $k$ ($s^{-1}$) is inversely proportional to the species’ lifetime under solar radiation. For a given wavelength bin $i$ defined by $\lambda_i$ and $\lambda_i + \Delta \lambda$, it can be written as:

$$
k_i = \int_{\lambda_i}^{\lambda_i + \Delta\lambda} \sigma(\lambda) \ \Phi(\lambda) \ d\lambda
$$

Where:  
- $\sigma(\lambda)$ is the wavelength-dependent photoionisation or photodissociation cross section ($cm^2$),  
- $\Phi(\lambda)$ is the solar photon flux (photons $cm^{-2} s^{-1} nm^{-1}$).

When $\sigma(\lambda)$ and $\Phi(\lambda)$ are known functions (from experimental or observational data), this integral can be numerically evaluated or approximated using bin-averaged quantities:

$$
k_i \approx \sigma_i \ \Phi_i
$$

where $\sigma_i$ is the mean cross section and $\Phi_i$ is the attenuated solar flux in the $i$-th wavelength bin.  

The total rate coefficient over all wavelength bins is then the sum of contributions from all bins:

$$
k = \sum_i k_i \Delta \lambda_i
$$

These formulations follow the approach described by [W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X).

## 📖 References

- **Gómez de Olea Ballester, C.** (2025). *Photolysis of Lunar Water in the Exosphere and on the Surface*. Master’s Thesis, Technische Universität München, 65 pp.
  [URL](https://mediatum.ub.tum.de/node?id=1784196)

- **Richardson, J. D., Wang, C., & Paularena, K. I.** (2001). The solar wind: from solar minimum to solar maximum. *Advances in Space Research*, 27(3), 471–479.  
  [DOI](https://doi.org/10.1016/S0273-1177(01)00074-6) | [URL](https://www.sciencedirect.com/science/article/pii/S0273117701000746)

- **Huebner, W., & Mukherjee, J.** (2015). Photoionization and photodissociation rates in solar and blackbody radiation fields. *Planetary and Space Science*, 106, 11–45.  
  [DOI](https://doi.org/10.1016/J.PSS.2014.11.022) | [URL](https://www.sciencedirect.com/science/article/pii/S003206331400381X)

- **Budzien, S. A., Festou, M. C., & Feldman, P. D.** (1994). Solar Flux Variability and the Lifetimes of Cometary H₂O and OH. *Icarus*.  
  [DOI](https://doi.org/10.1006/icar.1994.1014) | [URL](https://www.sciencedirect.com/science/article/pii/S0019103584710141)

- **Huebner, W. F., Keady, J. J., & Lyon, S. P.** (1992). Solar Photo Rates for Planetary Atmospheres and Atmospheric Pollutants. *Astrophysics and Space Science*, 195, 1–294.  
  [DOI](https://doi.org/10.1007/BF00644558) | [URL](https://www.researchgate.net/publication/234519282_Solar_Photo_Rates_for_Planetary_Atmospheres_and_Atmospheric_Pollutants)

- **Rottman, G. J.** (1998). Observations of the Sun at Ultraviolet Wavelengths: 1 TO 400 NM. In J. C. Hall (Ed.), *Solar Analogs: Characteristics and Optimum Candidates* (p. 31).
  [URL](http://www2.lowell.edu/users/jch/workshop/gjr/gjr.html)

- **Rohatgi-Mukherjee, K. K.** (1978). *Fundamentals of Photochemistry*. New Age International. ISBN: 9780852265667
  [URL](http://www.nupeg.ufrn.br/downloads/fotoquimica/fundamentals_photochemistry.pdf)

- **Heays, A., Bosman, A., & van Dishoeck, E.** (2017). Photodissociation and photoionisation of atoms and molecules of astrophysical interest. *Astronomy & Astrophysics*, 602.  
  [DOI](https://doi.org/10.1051/0004-6361/201628742) | [URL](https://www.aanda.org/articles/aa/abs/2017/06/aa28742-16/aa28742-16.html)

- **Wu, C. Y. R., & Chen, F. Z.** (1993). Velocity distributions of hydrogen atoms and hydroxyl radicals produced through solar photodissociation of water. *Journal of Geophysical Research*, 98(E4), 7415–7435.  
  [DOI](https://doi.org/10.1029/92JE03016) | 

- **Crovisier, J.** (1989). The photodissociation of water in cometary atmospheres. *Astronomy & Astrophysics*, 213, 459–464.
  [URL](https://ui.adsabs.harvard.edu/abs/1989A%26A...213..459C/abstract)

- **Mortimer, R. G.** (2008). Chapter 22. In *Physical Chemistry* (3rd ed.). Elsevier Academic Press.
  [URL](https://cetiquimica2.wordpress.com/wp-content/uploads/2015/02/phy51k4l_k3m15try_m0rt1m3r.pdf)

- **Molski, M., & Konarski, J.** (1992). Expansion of the Rotational Energy of Diatomic Molecules into a Continued Fraction. *Acta Physica Polonica A*, 81(4–5), 495–501.
  [URL](https://www.researchgate.net/publication/270394881_Expansion_of_the_Rotational_Energy_of_Diatomic_Molecules_into_a_Continued_Fraction)

- **Angelova, M. N., Dobrev, V. K., & Frank, A.** (2004). Revisiting the quantum group symmetry of diatomic molecules. *The European Physical Journal D*, 31(1), 27–37.  
  [DOI](https://doi.org/10.1140/epjd/e2004-00111-6) | [URL](https://arxiv.org/abs/cond-mat/0312326)

- **Barber, R. J., Tennyson, J., Harris, G. J., & Tolchenov, R. N.** (2006). A high-accuracy computed water line list. *Monthly Notices of the Royal Astronomical Society*, 368(3), 1087–1094.  
  [DOI](https://doi.org/10.1111/j.1365-2966.2006.10184.x) | [URL](https://arxiv.org/abs/astro-ph/0601236)

- **Herzberg, G.** (1945). *Molecular Spectra and Molecular Structure. Vol. 2: Infrared and Raman Spectra of Polyatomic Molecules*. Van Nostrand Reinhold.
  [URL](https://archive.org/details/in.ernet.dli.2015.177114/page/n1/mode/2up)

- **Shimanouchi, T.** (1972). *Tables of Molecular Vibrational Frequencies, Consolidated Volume I*. National Standard Reference Data Series (NSRDS), No. 39. U.S. Department of Commerce, National Bureau of Standards, National Institute of Standards and Technology (NIST), Washington, D.C.  
  [URL](https://apps.dtic.mil/sti/citations/ADD095224)

- **Technische Universität Braunschweig. (n.d.).** *Dissociation and Predissociation*. Retrieved October 6, 2025, [URL](http://www.pci.tu-bs.de/aggericke/PC4e/Kap_III/Praediss.htm) — Auf diesem Webangebot gilt die Datenschutzerklärung der TU Braunschweig mit Ausnahme der Abschnitte VI, VII und VIII.

