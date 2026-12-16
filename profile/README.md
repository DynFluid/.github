<!--
  DynFluid organisation profile README
  Location in the organisation: .github/profile/README.md  (public repository named ".github")
  Images are stored next to this file in profile/assets/.
  TODO before publishing: add a contact e-mail (see TODO below).
-->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/dynfluid-logo-dark.png">
    <img src="assets/dynfluid-logo-transparent.png" alt="DynFluid – Fluid Dynamics Laboratory" width="440">
  </picture>
</p>

<p align="center">
  <b>DynFluid – Fluid Dynamics Laboratory (EA 92)</b><br>
  Joint laboratory of <a href="https://artsetmetiers.fr"><b>ENSAM</b></a> and <a href="https://www.cnam.fr"><b>CNAM</b></a> · Paris, France<br>
  <sub>École nationale supérieure d'arts et métiers · Conservatoire national des arts et métiers</sub>
</p>

<p align="center">
  <a href="https://dynfluid.ensam.eu"><img alt="Website" src="https://img.shields.io/badge/website-dynfluid.ensam.eu-1f5fa8"></a>
<!--   <a href="https://hal.science/DYNFLUID"><img alt="Publications on HAL" src="https://img.shields.io/badge/publications-HAL%20DYNFLUID-0e8a7d"></a>
  <img alt="Open source" src="https://img.shields.io/badge/open%20source-%E2%9D%A4-d46a0c"> -->
</p>

---

## 🌊 About us

DynFluid is a fluid mechanics laboratory working on **aerodynamics, aeroacoustics and fundamental understanding of complex flow dynamics**, with applications in aeronautics, space, ground transport, energy and industrial processes.
<!-- We design original numerical methods to simulate flows and aeroacoustic phenomena and to analyse their instabilities, and we use them in national and international research programmes with many academic and industrial partners. -->

<!-- We have two historical strengths:
- **high-performance numerical methods for compressible flows**;
- **the physical analysis of these flows through modal decompositions and stability theory**, which reduce their apparent complexity and open the way to flow control. -->

This organisation hosts the open-source software developed at DynFluid.

## 🔬 Research themes

| | Theme | What we do |
|:-:|---|---|
| 🔵 | **Compressible flows** | High-fidelity simulation (DNS/LES) of compressible flows: aeroacoustics, shock/boundary-layer interactions, dense gases for organic Rankine cycle (ORC) turbines, hypersonic flows in thermochemical non-equilibrium, acoustic streaming. |
| 🟢 | **Machine learning & uncertainty quantification** | Bayesian uncertainty quantification for industrial turbulence models, data-driven RANS models and model aggregation, sparse and symbolic regression for system identification and reduced-order modelling, reinforcement learning for flow control. |
| 🟣 | **Instabilities, transition & control** | Modal and non-modal stability of complex flows, subcritical transition and turbulent bands, bifurcations of three-dimensional flows, coherent structures in wall-bounded turbulence, flow control. |
| 🟠 | **High-performance computing & numerical methods** | Cross-cutting theme: the laboratory's shared numerical tools (high-order solvers, lattice Boltzmann methods, Krylov methods, GPU porting) and computing resources. |

## 🛠️ Featured open-source software

