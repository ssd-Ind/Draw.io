# Project Diagrams & Vector Assets

This repository contains architecture, workflow, schematic, and circuit design diagrams created using [Draw.io (diagrams.net)](https://app.diagrams.net) along with exported Scalable Vector Graphics (`.svg`) and Enhanced Metafiles (`.emf`).

---

## 📁 Repository Structure

```text
draw.io/
├── LDO.drawio                         # Low-Dropout Voltage Regulator diagram
├── SAD_Architecture.svg               # Sum of Absolute Differences architecture
├── TestADC_V2I.svg                    # Test ADC Voltage-to-Current converter
├── Test_ADC_Diagram.drawio            # Test ADC complete block diagram
├── Untitled Diagram.drawio            # Template / draft diagram
├── SVG/                               # High-resolution vector graphics & plots
│   ├── README.md                      # Detailed catalog for all SVG/EMF assets
│   ├── CTLE.svg                       # CTLE frequency response
│   ├── CTLE_sch.svg                   # CTLE transistor schematic
│   ├── Channel+CTLE_response.svg      # Channel + Equalizer composite response
│   ├── Closed_EYE.svg                 # Pre-equalization closed eye diagram
│   ├── Eye_Open.svg                   # Post-equalization open eye diagram
│   ├── Delta_VBE.svg / .emf           # Delta VBE bandgap core
│   ├── IREF_Bias.svg / .emf           # Precision current bias generator
│   ├── LDO.svg                        # LDO architecture schematic
│   ├── Opamp_AC_Param.svg             # Opamp AC small-signal parameters
│   ├── Qadratic_Curve_fitting.svg     # Non-linear curve fitting plot
│   ├── SAD_Architecture.svg           # SAD / SAR architecture
│   ├── SAD_Timing_plot.svg            # Conversion timing waveform
│   ├── TMU_BIST.svg / .emf            # Time Measurement Unit BIST architecture
│   ├── TestADC_Current_Error.svg      # ADC current error curve
│   ├── TestADC_Silicon_vs_sim_error_plot.svg # Silicon vs Sim error correlation
│   ├── TestADC_V2I.svg                # ADC V-to-I converter
│   ├── Test_ADC_Diagram.drawio.svg    # Test ADC Draw.io editable SVG
│   ├── circuitikz_1mm_grid.svg        # 1mm schematic alignment grid
│   └── peaking_plot.svg               # High-frequency peaking curves
└── README.md
```

---

## 📐 Vector Graphics Catalog (`SVG/`)

The [`SVG/`](./SVG) folder hosts publication-ready vector assets for analog and mixed-signal integrated circuit design:

- **SerDes & Equalization**: Continuous-Time Linear Equalizer (CTLE) schematics, peaking curves, channel loss equalization, and Eye diagrams (Open vs. Closed).
- **Power Management & References**: LDO regulators, $I_{\text{REF}}$ current mirrors/biases, and PTAT $\Delta V_{BE}$ bandgap reference circuits.
- **Data Converters & Calibration**: Test ADC architecture, Voltage-to-Current ($V\text{-to-}I$) stages, Silicon vs. Simulation error plots, quadratic calibration curves, and SAD timing diagrams.
- **BIST & Characterization**: Time Measurement Unit (TMU) Built-In Self-Test (BIST) architectures and Op-amp AC small-signal response summaries.

👉 See [`SVG/README.md`](./SVG/README.md) for the detailed asset index and documentation.

---

## 🛠️ Requirements & Tools

To view or edit the diagrams:

- **Web Editor**: [diagrams.net](https://app.diagrams.net)
- **Desktop Application**: [Draw.io Desktop](https://github.com/jgraph/drawio-desktop/releases)
- **Vector Viewers**: Any modern web browser, Inkscape, or Adobe Illustrator

---

## 🚀 Opening & Editing a Diagram

### Using the Web Editor
1. Go to [https://app.diagrams.net](https://app.diagrams.net).
2. Click **Open Existing Diagram**.
3. Select any `.drawio` or `.drawio.svg` file from this repository.
4. Edit and export.

### Using Draw.io Desktop
1. Open Draw.io Desktop.
2. Open the `.drawio` file directly.
3. Save changes.

---

## 📤 Exporting Formats

Draw.io supports exporting to:
- **SVG / PNG / JPEG** (for documentation, web embedding, and presentations)
- **PDF / XML** (for publications and data exchange)

---

## 🤝 Version Control Guidelines

- Keep diagram commits clean and accompanied by clear commit messages.
- Commit exported SVGs alongside diagram source files when visual documentation updates are made.

---

## 📄 License

This repository is maintained for hardware architecture, integrated circuit diagrams, and technical documentation.
