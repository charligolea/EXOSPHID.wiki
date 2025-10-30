# `EXOSPHID` Testing 🧪

`EXOSPHID` includes a comprehensive TESTING suite built using Julia’s built-in [`Test`](https://docs.julialang.org/en/v1/stdlib/Test/) package, which provides tools for writing and organizing unit tests and ensuring numerical and physical consistency across all modules.

A total of **over 1.5 million individual tests** were executed to ensure correctness, type stability, and physical consistency throughout the `EXOSPHID` framework.

---

### 🧭 General Test Summary

| Module      | Passed | Total | Time  |
|--------------|--------:|--------:|-------:|
| **EXOSPHID** | 1,530,839 | 1,530,839 | 38.7 s |

---

## 1. Photochemical Database Tests

| Submodule | Passed | Total | Time |
|------------|--------:|--------:|------:|
| **TOTAL PHOTODATABASE** | 443 | 443 | 9.7 s |
| **Photodatabase Tables Validation** | 354 | 354 | 7.3 s |
| **Functions: is_photoreaction_occuring, get_current_reaction ** | 19 | 19 | 0.7 s |
| **Vibrorotational energy** | 38 | 38 | 0.1 s |
| **Electronic energy** | 12 | 12 | 0.0 s |
| **Species masses** | 20 | 20 | 0.0 s |

These tests focus on ensuring **completeness, consistency, and correctness** of all species data within the photochemical database.  
For guidance on database construction and species implementation, refer to the [Photochemical Database](https://github.com/charligolea/EXOSPHID/wiki/Photochemical-Database) wiki chapter.

---

### ✅ Validation Checklist per `exosphid_species`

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

### 2. Solar Database Tests
