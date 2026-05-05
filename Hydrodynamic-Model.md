# AEM3D model

AEM3D (Aquatic Ecosystem Model 3D) is a numerical modeling tool used to simulate hydrodynamic and thermodynamic processes in aquatic systems. Full documentation is made available at https://www.hydronumerics.com.au/software/aquatic-ecosystem-model-3d 
AEM3D can simulate:
- Water velocity and flow
- Temperature and stratification
- Salinity

It accounts for environmental forcing such as:
- Wind
- Surface heating/cooling
- Inflows and outflows

---

## Energy balance

# Surface Fluxes (AEM3D)

## Momentum fluxes
| Variable | Formula |
|----------|--------|
| τsx (x-component) | C10 ρ0 Wβ Wx |
| τsy (y-component) | C10 ρ0 Wβ Wy |

## Heat fluxes
| Variable | Formula |
|----------|--------|
| Latent heat flux | L · 0.622 / Patm · CW · u(wind) · ρ(air) · esat · (Rh − 1) |
| Sensible heat flux | CH · cp(air) · ρ(air) · (Tair10 − Twater) |

## Radiation
| Variable | Formula |
|----------|--------|
| Shortwave radiation | Qs · (1 − Rsw) |
| Incoming longwave | ϵair · σ · Tair⁴ · (1 − Rlw) |
| Emitted longwave | ϵwater · σ · Twater⁴ |

---

## Standard simulation workflow

1. [Prepare the bathymetry file](Prepare-bathymetry)
2. [Define the boundary conditions](Define-BC)
3. Run the pre-processor, which generates `sparsedata.unf` and `usedata.unf`
4. [Set up the simulation](set-up) by configuring `run_aem3d.dat`
5. [Prepare the boundary condition files](Define-BC-files)
6. [Prepare the initial condition files](Define-INI-files)
7. [Define the outputs](Define-OUT-files)
8. Run `aem3d.exe`
9. Post-process output files


---

## 🧪 Initialization

Initial conditions can be defined as:

- Uniform values
- Vertical profiles
- Horizontal fields
- Custom user subroutines

---

## 📥 Input Files

AEM3D uses multiple input types:
- Geometry (pre-processor output)
- Initial conditions
- Temporal boundary conditions
- Configuration files

---

## 📊 Output

Generated outputs include:
- `.unf` binary files
- `.nc` (NetCDF) datasets
- XML-defined outputs

Used for:
- Visualization
- Analysis
- Model validation

---

## 💧 Water Quality Model

Simulates ecological and chemical processes:

- Nutrients (N, P, C)
- Oxygen dynamics
- Sediment interactions
- Phytoplankton and zooplankton
- Organic matter
- Metals and contaminants

---

## 🔗 Related Pages

- [Hydrodynamic Model](Hydrodynamic-Model)
- [Ecological Model](Ecological-Model)
- [Transport Model](Transport-Model)
- [Input Files](Input-Files)
- [Boundary Conditions](Boundary-Conditions)

---

## 🚀 Notes

- Implemented in **Fortran 90**
- Optimized for large-scale simulations
- Supports parallel execution

---

## 📌 Summary

AEM3D provides a flexible, modular framework for simulating aquatic environments:

**Input → Pre-processing → Simulation → Output**

It is suitable for both research and engineering applications.