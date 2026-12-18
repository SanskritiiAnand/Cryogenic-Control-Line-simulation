# Cryogenic Control Line Simulation

## Introduction
Superconducting quantum processors require carefully engineered microwave control lines to deliver high-fidelity signals from room-temperature electronics (300K)  to qubits operating at millikelvin temperatures. These transmission harnesses must satisfy stringent, competing engineering constraints: 
1. Mandatory line attenuation to suppress high-temperature thermal noise and protect quantum states.
2. Resulting microwave signal-power dissipation and phonon-mediated conductive heat transfer must remain strictly bounded within the finite, highly constrained cooling capacities of a multi-stage dilution refrigerator.

This repository presents an analytical, python-based simulation framework designed for rigorous multi-physics modeling of the thermal, thermodynamic, and microwave behaviour of coaxial control harnesses spanning from room-temperature down to the 10mK mixing chamber.

The simulation integrates three fundamental physical mechanisms:
* Thermal Transport: Conductive heat transfer ($Q_{\text{cond}}$) calculated using temperature-dependent thermal conductivity models integrated numerically across individual coaxial cable segments spanning successive cryogenic stages.
* Microwave Power Dissipation: RF power absorbed and converted into heat ($Q_{\text{RF}}$) at discrete attenuation stages, calculated from incident microwave power, attenuation, and control-signal duty cycle.
* Noise and Signal Integrity: Cascaded thermal noise power spectral density propagation using the Planck-form thermal noise expression, calculation of final transmitted signal power ($P_{\text{sig}}$), and output SNR at the 10mK mixing chamber. The simulation also includes an optional "include_quantum" flag to incorporate the zero-point contribution ((hf/2)) into the modelled noise spectral density.

To evaluate large-scale hardware configurations, the framework performs automated constraint evaluations against established dilution-refrigerator stage cooling budgets (eg.: 1.5W limit at 4K and $15\,\mu\text{W}$ at 10mK) and generates multidimensional parameter-sweep maps. Three commonly used materials in cryogenic coaxial cable construction are considered: Stainless Steel 304 (SS304), Beryllium Copper (BeCu), and superconducting Niobium-Titanium (NbTi). The simulation implements approximate, piecewise temperature-dependent thermal conductivity models for these materials to evaluate and compare consuctive heat loads across cryogenic stages. 
Ultimately, this codebase bridges classical cryogenic electronics theory with a functional system-level computational tool for evaluating cryogenic control-line configurations, examining the trade-off between microwave attenuation, signal integrity, and thermal loading. Its parameter-sweep functionality supports configurable multi-line harness evaluations, including high-density wiring scenarios, while checking calculated thermal loads against predefined stage cooling budgets. 

## Physical Model
### Cryogenic Control-Line Architecture
The simulated control line traverses a multi-stage dilution refrigerator architecture, descending across distinct thermal anchors from room-temperature electronics down to the quantum processor:

|    Cryogenic Stage      |    Temperature (T)    |   Physical Role & Engineering Function    |
|-------------------------|-----------------------|-------------------------------------------|
| Room-Temperature Input  |    300 K              | Microwave signal source (AWG/generators)  | 
|                         |                       | and initial thermal noise baseline.       |
|-------------------------|-----------------------|-------------------------------------------|
| 4K stage                |    4.0 K              | Primary thermal interception anchor;      |
|                         |                       | absorbs bulk conductive loads             |
|                         |                       | ($1.5\text{ W}$ cooling budget) and bulk  |
|                         |                       | RF power dissipation.                     |
|-------------------------|-----------------------|-------------------------------------------|
| Intermediate stage      |    700 mK             | Secondary attenuation stage; provides     |
| (Still)                 |                       | further thermal isolation and noise       |
|                         |                       | suppression.                              |
|-------------------------|-----------------------|-------------------------------------------|
| Intermediate Stage      |    100 mK             | High-attenuation stage for deep thermal   |
| (Cold Plate)            |                       | noise stripping prior to mixing chamber   |
|                         |                       | entry                                     |
|-------------------------|-----------------------|-------------------------------------------|
| Mixing Chamber          |    10 mK              | Final signal delivery stage               |
|                         |                       | ($15\,\mu\text{W}$ cooling budget) housing|
|                         |                       | the quantum device and final output       |
|                         |                       | SNR evaluation                            |
-----------------------------------------------------------------------------------------------

