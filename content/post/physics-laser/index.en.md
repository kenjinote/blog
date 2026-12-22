---
title: "Physics: Principles of Lasers - Stimulated Emission, Population Inversion, and Optical Amplification"
description: "Explore the quantum physics behind lasers: Einstein's three radiative processes, population inversion, optical resonators, rate equations, and ultrashort pulses."
slug: "physics-laser"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
draft: false
categories: ["physics", "science"]
tags: ["laser", "optics", "quantum"]
---

# Physics: Principles of Lasers - Stimulated Emission, Population Inversion, and Optical Amplification

Lasers are used in many areas, including fiber-optic communications, barcode scanning, medicine, materials processing, and LiDAR.

“LASER” is an acronym for “Light Amplification by Stimulated Emission of Radiation.”

This article explains three basic parts of laser operation: stimulated emission, population inversion, and the optical resonator.

## 1. Light and Atoms: Absorption, Spontaneous Emission, and Stimulated Emission

In a 1917 paper, Albert Einstein treated the interaction of radiation with matter and introduced coefficients for absorption, spontaneous emission, and stimulated emission ([paper](https://www.rle.mit.edu/cua_pub/8.421_S16/Papers/Einstein%201917.pdf)). Distinguishing these processes is important for understanding lasers.

### Absorption
When an atom is in a lower energy state ($E_1$), it can absorb light whose energy matches the transition difference $h\nu=E_2-E_1$ and move to the higher state ($E_2$). Here, $h$ is Planck’s constant and $\nu$ is the light frequency.

### Spontaneous Emission
An atom in an excited state can probabilistically transition to a lower energy state without being stimulated by an external light field, emitting light with energy corresponding to the level difference. The emission is not phase-locked to an incident field; its angular and polarization distributions depend on the transition and environment. Spontaneous emission is involved in fluorescence, but sunlight is thermal radiation from hot matter and is not explained simply as spontaneous emission from isolated atoms.

### Stimulated Emission
Stimulated emission is central to laser operation. When light resonant with the transition energy $h\nu=E_2-E_1$ interacts with an atom in the excited state $E_2$, the atom can transition to the lower state $E_1$ and emit light. In the quantum description, this emission adds to the same optical mode as the stimulating field, increasing that mode’s photon occupation. Phase relation, propagation direction, and polarization depend on the field mode and the transition. This process enables optical amplification.

```mermaid
flowchart TD
    A["Atom in excited state"] --> B["Incident light in an optical mode"]
    B --> C["Stimulated emission adds light to the same mode"]
    C --> D["That optical mode is amplified"]
```

## 2. Population Inversion: The Condition for Net Optical Gain

For a laser medium to provide net optical gain, stimulated emission must exceed absorption for the transition being used. At thermal equilibrium, the Boltzmann distribution usually leaves the lower energy level more populated, so absorption dominates. In a simple two-level model with equal level degeneracies, inversion is represented by an upper-level population greater than the lower-level population, $N_2>N_1$. Real laser systems also depend on level degeneracies and transition strengths; the relevant condition is net gain on the laser transition.

### Excitation (Pumping)
To create inversion, energy must be supplied from outside the medium to move it away from thermal equilibrium. This is called pumping. Methods include optical pumping with a lamp or another laser, electrical pumping by discharge or current injection, and chemical pumping using energy from a chemical reaction.

### Three-Level and Four-Level Systems
The ruby laser is a standard three-level example. Atoms are pumped from the ground state to a higher level, then rapidly relax to a metastable upper laser level. The laser transition returns them to the ground state. Because the lower laser level is the ground state, a large fraction of the atoms must be pumped to create inversion.

The Nd:YAG laser is a standard four-level example. Pumped atoms relax to the upper laser level; after the laser transition, atoms quickly leave the lower laser level for the ground state. Because the lower laser level stays sparsely populated, inversion is generally easier to achieve than in a three-level system. A helium-neon laser is also a multilevel system, but it includes energy transfer in collisions from excited helium to neon and is not accurately described as simple direct pumping of neon.

For energy-level examples, see the [University of Arizona laser optics lecture notes](https://wp.optics.arizona.edu/opti544/wp-content/uploads/sites/54/2021/03/OPTI-544-Lecture-Posted-03222021.pdf).

## 3. The Optical Resonator: Feedback and Laser Oscillation

With population inversion, a gain medium can amplify a selected optical mode. Sustained oscillation requires feedback that returns light to the gain medium. Many lasers use an optical resonator formed by two mirrors around the medium, although other designs, such as ring resonators, also exist. One mirror reflects most of the light; an output coupler transmits a portion set by the design. There is no single reflectivity or transmission percentage that applies to all lasers.

1. Pumping creates population inversion, while spontaneous emission and other sources provide initial light in resonator modes.
2. Light traveling in modes supported by the resonator is amplified as it passes through the gain medium.
3. The resonator returns some light through the medium. Oscillation starts when the round-trip gain can overcome the losses; part of the light then leaves through the output coupler.
4. A real laser has finite linewidth and coherence, depending on its resonator, gain medium, losses, and noise. Lasers can operate continuously or in pulses.

### Lasing Threshold and Rate Equations

The lasing threshold is the condition at which gain over one resonator round trip compensates for losses. The time evolution of the populations and optical field is normally described with coupled rate equations, including level populations and the intracavity photon number. As a limited example, a simple two-level model with equal level degeneracies can use the following equation for the upper-level population density:

$$
\frac{dN_2}{dt}=R-\frac{N_2}{\tau}-B\rho(\nu)(N_2-N_1)
$$

Here, $N_2,N_1$ are level population densities, $R$ is the pumping rate per unit volume, $\tau$ is the spontaneous-emission lifetime, $B$ is the Einstein coefficient for stimulated transitions, and $\rho(\nu)$ is the radiation energy density near frequency $\nu$. This is only one equation for the upper-level population. Finding output, turn-on behavior, or relaxation oscillations requires a fuller coupled model that also describes the lower level, intracavity field, and resonator losses.

## 4. Common Properties of Laser Radiation

Laser oscillation results from optical gain by stimulated emission and feedback from an optical resonator. The observed properties depend on the gain medium, resonator, and operating conditions. The following are common tendencies, not ideal properties achieved perfectly by every laser.

1. **Narrow spectral width**: Many lasers have a narrower spectrum than broadband sources because the resonator selects frequencies that are amplified. The actual linewidth depends on the laser and its operating conditions; laser light is not perfectly monochromatic.
2. **Directionality**: A resonator favors light traveling along selected directions, so a laser output is usually a relatively narrow beam. The beam still diverges by a finite angle, which depends on its design and wavelength.
3. **Coherence**: Stimulated emission amplifies light in an optical mode that maintains a phase relationship with the stimulating field. A real laser’s phase correlation is finite in time and distance and is affected by linewidth and noise.
4. **High intensity**: Focusing sufficient optical power into a small spot can produce high intensity. The value depends on output power, spot size, pulse duration, and other operating conditions; it is not the same for every laser.

For an introduction to laser oscillation and directionality, see [OpenStax](https://openstax.org/books/university-physics-volume-3/pages/8-6-lasers) and [Cambridge University Press](https://www.cambridge.org/core/books/abs/principles-of-photonics/laser-oscillation/EAE57C0DF25BCAC5FD21ECF4984F72C9).

## 5. Modern Laser Architectures and Frontiers

Laser systems use different gain media and architectures.

- **Semiconductor lasers (laser diodes)** are compact and widely used in optical communications and CD, DVD, and Blu-ray equipment.
- **Solid-state lasers**, such as Nd:YAG and titanium-sapphire lasers, use a crystal or glass gain medium. Depending on their design, they are used in materials processing, medicine, and research.
- **Fiber lasers** use optical fiber doped with rare-earth elements as the gain medium. They can provide high average power and good beam quality and are used in applications such as industrial materials processing.

Mode locking synchronizes the phases of multiple longitudinal cavity modes and is commonly used to produce ultrashort pulses, especially in the femtosecond ($10^{-15}$ s) range. Attosecond ($10^{-18}$ s) pulses are produced using methods such as high-harmonic generation, where coherent harmonics combine into an ultrashort pulse. The 2023 Nobel Prize in Physics recognized experimental methods for generating attosecond light pulses to study electron dynamics in matter ([Nobel Prize](https://www.nobelprize.org/uploads/2023/10/advanced-physicsprize2023-2.pdf)).

Examples are described by [Cambridge University Press on semiconductor lasers](https://www.cambridge.org/core/books/abs/lasers-and-electrooptics/semiconductor-lasers/EAA0554B0EF2F6C4607891E1A8FB8D95), the [Boston University laser safety manual](https://www.bu.edu/research/files/2017/03/BU-BMC-Laser-Safety-Manual-Rev3-V3-2016-10-13-reformat-FINAL1.pdf), and [Lawrence Livermore National Laboratory on fiber lasers](https://lmf.llnl.gov/science/expanding-photonics-frontiers/fiber-lasers).

## Conclusion

In 1917, Einstein’s quantum theory of radiation treated stimulated emission, a process later used in lasers. In May 1960, Theodore Maiman and his colleagues demonstrated the first working laser, using ruby as the gain medium. Lasers combine optical gain, population inversion, and feedback, and their properties depend on their design. They are now used in communications, measurement, research, manufacturing, and medicine ([Einstein’s 1917 paper](https://www.rle.mit.edu/cua_pub/8.421_S16/Papers/Einstein%201917.pdf); [HRL Laboratories’ history of the first laser](https://www.hrl.com/lasers/lsr_laser.html)).
