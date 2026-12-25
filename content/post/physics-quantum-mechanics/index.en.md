---
title: "Physics: Foundations of Quantum Mechanics - Schrödinger's Cat and the Double-Slit Experiment"
description: "Explore the profound paradoxes of quantum physics: wave-particle duality, the double-slit experiment, wave function collapse, Schrödinger's cat, quantum entanglement, and quantum computing."
slug: "physics-quantum-mechanics"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
draft: false
categories: ["physics", "science"]
tags: ["Quantum Mechanics", "Physics"]
---

# Physics: Foundations of Quantum Mechanics - Schrödinger's Cat and the Double-Slit Experiment

## 1. Introduction: The Bizarre Microscopic Realm That Defies Intuition

Most phenomena we experience in daily life can be explained with extraordinary precision by classical physics, notably Newtonian mechanics. The parabolic trajectory of a tossed ball, the elliptical orbits of planets around the Sun, and the collision of billiard balls are deterministic: if one knows the initial conditions, every future state can in principle be predicted with absolute certainty.

However, at the beginning of the 20th century, as physicists probed deeper into the microscopic realm of atoms, electrons, and photons, classical mechanics broke down completely. Is light a continuous wave or a discrete stream of particles? Where does an electron actually reside before it is detected? In response to these foundational crises, theoretical physics forged **Quantum Mechanics**.

Quantum mechanics stands as one of the most rigorously tested and triumphant scientific theories in human history. It underpins the semiconductor chips in our smartphones, lasers in telecommunications, MRI scanners in hospitals, and emerging quantum supercomputers. This article explores the core principles of quantum physics through two celebrated paradigms: the **Double-Slit Experiment** and the paradox of **Schrödinger's Cat**.

## 2. The True Nature of Light and Matter: Wave-Particle Duality

One of the most revolutionary concepts in physics is **Wave-Particle Duality**. Classical physics separates localized particles from waves spread through space. Quantum objects are not simply classical particles and waves at once. Depending on the experimental arrangement, detectors register localized events while the distribution of many events can show wave-like interference. “Duality” is shorthand for these different quantum behaviors.

