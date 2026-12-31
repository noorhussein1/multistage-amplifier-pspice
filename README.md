# Three-Stage NMOS Amplifier: 44 dB Band-Pass Design

Design and PSpice simulation of a three-stage amplifier with a differential input and single-ended output, built to a given gain, bandwidth, roll-off, output resistance and power specification.

Course project (Analog Electronic Circuits), Electrical Engineering, Tel Aviv University. Done in a team of two.

## Goal

Meet all the target specifications using NMOS transistors, resistors and capacitors, and confirm the hand analysis in simulation.

## Tools

- OrCAD Capture / PSpice (operating point and AC analysis)
- MOSFET parameters: k = 1 mA/V² (ID = k(VGS - VTH)²), VTH = 0.5 V, λ = 0; VDD = 5 V

## Architecture

1. **Differential pair** biased by an NMOS current mirror (202.5 µA tail current), single-ended output
2. **Common-source stage** with source degeneration; its load capacitor sets the upper cutoff
3. **Common-source output stage** with source degeneration; its 11 kΩ load sets the output resistance

Input coupling and bypass capacitors set the lower cutoff.

## Results

| Specification | Target | Achieved | Source |
|---|---|---|---|
| Mid-band gain | 44 dB | 44.09 dB | Simulation |
| Lower cutoff | 10 kHz | 9.98 kHz | Simulation |
| Upper cutoff | 1 MHz | 955 kHz | Simulation |
| Low-frequency slope | +20 dB/dec | +19.97 dB/dec | Simulation |
| High-frequency slope | -40 dB/dec | -39.3 dB/dec | Simulation |
| Output resistance | 11 kΩ | 11 kΩ | Hand analysis (λ = 0) |
| Power consumption | < 100 mW | 4.215 mW | Simulation |

### Gain per stage

| Stage | Hand calculation | Simulation |
|---|---|---|
| Differential pair | 21.64 dB | 21.63 dB |
| Common source 1 | 18.73 dB | 18.77 dB |
| Common source 2 | 3.76 dB | 3.77 dB |
| **Total** | **44.14 dB** | **44.09 dB** (measured end to end) |

All six transistors were verified to operate in saturation.

## My role

My lab partner and I worked together on all stages: choosing the topology, the DC and small-signal hand analysis, component selection, and the PSpice simulations.
