<table>
<tr>
<td style="vertical-align: top; padding-right: 60px;">

# Photochemical Database

`EXOSPHID` provides a modular framework to study photochemical loss pathways of neutral and ionic species in surface-bounded exospheres of airless bodies. Any chemical species may be added by following the methodology described in the [`methods/`](https://github.com/charligolea/EXOSPHID/tree/main/methods) subfolder. The script also describes how to obtain and include solar fluxes, cross-sectional data, and photodestruction rates for a given species.

</td>
<td style="vertical-align: top;">
<img width="600" alt="Photochemical Database" src="https://github.com/user-attachments/assets/32eaefb4-1ac4-4895-89de-236e25c25511" />
</td>
</tr> 
</table>

Currently, `EXOSPHID` features a built-in database containing information on photodestruction mechanisms for 10 exospheric species ($\mathrm{H_2O}$, $\mathrm{OH}$, $\mathrm{H_2}$, $\mathrm{H}$, $\mathrm{H^-}$, $\mathrm{HO_2}$, $\mathrm{H_2O_2}$, $\mathrm{He}$, $\mathrm{Ne}$, $\mathrm{Ar}$), drawing from a range of disciplines including classical photochemistry, atmospheric and cometary space photochemistry, and recent studies on the exospheric and surface-bound water cycle processes on the Moon.  

The database, which may be found, updated and expanded in [`src/database/species/`](https://github.com/charligolea/EXOSPHID/tree/main/src/database/species/), includes details such as photodestruction pathways, branching ratios, photon absorption cross sections, solar flux distributions, reaction thresholds, and photodestruction rates. These rates are derived from literature and original thesis work.  

<p align="center">
<img width="600" alt="rates_overview" src="https://github.com/user-attachments/assets/b0abfbff-d6f1-4c31-a08c-24d197e01f35" />
</p>

<p align="center"><b>Figure 0.1:</b> Overview of photodestruction rates for <b>EXOSPHID</b> species.

<p align="center">
<img width="600" alt="lifetimes_overview" src="https://github.com/user-attachments/assets/2b81e0e5-6174-4ff8-9134-6395cb1432c8" />
</p>

<p align="center"><b>Figure 0.2:</b> Overview of <b>EXOSPHID</b> species lifetimes.</p>

For further references, [Gómez de Olea Ballester, 2025](https://mediatum.ub.tum.de/node?id=1784196) presents a chronological overview of representative literature in the field, reviewed and categorized by topic.

## 1. Water: $H_2O$

### 1.1. Photodestruction Mechanisms

The photodestruction of $H_2O$ encompasses both photodissociation and photoionisation processes, each with multiple distinct pathways. Four main photodissociation channels are identified, all of which become energetically accessible above a theoretical threshold of 5.11 eV, corresponding to a wavelength of approximately 2420 Å ([Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....)). However, due to the extremely low photoabsorption cross sections at these longer wavelengths, effective photodissociation occurs predominantly at photon energies above 6.67 eV (i.e., wavelengths shorter than 1860 Å) ([Combi, Harris, & Smyth, 2004](https://www.researchgate.net/publication/268274165_Gas_Dynamics_and_Kinetics_in_the_Cometary_Coma_Theory_and_Observations)). In practice, significant dissociation activity is concentrated in the 1357-1860 Å spectral range, with a major contribution from the $Lyman-\alpha$ line at 121.6 nm. Under conditions of elevated solar activity, the relative contribution from more energetic photon ranges, such as 984-1357 Å (excluding $Lyman-\alpha$) and the ionisation domain, increases slightly.

Among the photodissociation pathways, the dominant reaction is the fragmentation of the water molecule into hydroxyl in its ground state \$OH (X^2\Pi)$ and hydrogen, which occurs with a branching ratio of approximately 78.4% under Quiet Sun (QS) conditions and 73.3 % under Active Sun (AS) conditions. This is followed by the double dissociation into $H$, $H$, and $O$ (5.5 % QS, 6.0 % AS), the formation of molecular hydrogen and atomic oxygen ($H_2$ + $O$) with branching ratios of 5.1 % (QS) and 5.5 % (AS), and the dissociation into electronically excited hydroxyl $OH (A^2\Sigma^+)$ and hydrogen (3.6 % QS, 4.1 % AS) ([Combi, Harris, & Smyth, 2004](https://www.researchgate.net/publication/268274165_Gas_Dynamics_and_Kinetics_in_the_Cometary_Coma_Theory_and_Observations)).

Photoionisation becomes relevant for photon energies exceeding 12.6 eV, contributing between 7.4 % (QS) and 11 % (AS) of the total photodestruction events, depending on solar activity ([Combi, Harris, & Smyth, 2004](https://www.researchgate.net/publication/268274165_Gas_Dynamics_and_Kinetics_in_the_Cometary_Coma_Theory_and_Observations); [Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....)). In this process, if the incident photon energy surpasses the ionisation threshold, the molecule is first ionised to form $H2O^+$. When the photon energy is sufficiently high, the ionisation may be followed by dissociation, leading to additional fragmentation pathways. In total, four photoionisation channels are considered, including three dissociative ionisation reactions ([Kronebusch & Berkowitz, 1976](https://www.sciencedirect.com/science/article/pii/0020738176800885)). 

Note that the photoionisation pathways shown in Figures 1 and 2 are adapted from [Kronebusch & Berkowitz, 1976](https://www.sciencedirect.com/science/article/pii/0020738176800885), with simplified wavelength ranges and reaction probabilities to suit the scope of `EXOSPHID`.

<p align="center">
<img width="700" alt="H2O-min" src="https://github.com/user-attachments/assets/4021f1d1-1cb5-4245-9f61-cf9b6ef30494" />
</p>

<p align="center"><b>Figure 1.1:</b> Photodestruction pathways and threshold energies for water</p>

<p align="center">
<img width="700" alt="BranchingUpdated" src="https://github.com/user-attachments/assets/3581ca41-e3ed-49ee-a820-0b882df6ace0" />
</p>

<p align="center"><b>Figure 1.2:</b> Photodestruction processes for water depending on photon wavelength and solar activity</p>

---

### 1.2. Photodestruction Rates

Table 1.1, and figures 1.3 and 1.4 present a comparison of photodestruction rates for water compiled from the literature alongside the rates used for `EXOSPHID`, which were calculated from the photon fluxes in photons per second presented in [Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....). Individual reaction rates are derived by applying the branching ratios observed in the simulation.

<div align="center">

**Table 1.1**: Photodestruction rates (10⁻⁶ s⁻¹) of H₂O under quiet and active Sun conditions

| Source                  | H + OH | H₂ + O | H + H + O | Ionisation | Total |
|-------------------------|--------:|-------:|----------:|-----------:|------:|
| **Quiet Sun**          |         |        |           |            |       |
| Huebner 1979           |  10.00  |   1.40 |     -     |    0.4038  | 11.96 |
| Crovisier 1989         |  11.57  |   0.62 |     -     |    0.40    | 12.60 |
| Huebner 1992           |  10.30  |  0.597 |   0.755   |    0.458   | 12.06 |
| Combi & Budzien 2004   |   8.54  |   0.52 |   0.57    |    0.77    | 10.40 |
| Huebner 2015           |  10.30  |  0.597 |   0.754   |    0.405   | 12.60 |
| **Active Sun**        |         |        |           |            |       |
| Crovisier 1989         |  20.70  |   1.39 |     -     |    0.90    | 23.00 |
| Huebner 1992           |  17.60  |   1.48 |   1.91    |    1.04    | 22.03 |
| Combi & Budzien 2004   |  10.91  |   0.77 |   0.86    |    1.57    | 14.11 |
| Huebner 2015           |  17.60  |   1.48 |   1.91    |    1.04    | 22.03 |

</div>

The evolution of photodestruction rate estimations over time is evident when reviewing key historical references. The early predictions by [W. F. Huebner & Carpenter, 1979](https://ui.adsabs.harvard.edu/abs/1979STIN...8024243H/abstract) underestimated the total photodestruction rate and overestimated the contribution from the $H_2 + O$ channel, largely because the pathway for double dissociation into $O + H + H$ was not yet known. Similarly, [Crovisier, 1989](https://ui.adsabs.harvard.edu/abs/1989A%26A...213..459C/abstract) overestimated the rate of the first dissociation channel into ground-state $OH$.

More recent estimates by [Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....) and [W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X) show internal consistency and are often cited as standard references. In contrast, the values reported in  are noticeably lower across all solar activity levels, especially under high solar flux conditions. The paper provides little justification for this discrepancy, noting only that the rates were based on private communication with S.A. Budzien and subsequently updated slightly.

In [Gómez de Olea Ballester, 2025](https://mediatum.ub.tum.de/node?id=1784196), slight underpredictions were reported in the simulated results compared to earlier references, particularly [W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X), from which the solar flux and cross-sectional data were obtained. This discrepancy was most pronounced under quiet Sun conditions. However, it was later found that the reported rates in [W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X) contained an error: the previous model in fact exhibited a slight overprediction. This discrepancy has been partially corrected in the new calculations. For the `EXOSPHID` release, $H_2O$ photodestruction rates have been re-calculated using a more accurate numerical methodology.  Overall, the updated results show a good agreement with both [Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....) and [W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X).  

Furthermore, earlier simulations exhibited a higher-than-expected rate of ionization reactions compared to the reference, suggesting either a sensitivity to solar flux at specific wavelengths or an overestimation of ionization branching ratios in the model. In the new results, ionization rates are consistent with previously reported values, particularly those in [Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....) and [W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X), and agreement for dissociation reactions with these references has also been improved.

<p align="center">
<img width="600" alt="H2Oratesquiet" src="https://github.com/user-attachments/assets/9ebdb6d0-48ae-41e3-8156-e35cc139d193" />
</p>

<p align="center"><b>Figure 1.3:</b> Photodestruction rates for water (Quiet Sun)

<p align="center">
<img width="600" alt="H2Oratesactive" src="https://github.com/user-attachments/assets/cf5a19ba-f1bc-4638-ad78-e7531b5411bb" />
</p>

<p align="center"><b>Figure 1.4:</b> Photodestruction rates for water (Active Sun)</p>

---
---

## 2. Hydroxyl: $OH$

### 2.1. Photodestruction mechanisms

The photodestruction of the hydroxyl radical $OH$ proceeds through several dissociation pathways, highly dependent on both the electronic state of the initial $OH$ molecule and the energy of the incident photon ([van Dishoeck & Dalgarno, 1984](https://www.sciencedirect.com/science/article/pii/0019103584901040); [Combi, Harris, & Smyth, 2004](https://www.researchgate.net/publication/268274165_Gas_Dynamics_and_Kinetics_in_the_Cometary_Coma_Theory_and_Observations)). The greatest peculiarity for $OH$ is that it is always predissociated before suffering photodissociation; thus, the mechanisms explained in the relevant theory section directly apply.

All photodissociation reactions ultimately lead to the production of atomic hydrogen and atomic oxygen (see Figure 2.1), with the oxygen atom emerging in one of its three low-lying electronic states: $O(^3P)$, $O(^1D)$, or $O(^1S)$ ([Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....)). Among these, $O(^3P)$ corresponds to the electronic ground state of atomic oxygen. The $O(^1D)$ and $O(^1S)$ states are electronically excited singlet states, with $O(^1D)$ being metastable and relatively long-lived in rarefied environments, while $O(^1S)$ lies at a higher energy and decays more rapidly ([Hänninen, 2018](https://www.researchgate.net/publication/324518174_The_Role_of_Excited_Oxygen_Molecules_in_the_Formation_of_the_Secondary_Ozone_Layer_at_87_to_97_km)). The accessibility of these states depends on the energy imparted during the photodissociation event.

<p align="center">
<img width="600" alt="OH-min" src="https://github.com/user-attachments/assets/92c5ecd0-9dc3-4400-a3e9-5eae7e644a3c" />
</p>

<p align="center"><b>Figure 2.1:</b> Photodestruction pathways and threshold energies for hydroxyl</p>

Photodissociation of $OH$ into $H + O(^1S)$ can occur at photon energies as low as 0.2 eV ([Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....)), although the cross section and quantum yield for such low-energy processes are typically minimal. The distribution of final oxygen states, and thus the excess energy imparted to the fragments, varies across different wavelength bands and is heavily dependent on the pre-dissociation excitation conditions of the $OH$ radical (see Figure 2.2).

<p align="center">
<img width="700" alt="OH-branching-low" src="https://github.com/user-attachments/assets/9552f18c-8272-4b4d-95c2-375856f26f92" />
</p>

<p align="center"><b>Figure 2.2:</b> Photodestruction pathways and threshold energies for hydroxyl</p>

In contrast to the diversity of dissociation pathways, photoionisation of $OH$ occurs through a single channel. For photon energies exceeding the ionisation threshold of 13.36 eV, the radical can be ionised into $OH^+$ and a free electron [Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....). No dissociative ionisation pathways are typically observed for $OH$, distinguishing its photochemistry from that of $H_2O$.


---

### 2.2. Photodestruction rates

Table 2.1, and figures 2.3 and 2.4 present a compilation of photodestruction rates from the literature. The results used for `EXOSPHID` are taken from [Gómez de Olea Ballester, 2025](https://mediatum.ub.tum.de/node?id=1784196).

<div align="center">

**Table 2.1**: Photodestruction rates (10⁻⁶ s⁻¹) of OH under quiet and active Sun conditions

| Source                   | H + O (³P) | H + O (¹D) | H + O (¹S) | Ionisation | Total |
|--------------------------|-----------:|-----------:|-----------:|-----------:|-------:|
| **Quiet Sun**           |            |            |            |            |        |
| Van Dishoeck 1984       |     8.01   |     0.40   |     0.05   |     -      |  8.46  |
| Huebner 1992            |    12.00   |     7.01   |     0.833  |   0.243    | 20.09  |
| Budzien et al. 1994     |     7.00   |     0.62   |     0.05   |   0.25     |   -    |
| Huebner 2015 (theo)     |     6.54   |     0.635  |    0.0671  |   0.247    |  7.49  |
| Huebner 2015 (exp)      |    12.00   |     7.01   |     0.833  |   0.243    | 20.09  |
| **Active Sun**          |            |            |            |            |        |
| Van Dishoeck 1984       |     8.91   |     1.00   |     0.13   |     -      | 10.04  |
| Huebner 1992            |    13.80   |    17.60   |     2.11   |   0.643    | 34.15  |
| Budzien et al. 1994     |     7.18   |     0.96   |     0.08   |   0.47     |   -    |
| Huebner 2015 (theo)     |     7.17   |     1.51   |    0.164   |   0.652    |  9.50  |
| Huebner 2015 (exp)      |    13.70   |    17.60   |     2.11   |   0.643    | 34.14  |

</div>

In this case, it is important to distinguish between experimental measurements ([Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....); [W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X)) and theoretical model results ([Budzien, Festou, & Feldman, 1994](https://www.sciencedirect.com/science/article/pii/S0019103584710141); [van Dishoeck & Dalgarno, 1984](https://www.sciencedirect.com/science/article/pii/0019103584901040); [W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X)). Theoretical models consistently predict significantly lower total photodestruction rates, up to three times lower under quiet Sun conditions and slightly less than that under active Sun conditions. Furthermore, these models tend to assign negligible weight to dissociation channels leading to excited oxygen states such as $O(^1S)$ and $O(^1D)$. For instance, [Budzien, Festou, & Feldman, 1994](https://www.sciencedirect.com/science/article/pii/S0019103584710141) does not account for all dissociation pathways and does not report a total destruction rate. Despite these limitations, both the experimental and theoretical datasets from [W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X) are widely referenced and serve as standard benchmarks.

<p align="center">
<img width="600" alt="OHratesquiet" src="https://github.com/user-attachments/assets/0ed8c674-7718-4242-be42-5ddb4c3d1914" />
</p>

<p align="center"><b>Figure 2.3:</b> Photodestruction rates for hydroxyl: Quiet Sun</p>

<p align="center">
<img width="600" alt="OHratesactive" src="https://github.com/user-attachments/assets/a9d8dd5a-ed43-487e-aa59-a2f8a4caf83f" />
</p>

<p align="center"><b>Figure 2.4:</b> Photodestruction rates for hydroxyl: Active Sun</p>

Total photodestruction rates were again computed using solar flux and cross section data from [W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X), with specific reaction channels weighted according to the branching ratios observed in the simulation results. The agreement with [W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X) is good: total rates are slightly overestimated under quiet Sun conditions and slightly underestimated under active Sun conditions. Ionisation remains somewhat overrepresented, as was the case in the water photolysis model.


A discrepancy in the simulation lies in the distribution of dissociation products. The model tends to assign excessive weight to the dissociation channel forming ground-state oxygen $O(^3P)$, while underpredicting the formation of excited oxygen states, particularly $O(^1D)$ under active Sun conditions. This may be attributed to uncertainties in the underlying dissociation mechanisms, which are not yet fully understood or consistently described in the literature. Many of these processes occur over narrow wavelength intervals, and when spectral data are discretized into bins, the interpolation process may introduce systematic deviations. If the wavelength range assigned to a particular reaction is either too narrow or too broad, this can significantly affect the resulting branching ratios.

---
---

## 3. Molecular Hydrogen: $H_2$

### 3.1. Photodestruction mechanisms

The photodissociation threshold for molecular hydrogen is situated at 4.48 eV ([Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....)). Two principal dissociation channels are observed. The first, and most common, involves dissociation into two ground-state hydrogen atoms $H(1s) + H(1s)$. The second pathway leads to the formation of one ground-state atom and one excited atom, resulting in $H(1s) + H(2s)$ or $H(1s) + H(2p)$ ([Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....)).

<p align="center">
<img width="600" alt="H2-min" src="https://github.com/user-attachments/assets/29eb6a8c-d96a-4de1-be6c-47761ab70a04" />
</p>

<p align="center"><b>Figure 3.1:</b> Photodestruction pathways and threshold energies for molecular hydrogen</p>

Photoionisation of $H_2$ occurs for photon energies exceeding the ionisation threshold of 15.43 eV ([Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....)). In this regime, direct ionisation into $H_2^+$ and a free electron is the dominant process. At higher photon energies, dissociative ionisation may also occur, whereby the molecule is both ionised and subsequently dissociates, yielding two hydrogen atoms and a free electron ([Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....)).

---

### 3.2. Photodestruction rates

Figures 3.2 and 3.3 show a comparison between the photodestruction rates computed for `EXOSPHID` and the reference values available from [Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....) and [W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X), which remain the primary sources on the subject. Overall, the simulation results demonstrate excellent agreement with the literature in terms of total photodestruction rates, as well as for the simpler dissociation and ionisation pathways. However, a certain overestimation of the dissociative ionisation rate is observed, accompanied by an underprediction of the formation of electronically excited hydrogen atoms.

<p align="center">
<img width="600" alt="H2ratesquiet" src="https://github.com/user-attachments/assets/b6b11dd3-68b4-471c-b0e5-fedd25fdedad" />
</p>

<p align="center"><b>Figure 3.2:</b> Photodestruction rates for molecular hydrogen: Quiet Sun</p>

<p align="center">
<img width="600" alt="H2ratesactive" src="https://github.com/user-attachments/assets/f6fffe27-69e5-45b1-96b3-d755683d3ebb" />
</p>

<p align="center"><b>Figure 3.3:</b> Photodestruction rates for molecular hydrogen: Active Sun</p>

This discrepancy may suggest a coupling between these reaction channels that is not fully accounted for in the model. In particular, the overproduction of ionized hydrogen could imply the need to incorporate charge recombination processes, where some fraction of ionized hydrogen atoms ($H^+$) recombine to form neutral excited hydrogen $H(2s,2p)$ to achieve a physically consistent representation. Further investigation into the specific wavelengths and branching ratios associated with these transitions could help clarify the apparent imbalance.

---
---

## 4. Atomic Hydrogen: $H$

Atomic hydrogen is the first of the new species incorporated to `EXOSPHID` which was not present in the iteration of the model featured in [Gómez de Olea Ballester, 2025](https://mediatum.ub.tum.de/node?id=1784196). It is the simplest and most abundant element in the universe. In the lunar exosphere, it can originate from photodissociation of water and hydroxyl species or from solar wind implantation. It is a critical species for understanding exospheric escape processes and surface-exosphere interactions.  

### 4.1. Photodestruction mechanisms

$H$ undergoes direct photoionisation, producing $H^+$ and a free electron:

$$
H + h\nu \rightarrow H^+ + e^-
$$

This reaction has a threshold energy of 13.60 eV ($\lambda = 911.75 Å$) ([Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....)).  

---

### 4.2. Photodestruction rates

Solar fluxes in photons per second, already including cross sectional dependency, were extracted from [Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....). Photodestruction rates for atomic hydrogen are shown in Figure 4.1.

<p align="center">
<img width="600" alt="Hrates" src="https://github.com/user-attachments/assets/581d2219-1f35-4671-b334-584c914367ab" />
</p>

<p align="center"><b>Figure 4.1:</b> Photodestruction rates for atomic hydrogen</p>

---
---

## 5. Ionized "Negative" Hydrogen: $H^-$

Negative hydrogen ions are important intermediates in hydrogen chemistry, particularly in cold, rarefied environments such as the lunar exosphere. They may arise from electron attachment processes and influence the charge balance in the plasma environment.  

### 5.1. Photodestruction mechanisms

$H^-$ is destroyed via direct photoionisation:

$$
H^- + h\nu \rightarrow H + e^-
$$

and double photoionisation [Broad & Reinhardt, 1976](https://journals.aps.org/pra/abstract/10.1103/PhysRevA.14.2159):

$$
H^- + h\nu \rightarrow H^+ + 2e^-
$$

The direct photoionisation reaction has a threshold energy of 0.75 eV ($\lambda = 16439 Å$) ([W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X)), while the double photoionisation reaction has a threshold energy of 0.755 eV ($\lambda = 847.36 Å$) ([W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X)). 

The extremely low threshold energy of the first process make $H^-$ highly susceptible to photodestruction.  

---

### 5.2. Photodestruction rates

Solar fluxes in photons per second, already including cross sectional dependency, were extracted from [Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....). Photodestruction rates for $H^-$ are shown in Figure 5.1. Note that the effect of solar activity is negligeable in this case.

These rates are extremely high, on the order of $10^1$ s $^{-1}$, meaning that $H^-$ is extremely short-lived and is almost instantly converted into atomic hydrogen ($H$). Note that the effect of solar activity is negligible in this case.

<p align="center">
<img width="600" alt="Hminusrates" src="https://github.com/user-attachments/assets/e0c65287-31b7-4fdc-9edd-8a14dc4e51b4" />
</p>

<p align="center"><b>Figure 5.1:</b> Photodestruction rates for negative ionized hydrogen</p>

---
---

## 6. Hydroperoxyl: $HO_2$

$HO_2$ is a hydrogenated oxygen species of relevance in planetary atmospheres and exospheres, serving as a key intermediate in the oxidation of hydrogen- and oxygen-bearing species. As one of the most abundant HOx radicals, the hydroperoxyl radical plays a crucial role as an oxidizing agent in Earth’s atmosphere, biological systems, and combustion environments [Masoumpour  & Mousavipour, S. H., 2019](https://www.tandfonline.com/doi/10.1080/00268976.2019.1583387)


### 6.1. Photodestruction mechanisms

Its main photodestruction channel is:

$$
HO_2 + h\nu \rightarrow OH + O
$$

with a threshold energy of 2.82 eV ($\lambda = 4395 Å$) ([Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....)).  

---

### 6.2. Photodestruction rates

Solar fluxes in photons per second, already including cross sectional dependency, were extracted from [Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....). Photodestruction rates for hydroperoxyl are shown in Figure 6.1. Although [Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....) reports slightly different rates for Active and Quiet Sun, the difference has been assumed to be negligeable for `EXOSPHID`.

<p align="center">
<img width="600" alt="HO2rates" src="https://github.com/user-attachments/assets/475c2569-3050-4c97-a752-33a75cc8b3ea" />
</p>

<p align="center"><b>Figure 6.1:</b> Photodestruction rates for hydroperoxyl</p>

---
---

## 7. Hydrogen peroxide: $H_2O_2$

Hydrogen peroxide ($H_2O_2$) serves as an important atmospheric oxidant, primarily produced through the recombination of hydroperoxyl radicals ($HO_2$) [Ye et al., 2025](https://acp.copernicus.org/articles/25/6991/2025/#:~:text=Hydrogen%20peroxide%20(H2O2)%20serves%20as%20a%20significant,and%20carbon%20monoxide%20(CO).). It has also been detected on Jovian moons, such as the polar regions of Ganymede [Samantha K. Trumbo et al., 2023](https://www.science.org/doi/10.1126/sciadv.adg3724). Its dissociation can lead to the production of free hydroxyl radicals ($OH$), which can recombine to form $HO_2$, which in turn can recombine to produce $H_2O_2$ again, establishing a cyclical oxidizing process.

### 7.1. Photodestruction mechanisms

Its main photodissociation reaction is:

$$
H_2O_2 + h\nu \rightarrow OH + OH
$$

with a threshold energy of 2.15 eV ($\lambda = 5765 Å$) ([Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....)).  

---

### 7.2. Photodestruction rates

Solar fluxes in photons per second, already including cross sectional dependency, were extracted from [Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....). Photodestruction rates for hydrogen peroxide are shown in Figure 7.1. Although [Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....) reports slightly different rates for Active and Quiet Sun, the difference has been assumed to be negligeable for `EXOSPHID`.

<p align="center">
<img width="600" alt="H2O2rates" src="https://github.com/user-attachments/assets/ed644d26-2751-4e5d-a1a6-97e1fcc102b2" />
</p>

<p align="center"><b>Figure 7.1:</b> Photodestruction rates for hydrogen peroxyde</p>

---
---

## 8. Helium: $He$

Helium is an inert noble gas present in the lunar exosphere, primarily originating from the solar wind. It is chemically inert but relevant for understanding the exosphere’s composition, solar wind interactions, and thermal balance.

### 8.1. Photodestruction mechanisms
  
The only photodestruction channel is direct photoionisation:

$$
He + h\nu \rightarrow He^+ + e^-
$$

with a threshold energy of 24.59 eV ($\lambda = 504.27 Å$) ([Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....); [W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X)).  

---

### 8.2. Photodestruction rates

Photodestruction rates were calculated with photoionisation cross-sectional data from ([Marr & West, 1976](https://www.sciencedirect.com/science/article/pii/0092640X76900152)) and the cross-section dependent solar flux  database in [Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....) and are shown in Figure 8.1.

<p align="center">
<img width="600" alt="Herates" src="https://github.com/user-attachments/assets/0b6f1ee6-d30a-4bab-98d0-cf957c0c9b95" />
</p>

<p align="center"><b>Figure 8.1:</b> Photodestruction rates for Helium</p>

---
---

## 9. Neon: $Ne$

Neon, another inert noble gas in the lunar exosphere, originates from the solar wind and is important for constraining the noble gas inventory and exospheric escape processes.  

### 9.1. Photodestruction mechanisms

Its photodestruction channel is direct photoionisation:

$$
Ne + h\nu \rightarrow Ne^+ + e^-
$$

with a threshold energy of 21.57 eV ($\lambda = 574.94 Å$) ([W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X)).  

---

### 9.2. Photodestruction rates

Photodestruction rates were calculated with photoionisation cross-sectional data from [Marr & West, 1976](https://www.sciencedirect.com/science/article/pii/0092640X76900152) and the cross-section dependent solar flux  database in [Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....) and are shown in Figure 9.1.

<p align="center">
<img width="600" alt="Nerates" src="https://github.com/user-attachments/assets/85b11280-3bee-4ba5-8c98-00fd5a7364ba" />
</p>

<p align="center"><b>Figure 9.1:</b> Photodestruction rates for Neon</p>


## 10. Argon: $Ar$

Argon is yet another noble gas, and one of the main constituents of the lunar exosphere. 

### 10.1. Photodestruction mechanisms

Its photodestruction channel is direct photoionisation:

$$
Ar + h\nu \rightarrow Ar^+ + e^-
$$

with a threshold energy of 17.56 eV ($\lambda = 706.00 Å$) ([W. Huebner & Mukherjee, 2015](https://www.sciencedirect.com/science/article/pii/S003206331400381X)).  

---

### 10.2. Photodestruction rates

Photoionisation cross-sectional data from [Marr & West, 1976](https://www.sciencedirect.com/science/article/pii/0092640X76900152) is available up until $703 Å$. Between 703 $Å$ and the threshold wavelength of 706 $Å$, absorption cross-sections were assumed to be constant. This may explain the tiny deviations in the photodestruction rates calculated for `EXOSPHID`. Cross-section dependent solar flux was extracted, as usual, from the database in [Huebner, Keady, & Lion, 1992](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....) and are shown in Figure 10.1.

<p align="center">
<img width="600" alt="Arrates" src="https://github.com/user-attachments/assets/f1b669bc-7319-4a17-9886-0328c0c701f0" />
</p>

<p align="center"><b>Figure 10.1:</b> Photodestruction rates for Argon</p>

## References

- Gómez de Olea Ballester, C. (2025). *Photolysis of Lunar Water in the Exosphere and on the Surface*. Master’s Thesis, Technische Universität München, 65 pp.
  [URL](https://mediatum.ub.tum.de/node?id=1784196)

- **Huebner, W., & Mukherjee, J.** (2015). Photoionization and photodissociation rates in solar and blackbody radiation fields. *Planetary and Space Science*, 106, 11–45.  
  [DOI](https://doi.org/10.1016/J.PSS.2014.11.022) | [URL](https://www.sciencedirect.com/science/article/pii/S003206331400381X)

- **Huebner, W. F., Keady, J. J., & Lyon, S. P.** (1992). Solar Photo Rates for Planetary Atmospheres and Atmospheric Pollutants. *Astrophysics and Space Science*, 195, 1–294.  
  [DOI](https://doi.org/10.1007/BF00644558) | [URL](https://ui.adsabs.harvard.edu/abs/1992Ap%26SS.195....)

- **Huebner, W. F., Carpenter, C. W.** (1979). Solar Photo Rate Coefficients.  
  [URL](https://ui.adsabs.harvard.edu/abs/1979STIN...8024243H/abstract)

- **Budzien, S. A., Festou, M. C., & Feldman, P. D.** (1994). Solar Flux Variability and the Lifetimes of Cometary H₂O and OH. *Icarus*.  
  [DOI](https://doi.org/10.1006/icar.1994.1014) | [URL](https://www.sciencedirect.com/science/article/pii/S0019103584710141)

- **Crovisier, J.** (1989). The photodissociation of water in cometary atmospheres. *Astronomy & Astrophysics*, 213, 459–464.
  [URL](https://ui.adsabs.harvard.edu/abs/1989A%26A...213..459C/abstract)

- **Kronebusch, P.L. & Berkowitz, J.** (1976). *Photodissociative ionization in the 21–41 eV region: O₂, N₂, CO, NO, CO₂, H₂O, NH₃ and CH₄*. International Journal of Mass Spectrometry and Ion Physics, **22**(3), 283–306.  
  [DOI](https://doi.org/10.1016/0020-7381(76)80088-5) | [URL](https://www.sciencedirect.com/science/article/pii/0020738176800885)  

- **van Dishoeck, E.F. & Dalgarno, A.** (1984). *The dissociation of OH and OD in comets by solar radiation*. Icarus, **59**(3), 305–313.  
  [DOI](https://doi.org/10.1016/0019-1035(84)90104-0) | [URL](https://ui.adsabs.harvard.edu/abs/1984Icar...59..305V)  

- **Hänninen, Kari.** (2018). *The Role of Excited Oxygen Molecules in the Formation of the Secondary Ozone Layer at 87 to 97 km*. Environment and Ecology Research, **6**, 74–85.  
  [DOI](https://doi.org/10.13189/eer.2018.060107) | [URL](https://www.researchgate.net/publication/324518174_The_Role_of_Excited_Oxygen_Molecules_in_the_Formation_of_the_Secondary_Ozone_Layer_at_87_to_97_km)

- **Broad, John T. & Reinhardt, William P.** (1976). *One- and two-electron photoejection from H⁻: A multichannel J-matrix calculation*. Physical Review A, **14**(6), 2159–2173.  
  [DOI](https://doi.org/10.1103/PhysRevA.14.2159) | [URL](https://ui.adsabs.harvard.edu/abs/1976PhRvA..14.2159B)  

- **Marr, G.V. & West, J.B.** (1976). *Absolute Photoionization Cross-Section Tables for Helium, Neon, Argon and Krypton in the VUV Spectral Regions*. Atomic Data and Nuclear Data Tables, **18**, 497.  
  [DOI](https://doi.org/10.1016/0092-640X(76)90015-2) | [URL](https://ui.adsabs.harvard.edu/abs/1976ADNDT..18..497M)  

- **Masoumpour, M. S., & Mousavipour, S. H.** (2019). *A theoretical study on the kinetics of multichannel Multiwell reaction of H2S(1A1) with HO2(2A′′).* Molecular Physics, 118(1). 
  [DOI](https://doi.org/10.1080/00268976.2019.1583387) | [URL](https://www.tandfonline.com/doi/10.1080/00268976.2019.1583387) 

- **Samantha K. Trumbo et al.** (2023). *Hydrogen peroxide at the poles of Ganymede*
  [DOI](https://doi.org/10.1126/sciadv.adg3724) | [URL](https://www.science.org/doi/10.1126/sciadv.adg3724)

- **Ye, C., Liu, P., Xue, C., Zhang, C., Ma, Z., Liu, C., Liu, J., Lu, K., Mu, Y., & Zhang, Y.** (2025). *Understanding summertime H₂O₂ chemistry in the North China Plain through observations and modeling studies.* Atmospheric Chemistry and Physics, 25(11), 6991–7010. 
  [DOI](https://doi.org/10.5194/acp-25-6991-2025) | [URL](https://acp.copernicus.org/articles/25/6991/2025/#:~:text=Hydrogen%20peroxide%20(H2O2)%20serves%20as%20a%20significant,and%20carbon%20monoxide%20(CO).)

