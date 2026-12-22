---
title: "The Wonder of Physics: How LEDs Work, Why They Shine, and the Miracle of Blue LED Development"
description: "The physics of LED light emission and the history of the blue LED, a breakthrough recognized with the Nobel Prize."
slug: "physics-led-mechanism"
date: "2026-09-23T02:00:00+09:00"
image: eyecatch.jpg
categories:
    - "science"
    - "physics"
tags:
    - "physics"
    - "led"
    - "semiconductor"
    - "nobel-prize"
---

## Introduction

LEDs (light-emitting diodes) have become essential to modern life. They shine in traffic signals and lighting fixtures, as well as in smartphone and television displays. Until a few decades ago, incandescent bulbs and fluorescent lamps were the main forms of lighting, but the arrival of LEDs brought a dramatic shift. Why can such a small semiconductor chip emit light so brightly and efficiently?

This article explains how LEDs emit light from a physics perspective. It also explores the remarkable development of the blue LED, once considered impossible to achieve in the 20th century, and the work of the Japanese researchers who contributed to it.

## 1. What Is an LED? The Key Difference from Incandescent Bulbs and Fluorescent Lamps

First, let us look at how an LED (light-emitting diode) differs from earlier light-emitting devices.

### How an Incandescent Bulb Works: Thermal Radiation

An incandescent bulb, made practical by Edison, sends current through a filament such as tungsten and heats it to about 3,000 degrees through Joule heating. The hot filament emits light by a process called thermal radiation (blackbody radiation). Its light has a warm quality, but more than 90% of the electrical energy escapes as heat, making it very inefficient.

### How a Fluorescent Lamp Works: Discharge and Fluorescence

A fluorescent lamp contains mercury vapor in a glass tube. Applying a high voltage between its electrodes creates an electrical discharge. This excites mercury atoms, which emit ultraviolet light. A fluorescent coating inside the tube absorbs the ultraviolet light and converts it into visible light. This is a two-stage process. Fluorescent lamps are more efficient than incandescent bulbs, but they use toxic mercury, can take time to light up, and have a relatively limited lifespan.

### How an LED Works: Electroluminescence

An LED uses a phenomenon called electroluminescence (EL). It produces very little heat and converts electrical energy directly into light energy. It has no filament to burn out and uses no mercury. As a result, LEDs can achieve very high energy efficiency and a long service life, typically about 40,000 hours.

## 2. The Heart of an LED: Semiconductor Physics

Understanding how an LED emits light requires some knowledge of semiconductors, a topic in quantum mechanics and solid-state physics.

### What Is a Semiconductor?

Materials can be divided by how easily electricity flows through them: conductors such as metals, insulators such as glass and rubber, and semiconductors, whose properties lie between the two. Common semiconductor materials include silicon (Si) and germanium (Ge). At absolute zero (-273.15°C), these materials do not conduct electricity, but at room temperature or when illuminated, they conduct a small amount.

### Band Theory and the Energy Gap

According to the quantum-mechanical “band theory,” the energy states available to electrons in a crystal form energy bands. The band filled with electrons is called the valence band. The band in which electrons can move freely and carry current is called the conduction band.

The important feature of a semiconductor is the energy gap between these bands, called the band gap or forbidden gap. Electrons cannot occupy energies in this gap. For an electron to jump from the valence band to the conduction band, it must receive at least as much energy as the band gap from an external source.

### P-Type and N-Type Semiconductors

Pure, intrinsic semiconductors do not conduct electricity easily. Their electrical properties can be changed by adding a small amount of an impurity, a process called doping.

- **N-type semiconductor (negative)**: Adding phosphorus or arsenic (group 15) to silicon (group 14) leaves one extra electron. This free electron carries negative charge and acts as a carrier.
- **P-type semiconductor (positive)**: Adding boron or gallium (group 13) to silicon leaves one electron missing, creating an empty state called a “hole.” The hole behaves like a particle with positive charge and acts as a carrier.

## 3. The Moment Light Is Created: The PN Junction and Recombination

An LED has a structure called a PN junction, formed by joining a P-type semiconductor and an N-type semiconductor. This is where light is produced.

### What Happens When Current Flows (Forward Bias)

A voltage is applied with the positive side connected to the P-type material and the negative side connected to the N-type material. This is called forward bias. Electrons in the N-type material are repelled by the negative terminal and move toward the junction, the boundary between the P and N regions. Holes in the P-type material are repelled by the positive terminal and also move toward the junction.

```mermaid
graph LR
    Electron["Electron (N-type semiconductor)"] --> Junction["PN junction (recombination)"]
    Hole["Hole (P-type semiconductor)"] --> Junction
    Junction --> Photon["Photon (light emission)"]
```

### Recombination and the Release of Energy

At the junction, a high-energy electron moving through the conduction band meets a hole, a lower-energy empty state in the valence band. The electron falls into the hole. This process is called recombination.

When the electron moves from a higher to a lower energy state, the excess energy is released. The energy difference leaves the material as light (a photon). This is the fundamental mechanism that makes an LED glow.

