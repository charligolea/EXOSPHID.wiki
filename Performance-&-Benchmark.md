<table>
<tr>
<td style="vertical-align: top; padding-right: 60px;">

# Performance & Benchmark

This document summarizes the **numerical performance of the `photobenchmark` function** from [`benchmark/benchmark.jl`](https://github.com/charligolea/EXOSPHID/tree/main/benchmark) for various exospheric species. The benchmark evaluates execution time, memory usage, and garbage collection during the simulation of photolysis reactions.

</td>
<td style="vertical-align: top;">
<img width="600" alt="performance" src="https://github.com/user-attachments/assets/798f9996-e1be-46f8-9961-54860893780f" />
</td>
</tr> 
</table>

The benchmarks were executed on the following machine:

- **Julia Version**: 1.11.0  
- **Commit**: 501a4f25c2b (2024-10-07 11:40 UTC)  
- **Platform**: macOS (x86_64-apple-darwin22.4.0)  
- **CPU**: 12 × Intel(R) Core(TM) i7-9750H CPU @ 2.60GHz  
- **WORD_SIZE**: 64  
- **LLVM**: libLLVM-16.0.6 (ORCJIT, skylake)  
- **Threads**: 8 default, 0 interactive, 4 GC (on 12 virtual cores)   

---

## Benchmark Summary

All benchmarks were performed using:

``` julia
photobenchmark(1e10, 0, "<SPECIES>")
```

where:
- **dt** = 1e10 s (this time window ensures a photoreaction is almost surely happening at all iterations, which gives the worst case numerically)
- **solar_activity** = 0 (quiet Sun)
- All `EXOSPHID`species are used as **parent_name**

<div align="center">

**Table 1.** Benchmark Table (27.11.2025).  

| Species | Range (μs)   | Median (μs)| Mean ± σ (μs)   | GC mean %    | Memory (KiB) | Allocations Estimate |
|---------|--------------|------------|-----------------|--------------|--------------|----------------------|
| H₂O     | 5.878 … 2166 | 7.163      | 10.078 ± 19.652 | 11.27 ± 8.05 | 22.60        |50                    |
| OH      | 2.673 … 1778 | 6.131      | 8.947 ± 21.367  | 14.86 ± 8.26 | 21.40        |26                    |
| H₂      | 5.252 … 2376 | 7.279      | 9.946 ± 42.924  | 17.24 ± 7.17 | 22.05        |42                    |
| H       | 4.758 … 2129 | 6.596      | 9.082 ± 33.453  | 19.36 ± 8.17 | 22.24        |49                    |
| H⁻      | 4.823 … 2215 | 5.928      | 8.431 ± 31.373  | 17.28 ± 8.15 | 22.25        |50                    |
| HO₂     | 5.250 … 2298 | 6.315      | 9.242 ± 46.933  | 17.95 ± 7.24 | 21.97        |41                    |
| H₂O₂    | 5.324 … 2213 | 6.776      | 9.216 ± 45.173  | 17.70 ± 7.36 | 21.96        |41                    |
| He      | 5.749 … 2236 | 6.772      | 9.468 ± 52.082  | 20.99 ± 7.33 | 22.23        |49                    |
| Ne      | 4.705 … 2004 | 6.183      | 9.114 ± 40.178  | 18.12 ± 8.20 | 22.23        |49                    |
| Ar      | 2.659 … 1049 | 5.364      | 8.419 ± 25.259  | 19.51 ± 8.47 | 21.28        |22                    |

</div>

## Allocation Profiling: example for $H_2O$

We ran **memory allocation profiling** for $H_2O$ photodestruction in EXOSPHID. Key observations:

- **Main allocation hotspots**:
  - `get_current_reaction` and `get_reaction_index` (photochemical database lookups)
  - Temporary array operations (`push!`, `_growend!`)
  - Julia compiler internals (`abstractinterpretation.jl`, `typeinfer.jl`) — expected for dynamic code

- **Patterns**:
  - Repeated small allocations occur when looping over photons and reactions
  - Arrays for intermediate calculations are frequently created and destroyed

- **Implications for performance**:
  - Memory usage is generally predictable and not excessive
  - Optimizations could include **pre-allocating arrays**, using **StaticArrays** for small fixed-size vectors, or reducing dynamic dispatch

- **Conclusion**:
  - The profiler confirms the code is **memory-efficient for typical use cases**, and allocations mainly reflect necessary computations rather than memory leaks