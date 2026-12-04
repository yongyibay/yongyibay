<img src="assets/banner_yongyibay.png" alt="Isosurfaces of vorticity magnitude in a compressible Taylor-Green vortex, coloured by dilatation" width="100%">

**Yong Yi Bay, PhD.** I build numerical solvers that learn and run on GPUs: learned multigrid with exact guarantees, differentiable sparse solves, and structure-preserving discretizations that do not fail.

- **[learned-cutcell-amg](https://github.com/bay-yearick-lab/learned-cutcell-amg)**: AI-guided algebraic multigrid, SPD by construction and trained solver-in-the-loop. **45% fewer PCG iterations** than smoothed-aggregation AMG of equal sparsity on 25 unseen cut geometries. NVIDIA Warp, JAX, PyTorch.
- **[gpu-cutcell-navier-stokes](https://github.com/bay-yearick-lab/gpu-cutcell-navier-stokes)**: B-spline cut-cell Navier-Stokes in CUDA and C++17. Polynomial-preserving aggregation keeps mass conditioning **within 3.7×** per degree over 72 cut geometries (up to 1.8×10¹¹ without it). cuBLAS, cuFFT, CuPy.
- **[pinn-boundary-conditioning](https://github.com/bay-yearick-lab/pinn-boundary-conditioning)**: an *a priori* conditioning law for PINN and DeepONet boundary penalties; the hard-constrained fix it motivates is **9–25× more accurate**.
- **[petsc-bspline-compressible](https://github.com/bay-yearick-lab/petsc-bspline-compressible)**: a **12k-line** parallel Fortran + PETSc/MPI 3D compressible-flow solver built at NCSA (GMRES, CG, SuperLU_DIST, FFTW).
- **[no-3d-matrices](https://github.com/bay-yearick-lab/no-3d-matrices)** · **[high-order-turbulence-dns](https://github.com/bay-yearick-lab/high-order-turbulence-dns)**: matrix-free tensor-product solvers, a **16.8M-unknown** 3D Poisson solve in 2 s ([arXiv:2606.25148](https://arxiv.org/abs/2606.25148)); automated per-step solver control, stable where 9 of 10 schemes diverged ([JCP 2020](https://doi.org/10.1016/j.jcp.2020.109680)).

<table>
<tr>
<td width="33%"><a href="https://github.com/bay-yearick-lab/learned-cutcell-amg"><img src="assets/card_learned_amg.gif" width="100%" alt="Two-level multigrid hierarchy on a cut-cell mesh with learned prolongation"></a></td>
<td width="33%"><a href="https://github.com/bay-yearick-lab/gpu-cutcell-navier-stokes"><img src="assets/card_tgv.gif" width="100%" alt="Compressible Taylor-Green vortex, vorticity isosurfaces"></a></td>
<td width="33%"><a href="https://github.com/bay-yearick-lab/high-order-turbulence-dns"><img src="assets/card_channel_volume.gif" width="100%" alt="Vortex cores over near-wall streaks in a compressible turbulent channel"></a></td>
</tr>
</table>

**SciPy 2.0 contributor.** Diagnosed and fixed `integrate.solve_bvp` for complex problems: the damped-Newton step used the bilinear form xᵀx instead of the Hermitian norm xᴴx ([scipy/scipy#26900](https://github.com/scipy/scipy/pull/26900), merged).

**Experience.** Director of Data Science & ML at NBCUniversal (2022–present); previously Wells Fargo, USAA, NCSA (NNSA PSAAP-II exascale center), Los Alamos National Laboratory and Stanford AI Lab. PhD, UIUC (2019).

**Patents.** 8 US patents, 4 granted and 4 pending, on automated model selection, hybrid analytic/ML models and reliability of deployed ML: [11,626,112](https://patents.google.com/patent/US11626112B1/en), [11,817,098](https://patents.google.com/patent/US11817098B1/en), [11,922,943](https://patents.google.com/patent/US11922943B1/en), [12,308,030](https://patents.google.com/patent/US12308030B2/en) (granted); [2025/0104103](https://patents.google.com/patent/US20250104103A1/en), [2025/0390800](https://patents.google.com/patent/US20250390800A1/en), [2025/0390898](https://patents.google.com/patent/US20250390898A1/en), [2025/0273215](https://patents.google.com/patent/US20250273215A1/en) (pending).

Also: learning theory for RL fine-tuning and test-time scaling ([passk-single-crossing-law](https://github.com/bay-yearick-lab/passk-single-crossing-law), [sampling-ceilings](https://github.com/bay-yearick-lab/sampling-ceilings), [grpo-standard-deviation-identity](https://github.com/bay-yearick-lab/grpo-standard-deviation-identity)).

All research code: [bay-yearick-lab](https://github.com/bay-yearick-lab) · [LinkedIn](https://www.linkedin.com/in/yong-yi-bay) · [ORCID](https://orcid.org/0009-0006-6464-5344) · yongyibay@gmail.com
