# Numerical structure and logic of `EXOSPHID`

This chapter presents the numerical intricacies behind **`EXOSPHID`** (*EXOSpheric PhotoIonisation and photoDissociation*), developed to investigate the photodestruction dynamics of relevant species in the lunar exosphere. Implemented entirely in **Julia**, `EXOSPHID` adopts a particle-based approach that traces the trajectories and velocities of photoproducts resulting from solar photon interactions. The aim is to quantify the kinematic outcomes of different photodissociation and photoionisation pathways, leveraging fundamental physical principles such as energy and momentum conservation. By incorporating literature-derived databases of solar flux data and photochemical loss mechanisms, the simulation provides a computationally efficient tool to analyze species-specific behavior under variable solar conditions.  

---

## 1. General Model Inputs

### 1.1. Solar Activity: `solar_activity`

The work in [Gómez de Olea Ballester, 2025](https://mediatum.ub.tum.de/node?id=1784196) presented a simplified analysis of photodestruction rates for water, hydroxyl, and molecular hydrogen, taking into account the variations in solar activity over the 11-year solar cycle. This cycle is driven by the variation in the number of sunspots, which in turn enhance the extreme ultraviolet (EUV) and far ultraviolet (FUV) fluxes from the Sun ([Richardson Wang & Paularena, 2001](https://www.sciencedirect.com/science/article/pii/S0273117701000746), [M. Combi, Harris, & Smith, 2004](https://www.researchgate.net/publication/268274165_Gas_Dynamics_and_Kinetics_in_the_Cometary_Coma_Theory_and_Observations)). Two limiting cases were considered: the Quiet Sun (QS), representative of solar minimum, and the Active Sun (AS), corresponding to solar maximum.

`EXOSPHID` adopts a simple yet flexible treatment of solar activity by introducing a continuous parameter, `solar_activity` ∈ [0.0,1.0]. Let `solar_activity` be $p$ for the sake of this explanation. Here, $p=0$ corresponds to the Quiet Sun (QS) state and $p=1$ to the Active Sun (AS) state, with intermediate values interpolating between them. For a given solar activity $p$, the flux of incident solar photons per unit wavelength and time, $\psi$ (defined as the product of the solar photon flux $\phi(\lambda)$ and the wavelength-dependent absorption cross section $\sigma(\lambda)$ in [Gómez de Olea Ballester, 2025](https://mediatum.ub.tum.de/node?id=1784196)), is expressed as:


$\psi(p) = p \psi_{\mathrm{AS}} + (1-p) \psi_{\mathrm{QS}}$

where $\psi_{\mathrm{AS}}$ and $\psi_{\mathrm{QS}}$ denote the fluxes for the Active and Quiet Sun conditions, respectively. This linear interpolation enables the simulation of arbitrary intermediate states across the 11-year solar cycle.

---

### 1.2. Time window: `dt`

Total tracking time per particle. This `Float64` variable has crucial importance, as it influences the probability of a photon-induced interaction, computed as:

$p = 1 - e^{-k dt}$

where $k$ is the photodestruction rate of the species.

---

### 1.3. Parent species: `parent_type`

String variable containing the chemical formula of the parent species for which we want to simulate photolysis. So far, `EXOSPHID` accepts the following:  
H₂O, OH, H₂, H, H⁻, HO₂, H₂O₂, He, Ne.

---

### 1.4. Initial velocity of the parent: `parent_velocity`

Can be provided either as a 3D tuple $(v_x, v_y, v_z)$ in m/s or as a `Float64` magnitude (in which case the direction will be randomly generated).

In potential applications within full exospheric frameworks, this would be provided directly by such models. For testing and validation purposes, estimations or approximations may be used with the method of choice (thermal velocity models, empirical values, etc.).

---

### 1.5. Solar vector: `solar_vector`

Can be provided as a 3D unit tuple or as an empty variable `nothing`, in which case it will be randomly generated.

This variable represents the direction of the incoming photon, which is required to calculate its momentum as a vectorial quantity.

---

## 2. Built-in Inputs and Photochemical Database

`EXOSPHID` is distributed with a built-in array of photochemical data for the integrated species.  
Further details on this database can be found in the *Photochemical Database* wiki chapter.

The main script, [`ExosPHID.jl`](./src/ExosPHID.jl), provides, for all integrated species:  

- Photodestruction rates, calculated in [Gómez de Olea Ballester, 2025](https://mediatum.ub.tum.de/node?id=1784196) and for the `EXOSPHID` release. These can be accessed through the function `get_photodestruction_rates_and_lifetimes`, which returns the photodestruction rate or lifetime of a species given a specified `solar_activity` parameter.
- Wavelength thresholds for each reaction channel.
- Branching ratios, defined per wavelength range.

In addition, the script [`solar_spectrum.jl`](./src/solar_spectrum.jl) contains, for each species:  

- Solar photon flux, expressed in photons per unit time, which already accounts for the species-dependent absorption cross-section.
- Normalized fluxes for the range $(0, 95 \times 10^{3})$ Å, representing the probability distribution of photons as a function of wavelength/energy within the solar spectrum.

## 3. Model Outputs

For every photon–particle interaction, **`EXOSPHID`** generates a set of outputs that describe whether a reaction took place, what channel was selected, and the resulting products.  
These outputs are stored in parallel arrays, where each index corresponds to one simulated photon event.  

Table 1 summarises the contents of the output arrays.

---

### Table 1 — Structure of the output arrays in `EXOSPHID`

| Variable | Description |
|----------|-------------|
| `reaction_occurrence` | Boolean flag indicating whether a photon interaction occurred for the given trial. If `false`, the photon did not trigger any channel. |
| `reaction_name` | String label identifying which reaction channel occurred. Follows the naming convention defined in `reaction_names` in the input arrays: <br><br> `"ParentSpecies-ReactionTypeReactionNumber"` <br><br> Where **ParentSpecies** is the chemical species undergoing the reaction (e.g., `H2O`), **ReactionType** is the type of reaction (`PD` for photodissociation and `PI` for photoionization), and **ReactionNumber** is an index identifying the specific reaction channel of that type. <br><br> **Examples:** <ul><li>`"H2O-PD1"` — first photodissociation channel of H₂O</li><li>`"H2O-PD2"` — second photodissociation channel of H₂O</li><li>`"H2O-PI1"` — first photoionization channel of H₂O</li><li>`"H2O-PI4"` — twelfth photoionization channel of H₂O</li></ul> |
| `product_types` | List of product species returned as strings. <ul><li>`SPI`, `DPI`: single-element vector (ionised parent or electron)</li><li>`SPD`, `DPD`, `DiPI`: two-element vector (heavy product, light product)</li></ul> |
| `product_velocities` | List of product velocity vectors (3D tuples in simulation coordinates). <ul><li>`SPI`, `DPI`: single 3D tuple</li><li>`SPD`, `DPD`, `DiPI`: two 3D tuples (one per fragment)</li></ul> |
| `wvl_range` | Wavelength interval (in Å) at which the reaction occurred. Used for post-processing and cross-checking channel properties. |

This output structure ensures that each simulated photon event can be traced from its parent species and wavelength to the specific reaction channel and resulting product kinematics.

---

## 4. Photochemical reactions dealt by `EXOSPHID`

The simulation implements 2 core modules (`SimplePhotodissociation` and `SimplePhotoionisation`) to model 5 different types of photodestruction events, all of which are listed in Table 2.

---

### Table 2 — Photochemical reactions implemented in `EXOSPHID`

| Reaction type | Module call(s) | Example |
|---------------|----------------|---------|
| `SPD` (Single Photodissociation) | `SimplePhotodissociation` (once) | OH + γ → O + H |
| `DPD` (Double Photodissociation) | `SimplePhotodissociation` (twice) | H₂O + γ → O + H + H |
| `SPI` (Single Photoionisation) | `SimplePhotoionisation` (once) | H₂ + γ → H₂⁺ + e⁻ |
| `DPI` (Double Photoionisation) | `SimplePhotoionisation` (twice) | H⁻ + γ → H⁺ + 2 e⁻ |
| `DiPI` (Dissociative Photoionisation) | `SimplePhotoionisation` + `SimplePhotodissociation` | H₂ + γ → H⁺ + H + e⁻ |

For each parent species, `EXOSPHID` builds a loop over all possible photon-induced interaction channels.  
This loop is constructed from a set of parallel arrays:  
`tsh_energies`, `species_names`, `reaction_probabilities`, `reaction_names`, `reaction_types`, and `wavelength_range`.

Each index in these arrays (excluding `wavelength_range`) corresponds to one possible photochemical pathway.  
If a species has *n* pathways, each array will contain *n* elements, where the *i*-th element in each array fully defines one photodestruction channel.  

---

### Table 3 — Structure of the reaction loop arrays

| Array | Contents and formatting rules |
|-------|-------------------------------|
| `tsh_energies` | Threshold energy expressed in eV for the given photodestruction channel. <ul><li>`SPD`: single dissociation energy (`Float64`)</li><li>`SPI`: ionisation threshold (`Float64`)</li><li>`DPD`: 2D-tuple containing `Float64` variables (bond energy for first dissociation and bond energy for full process)</li><li>`DPI`: 2D-tuple containing `Float64` variables (ionisation energy for first step, ionisation energy for full process)</li><li>`DiPI`: 2D-tuple containing `Float64` variables (ionisation threshold, total dissociative ionisation energy)</li></ul> |
| `species_names` | Tuples of reactants and products. <ul><li>`SPD`: 3D-tuple of `String` type objects (parent, heavy product, light product). Electronic states may and should be indicated, e.g. OH(X²Π)</li><li>`SPI`: 3D-tuple of `String` type objects (parent, ionised parent, e⁻)</li><li>`DPD`, `DPI`, `DiPI`: nested 2D tuple, each containing 3D-tuple of `String` type objects describing the multi-step decomposition</li></ul> |
| `reaction_probabilities` | Tuple of `Float64` type objects: Branching ratios per wavelength range. For each channel, probabilities at a given wavelength must sum to 1 across all channels. |
| `reaction_names` | See Model Outputs. |
| `reaction_types` | Specifies the interaction class: <ul><li>`SPD` (Single Photodissociation)</li><li>`DPD` (Double Photodissociation)</li><li>`SPI` (Single Photoionisation)</li><li>`DPI` (Double Photoionisation)</li><li>`DiPI` (Dissociative Photoionisation)</li></ul> |
| `wavelength_range` | Photon wavelength interval (in Å) for which the channel is active (2D-tuple of `Float64`type objects corresponding to the edges of the wavelength range). |

---

## 5. Simulation Outflow

The main implementation for `EXOSPHID` is encapsulated in the **Julia** module `ExosPhID`.  
Its overall logic is summarized in the flowchart below, which outlines the simulation workflow from initial conditions to the final outputs.  


<p align="center">
<img width="700" alt="Legend" src="https://github.com/user-attachments/assets/506ebcba-6749-4dec-80a8-a7c3c74ec8a4" />
</p>
<p align="center"><b>Figure 1:</b> Flowchart Legend. </p>



<p align="center">
<img width="700" alt="Final_Flowchart" src="https://github.com/user-attachments/assets/174dcbe8-1bf9-4330-a6cd-1b30d82e10b5" />
</p>
<p align="center"><b>Figure 2:</b>General flowchart for EXOSPHID. </p>



<p align="center">
  <img src="https://github.com/user-attachments/assets/478e51b1-b811-414b-9269-7740d58232b2" alt="EXOSPHID_photoreaction" width="700">
</p>
<p align="center"><b>Figure 3:</b> Flowchart for the computation of photodestruction product dynamics.</p>

---

If an interaction occurs, based on the probability:

$$
p = 1 - e^{-k \Delta t},
$$

where $k$ is the photodestruction rate of the species, a photon energy is selected based on the weighted/normalized solar fluxes stored in the [`solar_spectrum.jl`](./src/solar_spectrum.jl) script (see *Photochemical Database* wiki chapter).  

Once a photon energy is sampled (and confirmed to exceed the dissociation threshold), the model selects a photodestruction reaction based on branching ratios from the photochemical database.  
The final velocities of the photoproducts are then computed from **energy and momentum conservation**.

---

### 5.1. Assumptions & Derivations

The `EXOSPHID` logic assumes that molecular fragments resulting from dissociation are ejected **isotropically**. This means the angular distribution of photoproducts is uniform in all directions, neglecting anisotropic effects due to photon momentum or surface interactions.

Final velocities are derived from:

**Momentum conservation:**

$$
\vec{p}_\gamma + \vec{p}_{\text{parent}} = \sum_i \vec{p}_{\text{product},i}
$$

**Energy conservation:**

$$
E_\gamma + E_{\text{parent}} = \sum_i E_{\text{translational},i} + E_{\text{vibrorotational},i} + E_{\text{electronic},i}
$$

where index $i$ identifies each photoproduct and $\gamma$ refers to the photon.  

---

To isolate the translational contribution:

$$
\Delta E_{\text{trans}} = \sum_i \tfrac{1}{2} m_i v_i^2
$$

with $\Delta E_{\text{trans}}$ the excess energy available for translational motion.  

In practice:

$$
\Delta E = E_\gamma + E_{\text{parent}} - \sum_i E_{\text{vibrorotational},i}
$$

where $E_{\text{parent}}$ may include translational and vibrorotational contributions. Differences in electronic energy between ground and excited states are already accounted for in the specific dissociation thresholds for those processes (see **General Theory of photodestruction processes** section).

---

### 5.2. Derivation of Equations

As an example, consider the primary photodissociation of water, which can be generalized to other dissociation or ionisation events:

$$
H_2O + \gamma \rightarrow OH(X^2\Pi) + H \quad (E1)
$$

Here the heavier fragment is OH and the lighter fragment is H. For ionisation, the heavier product would be the ionised parent, and the lighter product the electron.  

Applying conservation laws:

- **Energy conservation:**

$$
\Delta E_{trans} = \tfrac{1}{2} m_{\ce{OH}} v_{\ce{OH}}^2 + \tfrac{1}{2} m_{\ce{H}} v_{\ce{H}}^2
\quad (E2)
$$

- **Momentum conservation:**

$$
\vec{p}_{total} = \vec{p}_{\gamma} + \vec{p}_{H_2O} = \vec{p}_{OH} + \vec{p}_{H} \quad (E3)
$$

$$
\frac{E_\gamma}{c} \vec{u}_\gamma + m_{\ce{H2O}} \vec{v}_{\ce{H2O}}
= m_{\ce{OH}} v_{\ce{OH}} \vec{u}_{\ce{OH}} + m_{\ce{H}} v_{\ce{H}} \vec{u}_{\ce{H}}
\quad (E4)
$$

Here, 

$$\vec{u}_\gamma, \vec{u}_{\mathrm{OH}}, \vec{u}_{\mathrm{H}}$$ 

are unit vectors representing the directions of the incoming photon, OH, and H, respectively.  

$$\vec{p}_\gamma, \vec{p}_{\mathrm{OH}}, \vec{p}_{\mathrm{H}}$$ 

denote the linear momenta of the photon, OH, and H, respectively.  

Finally, 

$$E_\gamma = h\nu$$ 

is the photon energy, and $c$ is the speed of light in vacuum.

---

### Steps to compute fragment velocities:

1. On a first approach, unit vectors 

$$
\vec{u}_{\mathrm{OH}}, \vec{u}_{\mathrm{H}}
$$ 

are generated randomly.  

2. Convert Eq. (E4) into scalar form by performing a dot product with the photon unit vector:  

$$
\vec{p}_{\text{total}} \cdot \vec{u}_\gamma = m_{\mathrm{OH}} v_{\mathrm{OH}} (\vec{u}_{\mathrm{OH}} \cdot \vec{u}_\gamma)+ m_{\mathrm{H}} v_{\mathrm{H}} (\vec{u}_{\mathrm{H}} \cdot \vec{u}_\gamma) \quad (E5)
$$

3. Solve Eq. (E5) for $v_{\mathrm{OH}}$:  

$$
v_{\mathrm{OH}} = \frac{(\vec{p}_{\text{total}} \cdot \vec{u}_\gamma) - m_{\mathrm{H}} v_{\mathrm{H}} (\vec{u}_{\mathrm{H}} \cdot \vec{u}_\gamma)}{m_{\mathrm{OH}} (\vec{u}_{\mathrm{OH}} \cdot \vec{u}_\gamma)} \quad (E6)
$$

4. Substitute Eq. (E6) into Eq. (E2):  

$$
\Delta E_{trans} = \tfrac{1}{2} m_{\mathrm{OH}} \left( \frac{(\vec{p}_{\text{total}} \cdot \vec{u}_\gamma) - m_{\mathrm{H}} v_{\mathrm{H}} (\vec{u}_{\mathrm{H}} \cdot \vec{u}_\gamma)}{m_{\mathrm{OH}} (\vec{u}_{\mathrm{OH}} \cdot \vec{u}_\gamma)} \right)^2 + \tfrac{1}{2} m_{\mathrm{H}} v_{\mathrm{H}}^2 \quad (E7)
$$

5. Rearranging gives a quadratic in $v_{\mathrm{H}}$:  

$$
\big[ m_{\mathrm{H}} m_{\mathrm{OH}}^{2} (\vec{u}_{\mathrm{OH}} \cdot \vec{u}_\gamma)^{2} + m_{\mathrm{H}}^2 m_{\mathrm{OH}} (\vec{u}_{\mathrm{H}} \cdot \vec{u}_\gamma)^2 \big] v_{\mathrm{H}}^2 - 2 m_{\mathrm{H}} m_{\mathrm{OH}} (\vec{p}_{\text{total}} \cdot \vec{u}_\gamma)(\vec{u}_{\mathrm{H}} \cdot \vec{u}_\gamma) v_{\mathrm{H}} + \big[ m_{\mathrm{OH}}(\vec{p}_{\text{total}} \cdot \vec{u}_\gamma)^2 - 2 \Delta E_{trans} m_{\mathrm{OH}}^2 (\vec{u}_{\mathrm{OH}} \cdot \vec{u}_\gamma)^2 \big] = 0 \quad (E8)
$$

6. Solve Eq. (E8) for $v_{\mathrm{H}}$, and build the velocity vector with the isotropically generated direction:  

$$
\vec{v}_{\mathrm{H}} = v_{\mathrm{H}} \, \vec{u}_{\mathrm{H}} \quad (E9)
$$

7. Finally, use momentum conservation (Eq. E4) to obtain the OH velocity vector:  

$$
\vec{v}_{\mathrm{OH}} = \frac{\vec{p}_{\text{total}} - m_{\mathrm{H}} \vec{v}_{\mathrm{H}}}{m_{\mathrm{OH}}} \quad (E10)
$$

More advanced models may treat multi-body channels (e.g. double dissociation) by solving the conservation equations as a coupled nonlinear system.


## 📖 References

- Gómez de Olea Ballester, C. (2025). *Photolysis of Lunar Water in the Exosphere and on the Surface*. Master’s Thesis, Technische Universität München, 65 pp.

- Richardson, J. D., Wang, C., & Paularena, K. I. (2001). The solar wind: from solar minimum to solar maximum. *Advances in Space Research*, 27(3), 471–479. https://doi.org/10.1016/S0273-1177(01)00074-6

- Combi, M., Harris, W., & Smyth, W. (2004). Gas Dynamics and Kinetics in the Cometary Coma: Theory and Observations. *Comets II*.


