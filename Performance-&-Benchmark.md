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
- **Threads**: 1 default, 0 interactive, 1 GC (on 12 virtual cores)   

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

**Table 1.** Benchmark Table.  

| Species | Range (μs)   | Median (μs)| Mean ± σ (μs)   | GC mean %    | Memory (KiB) | Allocations Estimate |
|---------|--------------|------------|-----------------|--------------|--------------|----------------------|
| H₂O     | 6.486 … 1207 | 8.201      | 10.078 ± 19.652 | 11.27 ± 8.05 | 29.29        |54                    |
| OH      | 3.668 … 938  | 7.277      | 8.947 ± 21.367  | 14.86 ± 8.26 | 28.10        |29                    |
| H₂      | 5.820 … 2376 | 7.511      | 9.946 ± 42.924  | 17.24 ± 7.17 | 28.77        |46                    |
| H       | 5.387 … 2129 | 6.139      | 8.495 ± 42.361  | 19.36 ± 8.17 | 28.97        |54                    |
| H⁻      | 5.412 … 1615 | 6.154      | 8.176 ± 31.373  | 17.28 ± 8.15 | 28.97        |54                    |
| He      | 5.861 … 2236 | 6.782      | 9.468 ± 52.082  | 20.99 ± 7.33 | 28.97        |54                    |
| Ne      | 5.715 … 1824 | 6.342      | 8.560 ± 35.314  | 18.12 ± 8.20 | 28.97        |54                    |
| HO₂     | 6.210 … 2334 | 7.097      | 9.242 ± 46.933  | 17.95 ± 7.24 | 28.69        |46                    |
| H₂O₂    | 6.138 … 2306 | 6.847      | 9.216 ± 45.173  | 17.70 ± 7.36 | 28.69        |46                    |
| Ar      | x.xxx … xxxx | xxxxx      | xxxxx ± xxxxxx  | xxxxx ± xxxx | xxxxx        |xx                    |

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