---
title: Instrumentation & Methods
summary: The terahertz STM system, sample fabrication and analysis tools available in the group.
date: 2026-11-29
type: page
show_date: false
---

This page describes what is available in the laboratory, for colleagues
considering a collaboration or a sample exchange.

## Terahertz STM system

| | |
|---|---|
| Microscope | UNISOKU USM1400, optical access to the tunnel junction |
| Controller | RHK R10 |
| Temperature | Liquid nitrogen |
| Vibration isolation | Active isolation table; microscope housed in an acoustic enclosure |
| Tip–sample viewing | CCD camera with zoom optics through a viewport |
| Tips | Electrochemically etched tungsten (0.3 mm wire) |

## Terahertz generation and detection

| | |
|---|---|
| Driving laser | Coherent Monaco — 1035 nm fundamental, 517 nm second harmonic, ≈300 fs |
| Repetition rate | 50 MHz |
| THz generation | Optical rectification in lithium niobate, tilted-pulse-front scheme |
| Far-field characterisation | Electro-optic sampling with carrier-envelope-phase control |
| Near-field characterisation | Photoemission sampling at the tip, calibrated against the junction *I–V* |
| Pulse pairs | Michelson geometry with motorised delay |
| Intensity control | Wire-grid attenuators on rotation mounts |
| Detection | Lock-in detection of the THz-induced current, acousto-optic modulation |

## Sample fabrication

- Gold-assisted exfoliation for large-area monolayer MoS₂ on gold
- Mechanical exfoliation and stacking of transition metal dichalcogenides,
  including twisted bilayers
- Lithography down to 1 µm minimum linewidth

## Control and analysis software

Instrument control for the terahertz measurements runs from a single
Python application that coordinates the delay stages, the lock-in detection and
the microscope controller. Data analysis is done in Igor Pro, including a
browser for RHK SM4 files developed in the group.