Each stage is parameterized by its absolute temperature, assigned discrete attenuation, and coaxial cable segment dimensions. As input microwave signals propagate downward, power is attenuated sequentially through the cascaded stages. 
To evaluate system performance, the simulation engine decouples and tracks two concurrent physical pathways:
* Thermal Path: Calculates phonon-mediated conductive heat transfer ($Q_{\text{cond}}$) and RF microwave power dissipation ($Q_{\text{RF}}$) deposited at each stage anchor.
* Microwave Path: Propagates signal power ($P_{\text{sig}}$) and cascaded noise power spectral density ($S_{\text{noise}}$) through the attenuator chain.
This architectural separation enables simultaneous evaluation of hardware thermal budget constraints and output signal integrity within a unified computational pipeline.

### Microwave Attenuation
Attenuation specified in decibels is converted into a linnear power-transmission coefficient:
$$\eta = 10^{-\frac{\vert{}A_{\mathrm{dB}}\vert{}}{10}}$$
where $A_{\mathrm{dB}}$: attenuation in decibels
      $\eta$: resulting transmitted power fraction
For a cascaded sequence of $N$ attenuation stages, the total output signal power at the termination of the transmission line is evaluated as:
$$P_{\mathrm{out}} = P_{\mathrm{in}} \prod_{i=1}^{N} \eta_i$$

To interface between standard radio-frequency (RF) power metrics and absolute thermal dissipation calculations, input power specified in decibels-relative-to-one-milliwatt ($\text{dBm}$) is converted into absolute watts via:                                                         $$P_{\mathrm{in}}[\mathrm{W}] = 10^{\frac{P_{\mathrm{in}}[\mathrm{dBm}]}{10}} \times 10^{-3}$$

For parameter-sweep evaluations, the framework distributes the specified total attenuation across the four cryogenic stages using a non-uniform 40:20:20:20 allocation profile (4 K : 700 mK : 100 mK : 10 mK). This allocation places 40% of the total attenuation at the 4 K stage, with the remaining 60% distributed equally across the three lower-temperature stages.
For standard and custom simulations, the default attenuation configuration is independently specified as 10 dB, 10 dB, 10 dB, and 20 dB across the respective stages, giving a total attenuation of 50 dB. Custom simulations allow these individual stage values to be modified.

### Conductive Heat Transfer
Conductive heat transfer through a coaxial cable segment spanning between boundary temperatures $T_{\mathrm{hot}}$ and $T_{\mathrm{cold}}$ is modeled via Fourier's law of thermal conduction:
$$Q_{\mathrm{cond}} = \frac{A}{L} \int_{T_{\mathrm{cold}}}^{T_{\mathrm{hot}}} k(T) \, dT$$
where, A: effective conductor cross-sectional area
       L: physical cable-segment length
       k(T): temperature-dependent thermal conductivity profile.
       $T_{\mathrm{hot}}$: absolute temperature at upper segment boundary
       $T_{\mathrm{cold}}$: absolute temperature at lower segment boundary

For material-based calculations, the thermal conductivity integral is evaluated numerically using NumPy's trapezoidal integration across a refined discretization grid of 200 equally spaced temperature points.
To support simplified preliminary estimations or fallback conditions when a temperature-dependent material fit is omitted, an alternative constant-average-conductivity model is also implemented:
$$Q_{\mathrm{cond}} = k_{\mathrm{avg}} \frac{A}{L} (T_{\mathrm{hot}} - T_{\mathrm{cold}})$$

