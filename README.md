# Chip Cooling Plate | Computer-Aided Design

Thermal analysis and design improvement of a liquid-cooled copper cold plate for an EV inverter power module (IGBT), done in **ANSYS 2026 R1 Student** for the Computer-Aided Design course, Semester 1, 2026.

## Overview

The cold plate is based on a textbook problem (Incropera, *Fundamentals of Heat and Mass Transfer*, Problem 8.82). It cools **6 silicon chips at 300 W each (1,800 W total)** mounted on DBC substrates. Water at 27 °C flows through the plate.

**Design target:** maximum chip (junction) temperature **≤ 125 °C**, with the same heat load, water flow and a 100 × 100 mm footprint.

<p align="center">
  <img src="image/baseline_layout.png" width="48%">
  <img src="image/layer_stack.png" width="48%">
</p>
<p align="center"><i>Baseline layout (10 straight channels, 6 chips) and the layer stack of one module</i></p>

## Workflow

1. **Model**: built the cold plate and module stack in SpaceClaim / Fusion and ran a Steady-State Thermal analysis.
2. **Verify**: compared ANSYS with hand calculations based on textbook theory (convection in channels plus a thermal resistance network). The ANSYS result fell between the two hand-calculation estimates and was within about 10% of the closer one.
3. **Validate**: ran a mesh convergence study until the result changed by less than 1%.
4. **Improve**: replaced the channels with plate fins. Checked the water-side heat transfer coefficient with **ANSYS Fluent**, then reran the thermal analysis.

## Results

| | Baseline | Plate Fin (improved) |
|---|---|---|
| Max chip temperature | 128.9 °C ❌ | **120.5 °C ✅** |
| Footprint | 100 × 100 × 10 mm | 100 × 100 × 10 mm |
| Heat load / water flow | 6 × 300 W, 27 °C | same |

The plate-fin design lowered the maximum chip temperature by **8.4 °C** and met every design criterion without changing the plate size or the water flow rate.

<p align="center">
  <img src="image/plate_fin_section.png" width="80%">
</p>
<p align="center"><i>Cross-section of the improved cold plate with 23 plate fins</i></p>

<p align="center">
  <img src="image/baseline_temperature.png" width="48%">
  <img src="image/plate_fin_temperature.png" width="48%">
</p>
<p align="center"><i>Temperature distribution: baseline (left) and plate-fin design (right)</i></p>

## Files

| File | Description |
|---|---|
| `Preliminary_Report_Baseline_v2.docx` | Full report (baseline, verification, validation and improvement) |
| `Improvement_plate_fin.docx` | Improvement part of the report (Sections 6–7) |
| `cool_plate.rar` | ANSYS project archive |
| `image/` | Figures used in this README |
