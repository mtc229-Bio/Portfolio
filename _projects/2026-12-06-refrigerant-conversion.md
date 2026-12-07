---

layout: project
title: Automotive Air-Conditioning System Redesign
description: Thermodynamic performance analysis and refrigerant conversion from R-134a to R-1234yf.
technologies:
  - Thermodynamics
  - Refrigeration Systems
  - Engineering Analysis
  - Component Sizing
featured: true
image: /assets/images/refrigeration-cycle.png
imagealt: Automotive refrigeration cycle schematic
---


## Project Overview

This project investigates the conversion of an automotive vapor-compression refrigeration system from R-134a to R-1234yf while maintaining identical cooling capacity and saturation temperatures.

The objective was to quantify the effects of refrigerant selection on system efficiency, compressor displacement, mass flow rate, and heat rejection.

Completed as part of MAE 2210: Thermodynamics at Cornell University.

## Design Requirements

| Parameter | Design Requirement |
|---|---:|
| Cooling Capacity | 6.50 kW |
| Evaporator Temperature | 5°C |
| Condenser Temperature | 50°C |
| Compressor Isentropic Efficiency | 75% |
| Compressor Inlet | Saturated Vapor |
| Condenser Outlet | Saturated Liquid |

## Methodology

- Determined operating pressures using refrigerant saturation property tables.
- Calculated thermodynamic properties at each state of the vapor-compression cycle.
- Applied compressor isentropic efficiency and steady-state energy balances.
- Interpolated superheated vapor properties to determine compressor discharge conditions.
- Evaluated compressor sizing and system performance relative to the R-134a baseline.

### Additional State Calculations

At the compressor inlet, the saturated vapor properties are:

- Enthalpy: 366.52 kJ/kg
- Entropy: 1.5987 kJ/(kg·K)
- Specific volume: 0.048235 m³/kg

At the condenser outlet, the saturated liquid enthalpy is 269.85 kJ/kg.

The expansion valve is isenthalpic:

h4 = h3 = 269.85 kJ/kg

The expansion valve outlet quality is:

x4 = (h4 - hf)/(hg - hf)

x4 = (269.85 - 206.51)/(366.52 - 206.51)

x4 = 0.39585

The resulting state is a saturated liquid-vapor mixture at 5°C.

## Performance Results

| Parameter | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Cooling Capacity (kW) | 6.50 | 6.50 | 0% |
| Evaporator Pressure (bar abs.) | 3.626 | 3.731 | +2.89% |
| Condenser Pressure (bar abs.) | 13.189 | 13.023 | -1.26% |
| Pressure Ratio | 3.64 | 3.491 | -4.10% |
| Refrigeration Effect (kJ/kg) | 129.20 | 96.67 | -25.18% |
| Mass Flow Rate (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Discharge Enthalpy (kJ/kg) | 286.22 | 395.94 | N/A |
| Compressor Power (kW) | 1.79 | 1.978 | +10.52% |
| Cooling COP | 3.63 | 3.285 | -9.49% |
| Heat Rejection (kW) | 8.29 | 8.478 | +2.27% |
| Inlet Volumetric Flow (m³/h) | 10.19 | 11.676 | +14.58% |
| Expansion Valve Outlet Quality | 0.329 | 0.396 | +6.69 percentage points |
| Relative Compressor Displacement | 1.000 | 1.146 | +14.58% |

Absolute enthalpy values are not compared by percentage because the refrigerant property tables may use different reference states.

## Engineering Discussion

The conversion to R-1234yf successfully maintains the required cooling capacity of 6.50 kW. However, the reduction in refrigeration effect requires a 33.65% increase in refrigerant mass flow rate.

The compressor inlet volumetric flow rate increases by 14.58%. Assuming constant rotational speed and volumetric efficiency, compressor displacement must therefore increase by approximately 14.6% to maintain the original cooling capacity.

Despite a lower compressor pressure ratio, compressor power increases by 10.52%, reducing the cooling coefficient of performance by 9.49%. The condenser must also reject approximately 2.27% more heat.

The expansion valve may require resizing or recalibration to accommodate the increased mass flow rate, different pressure conditions, and refrigerant-specific properties. The compressor and condenser should also be evaluated against the revised operating requirements.

These results demonstrate that refrigerant conversion is not necessarily a direct substitution and may require changes to component sizing and system design.

## Limitations

This analysis assumes steady-state operation, fixed evaporator and condenser temperatures, negligible pressure losses, constant compressor isentropic efficiency, zero suction superheat, and zero liquid subcooling.

Actual automotive air-conditioning systems may require additional analysis of compressor performance maps, heat exchanger sizing, ambient operating conditions, and refrigerant-specific component compatibility.

The results represent a simplified thermodynamic comparison rather than experimental validation of a redesigned system.

## Supporting Engineering Calculations

[View Full Engineering Analysis (PDF)]({{ '/assets/documents/Automotive_Refrigeration_Analysis.pdf' | relative_url }})

## References

- MAE 2210 Homework #11: Automobile Air-Conditioning System.
- MAE 2210 R-1234yf Saturation Property Tables.
- Chemours Opteon YF Superheated Vapor Property Tables, supplied in MAE 2210 textbook format.
