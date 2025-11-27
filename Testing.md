<table>
<tr>
<td style="vertical-align: top; padding-right: 60px;">

# `EXOSPHID` Testing 🧪

`EXOSPHID` includes a comprehensive TESTING suite built using Julia’s built-in [`Test`](https://docs.julialang.org/en/v1/stdlib/Test/) package, which provides tools for writing and organizing unit tests and ensuring numerical and physical consistency across all modules.

A total of **over 1.5 million individual tests** were executed to ensure correctness, type stability, and physical consistency throughout the `EXOSPHID` framework.

</td>
<td style="vertical-align: top;">
<img width="600" alt="Testing" src="https://github.com/user-attachments/assets/0870017a-8a7b-486a-b3f2-084f498b465d" />
</td>
</tr> 
</table>

---

### 🧭 General Test Summary

| Module       | Passed    | Total     | Time   |
|--------------|----------:|----------:|-------:|
| **EXOSPHID** | 1,600,755 | 1,600,755 | 40.6 s |

---

## 1. Photochemical Database Tests

| Submodule                                                       | Passed | Total | Time  |
|-----------------------------------------------------------------|-------:|------:|------:|
| **TOTAL PHOTODATABASE**                                         | 529    | 529   | 12.7 s |
| Photodatabase Tables Validation                                 | 446    | 446   | 9.4 s |
| Functions: is_photoreaction_occuring, get_current_reaction      | 21     | 21    | 0.8 s |
| Vibrorotational energy                                          | 38     | 38    | 0.1 s |
| Electronic energy                                               | 12     | 12    | 0.0 s |
| Species masses                                                  | 12     | 12    | 0.0 s |

These tests focus on ensuring **completeness, consistency, and correctness** of all species data within the photochemical database.  
For guidance on database construction and species implementation, refer to the [Photochemical Database](https://github.com/charligolea/EXOSPHID/wiki/Photochemical-Database) wiki chapter.

---

### ✅ Validation Checklist for `exosphid_species`

Each test verifies that:

- A **database file exists** for every species under [`src/database/species/`](https://github.com/charligolea/EXOSPHID/tree/main/src/database/species).
- The **database is complete**, i.e., it includes all mandatory arrays as described in the Photochemical Database wiki chapter.
- All **arrays have the correct length and internal consistency**.
- The **structure and types** of all entries are valid:
  - Each reaction’s `reaction_type` belongs to accepted categories:  
    `SPD`, `DPD`, `SPI`, `DPI`, or `DiPI`.
  - Threshold energies are properly defined:  
    - As a **scalar** or a **2D tuple** depending on the reaction type.  
    - The second energy (if present) must be **greater than** the first.
  - The **species involved** in the reaction are correctly listed as 3D tuples, depending on the `reaction_type`.
  - Reaction probabilities are provided for **every wavelength range**.
  - Wavelength ranges are 2D arrays where the **second element > first**.
  - Threshold wavelengths are **positive** and of the correct type.
  - Wavelength ranges for photoreactions are **below** the threshold wavelength.
  - **Cumulative probabilities per wavelength range = 1**.
  - Photodestruction rates are **consistent with solar fluxes**:  
    if rates for Quiet and Active Sun are equal, the corresponding fluxes (standard and normalized) must also match, and vice versa.

---

### 🧩 Functional Tests

Additional physical and numerical checks include:

- **`is_photoreaction_happening()`**  
  → Ensures the return type is strictly Boolean (`true`/`false`).

- **`get_current_reaction()`**  
  → Verifies that:
  - Photons with wavelengths **inside** the relevant range **trigger** reactions.  
  - No reaction occurs if `λ > λ_threshold`,  
    while reactions are triggered if `λ < λ_threshold` *and* within the defined range.

- **Vibro-Rotational Energies**  
  → Confirms that all vibrational and rotational energy levels are **positive and available** for all relevant species and electronic states in [`src/database/species/$parent.jl`](https://github.com/charligolea/EXOSPHID/tree/main/src/database/species).

- **Electronic Energies**  
  → Checked for availability and positivity, specifically for **predissociation cases** (e.g., OH).

- **Species Masses**  
  → Ensures that all parent and daughter species involved in EXOSPHID photoreactions have:
  - Defined and **positive masses**.
  - Correct functionality of `get_masses()` returning a **numeric value** for all valid species.

---

## 2. Solar Database Tests

| Submodule                | Passed | Total  | Time   |
|--------------------------|-------:|-------:|-------:|
| **TOTAL SOLAR DATABASE** | 40,081 | 40,081 | 10.5 s |
| solar_database.jl        | 40,000 | 40,000 | 7.3 s  |
| solar_spectrum.jl        | 81     | 81     | 0.2 s  |

These tests focus on ensuring **consistency, completeness, and correctness** of the solar flux data and wavelength bins used throughout EXOSPHID.  
For guidance on solar data structure and flux normalization, refer to the [Solar Database](https://github.com/charligolea/EXOSPHID/wiki/Solar-Database) wiki chapter.

---

### ✅ Validation Checklist for `solar_database.jl`

Each test verifies that:

- **Wavelength bins are correctly sorted** in ascending order.  
- For every `exosphid_species`:
  - Default **standard and normalized flux arrays** have the same size as the wavelength bins.  
  - **Normalized fluxes** are correctly obtained by applying the `normalize_flux_distribution` function to standard fluxes.  
- Fluxes are **non-negative** and the normalization preserves the total energy (sum = 1).

---

### 🧩 Functional Tests for `solar_spectrum.jl`

Additional physical and numerical checks include:

- **Custom wavelength ranges**  
  → Ensures that if a wavelength range different from the default `1–95,000 Å` is provided:
  - The **reduced energy and wavelength vectors** have consistent sizes.  
  - Some tests may fail when the random bounds fall exactly between two consecutive bins, producing an array of size 0; in general execution, this is caught by an `@assert` statement.  

- **Flux normalization**  
  → Confirms that normalization is correctly applied in all cases, including custom ranges, with the **sum of normalized reduced fluxes equal to 1**.

- **Solar spectrum integrity**  
  → Validates that both standard and normalized spectra maintain their expected shapes, sizes, and relative distribution across all wavelength bins.


## 3. Photoreactions Tests

Now we perform a large number of tests (10,000 each time) for all possible reactions, wavelength ranges, and all `exosphid_species`. For every possible reaction, we verify that:

- `random_unit_tuple()` generates a **3D tuple** of the correct type, with **norm 1** and **random orientation**.  
- **Photon momentum vector** has the correct magnitude and is a **3D array of the correct type**.  
- **Excess energy** is correctly calculated (matches expected values).  
- Excess energy is always **positive** or, in extreme cases, **0**.  
- If excess energy is 0, **product velocities are 0**; if excess energy is non-zero, product velocities **cannot simultaneously be 0**.  
- Product velocity outputs are provided in the **correct format and type**, both for **simple** and **multiple reaction logic**.

| Submodule                                           | Passed    | Total     | Time   |
|-----------------------------------------------------|----------:|----------:|-------:|
| **PHOTOREACTIONS**                                  | 1,560,145 | 1,530,143 | 17.3 s |
|                                                     |           |           |        |
| **SimplePhotodissociation.jl**                      | 1,140,112 | 1,140,112 | 13.3 s |
| Various functions                                   | 7         | 7         | 1.3 s  |
| Test Positive excess energy and velocities          | 620,000   | 620,000   | 6.3 s  |
| simulate_photodissociation() output type            | 520,000   | 520,000   | 4.3 s  |
| multiple_photodissociation() output type and length | 104       | 104       | 1.3 s  |
|                                                     |           |           |        |
| **SimplePhotoionisation.jl**                        | 420,033   | 420,033   | 3.6 s  |
| Various functions                                   | 5         | 5         | 0.0 s  |
| Test Positive excess energy and velocities          | 280,000   | 280,000   | 2.7 s  |
| simulate_photoionisation() output type              | 140,000   | 140,000   | 0.8 s  |
| multiple_photoionisation() output type and size     | 28        | 28        | 0.1 s  |

---

### 🧩 Functional Checks

- **Random Unit Tuple Generation**  
  → Validates that random vectors are properly normalized and have random orientation.  

- **Photon Momentum Calculation**  
  → Confirms correct magnitude and 3D structure.  

- **Excess Energy Computation**  
  → Ensures positivity and correct allocation to product velocities.  

- **Product Velocities**  
  → Checks type, format, and consistency for both **single** and **multiple photoreaction scenarios**.  
  → Zero excess energy → velocities = 0.  
  → Non-zero excess energy → velocities ≠ 0.  


### ⚠️ Final Note

The author has strived to cover as many **numerical and physical verifications** as possible with these tests.  
However, **errors may still appear** in specific cases. If you encounter any issues, please **open an issue** on the repository or **contact the developer** directly. Your feedback helps improve `EXOSPHID`'s reliability and accuracy.