### RF Dissipation
Microwave power absorbed by an attenuator is modelled as RF thermal dissipation at the corresponding cryogenic stage. The average dissipated power is calculated from the incident microwave power, linear power attenuation coefficient, and control-signal duty cycle:
$$Q_{\mathrm{RF}} = P_{\mathrm{in}} (1 - \eta) D$$
where D represents the control signal duty cycle, constrained within the closed interval $0 \le D \le 1$.
The total thermal load $Q_{\mathrm{total}}$ imposed on each individual cryogenic stage is evaluated as the linear superposition of phono-mediated conduction and active RF dissipation:
$$Q_{\mathrm{total}} = Q_{\mathrm{cond}} + Q_{\mathrm{RF}}$$

The simulation framework computes these thermal components independently for every stage and outputs a granular stage-wise breakdown. This isolation allows researchers to directly analyse and inspect the relative contributions of conductive heat transport versus microwave signal dissipation across the dilution refrigerator stack.

### Cryogenic Thermal Load Model
The commplete cryogenic thermal load model is implemented within src/thermal.py, providing a modular computational structure for stage-wise thermodynamics. The module incorporates:
* Temperature dependent thermal conductivity profiles k(T) for multiple coaxial cable material models.
* High-precision numerical integration of conductive heat transfer ($Q_{\text{cond}}$) via trapezoidal integration.
* An alternative constant-average-conductivity approximation ($k_{\text{avg}}$) for preliminary or fallback estimates.
* Active RF power dissipation calculations ($Q_{\text{RF}}$) governed by incident power, discrete stage attenuation, and signal duty cycles.
* Granular per-stage thermal evaluations that calculate conductive, RF, and total heat loads independently, allowing researchers to inspect the relative contributions of transport versus dissipation across the entire harness.

### Material Dependent Conductivity
Three approximate conductivity models are implemented as piecewise functions of temperature to capture distinct material behaviours across cryogenic thermal regimes:
* Stainless Steel 304: The model uses separate temperature-dependent expressions below 1K, between 1K and 10K, and above 10K
* Beryllium Copper (BeCu): The model uses separate expressions below 4K, between 4K and 20K, and above 20K.
* Niobium-Titanium (NbTi): The model distinguishes temperatures below and above the nominal critical temperature, $$T_c = 9.2\text{ K}$$

Below this critical temperature, a low-temperature power-law fit is applied. Above $T_c$, a distinct power law approximates the normal-state thermal conductivity region.
Note: These are simplified, piecewise conductivity fits utilized to explore material-dependent thermal behavior within the simulation framework. They are not presented or validated as experimental material-property datasets.

## Thermal Noise Spectral Density
The model calculates the thermal noise power spectral density using the Planck-form expression:
$$S_{\mathrm{th}}(f,T) = \frac{hf}{\exp(hf/k_BT)-1}$$
where, $h$: Planck's constant
       $f$: microwave frequency
       $k_B$: Boltzmann's constant
       T: absolute stage temperature
The simulation optionally incorporates the zero-point contribution ((hf/2)) into the modelled noise power spectral density. 
$$S_{\mathrm{model}}(f,T) = S_{\mathrm{th}}(f,T) + \frac{hf}{2}$$
This contribution is controlled by the include_quantum parameter, which is disabled by default and can be enabled during custom simulations and parameter sweeps.

### Cascaded Noise Propagation
Each attenuator is modeled as a thermal element operating at its corresponding stage temperature. The noise power spectral density propagates according to:
$$S_{\mathrm{out}} = \eta S_{\mathrm{in}} + (1 - \eta) S_{\mathrm{th}}(f, T_{\mathrm{stage}})$$
This relation combines the transmitted input noise power spectral density with the thermal noise contribution associated with the attenuator's local thermal environment.
The calculation begins at room temperature (300K) and cascades sequentially through the four cryogenic stages, producing the final accumulated output noise spectral density at the 10mK mixing chamber.