### The Equation That Determines Light Color

The color (wavelength) of light emitted by an LED is determined by the semiconductor's band-gap energy ($E_g$). It can be described by this important equation based on Einstein's light-quantum hypothesis and Planck's law:

$$
E = h \nu = \frac{hc}{\lambda}
$$

where:

- $E$ is the band-gap energy, measured in eV or joules (J).
- $h$ is Planck's constant ($6.626 \times 10^{-34} \text{ J}\cdot\text{s}$).
- $\nu$ is the frequency of the light.
- $c$ is the speed of light ($3 \times 10^8 \text{ m/s}$).
- $\lambda$ is the wavelength of the light, which determines its color.

Rearranging gives $\lambda = \frac{hc}{E}$. A semiconductor with a larger band gap (larger $E$) emits shorter-wavelength light, such as blue or violet. A material with a smaller band gap (smaller $E$) emits longer-wavelength light, such as red or infrared.

## 4. The 20th-Century Barrier: Why Was a Blue LED So Difficult?

The history of LEDs goes back further than many people expect. Red and green LEDs were invented one after another in the 1960s. They were developed relatively smoothly using materials such as GaAsP (gallium arsenide phosphide).

Blue LEDs were essential for combining the three primary colors of light (red, green, and blue) to make white light and for building full-color displays. Because blue light has a short wavelength and high energy, researchers needed a semiconductor material with a very large band gap—about 2.6 eV or more.

### Three Candidate Materials

At the time, three materials were considered promising candidates for blue light emission:

1. Zinc selenide (ZnSe)
2. Silicon carbide (SiC)
3. **Gallium nitride (GaN)**

Many large companies and research institutions invested heavily in zinc selenide because it seemed comparatively easy to grow as a crystal. Gallium nitride had the desired band gap of 3.4 eV, but producing a high-quality crystal was extraordinarily difficult. The challenge was so severe that a blue LED was said to be impossible to develop in the 20th century. GaN has an extremely high melting point, and there was no suitable substrate on which to grow it. The result was poor-quality crystals with heavily cracked surfaces.

## 5. The Persistence and Breakthroughs of Japanese Researchers

Japanese researchers took on the seemingly impossible challenge of growing gallium nitride crystals. Their original approaches and persistence changed history.

### Isamu Akasaki and Hiroshi Amano: The Low-Temperature Buffer Layer

Professor Isamu Akasaki of Nagoya University and Hiroshi Amano, then a graduate student, continued their difficult research on gallium nitride. In 1986, they devised a groundbreaking approach: instead of growing GaN directly on a sapphire substrate, they inserted a thin “cushion” layer of aluminum nitride (AlN), called a low-temperature buffer layer. This eased the strain caused by lattice mismatch, and they became the first to produce high-quality GaN crystals.

In 1989, they added magnesium to GaN and irradiated it with an electron beam to create the world's first P-type GaN. This completed the foundation for a PN-junction LED that emitted blue light.

### Shuji Nakamura: Two-Flow MOCVD and InGaN

Shuji Nakamura, a researcher at Nichia Corporation, began his own research on GaN. In 1990, he built a groundbreaking “two-flow MOCVD” (metal-organic chemical vapor deposition) apparatus that directed source gases at the substrate from above and from the side. He established a method for producing high-quality GaN crystals at scale.

Nakamura also developed a double-heterostructure using InGaN (indium gallium nitride), which mixes indium (In) into the light-emitting layer. In 1993, he succeeded in commercializing a high-brightness blue LED with outstanding practical brightness, astonishing the world.

### 2014 Nobel Prize in Physics

The Nobel Prize in Physics in 2014 was awarded jointly to Isamu Akasaki, Hiroshi Amano, and Shuji Nakamura for the invention of efficient blue light-emitting diodes that enabled bright, energy-saving white light. It was a moment when technology developed in Japan—from basic research through practical application—helped illuminate the world.

## 6. The Future Opened Up by LEDs

The invention of the blue LED completed the three primary colors of light: red, green, and blue. Combining them made white LED light possible, giving humanity an entirely new light source for the first time in thousands of years.

Today, a common method for producing white light is to shine a blue LED onto a yellow phosphor. This approach is widely used, from home ceiling lights to smartphone backlights. LEDs can produce the same brightness using about one-tenth of the electricity consumed by incandescent bulbs, making a major contribution to reducing global carbon dioxide emissions and addressing energy challenges.

UV LEDs, which emit ultraviolet light, are also finding applications in sterilization and medicine. Infrared LEDs are being used in areas such as sensors for autonomous driving (LiDAR).

## Conclusion

LEDs shine because electrons and holes recombine and release their energy difference as photons—an elegant result of quantum mechanics. The passion and technical skill of the Japanese researchers who mastered these physical principles and developed the blue LED, once considered impossible, are truly remarkable.

Behind the light that fills a room when we switch it on each night lie the laws of the vast universe—physics—and a long history of human inquiry. The next time you see the bright light of an LED, consider the dance of electrons and photons taking place in that microscopic world.
