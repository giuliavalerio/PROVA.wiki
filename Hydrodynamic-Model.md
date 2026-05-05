# AEM3D model

AEM3D (Aquatic Ecosystem Model 3D) is a numerical modeling tool used to simulate hydrodynamic and thermodynamic processes in aquatic systems.
AEM3D can simulate:
- Water velocity and flow
- Temperature and stratification
- Salinity

It accounts for environmental forcing such as:
- Wind
- Surface heating/cooling
- Inflows and outflows

---

## ⚙️ Workflow

Typical simulation workflow:

1. Prepare geometry (`bathymetry.dat`)
2. Define boundary conditions (`bc.dat`)
3. Run pre-processor
4. Configure simulation (`run_aem3d.dat`)
5. Prepare temporal boundary condition files
6. Run AEM3D
7. Post-process results

---

## 🛠️ Pre-Processor

### Input files
- `bathymetry.dat` → geometry and grid
- `bc.dat` → boundary conditions
- `levee.dat` (optional) → barriers
- `update.dat` (optional) → scalar updates

### Output files
- `sparsedata.unf`
- `usedata.unf`

The pre-processor converts 3D spatial data into optimized computational format.

---

## 🌍 Bathymetry

Defines the simulation domain geometry using a 3D Cartesian grid.

### Key concepts
- Grid cells: interior, land, open
- Coordinates: (x, y, z) and (i, j, k)
- Grid spacing: `dx`, `dy`, `dz`

### Key parameters
- `x_rows`, `y_columns`, `z_layers`
- `land_value`
- `open_value`

---

## 🌊 Boundary Conditions

Defined in `bc.dat`.

### Types
- `flow` → inflow/outflow
- `open` → external water body
- `slip` / `land` → wall conditions
- `section` → environmental forcing regions
- `bubbler` → mixing devices

Used to represent:
- Rivers
- Dams
- Wind forcing
- External connections

---

## ▶️ Running AEM3D

Main configuration file:
- `run_aem3d.dat`

Controls:
- Simulation parameters
- Active modules
- Input/output configuration

---

## 🧩 Simulation Modules

Modules can be enabled/disabled.

### Physical processes
- Stratification (temperature, salinity)
- Wind forcing
- Rainfall
- Surface thermodynamics
- Waves

### Hydrodynamics
- Inflow/outflow
- Mixing and turbulence

### Advanced features
- Drifters / particles
- Jets and pumps
- Oxygenators
- Vegetation drag
- Non-hydrostatic simulation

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