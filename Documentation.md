# How to use

Once everything is properly installed (see [**`README`**](https://github.com/weber1158/StokesSimulator)), you can open the Stokes' Law simulation GUI by executing the following in the MATLAB Command Window:

```matlab
>> StokesSimulator
```

After a few seconds, the app should open in a separate window. The `v1.0` interface looks like this:

<img width="665" height="516" alt="image" src="https://github.com/user-attachments/assets/665a4a64-9a6c-4a53-a2df-e0e617a3759f" />

### The Interface
The `StokesSimulator` app has **four** interactive components.

#### Components
1. Upon startup, the **UIAxes component** will plot the particles' settling velocities using the default model input parameters. Just like a normal MATLAB figure, you can mouse over the chart and a set of interactive tools will appear above the plot in the top-right corner. You can use these tools to zoom, pan, copy, and brush the data. You can also mouse over the individual data points to see the corresponding x- and y-coordinates. 

2. You can move the **Elevation slider** to adjust the height above ground level. Earth's atmosphere becomes thinner at higher altitudes, and so by increasing the starting elevation the settling velocities of the particles will also increase (because less air = less air resistance).

3. By default, the **Mineralogy dropdown** sets the density of the particles to 2700 kg/m^3, or the average density of the continental crust. You can select a specific mineral species by clicking the dropdown and choosing from a list of 13 minerals.

4. Stokes' Law assumes that particles are spherical, and so by default the **Aspect Ratio slider** is set to 1. However, you can increase the elongation of the particles by moving the slider. This will apply a correction factor to the values modeled using Stokes' Law. Increasing the aspect ratio of the particles increases their drag coefficients; in consequence, their settling velocities decrease.


# How does the app work?
### What's going on in the backend?
#### Stokes' Law
The physical equations behind the model are relatively simple. Stokes' Law is defined as:

```tex
V_p = (2/9) * (r^2 * (rho_p - rho_f) * 9.81) / mu_f
```

where `V_p` is the settling velocity of a particle, `r` is the radius the particle, `rho_p` is the density of the particle, `rho_f` is the density of the fluid medium, and `mu_f` is the dynamic viscosity of the fluid.

#### Particle Size
The `StokesSimulator` app evaluates the settling velocities of particles with diameters ranging from 0.63 microns to 16.00 microns. 

#### Air Density and Dynamic Viscosity

In order to calculate `rho_f` and `mu_f` for the fluid, the `StokesSimulator` app uses air density and air viscosity data from [Engineering Toolbox](https://www.engineeringtoolbox.com/standard-atmosphere-d_604.html). Because Engineering Toolbox only provides data in 1000-meter intervals, we have to interpolation for the remaining air density and air viscosity values. In the model backend, this is accomplished by fitting simple, second-order polynomials to the fluid data:

<img width="800" height="360" alt="air_density_viscosity" src="https://github.com/user-attachments/assets/d87102e7-b71f-4e5d-bd32-ddd87895d199" />

#### Particle Density

The value for `rho_p` (the density of the particles) is a determined by mineralogy. The mineral densities used in the `StokesSimulator` app are from [Gonçalves Ageitos et al. (2023)](https://doi.org/10.5194/acp-23-8623-2023):

| **Mineral** | **Density (kg/m^3)** |
| --- | :---: |
| Quartz | 2670 |
| Calcite | 2710 |
| Feldspars | 2680 |
| Gypsum | 2308 |
| Illite | 2570 |
| Kaolinite | 2630 |
| Smectite | 2570 |
| Vermiculite | 2300 |
| Chlorite | 2420 |
| Mica | 2810 |
| Iron oxides | 4770 |
| Hematite | 5210 |
| Goethite | 4180 |

#### Aspect Ratio Correction
Stokes' Law assumes that the particles are perfectly spherical. In reality, this is rarely true. According to [Ginoux (2003)](https://doi.org/10.1029/2002JD002516), increasing the aspect ratio of a particle decreases its settling velocity. A correction factor (`du`) for calculating the relative reduction in settling velocity (`Vp`) was derived as:

```tex
du ~ a0 * exp(-(z^2)/2) + a3 + a4*x + a5*x^2
```

where `z = (x - a1)/a2` and `x = log10(2r)` (recall that `r` is the radius of the particle). The formula is constrained by six parameters, `a0` through `a5`. Table 2 in Ginoux (2003) defines the values of these parameters for aspect ratios ranging from 2 to 10. The `StokesSimulator` app takes this data and fits polynomial models to each parameter. The resulting model equations are used to estimate `du` for any aspect ratio between 1 (exclusive) and 10 (inclusive). The values for the fitting parameters, and the fifth-order polynomial model fits, are shown below:

<img width="600" height="600" alt="fitting_parameters" src="https://github.com/user-attachments/assets/302cffc3-ee6d-42f5-b641-127444c04344" />