For a specified measurement or control bandwidth B, the integrated output noise power is evaluated as: 
$$P_{\mathrm{noise}} = S_{\mathrm{out}} B$$

### Signal-to-Noise Ratio and Qubit Thermal Metrics
The output signal-to-noise ratio is evaluated using the final transmitted signal power and integrated noise power:
$$\mathrm{SNR}_{\mathrm{linear}} =\frac{P_{\mathrm{signal}}}{P_{\mathrm{noise}}}$$

The corresponding SNR in decibels is calculated as:

$$[\mathrm{SNR}_{\mathrm{linear}} = \frac{P_{\mathrm{signal}}}{P_{\mathrm{noise}}}\]$$

To connect thermal noise performance directly with quantum hardware considerations, the model estimates the thermal photon occupation number $n_{\mathrm{th}}$ at the mixing-chamber temperature:
$$n_{\mathrm{th}} = \frac{1}{\exp(hf/k_B T) - 1}$$
Using this thermal photon occupancy, the simulation computes the corresponding two-level thermal excited-state population $P_1$ for a qubit coupled to the line:
$$P_1 = \frac{n_{\mathrm{th}}}{2n_{\mathrm{th}} + 1}$$

These metrics provide quantitative estimates of the residual thermal environment at the mixing chamber, including the expected thermal photon occupation and equilibrium excited-state population of a two-level system at the specified transition frequency and temperature. They offer useful indicators for assessing the thermal conditions relevant to superconducting-qubit operation.

## Simulation Outputs and Their Interpretation
The simulation produces quantitative estimates of the thermal and microwave performance of a cryogenic control line operating across multiple temperature stages. Its outputs are intended to evaluate the trade-off between microwave signal transmission, thermal loading, and the cooling capacity available at different stages of a dilution refrigerator.

### Stage-wise Thermal Load
For each cryogenic stage, the simulation calculates the conductive heat load and RF dissipation:
* Conductive Heat Load (Q_cond): Estimates heat transferred through the cabels due to the temperature difference between adjacent stages. When a material is selected, its temperature-dependent thermal conductivity is numerically integrated over the corresponding temperature interval.
* RF Dissipation (Q_RF): Estimates the average power dissipated at an attenuator using its power loss and the specified duty cycle.
* Total Thermal Load (Q_Total): Combines the conductive and RF contributions to estimates the total heat load associated with each stage.

The following results were obtained using a custom operating configuration with an input power of 10 dBm, stage attenuations of 8dB, 12dB, 13dB, and 5dB, an 80 MHz bandwidth, and a duty cycle of 0.2. These values are user-specified inputs.
The resulting total thermal loads for the three material models are summarized below:

|Cryogenic Stage |   SS304      |     BeCu      |     NbTi     |
|----------------|--------------|---------------|--------------|
|    4 K         |  30.323 mW   |   42.864 mW   |   12.009 mW  |
|----------------|--------------|---------------|--------------|
|   700 mK       |  303.250 µW  |   308.605 µW  |  297.242 µW  |
|----------------|--------------|---------------|--------------|
|   100 mK       |  19.190 µW   |   19.358 µW   |   18.999 µW  |
|----------------|--------------|---------------|--------------|
|   10 mK        |  689.356 nW  |   692.821 nW  |  685.398 nW  |

The results show that the estimated conductive contribution varies with the selected material model. BeCu produces the highest total thermal load at the 4K stage among the three evaluated materials, while NbTi produces the lowest. The difference between the material models become smaller at the lower-emperature stages for this particular operating configuration.
The RF dissipation values remain identical across the three material models because the input power, attenuation distribution, and duty cycle are held constant. Consequently, the differences in total heat load arise from the material-dependent conductive contribution.