<table>
  <tr>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/dNamiLab/dNami">dNami</a></h3>
      <p><img alt="Python" src="https://img.shields.io/badge/-Python-3776ab"> <img alt="Fortran" src="https://img.shields.io/badge/-Fortran-734f96"> <img alt="MPI" src="https://img.shields.io/badge/-MPI-555"></p>
      <p>A framework for solving <b>systems of balance laws</b> ∂<sub>t</sub><b>q</b> = <i>f</i>(<b>q</b>) with explicit schemes on structured meshes. You write the equations in a readable Python syntax. dNami turns them into optimised Fortran (MPI, loop unrolling, cache blocking) that can be called from Python. The same code runs from a workstation to national supercomputers.</p>
      <p><i>Example use:</i> coupled ocean–atmosphere waves after the 2022 Hunga Tonga eruption.<br>
      📖 <a href="https://dnami.readthedocs.io">Documentation</a> · developed with OIST (Japan)</p>
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/nekStab/LightKrylov">LightKrylov</a></h3>
      <p><img alt="Fortran" src="https://img.shields.io/badge/-Modern%20Fortran-734f96"> <img alt="License" src="https://img.shields.io/badge/license-BSD--3-blue"> <img alt="JOSS" src="https://img.shields.io/badge/JOSS-10.21105%2Fjoss.09623-f5a623"></p>
      <p>Lightweight, <b>matrix-free Krylov methods</b> in modern Fortran, for large problems where the operator is only known through a matrix–vector product. It offers Arnoldi, Lanczos and bidiagonalisation factorisations; eigenvalue and singular-value solvers (<code>eigs</code>, <code>eighs</code>, <code>svds</code>); linear solvers (<code>gmres</code>, <code>cg</code>); and a Newton–Krylov solver. Vectors and operators can be real or complex, in single or double precision.</p>
      <p><i>Example use:</i> global stability and bifurcation analysis of flows with millions of degrees of freedom.<br>
      📖 <a href="https://nekstab.github.io/LightKrylov">Documentation</a></p>
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/DynFluid/LBM">LBM</a></h3>
      <p><img alt="Lattice Boltzmann" src="https://img.shields.io/badge/-Lattice%20Boltzmann-0e8a7d"> <img alt="GPU" src="https://img.shields.io/badge/-GPU-76b900"></p>
      <p>The laboratory's <b>lattice Boltzmann solver</b> for unsteady aerodynamics and aeroacoustics, ported to GPUs. It includes collision models with adaptive relaxation times (low acoustic dissipation with MRT-like stability) and Brinkman penalisation for flows through porous media. It also underpins our work on hybrid lattice Boltzmann / Navier–Stokes coupling.</p>
      <p><i>Current work:</i> compressible lattice Boltzmann methods and wind farms in atmospheric boundary layers.</p>
    </td>
  </tr>
</table>

### Related projects developed with our collaborators

| Project | Description |
|---|---|
| [**nekStab**](https://github.com/nekStab/nekStab) | Open-source toolbox for global stability analysis of steady and time-periodic flows in complex 3D geometries, built on the spectral-element solver Nek5000 (Newton–Krylov, Arnoldi, Floquet, transient growth, adjoint sensitivity). |
| [**neklab**](https://github.com/nekStab/neklab) | Bifurcation and stability analysis toolbox for Nek5000 built on LightKrylov. |
| [**PySINDy**](https://github.com/dynamicslab/pysindy) | Python package for sparse identification of nonlinear dynamical systems from data (co-developed with the University of Washington). |
| [**HydroGym**](https://github.com/dynamicslab/hydrogym) | Solver-independent reinforcement-learning platform for flow control, developed by an international consortium in which DynFluid takes part. |

<!-- ## 📊 DynFluid in numbers (2021 – 2025)

- **80** articles in international peer-reviewed journals
- **17** PhD theses defended, and around **18 PhD students** in the laboratory each year since 2022
- Research carried out on national supercomputers (GENCI) and on the laboratory's own GPU resources -->

## 🤝 Partners

Our work is done with academic partners such as Sorbonne Université (Institut Jean Le Rond d'Alembert), Politecnico di Bari, FH Münster, ONERA, Institut Pprime, PRISME (Univ. Orléans), the University of Washington, OIST, the University of Stuttgart, Unicamp and ITA (Brazil). Industrial partners include Airbus, Safran, ArianeGroup and CNES.

## 💬 Contributing, contact and citation

- **Questions, bugs and ideas** are welcome in the issue tracker of each repository.
- **Contributions:** please read the `CONTRIBUTING.md` of each project before opening a pull request.
- **Citing our software:** each repository has a `CITATION.cff` file or a reference publication. Please cite it if our code is useful in your research.
<!-- - **Contact:** [dynfluid.ensam.eu](https://dynfluid.ensam.eu) (TODO: add a contact e-mail address here) -->
- **Address:** Laboratoire DynFluid, 151 boulevard de l'Hôpital, 75013 Paris, France

---

<p align="center">
  <a href="https://artsetmetiers.fr"><img src="assets/arts-et-metiers-logo.png" alt="ENSAM – École nationale supérieure d'arts et métiers" height="56"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.cnam.fr"><img src="assets/cnam-logo.png" alt="CNAM – Conservatoire national des arts et métiers" height="40"></a>
</p>