In 1905, Albert Einstein published his **photoelectric effect hypothesis**, proposing that light travels and exchanges energy in discrete packets called **photons** ($E = h\nu$, where $h$ is Planck's constant and $\nu$ is frequency). In 1924, French physicist Louis de Broglie took this symmetry further: if light waves behave as particles, then material particles (like electrons) must possess an associated wavelength:

$$ \lambda = \frac{h}{p} $$

Here $p$ is momentum; for a nonrelativistic particle, $p = mv$. Subsequent diffraction experiments by Davisson and Germer showed that electron beams diffract, confirming de Broglie's matter-wave prediction.

## 3. The Core of Quantum Mystery: The Double-Slit Experiment

The double-slit experiment demonstrates wave-particle duality in its most startling, counterintuitive form. Physicist [Richard Feynman](/p/biography-richard-feynman/) famously declared that the double-slit experiment contains "the only mystery of quantum mechanics."

### The Experimental Setup
1. An electron gun shoots electrons toward a barrier.
2. The barrier contains two narrow, closely spaced vertical slits (Slit A and Slit B).
3. Behind the barrier sits a phosphor detection screen that registers the impact of each arriving electron as a localized flash of light.

### If Electrons Were Purely Classical Particles
If electrons were miniature billiard balls, each would pass through either Slit A or Slit B. The screen would record two distinct vertical bands directly behind the two slits.

### If Electrons Were Purely Classical Waves
If continuous water waves passed through two slits, two semicircular wavefronts would emerge from the slits, spreading out and overlapping. Where wave crest meets crest, constructive interference produces a bright fringe; where crest meets trough, destructive interference cancels out the wave. The screen would display an **interference pattern** with multiple alternating bright and dark fringes.

### The Staggering Experimental Reality
When physicists fired electrons through the slits **one at a time**, each electron produced a discrete, localized detection event. As many events accumulated, their distribution formed an **interference pattern**, as predicted when the quantum amplitudes associated with the two paths are superposed. This result does not by itself establish that each electron followed a classical path through both slits.

### Which-Path Information and Interference
Researchers can place a detector near the slits so that information about which path is available. The physical interaction that records this information reduces or removes interference between the paths. No conscious observer is needed. The broader question of how measurement outcomes arise and should be understood is known as the **Measurement Problem**.

## 4. Quantum Superposition and the Probabilistic Interpretation

When alternatives such as the two paths are not distinguished by a measurement, their quantum amplitudes can be superposed. This is an example of **Quantum Superposition**.

The quantum state is described by a complex **Wave Function ($\Psi$)**. In 1926, Max Born proposed the rule that the absolute square of the wave function gives the **probability density** for position measurements:

$$ P(\mathbf{r}) = |\Psi(\mathbf{r}, t)|^2 $$

For an idealized two-path experiment, the state before a which-path measurement can be represented as a superposition:

$$ |\psi\rangle = \frac{1}{\sqrt{2}} |\text{Slit A}\rangle + \frac{1}{\sqrt{2}} |\text{Slit B}\rangle $$

In textbook treatments, a measurement is often represented by updating the state to match the recorded outcome, sometimes called **wave function collapse**. Whether this update is a physical process or part of an interpretation is disputed. The Born rule supplies outcome probabilities; it does not by itself settle the measurement problem. Einstein famously objected to the probabilistic account, saying: *"God does not play dice with the universe."*

```mermaid
graph TD
    A["Quantum State (Wave Function Psi)"] --> B["Superposition of Multiple Possibilities"]
    B --> C{"Measurement / Observation Event"}
    C -->|recorded outcome| D["Outcome A (Born-rule probability P_A)"]
    C -->|recorded outcome| E["Outcome B (Born-rule probability P_B)"]
```

## 5. The Schrödinger Equation: Governing the Quantum World

To describe how a quantum wave function evolves deterministically over time, Austrian physicist Erwin Schrödinger formulated the central dynamical equation of quantum mechanics in 1926:

$$ i\hbar \frac{\partial}{\partial t} \Psi(\mathbf{r},t) = \hat{H} \Psi(\mathbf{r},t) $$

Where:
- $i$ is the imaginary unit ($\sqrt{-1}$),
- $\hbar = \frac{h}{2\pi}$ is the reduced Planck constant,
- $\Psi(\mathbf{r},t)$ is the time-dependent wave function,
- $\hat{H}$ is the Hamiltonian operator representing the total energy (kinetic + potential) of the system.

Analogous in its role to dynamical laws in classical physics, solving the Schrödinger equation lets physicists calculate quantum states and, for bound systems, discrete energy levels. It underlies much of modern chemistry, solid-state physics, and materials science.

## 6. The Ultimate Paradox: "Schrödinger's Cat"

Interpretations such as the Copenhagen interpretation use state updates to describe measurements in microscopic systems. Schrödinger used his thought experiment to highlight the problem that arises when such descriptions are applied to macroscopic systems.

In 1935, Schrödinger proposed his legendary thought experiment: **Schrödinger's Cat**.

### The Thought Experiment
1. A living cat is placed inside a sealed, opaque steel chamber.
2. Inside the chamber is a radioactive atom, a Geiger counter, a relay-driven hammer, and a sealed glass vial of lethal hydrocyanic gas.
3. Within one hour, the radioactive atom has exactly a 50% quantum probability of decaying, and a 50% probability of remaining intact.
4. If the atom decays, the Geiger counter detects radiation, triggers the hammer, shatters the vial, and kills the cat.
5. If the atom does not decay, no poison is released, and the cat lives.

### The Cat's State Before Opening the Box
The radioactive decay is a quantum event. In a quantum description of the whole setup, the atom can be in a superposition of decayed and undecayed states correlated with the detector and cat:

Because the fate of the cat is mechanically correlated with the quantum state of the atom, the entire system can be represented as an entangled state:

$$ |\Psi_{\text{system}}\rangle = \frac{1}{\sqrt{2}} |\text{Dead Cat}\rangle + \frac{1}{\sqrt{2}} |\text{Living Cat}\rangle $$

The thought experiment highlights the tension in extending a quantum description to a macroscopic system: the states corresponding to a living and a dead cat are correlated with the atom and apparatus. It does not imply that human consciousness is required for a result to occur.

### Meaning and Interpretations
Schrödinger designed this thought experiment not to suggest that zombie cats exist, but to demonstrate the absurdity of applying microscopic Copenhagen rules directly to macroscopic systems. Where does the quantum realm end and the classical realm begin? What defines an "observation"?

**Quantum Decoherence** describes how interactions with the environment suppress observable interference between macroscopically different alternatives. It helps explain why such systems appear classical, but whether decoherence alone explains why a single outcome is observed remains a question of interpretation. The timescale depends on the system and its environment; there is no universal value.

Hugh Everett III proposed the **Many-Worlds Interpretation (MWI)** in 1957. In this interpretation, the universal wave function does not collapse; after measurement, it continues to evolve unitarily into branches correlated with different outcomes. This is one interpretation of quantum mechanics, not an experimentally established unique account.

## 7. Quantum Entanglement: Einstein's "Spooky Action at a Distance"

Another astonishing feature of quantum mechanics is **Quantum Entanglement**. When two particles are generated in an entangled state, their quantum states become inextricably linked, regardless of distance:

$$ |\Phi^+\rangle = \frac{1}{\sqrt{2}} \left( |\uparrow\uparrow\rangle + |\downarrow\downarrow\rangle \right) $$

Measurements on entangled particles show correlations even when the particles are far apart. Individual outcomes are not controllable, and these correlations cannot be used to send information faster than light.

Einstein called these correlations *"spooky action at a distance"* (spukhafte Fernwirkung) and argued that quantum mechanics might be incomplete. Bell showed that theories satisfying specified locality assumptions obey inequalities that quantum mechanics can violate. Experiments testing Bell inequalities, including work recognized by the 2022 Nobel Prize in Physics, rule out local hidden-variable explanations under the experiments' assumptions. They do not enable faster-than-light communication.

## 8. Real-World Applications and the Second Quantum Revolution

Once viewed as metaphysical debates, the bizarre principles of quantum mechanics now power the **Second Quantum Revolution**:

- **Quantum Computing**: Quantum algorithms use interference and entanglement to gain advantages for particular tasks. Shor's algorithm gives a polynomial-time method for factoring, but quantum computers do not simply evaluate every possibility in parallel, and there is no general speedup for all problems. Large-scale fault-tolerant machines remain an engineering challenge.
- **Quantum Key Distribution (QKD)**: Protocols such as BB84 use quantum states to establish shared keys. Eavesdropping can introduce detectable errors, which are assessed statistically. Security depends on the protocol's assumptions, implementation, and authentication of the classical channel; QKD does not make every part of a network invulnerable.
- **Quantum Sensors**: Quantum systems, including nitrogen-vacancy centers in diamond, are used or studied for sensitive measurements of magnetic fields, gravity, and time. Applications such as GPS-independent navigation and non-invasive brain imaging remain areas of research and development.

## 9. Conclusion: An Invitation into the Quantum Realm

Quantum mechanics challenges classical intuition. It predicts localized measurement outcomes alongside interference patterns, raises questions about how measurements should be understood, and predicts correlations between distant entangled particles without allowing faster-than-light communication.

As [Richard Feynman](/p/biography-richard-feynman/) famously remarked: *"I think I can safely say that nobody understands quantum mechanics."* Yet, by formalizing its mathematical equations and verifying them through rigorous experimentation, humanity has unlocked the deepest mechanisms of nature. When we ponder the mystery of the double-slit experiment and the fate of Schrödinger's cat, we gaze into the ultimate fabric of reality.
