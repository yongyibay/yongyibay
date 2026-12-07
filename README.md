<img src="assets/banner_yongyibay.png" alt="Isosurfaces of vorticity magnitude in a compressible Taylor-Green vortex, coloured by dilatation" width="100%">

### Experience

NBCUniversal · Wells&nbsp;Fargo · USAA · NCSA · Los&nbsp;Alamos&nbsp;National&nbsp;Laboratory · Stanford&nbsp;AI&nbsp;Lab

### Open source

- **PETSc.** Added single-precision support to `PCAMGX`, the NVIDIA AmgX GPU multigrid preconditioner: it selected the double-precision AmgX mode for every build, and configure rejected AmgX with `--with-precision=single` ([petsc/petsc!9911](https://gitlab.com/petsc/petsc/-/merge_requests/9911), merged).
- **SciPy.** Fixed convergence of `scipy.integrate.solve_bvp` for complex-valued problems: the Newton line search measured complex steps with `np.dot` instead of the squared norm ([scipy/scipy#26900](https://github.com/scipy/scipy/pull/26900), merged for SciPy 2.0.0).

### Research

- **LLM and agentic AI science.** Exact results for when RL fine-tuning and extra sampling pay off: the pass@k single-crossing law between base and RL-tuned models ([code](https://github.com/bay-yearick-lab/passk-single-crossing-law)), the modal and correlation ceilings of test-time scaling ([arXiv:2606.28661](https://arxiv.org/abs/2606.28661), [code](https://github.com/bay-yearick-lab/sampling-ceilings)), and GRPO, Dr. GRPO and DAPO as operations on one group-standard-deviation identity ([arXiv:2607.00152](https://arxiv.org/abs/2607.00152), [code](https://github.com/bay-yearick-lab/grpo-standard-deviation-identity)).
- **GPU-native sparse solvers.** Krylov solvers for cut-cell discretizations: polynomial-preserving aggregation keeps cut-cell conditioning within 3.7x (vs 1.8e11), so preconditioned CG converges in every stress case. 14 CUDA kernels ([code](https://github.com/bay-yearick-lab/gpu-cutcell-navier-stokes)); parallel PETSc solver for 3D compressible flow ([code](https://github.com/bay-yearick-lab/petsc-bspline-compressible)).
- **Learned solvers with guarantees.** Machine learning inside the solver without giving up convergence: a learned algebraic multigrid preconditioner whose prolongator keeps an exact partition of unity and whose smoother is SPD for every network output; 45% fewer PCG iterations than same-sparsity smoothed aggregation on unseen cut-cell geometries, with NVIDIA Warp GPU kernels and JAX/PyTorch adjoints ([code](https://github.com/bay-yearick-lab/learned-cutcell-amg)).
- **Mimetic discretizations of partial differential equations.** Summation-by-parts operators on B-spline finite element spaces; mass, momentum and energy conserved to round-off; provably energy-stable wall closures with 76 Lean-checked theorems ([code](https://github.com/bay-yearick-lab/energy-stable-sbp-closures)), closure search ([code](https://github.com/bay-yearick-lab/sbp-closure-optimizer)), periodic exponential B-splines ([code](https://github.com/bay-yearick-lab/high-order-periodic-bspline)) and energy-conserving cut cells ([code](https://github.com/bay-yearick-lab/energy-conserving-cutcell)).
- **Matrix-free methods.** Batched 1D line kernels instead of assembled 3D operators: 16.8M unknowns in 1.98 s with 6.14 KB of operator data ([arXiv:2606.25148](https://arxiv.org/abs/2606.25148), [code](https://github.com/bay-yearick-lab/no-3d-matrices)).
- **Scientific ML.** Conditioning of PINNs and DeepONets ([code](https://github.com/bay-yearick-lab/pinn-boundary-conditioning)), closed-form spline hyperparameter selection ([arXiv:2606.23575](https://arxiv.org/abs/2606.23575), [code](https://github.com/bay-yearick-lab/kore)), automated solver control, hybrid analytic and ML models, automated algorithm selection.

### Selected projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/bay-yearick-lab/learned-cutcell-amg"><img src="assets/card_learned_amg.gif" width="100%" alt="Two-level multigrid hierarchy on a cut-cell mesh with learned prolongation"></a><br>
<a href="https://github.com/bay-yearick-lab/learned-cutcell-amg"><b>learned-cutcell-amg</b></a><br>
Learned algebraic multigrid inside preconditioned CG, SPD by construction: 45% fewer iterations than same-sparsity smoothed aggregation on 25 unseen cut geometries, trained on 24&sup2; grids and run zero-shot at 224&sup2;. NVIDIA Warp GPU kernels, JAX and PyTorch adjoints.
</td>
<td width="50%" valign="top">
<a href="https://github.com/bay-yearick-lab/gpu-cutcell-navier-stokes"><img src="assets/card_tgv.gif" width="100%" alt="Compressible Taylor-Green vortex, vorticity isosurfaces"></a><br>
<a href="https://github.com/bay-yearick-lab/gpu-cutcell-navier-stokes"><b>gpu-cutcell-navier-stokes</b></a><br>
Solves the small-cell problem in cut-cell CFD: preconditioned Krylov solvers converge in every sliver stress case on GPU; skew-symmetric compressible solver (Taylor-Green vortex, 96&sup3;).
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/bay-yearick-lab/high-order-turbulence-dns"><img src="assets/card_channel_volume.gif" width="100%" alt="Vortex cores over near-wall streaks in a compressible turbulent channel"></a><br>
<a href="https://github.com/bay-yearick-lab/high-order-turbulence-dns"><b>high-order-turbulence-dns</b></a><br>
High-order B-spline DNS of compressible turbulence (M = 1.5) with provably stable, boundary-consistent stabilization and automated per-step solver control (JCP 2020).
</td>
<td width="50%" valign="top">
<a href="https://github.com/bay-yearick-lab/energy-stable-sbp-closures"><img src="assets/card_wall_vortex.gif" width="100%" alt="Vortex-wall interaction"></a><br>
<a href="https://github.com/bay-yearick-lab/energy-stable-sbp-closures"><b>energy-stable-sbp-closures</b></a><br>
Provably energy-stable high-order wall closures with inf-sup-stable pressure; 1.6&times;10<sup>5</sup> lower error than the strongest published stable closure.
</td>
</tr>
</table>

Also: [high-order-periodic-bspline](https://github.com/bay-yearick-lab/high-order-periodic-bspline) (periodic B-spline operators, up to 43x more accurate than the spectral-like compact scheme), **[pinn-boundary-conditioning](https://github.com/bay-yearick-lab/pinn-boundary-conditioning)** (conditioning laws for PINNs and DeepONets; hard constraints 9x more accurate, theory within 0.36%), [no-3d-matrices](https://github.com/bay-yearick-lab/no-3d-matrices) (matrix-free batched line solvers), [petsc-bspline-compressible](https://github.com/bay-yearick-lab/petsc-bspline-compressible) (parallel PETSc, GMRES/CG, MPI), [energy-conserving-cutcell](https://github.com/bay-yearick-lab/energy-conserving-cutcell), [sharp-immersed-boundary-projection](https://github.com/bay-yearick-lab/sharp-immersed-boundary-projection), [sbp-closure-optimizer](https://github.com/bay-yearick-lab/sbp-closure-optimizer).

### Publications and software

- Y. Y. Bay, K. A. Yearick. When more sampling hurts: the modal ceiling and correlation ceiling of test-time scaling. [arXiv:2606.28661](https://arxiv.org/abs/2606.28661) (2026) · [code](https://github.com/bay-yearick-lab/sampling-ceilings)
- Y. Y. Bay, K. A. Yearick. GRPO, Dr. GRPO, and DAPO are three operations on one number: the group-standard-deviation identity. [arXiv:2607.00152](https://arxiv.org/abs/2607.00152) (2026) · [code](https://github.com/bay-yearick-lab/grpo-standard-deviation-identity)
- Y. Y. Bay, K. A. Yearick. The single-crossing law: the pass@k crossover in RLVR is a theorem, not a finding. Manuscript · [code](https://github.com/bay-yearick-lab/passk-single-crossing-law)
- Y. Y. Bay et al. Boundary consistent B-spline filtering schemes and application to high fidelity simulations of turbulence. *Journal of Computational Physics* 419 (2020). [doi:10.1016/j.jcp.2020.109680](https://doi.org/10.1016/j.jcp.2020.109680) · [code](https://github.com/bay-yearick-lab/high-order-turbulence-dns)
- Y. Y. Bay, K. A. Yearick. No 3D Matrices: a unified tensor-product view of matrix-free Cartesian PDE solvers. [arXiv:2606.25148](https://arxiv.org/abs/2606.25148) (2026) · [code](https://github.com/bay-yearick-lab/no-3d-matrices)
- Y. Y. Bay, K. A. Yearick. Structure-preserving B-spline cut-cell flow solvers on the GPU. In preparation · [code](https://github.com/bay-yearick-lab/gpu-cutcell-navier-stokes)
- Y. Y. Bay, K. A. Yearick. Energy-stable summation-by-parts closures for clamped B-splines. In preparation · [code](https://github.com/bay-yearick-lab/energy-stable-sbp-closures)
- Y. Y. Bay, K. A. Yearick. Soft boundary conditions in physics-informed neural networks and DeepONets: a penalty-method analysis. In preparation · [code](https://github.com/bay-yearick-lab/pinn-boundary-conditioning)
- Y. Y. Bay, K. A. Yearick. High-order periodic exponential B-spline operators. In preparation · [code](https://github.com/bay-yearick-lab/high-order-periodic-bspline)
- Y. Y. Bay. Energy-conserving cut-cell method for the incompressible Navier-Stokes equations. In preparation · [code](https://github.com/bay-yearick-lab/energy-conserving-cutcell)
- Y. Y. Bay, K. A. Yearick. Solve for the hyperparameter, skip the search: Kolmogorov-optimal scaling laws for spline regression. [arXiv:2606.23575](https://arxiv.org/abs/2606.23575) (2026) · [code](https://github.com/bay-yearick-lab/kore)
- Y. Y. Bay, K. A. Yearick. Machine learning vs deep learning: the generalization problem. [arXiv:2403.01621](https://arxiv.org/abs/2403.01621) (2024)

Also: [learned cut-cell AMG](https://github.com/bay-yearick-lab/learned-cutcell-amg), [parallel PETSc Galerkin solver](https://github.com/bay-yearick-lab/petsc-bspline-compressible), [sharp immersed boundary projection](https://github.com/bay-yearick-lab/sharp-immersed-boundary-projection), [SBP closure optimizer](https://github.com/bay-yearick-lab/sbp-closure-optimizer). Full list on [ORCID](https://orcid.org/0009-0006-6464-5344).

### Patents

New ML methods invented and patented in industry: 4 granted, 4 pending.

1. **Automated model selection.** Diagnostics on each time series select an analytic or ML method, cutting the failure rate from 23% to 5%. [US 2025/0104103](https://patents.google.com/patent/US20250104103A1/en) (pending)
2. **Sequence-aware transfer learning.** Transfer learning from related time series gives accurate cold-start forecasts from 1 day of history. [US 2025/0390800](https://patents.google.com/patent/US20250390800A1/en) (pending)
3. **Hybrid analytic and machine learning models.** Closed-form analytic solutions generate the training data for the ML model. [US 2025/0390898](https://patents.google.com/patent/US20250390898A1/en) (pending)
4. **Robustness evaluation for deployed models.** Statistical and practical significance tests separate real accuracy gaps from noise in speech recognition. [US 11,626,112](https://patents.google.com/patent/US11626112B1/en) (granted)
5. **Automated failure detection and retraining triggers.** A continuation of the first patent: when both tests fire, the system flags the model for retraining or replacement. [US 11,817,098](https://patents.google.com/patent/US11817098B1/en) (granted)
6. **Automated accuracy control.** Error-rate thresholds calibrated against expert rankings grade every transcription as it is produced. [US 11,922,943](https://patents.google.com/patent/US11922943B1/en) (granted)
7. **Learned accuracy categories.** A margin classifier learns category boundaries from limited expert labels. [US 12,308,030](https://patents.google.com/patent/US12308030B2/en) (granted)
8. **Automated correctness monitoring.** Continuous grading of model outputs with alerts when quality degrades. [US 2025/0273215](https://patents.google.com/patent/US20250273215A1/en) (pending)

### Contact

[LinkedIn](https://www.linkedin.com/in/yong-yi-bay) · yongyibay@gmail.com
