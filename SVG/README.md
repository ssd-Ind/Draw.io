# SVG & Vector Graphics Collection

This folder contains high-resolution Scalable Vector Graphics (`.svg`) and Enhanced Metafiles (`.emf`) for analog, mixed-signal, and system-level IC design diagrams, schematics, frequency responses, and test architectures.

---

## Asset Catalog

### 1. High-Speed SerDes & Equalization (CTLE)

| File | Type | Description |
| :--- | :---: | :--- |
| [`CTLE.svg`](./CTLE.svg) | SVG | Continuous-Time Linear Equalizer (CTLE) transfer characteristics and frequency response curves. |
| [`CTLE_sch.svg`](./CTLE_sch.svg) | SVG | Transistor-level schematic of differential CTLE with tunable capacitive and resistive source degeneration. |
| [`Channel+CTLE_response.svg`](./Channel+CTLE_response.svg) | SVG | Frequency response comparison: Channel Loss + CTLE Peaking vs. Combined Equalized Response. |
| [`peaking_plot.svg`](./peaking_plot.svg) | SVG | Frequency peaking / high-frequency boost curves across multiple tuning settings. |
| [`Closed_EYE.svg`](./Closed_EYE.svg) | SVG | Degraded high-speed Eye diagram with Inter-Symbol Interference (ISI) jitter before equalization. |
| [`Eye_Open.svg`](./Eye_Open.svg) | SVG | Restored, wide-open Eye diagram demonstrating timing and voltage margins after equalization. |

---

### 2. Power Management & Reference Generators

| File | Type | Description |
| :--- | :---: | :--- |
| [`LDO.svg`](./LDO.svg) | SVG | Low-Dropout Voltage Regulator (LDO) architecture with error amplifier, pass transistor, and feedback divider. |
| [`IREF_Bias.svg`](./IREF_Bias.svg) / [`IREF_Bias.emf`](./IREF_Bias.emf) | SVG / EMF | Precision reference current ($I_{\text{REF}}$) bias generation circuit schematic. |
| [`Delta_VBE.svg`](./Delta_VBE.svg) / [`Delta_VBE.emf`](./Delta_VBE.emf) | SVG / EMF | Proportional to Absolute Temperature (PTAT) $\Delta V_{BE}$ bandgap reference core diagram. |

---

### 3. Data Converters (ADC) & Signal Processing

| File | Type | Description |
| :--- | :---: | :--- |
| [`Test_ADC_Diagram.drawio.svg`](./Test_ADC_Diagram.drawio.svg) | SVG | Complete test ADC architecture diagram exported from Draw.io. |
| [`TestADC_V2I.svg`](./TestADC_V2I.svg) | SVG | Voltage-to-Current ($V\text{-to-}I$) converter circuit for ADC input stages. |
| [`TestADC_Current_Error.svg`](./TestADC_Current_Error.svg) | SVG | Current error transfer characteristics and non-linearity analysis for ADC testing. |
| [`TestADC_Silicon_vs_sim_error_plot.svg`](./TestADC_Silicon_vs_sim_error_plot.svg) | SVG | Measured silicon vs. transistor-level simulation error correlation plot. |
| [`SAD_Architecture.svg`](./SAD_Architecture.svg) | SVG | Sum of Absolute Differences (SAD) / SAR ADC architecture block diagram. |
| [`SAD_Timing_plot.svg`](./SAD_Timing_plot.svg) | SVG | Conversion timing, clock phases, sampling, and decision waveforms for SAD architecture. |
| [`Qadratic_Curve_fitting.svg`](./Qadratic_Curve_fitting.svg) | SVG | Quadratic curve fitting plot for ADC non-linearity correction and calibration. |

---

### 4. BIST, Characterization & Templates

| File | Type | Description |
| :--- | :---: | :--- |
| [`TMU_BIST.svg`](./TMU_BIST.svg) / [`TMU_BIST.emf`](./TMU_BIST.emf) | SVG / EMF | Time Measurement Unit (TMU) Built-In Self-Test (BIST) hardware architecture. |
| [`Opamp_AC_Param.svg`](./Opamp_AC_Param.svg) | SVG | Operational Amplifier AC small-signal parameter definitions (Gain, UGBW, Phase Margin, PM/GM). |
| [`circuitikz_1mm_grid.svg`](./circuitikz_1mm_grid.svg) | SVG | 1mm precision alignment grid template for CircuiTikZ and schematic vector drawings. |

---

## Usage Guidelines

- **Web / Markdown**: Direct inclusion via `![Diagram Name](./SVG/filename.svg)`.
- **Vector Quality**: All SVG files are scalable without loss of resolution, ideal for publications, presentations, and technical documentation.
- **Draw.io Editing**: Files containing `.drawio.svg` can be opened directly in [Draw.io / diagrams.net](https://app.diagrams.net) to edit embedded XML diagram layers.
