# InGaAs/InAlAs MQW Fabry–Pérot Laser Simulation

## Overview

This project presents a numerical investigation of the optical confinement, near-field emission, and far-field emission characteristics of an InGaAs/InAlAs multiple-quantum-well (MQW) Fabry–Pérot semiconductor laser designed to operate at 1550 nm.

The simulations investigate the influence of transverse cavity dimensions on optical mode distribution, spatial confinement, and angular beam divergence. The numerical model is implemented in Python using the finite-difference method and spatial Fourier transformation.

## Device Specifications

| Parameter | Value |
|---|---|
| Design wavelength | 1550 nm |
| Substrate | InP (100) |
| Quantum well material | In₀.₅₃Ga₀.₄₇As |
| Barrier material | In₀.₅₂Al₀.₄₈As |
| Number of quantum wells | 13 |
| Quantum well thickness | 9 nm |
| Barrier thickness | 3 nm |
| MQW active region thickness | 153 nm |
| Upper cladding thickness | 1.8 µm |
| Lower cladding thickness | 1.8 µm |
| Fabry–Pérot cavity length | 300 µm |
| Ridge width | 3 µm |
| Temperature | 300 K (nominal) |

## Simulation Objectives

- Calculate the fundamental transverse optical mode.
- Investigate optical confinement within the MQW active region.
- Generate one-dimensional and two-dimensional near-field emission patterns.
- Calculate horizontal and vertical far-field angular divergence.
- Investigate the influence of ridge width and cladding thickness on emission characteristics.
- Estimate the longitudinal mode spacing of the Fabry–Pérot resonator.

## Numerical Methodology

The simulation employs the following numerical techniques:

- Finite-difference discretization of the scalar Helmholtz equation.
- Eigenvalue analysis for determining the fundamental optical mode and effective refractive index.
- Effective index approximation for lateral optical confinement.
- Spatial Fourier transformation of the near-field electric field to obtain far-field angular intensity distributions.
- Full width at half maximum (FWHM) calculations for spatial and angular emission profiles.
- Parametric analysis of ridge width and cladding thickness.

## Simulation Results

The following results were obtained for the proposed 3 µm ridge configuration.

| Parameter | Calculated value |
|---|---:|
| Effective refractive index | 3.24852 |
| Lateral optical intensity overlap | 71.42% |
| Vertical quantum well intensity overlap | 21.83% |
| Vertical MQW active region intensity overlap | 28.60% |
| Horizontal near-field FWHM | 3.023 µm |
| Vertical near-field FWHM | 0.378 µm |
| Horizontal far-field divergence | 8.81° |
| Vertical far-field divergence | 47.08° |
| Near-field aspect ratio | 8.00:1 |
| Far-field aspect ratio (vertical/horizontal) | 5.34:1 |
| Longitudinal mode spacing (analytical) | 1.11 nm |

The simulation predicts a horizontally elongated near-field emission pattern and a vertically elongated far-field emission pattern. This behavior results from stronger optical confinement in the vertical direction, producing greater vertical angular divergence.

## Simulation Figures

### Near-Field Emission

Two-dimensional spatial intensity distribution at the emitting facet of the proposed laser.

![Near-Field Emission](figures/Near_Field_3um.png)

### Horizontal and Vertical Far-Field Divergence

Comparison of the normalized angular intensity distributions along the horizontal and vertical directions.

![Far-Field Comparison](figures/Far_Field_Comparison_3um.png)

### Two-Dimensional Far-Field Emission

Angular intensity distribution illustrating the asymmetric emission characteristics of the proposed semiconductor laser.

![Far-Field Emission](figures/Far_Field_3um.png)

## Software and Dependencies

The simulation is implemented using:

- Python 3
- JupyterLab
- NumPy
- SciPy
- Matplotlib
- Pandas

## Running the Simulation

1. Clone or download this repository.
2. Install the required Python dependencies.
3. Launch JupyterLab.
4. Open the simulation notebook.
5. Execute the notebook cells sequentially to reproduce the numerical results and figures.

## Model Assumptions and Limitations

The simulation is based on a scalar optical waveguide model with a separable approximation for vertical and lateral optical confinement.

The assumed refractive indices are 3.6 for InGaAs and 3.2 for InAlAs, with an effective lateral refractive index contrast of 0.005.

The model does not explicitly account for carrier-induced refractive index variations, thermal effects, detailed facet transmission, optical absorption, or higher-order mode competition. The complete contact and substrate layers are not included in the optical model.

The results represent preliminary numerical predictions of fundamental-mode emission characteristics rather than experimentally validated laser performance.

## Author

Graduate Research Project  
M.S. in Semiconductor Manufacturing Engineering  
University of North Texas

## Purpose

This repository accompanies an academic research proposal on the design and numerical investigation of a 1550 nm InGaAs/InAlAs MQW Fabry–Pérot semiconductor laser. The source code and simulation results are provided to support transparency and reproducibility.
