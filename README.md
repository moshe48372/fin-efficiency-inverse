# An explicit inverse fin-efficiency formula, accurate to 5e-7

**Moshe Barak** (Independent) — ORCID [0009-0002-5772-2058](https://orcid.org/0009-0002-5772-2058)

Preprint: [doi:10.5281/zenodo.25612111](https://doi.org/10.5281/zenodo.25612111)

## Abstract

The efficiency of a straight fin of uniform cross-section is `eta = tanh(u)/u`, where `u = m L_c` and `m = sqrt(hP/(kA_c))`. In design, however, one often needs the inverse problem: given a target efficiency `eta`, find the fin size parameter `u`, as in heat sinks, HVAC and electronics cooling. Standard practice relies on charts or iteration, and no explicit inverse is in standard use.

This note gives an explicit formula valid over the whole range `0 < eta < 1`:

`u_hat = sqrt(3(1-eta)) R(1-eta)/eta`,

where `R` is a degree-5/5 Chebyshev rational function with exact endpoints `R(0) = 1` and `R(1) = 1/sqrt(3)`, so both asymptotic limits are exact. The maximum relative error is `4.91e-7` on a dense grid, bounded by `4.95e-7` via a grid-plus-Lipschitz argument; a compact degree-4/4 variant gives `9.7e-6`. Simpler candidates are far less accurate, from 0.91% for a cubic to 73% for the bare backbone. A single Newton step improves the result to `4.1e-10`, with no iteration or hyperbolic functions required for the formula itself.

Limitations: the literature and web search was not exhaustive, and the error bound is numerical rather than interval-arithmetic. AI assistance (Muse, Meta) was substantial; the author directed the work and is responsible for it.

## Files

- `fin-efficiency-inverse.pdf` — the preprint.
- `fin-efficiency-inverse.zip` — supplementary files.
- `CITATION.cff` — citation metadata.

## Keywords

fin efficiency; extended surface; heat sink; inverse function; rational approximation; heat transfer

## License

Creative Commons Attribution 4.0 International (CC BY 4.0).
