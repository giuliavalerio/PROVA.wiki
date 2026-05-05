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

## Surface Fluxes in AEM3D

### Momentum fluxes
| Variable | Formula |
|----------|--------|
| τsx (x-component) | C10 ρ0 Wβ Wx |
| τsy (y-component) | C10 ρ0 Wβ Wy |

### Heat fluxes
| Variable | Formula |
|----------|--------|
| Latent heat flux | L · 0.622 / Patm · CW · u(wind) · ρ(air) · esat · (Rh − 1) |
| Sensible heat flux | CH · cp(air) · ρ(air) · (Tair10 − Twater) |
| Shortwave radiation | Qs · (1 − Rsw) |
| Incoming longwave | ϵair · σ · Tair⁴ · (1 − Rlw) |
| Emitted longwave | ϵwater · σ · Twater⁴ |

### Parameters

| Parameter | Description |
|----------|------------|
| C10 | Bulk wind stress coefficient (wind at 10 m) |
| CW | Bulk transfer coefficient for latent heat |
| CH | Bulk transfer coefficient for sensible heat |
| ρ0 | Reference water density |
| ρ(air) | Air density |
| Patm | Atmospheric pressure |
| Wβ | Wind speed vector |
| u(wind) | Wind speed magnitude |
| L | Latent heat of evaporation |
| cp(air) | Specific heat of air |
| esat | Saturation vapor pressure |
| Rh | Relative humidity |
| Tair10 | Air temperature at 10 m |
| Twater | Water surface temperature |
| Qs | Incoming shortwave radiation |
| C | Cloud cover fraction |
| Rsw | Shortwave reflectivity |
| Rlw | Longwave reflectivity |
| ϵair | Air emissivity |
| ϵwater | Water emissivity |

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