### Microwave Signal and Noise Performance
The simulation tracks the signal as it passes through the successive attenuation stages.
The output includes:
* Output signal power(P_signal): The remaining signal power after the cumulative attenuation across all stages.
* Output noise power(P_noise): The noise power estimated by cascading the thermal noise contributions through the attenuation stages and integrating the resulting noise spectral density over the specified bandwidth.
* Linear SNR(SNR_linear): The ratio of output signal power to output noise power.
* SNR in decibels(SNR_dB): the corresponding signal-to-noise ration expressed on a logarithmic scale.
For the custom operating configuration describede above, the output signal power was approximately 1.585 µW. The calculated noise and SNR values for the two noise-model configurations are summarised below:

| Output Metric | Classical Mode | Zero-Point Contribution Enabled |
|---------------|----------------|---------------------------------|
| Output signal |   1.585 µW     |           1.585 µW              |
| power         |                |                                 |
|---------------|----------------|---------------------------------|
| Noise Power   |   73.674 aW    |           206.195 aW            |
|---------------|----------------|---------------------------------|
| Linear SNR    |   2.151 × 10¹⁰ |           7.686 × 10⁹           |
|---------------|----------------|---------------------------------|
| SNR           |   103.33 dB    |           98.86 dB              |

Enabling the zero-point contribution increases the calculated output noise power and correspondingly reduces the estimated SNR by approximately 4.47dB. The output signal power remains unchanged because the attenuation configuration is identical in both cases.
The material selection does not change the calculated SNR in these simulations because the material-dependent conductivity model affects the conductive thermal-load calculation, whereas the microwave attenuation and cascaded noise calculations use the same operating frequency, stage temperatures, attenuation values, and input parameters.

### Thermal Operation at the Mixing Chamber
At the final temperature stage, the simulation also calculates:
* Thermal photon occupation(n_thermal_10mK): the estimated mean thermal occupation at the specified operating frequency and final-stage temperature.
* Excited-state population(P_excited_10mK): An equilibrium two-level population estimate derived from the thermal occupation.

For the 5GHz operating frequency and 10mK mixing-chamber temperature, the simulation reports:

|               Metric               | Calculated Value |
|------------------------------------|------------------|
| Thermal photon occupation          |  3.7894 × 10⁻¹¹  |
|------------------------------------|------------------|
| Estimated excited-state population |  3.7894 × 10⁻¹¹  |

These values remain unchanged when the zero-point contribution is enabled because the thermal occupation and excited-state population are calculated from the specified frequency and stage temperature rather than the modified noise spectral density.
These quantities provide an indication of the thermal excitation associated with the microwave environment at the mixing chamber. They are not a direct calculation of qubit gate fidelity or decoherence.

### Cooling-Budget Compliance
The simulation evaluates whether the estimated thermal load remains within the assumed cooling-power budget of each refrigerator stage.
For multi-line configurations, the per-line thermal load is multiplied by the specified number of control lines before comparison with the stage cooling budgets.
The constraint evaluation reports:
* whether each stage satisfies its assumed thermal budget.
* the remaining thermal headroom at each stage.
* any stages where the estimated loads exceeds the specified budget.
For the custom SS304 simulation, the terminal report evaluates the thermal constraints using the default harness size of 24 lines. It reports violations at the 100mK and 10mK stages:

| Stage | Aggregate thermal Load | Cooling Budget |
|-------|------------------------|----------------|
| 100mK |        460.551 µW      |      100 µW    |
|-------|------------------------|----------------|
| 10mK  |        16.545 µW       |      15 µW     |

The aggregate load at each stage exceeds its corresponding assumed cooling budget. This demonstrates why evaluating an individual control line alone is insufficient- the combined thermal contribution of multiple lines can exceed the available cooling capacity even when the per-line heat load is comparatively small. 
The constraint evaluation therefore provides a system-level assessment of thermal feasibility under the specified harness configuration.

