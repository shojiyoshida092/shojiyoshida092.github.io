---
title: Research
summary: Lightwave-driven scanning tunneling microscopy, and the electronic structure of two-dimensional materials.
date: 2026-12-05
type: page
show_date: false
---

## Lightwave-driven scanning tunneling microscopy

Scanning tunneling microscopy (STM) resolves individual atoms and, through
tunneling spectroscopy, the local density of states. Its time resolution,
however, is set by the measurement circuit: the preamplifier that reads a
sub-nanoampere tunnel current has a bandwidth of only a few kilohertz, so
everything faster is averaged away — many orders of magnitude slower than the
carrier and lattice dynamics that govern how a material responds to excitation.

Advances in nonlinear optics and ultrashort-pulse lasers now make it possible to
generate *sub-cycle* pulses — pulses shorter than a single oscillation period of
the field — from the terahertz to the visible. When the carrier-envelope phase
(CEP) of such a pulse is stabilised, the optical field itself can drive electrons
in a solid and steer their motion. Bringing these pulses into an STM junction
gives **lightwave-driven STM (LD-STM)**.

**How the current is driven.** Focused onto the tip, a sub-cycle pulse couples to
the tip through an antenna effect, and the near field at the apex is enhanced by
roughly five orders of magnitude. Field strengths of order 1 V/nm (10 MV/cm) —
what it takes to drive tunneling with the field itself — are therefore reached
without difficulty. The transient voltage adds to the DC bias, and because the
junction's current–voltage characteristic is strongly nonlinear, the induced
current is rectified: it flows preferentially in one direction, and its effective
duration is shorter than that of the voltage transient. Sub-picosecond time
resolution follows from the waveform, not from the circuit.

That same rectification is why the waveform matters. Since the preamplifier
time-averages, a field oscillating symmetrically about zero would very nearly
cancel itself out; a usable signal requires a waveform that is both shorter than
one cycle and strongly unipolar.

In a pump–probe measurement an infrared, visible or terahertz pulse excites the
sample and the driven current probes the excited state that follows. The current
is modulated with an optical chopper and recovered with a lock-in amplifier, and
it carries the same atomic-scale spatial resolution as the steady tunnel current.

**The near field is not the far field.** The waveform that actually appears
across the junction is reshaped by the tip and its surroundings, and it is the
near-field waveform that sets the effective bias and the time resolution. We
measure it rather than infer it, by photoemission sampling: visible and terahertz
pulses are focused on the tip, multiphoton absorption lifts electrons from the
tip metal into vacuum, and the terahertz field modulates the effective barrier
they must cross. Plotting the photoelectron current against the delay between the
two pulses therefore traces out the near-field waveform. The measurement runs in
the same setup as the LD-STM experiment itself, and it has become the standard
way of characterising the tip near field. Combined with a broadband terahertz
waveplate — silicon Fresnel-rhomb quarter- and half-wave plates with wire-grid
polarisers — the CEP of the near field can then be tuned continuously to the
value an experiment needs.

Measurements are performed at liquid-nitrogen temperature, with a time
resolution of a few hundred femtoseconds.

**What this makes visible.** On a C₆₀ film on Au(111), an infrared pump promotes
electrons at the gold Fermi level into the C₆₀ LUMO; setting the CEP so that the
field draws those electrons towards the tip makes the driven current track their
population. Under the tip the electrons decay with a lifetime of 3.8 ps, while
on defect molecules carrying states inside the HOMO–LUMO gap they remain trapped
beyond 40 ps. Recording an image at each delay turns the measurement into a movie
of picosecond electron dynamics in real space.

> [!NOTE]
> A practical consequence for collaborators: because the technique reads out a
> rectified current, it measures the *change* in the junction's transport
> characteristic after excitation. Experiments are therefore best designed around
> systems whose response leaves a signature in the local density of states.

## Electronic structure of two-dimensional materials

Two-dimensional materials are a natural target for a local probe. In a
transition metal dichalcogenide monolayer, a single sulfur vacancy introduces
states in the gap; in a twisted bilayer, the moiré superlattice modulates the
band structure over a few nanometres. Neither is accessible to a
spatially-averaging measurement.

Our main line of work here uses conventional low-temperature STM and scanning
tunneling spectroscopy:

- **Local electronic structure and defect states** in monolayer and few-layer
  transition metal dichalcogenides — WSe₂, MoS₂ and MoTe₂ — on graphite and on
  gold substrates.
- **Twisted bilayers and moiré superlattices**, where spectroscopic maps relate
  the local stacking registry to the modulation of the electronic structure.

Gold-assisted exfoliation in our own laboratory yields large-area monolayer
MoS₂ on gold, giving the clean, extended terraces that spectroscopic mapping
requires. Most of the samples we measure, however, are provided by several
collaborating groups.

**A recent direction.** We have begun applying lightwave-driven STM to these same
systems, with the aim of following carrier and exciton dynamics at atomic
resolution in the moiré potential. This work is in progress and not yet
published; measurements are at an early stage.
