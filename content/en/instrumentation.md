---
title: Instrumentation & Methods
summary: The lightwave-driven STM system and the analysis tools available in the group.
date: 2026-12-05
type: page
show_date: false
---

This page describes what is available in the laboratory, for colleagues
considering a collaboration or a sample exchange.

<style>
.lab-gallery{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:1.25rem;margin:1.75rem 0;}
.lab-gallery figure{margin:0;}
.lab-gallery img{width:100%;height:230px;object-fit:cover;border-radius:.5rem;display:block;}
.lab-gallery figcaption{margin-top:.5rem;font-size:.875rem;line-height:1.45;opacity:.78;}
@media (max-width:640px){.lab-gallery img{height:200px;}}
</style>

<div class="lab-gallery">
  <figure>
    <img src="/img/instr-stm-system.jpg" loading="lazy"
         alt="Ultra-high-vacuum chambers of the scanning tunneling microscope on an active isolation table inside an acoustic enclosure">
    <figcaption>The UNISOKU USM1400: preparation and microscope chambers on an active isolation table, inside an acoustic enclosure.</figcaption>
  </figure>
  <figure>
    <img src="/img/instr-stm-head.jpg" loading="lazy"
         alt="Close-up of the scanning tunneling microscope head, carrying two pairs of lens stages">
    <figcaption>The microscope head, with optical access to the tunnel junction. It carries two pairs of lens stages and an <em>f</em> = 30 mm Tsurupica lens mount.</figcaption>
  </figure>
  <figure>
    <img src="/img/instr-thz-optics.jpg" loading="lazy"
         alt="Terahertz optics in a purged enclosure alongside the microscope cryostat">
    <figcaption>Terahertz optics coupled to the microscope. Measurements run from 80 K to room temperature.</figcaption>
  </figure>
  <figure>
    <img src="/img/instr-laser.jpg" loading="lazy"
         alt="Coherent Monaco femtosecond laser on the optical table">
    <figcaption>The driving laser: a Coherent Monaco at 1035 nm, feeding both terahertz generation and the pump arm.</figcaption>
  </figure>
</div>

## Lightwave-driven STM system

| | |
|---|---|
| Microscope | UNISOKU USM1400, optical access to the tunnel junction |
| Controller | RHK R10 |
| Temperature | 80 K – 300 K |
| Vibration isolation | Active isolation table; microscope housed in an acoustic enclosure |
| Optics at the head | Two pairs of lens stages; *f* = 30 mm Tsurupica lens mount |

## Terahertz generation and detection

| | |
|---|---|
| Driving laser | Coherent Monaco — 1035 nm fundamental, 517 nm second harmonic, ≈300 fs |
| Repetition rate | 10 kHz – 50 MHz |
| THz generation | Optical rectification in lithium niobate, tilted-pulse-front scheme |
| Detection | Lock-in detection of the driven current, acousto-optic modulation |

## Control and analysis software

Instrument control for the time-resolved measurements runs from a single
Python application that coordinates the delay stages, the lock-in detection and
the microscope controller. Data analysis is done in Igor Pro, including a
browser for RHK SM4 files developed in the group.