### Parameter Sweep and Thermal Constraint Mapping
The parameter-sweep module evaluates  the system over a range of input microwave powers and total attenuation values.
The total attenuation is distributed across the four cryogenic stages using a 40:20:20:20 allocation in sweep mode. For each configuration, the simulation evaluates the thermal constraints and output SNR. The resulting thermal constraint maps classify each evaluated configuration as either a safe operating region or a thermal-budget violation.

The accompanying comparison evaluates three material models- Stainless Steel 304, Beryllium Copper, and Niobium-Titanium, using a 70-line harness.

The maps show distinct material-dependent operating regions:
* Stainless Steel 304 (SS304): All evaluated configurations fall within the thermal-budget violation region over the displayed sweep.
* Beryllium Copper (BeCu): The evaluated configurations likewise show thermal-budget violations throughout the displayed sweep.
* Niobium-Titanium (NbTi): A safe operating region appears across part of the evaluated parameter space. Lower input powers and higher total attenuation generally correspond  to configurations that satisfy the modeled thermal constraints.

The difference between the three maps reflects the influence of the selected material's thermal conductivity model on the conductive heat load, together with RF dissipation associated with each attenuation configuration. The results indicate that material selection can substantially affect the thermal feasibility of a multi-line control harness.
The parameter sweep therefore provides a visual means of examining how input power, attenuation distribution, and cable material influence the thermal operating limits of a cryogenic control-line system.

## Physical Implications and Applications
Cryogenic microwave control lines are an important part of superconducting quantum-computing architectures. They must deliver microwave signals to the qubits while limiting the amount of heat introduced into the refrigerator's progressively colder stages.
The simulation addresses several physical considerations relevant to this design problem:
* Trade-off between attenuation and signal transmission: Attenuators reduce the propagation of thermal noise from warmer stages towards the mixing chamber. However, attenuation also reduces the available microwave signal power. The resulting signal level must therefore be considered alongside the noise environment at the output.
* Thermal loading across refrigerator stages: Both conductive heat transfer through the cable and RF power dissipation continue to the thermal burden on the refrigerator. Their combined contribution is particularly important at colder stages, where the available cooling power is considerably smaller.
* Material-dependent conductive heat transfer: The thermal conductivity of the cable material varies with temperature. Consequently, material selection influences the estimated conductive heat load across the cryogenic temperature gradient. The implemented material models allow the thermal contribution of Stainless Steel 304, Beryllium Copper, and Niobium-Titanium to be compared within the simulation.
The parameter-sweep results further demonstrate that the choice of material can influence the region of input-power and attenuation configurations that satisfy the assumed cooling budgets.

### Scaling to multi-line quantum-control architectures
A practical quantum processor requires multiple control lines. Even when the thermal load associated with an individual line is relatively small, the aggregate load can become significant as the number of lines increases. The multi-line constraint evaluation provides  a basic way to examine this scaling effect.
Overall, the project provides a computational framework for examining the relationship between microwave attenuation, thermal dissipation, material selection, and cooling-power constraints in cryogenic quantum-control infrastructure.

## Tools and Technologies
* Python: core implementation and simulation workflow
* NumPy: numerical calculations, array operations, and temperature-dependent integration.
* Matplotlib: visualization of simulation and parameter-sweep results
* Seaborn: heatmap visualization
* JSON: export of simulation results

## Project Architecture and Repository Structure
The project is organized into separate modules for microwave attenuation, thermal modeling, noise calculations, simulation orchestration, and parameter sweeps. This modular structure separates the underlying physical calculations from the main simulation workflow and  user interaction.
_________________________________________________________________________

Cryogenic_Control_Line_Constraints_Simulation

├── config.py

├── main.py

├── src/
    
   ├── attenuation.py
    
   ├── gradient.py
    
   ├── simulator.py
    
   ├── snr.py
   
   ├── sweeps.py
    
   └── thermal.py
