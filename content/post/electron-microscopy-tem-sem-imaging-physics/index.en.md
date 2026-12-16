---
title: "Electron Microscopy (TEM/SEM): The Physics of Electron Beams and Practical Resolution"
description: "An introduction to electron wavelengths, sources, electromagnetic lenses, aberrations, SEM/TEM contrast, and cryo-electron microscopy—with the practical limits of resolution."
slug: "electron-microscopy-tem-sem-imaging-physics"
date: "2026-10-03T05:00:00+09:00"
categories: ["engineering", "physics"]
tags: ["microscopy", "electron-microscopy", "nanotechnology", "quantum-physics"]
image: "eyecatch.jpg"
---

# Introduction: What Electron Microscopes Can Resolve

Optical microscopes are limited by diffraction: the wavelength of visible light and the objective-lens aperture constrain which spatial detail can be transferred to an image. Electron microscopes use electron waves with much shorter wavelengths, but wavelength alone does not set practical resolution. Electron sources, lens aberrations, specimen thickness and stability, radiation damage, detectors, and image processing also matter.

This article introduces scanning electron microscopy (SEM), transmission electron microscopy (TEM), and scanning transmission electron microscopy (STEM). It covers de Broglie wavelengths, electron sources, electromagnetic lenses and their aberrations, image contrast, and cryo-electron microscopy (cryo-EM). Atomic-scale information has been reported under specific instrument and specimen conditions; it is not a universal outcome for every microscope or sample.

## Chapter 1: The Limit of Optical Microscopes and de Broglie's Leap: The Dawn of Wave Nature and Quantum Mechanics

### 1.1 Abbe's Diffraction Limit: Physical Constraints of the Wave Nature of Light and Spatial Frequency
In optical imaging, behind the act of our "seeing an object," there is a process of spatial Fourier transform that reconstructs the wavefront of light scattered and diffracted by the object using a lens system. In 1873, the German physicist Ernst Abbe formulated the imaging mechanism of a microscope as a diffraction phenomenon. When a plane wave of wavelength $\lambda$ is incident on an object (e.g., a diffraction grating with period $d$), the light is diffracted at various angles $\theta$. The minimum condition for imaging is that, in addition to the 0th-order wave traveling straight, at least the 1st-order diffracted wave is captured by the pupil (aperture) of the objective lens, causing interference.

In the basic diffraction equation $d \sin \theta = n\lambda$, considering the 1st-order diffraction ($n=1$), the resolution is determined by the maximum angle the lens can capture (related to the numerical aperture $NA = n \sin \theta$). Abbe's formula for the diffraction limit is as follows:

$$ d = \frac{\lambda}{2NA} $$

Here, $d$ is the resolution (the minimum distance at which two points can be distinguished), $\lambda$ is the wavelength of the light used, and $NA$ is the numerical aperture of the objective lens. More strictly, based on the Rayleigh criterion as the radius of the Airy disk for a circular aperture, the resolution $\delta$ is expressed as $\delta = 0.61 \frac{\lambda}{NA}$. These criteria describe diffraction-limited resolution under their respective assumptions. Both scale with wavelength $\lambda$ and inversely with numerical aperture $NA$, but the numerical value depends on the resolution criterion and imaging conditions.

In ordinary air (medium refractive index $n \approx 1$), $NA$ is below 1; about 1.4 is a typical upper range for oil immersion. Substituting 400 nm and $NA=1.4$ into $d=\lambda/(2NA)$ gives about 143 nm, while the Rayleigh criterion $0.61\lambda/NA$ gives about 174 nm. These are estimates under different resolution definitions; 200 nm is not the result for these stated inputs. Virus sizes vary, and optical detectability also depends on staining, labeling, and method. A short electron wavelength alone does not determine practical resolution: lens aberrations, source, specimen, detector, and processing also impose limits.

### 1.2 De Broglie's Matter Waves and the Quantum Mechanical Approach
The key to breaking down this desperate wall came from a completely unexpected direction. In 1924, French physicist Louis de Broglie proposed the hypothesis of "matter waves (de Broglie waves)," stating that if light has a wave-particle duality, matter particles with mass, such as electrons, should also possess wave nature. From the analogy of Einstein's light quantum hypothesis $E = h\nu$ and the special theory of relativity $E = mc^2$, the wavelength $\lambda$ of a de Broglie wave is inversely proportional to the particle's momentum $p$ (the product of mass $m$ and velocity $v$), and is expressed using Planck's constant $h$ as follows:

$$ \lambda = \frac{h}{p} = \frac{h}{mv} $$

When an electron is accelerated in an electric field with a potential difference $V$ (accelerating voltage), the kinetic energy $E_k$ obtained by the electron is $E_k = eV$, where $e$ is the electron charge. In the non-relativistic region, the relationship between kinetic energy and momentum is $E_k = \frac{p^2}{2m}$, so the momentum $p$ is $p = \sqrt{2meV}$. By substituting this into the de Broglie wavelength equation, the wavelength of the electron can be calculated as follows:

$$ \lambda = \frac{h}{\sqrt{2meV}} $$

### 1.3 Strict Derivation of Accelerating Voltage and Electron Wavelength with Relativistic Correction
In an actual transmission electron microscope (TEM), extremely high accelerating voltages ranging from tens of kV to several thousand kV are used. For instance, the velocity of an electron accelerated at 200 kV reaches about 70% of the speed of light, and at 300 kV, it reaches about 78%. In such an ultra-high-speed region, the mass increase effect due to the special theory of relativity (Lorentz factor $\gamma = \frac{1}{\sqrt{1 - v^2/c^2}}$) cannot be ignored, and classical mechanics equations will produce serious errors.

The total energy $E$ is expressed as the sum of kinetic energy $E_k$ and rest mass energy $m_0 c^2$.
$$ E = E_k + m_0 c^2 = eV + m_0 c^2 $$

On the other hand, the relational expression between relativistic energy and momentum $p$ is given as follows:
$$ E^2 = (pc)^2 + (m_0 c^2)^2 $$

Eliminating energy $E$ from these two equations and solving for momentum $p$:
$$ (eV + m_0 c^2)^2 = (pc)^2 + (m_0 c^2)^2 $$
$$ (eV)^2 + 2eV m_0 c^2 + (m_0 c^2)^2 = (pc)^2 + (m_0 c^2)^2 $$
$$ (pc)^2 = (eV)^2 + 2eV m_0 c^2 $$
$$ p = \frac{1}{c} \sqrt{(eV)^2 + 2eV m_0 c^2} = \sqrt{2m_0 eV \left(1 + \frac{eV}{2m_0 c^2}\right)} $$

By substituting this relativistic momentum $p$ into the de Broglie equation $\lambda = \frac{h}{p}$, the electron beam wavelength formula with relativistic correction is derived.
$$ \lambda = \frac{h}{\sqrt{2m_0 eV \left(1 + \frac{eV}{2m_0 c^2}\right)}} $$

Substituting the physical constants (Planck's constant $h \approx 6.626 \times 10^{-34} \text{ J s}$, electron rest mass $m_0 \approx 9.109 \times 10^{-31} \text{ kg}$, elementary charge $e \approx 1.602 \times 10^{-19} \text{ C}$, speed of light $c \approx 2.998 \times 10^8 \text{ m/s}$) into this equation and simplifying, the wavelength $\lambda$ [nm] for an accelerating voltage $V$ [volts] can be approximately calculated as follows:

$$ \lambda \approx \frac{1.226}{\sqrt{V \left(1 + 0.978 \times 10^{-6} V\right)}} \text{ [nm]} $$

An electron wavelength much shorter than typical atomic spacings is a basis for high-resolution imaging, but it does not by itself mean that atoms can be resolved or visualized. Practical image resolution and interpretation also depend on lens aberrations, specimen thickness and stability, beam damage, detector, and imaging mode.
## Chapter 2: Electron Sources and Electron Guns

Electron-source brightness, energy spread, and coherence influence the current available in a small probe and the signals that can be measured. These properties interact with the lenses, specimen, and detector; no single source metric determines resolution on its own.

1. **Brightness ($\beta$)**
Brightness describes beam current per source area and solid angle. In ideal electron optics it is constrained by phase-space conservation; real instruments also have source and lens effects.
$$ \beta = \frac{I}{\pi r^2 \cdot \pi \alpha^2} = \frac{J}{\pi \alpha^2} $$
(where $I$ is the beam current, $r$ is the effective radius of the electron source, $\alpha$ is the convergence half-angle of the beam, and $J$ is the current density)
In STEM and SEM, a bright electron source helps provide useful current in a small probe. Performance also depends on the lens system, specimen, detector, and operating conditions.

2. **Energy spread ($\Delta E$)**
Electrons emitted from an electron gun do not have a single energy, but have an energy distribution due to thermal energy and the characteristics of the tunnel effect. If this variation $\Delta E$ is large, it causes chromatic aberration of the electromagnetic lens, which will be described later, and significantly degrades the resolution.

3. **Spatial coherence**
A smaller effective electron-source size can improve spatial coherence, although coherence also depends on energy spread and instrument conditions. In high-resolution TEM (HRTEM) and electron holography, in order to clearly form interference fringes of electron waves, an electron source with high spatial coherence (close to a point source) is indispensable.

The mechanism of an "electron gun" that emits electrons into a vacuum can be broadly divided into two types, "Thermionic Emission" and "Field Emission," depending on how electrons overcome the potential barrier called the work function of a substance.

### 2.1 Thermionic Emission
When a material is heated to a high temperature, electrons near the Fermi level acquire high thermal energy $kT$ ($k$ is the Boltzmann constant, $T$ is the absolute temperature). When this energy exceeds the work function ($\Phi$) of the material, electrons can jump out into the vacuum. This is called the Richardson-Dushman effect, and the emitted current density $J$ is described by the following equation.

$$ J = A T^2 \exp\left( -\frac{\Phi}{kT} \right) $$
Here, $A$ is the Richardson constant (about $1.2 \times 10^6 \text{ A/m}^2\text{K}^2$).

Thermionic tungsten sources operate at high temperatures and generally have a broader energy spread than field-emission sources. Their output depends on the filament and operating conditions.
Lanthanum hexaboride (LaB$_6$) has a lower work function than tungsten and can provide higher brightness at a lower operating temperature in suitable conditions. Thermionic sources generally have a larger effective source than field-emission sources, which can limit coherence and probe current.

### 2.2 Field Emission Sources
The Field Emission Gun (FEG), which utilizes the quantum mechanical tunnel effect, dramatically improved brightness, energy monochromaticity, and spatial coherence.
An extremely sharp tungsten single crystal tip with a radius of curvature of several nm to several tens of nm is maintained at a negative high potential relative to the anode, and a strong electric field (on the order of $10^9 \text{ V/m}$) is applied. Then, the potential barrier on the surface becomes extremely thin, and electrons are directly emitted into the vacuum by the quantum tunnel effect without borrowing thermal energy. This is called the Fowler-Nordheim effect.

There are mainly two types of field emission methods.

**① Cold Field Emission Gun (Cold FEG, C-FEG)**
Electrons are extracted only by a strong electric field while keeping the tip at room temperature. Cold field-emission sources can provide relatively narrow energy spread and a small effective source under suitable conditions, reducing—but not eliminating—the contribution of chromatic aberration. In addition, because the electron source size is extremely small at a few nm, it boasts ultra-high brightness (over $10^8 \text{ A/cm}^2\cdot\text{sr}$) and extremely high spatial coherence. Due to these characteristics, it is ideal for electron holography and ultra-high resolution STEM using an ultra-small probe. However, if residual gas molecules adsorb to the tip of the tip, the work function changes and the emission current becomes unstable, so there is an operational difficulty that ultra-high vacuum (in the $10^{-9}$ Pa range) and regular flashing (surface cleaning by instantaneous heating) are indispensable.

**② Schottky FEG (Thermal Field Emission Gun)**
By coating the surface of a tungsten (100) single crystal tip with zirconium oxide (ZrO2), the work function is significantly reduced (about 2.7 eV). Then, the tip is heated to about 1800 K, and simultaneously a strong electric field is applied to extract electrons. Strictly speaking, this is not a tunnel effect, but an extension of thermionic emission utilizing the "Schottky effect" in which the work function apparently decreases due to the electric field.
Although the energy spread is slightly wider than C-FEG (about 0.7 eV), since the tip is constantly heated, the adsorption of residual gas can be prevented, and the emission current is extremely stable for a long time. Furthermore, since the total current that can be emitted at one time is large, it is widely used worldwide as a main electron source for analytical functions such as EDS (Energy Dispersive X-ray Spectroscopy) and EELS (Electron Energy Loss Spectroscopy), and highly versatile high-resolution SEM/TEM.

## Chapter 3: Electromagnetic Lenses and Aberrations

Just as light is refracted by a glass lens to form an image, the "Electromagnetic Lens" plays the role of bending the electron beam to form an image. In electron optics, there are electrostatic lenses using electrostatic fields and magnetic lenses using magnetic fields, but magnetic lenses with little aberration and extremely strong focusing power (short focal length) are mainly used for the objective lenses and condenser lenses of electron microscopes.

### 3.1 Lorentz Force and Focal Length
The basic structure of a magnetic lens is a copper wire coil (solenoid) covered with a soft magnetic material (pole piece) such as pure iron. The pole piece has a gap of a few millimeters near the optical axis, and when a direct current flows through the coil, a strong leakage magnetic field $B_z$ that is axially symmetric along the optical axis (Z-axis) is formed. In the highest performance objective lenses, an intense magnetic field of 2 to 3 Tesla is concentrated in the gap.

When an electron (charge $-e$, velocity $\mathbf{v}$) enters this magnetic field $\mathbf{B}$, it is subjected to the Lorentz force $\mathbf{F} = -e(\mathbf{v} \times \mathbf{B})$ according to Fleming's left-hand rule.
An electron incident at a small angle to the optical axis has a velocity component $v_z$ in the optical axis direction and a velocity component $v_r$ in the radial direction.
1. Near the entrance of the lens, the radial velocity $v_r$ of the electron interacts with the leaking radial magnetic field $B_r$, generating a force in the azimuthal direction ($\theta$ direction). As a result, the electron begins to swirl helically around the optical axis (swirl velocity $v_\theta$).
2. Next, this swirl velocity $v_\theta$ interacts with the strong axial magnetic field $B_z$ in the center of the lens, generating a centripetal force (focusing force) $F_r = -e v_\theta B_z$ that always pulls the electron back toward the optical axis.

Solving the equation of motion using the paraxial approximation, assuming that the electron trajectory is close to the optical axis, the focal length $f$ of a thin lens is derived as follows:

$$ \frac{1}{f} = \frac{e}{8m_0 V_r} \int_{-\infty}^{\infty} B_z^2(z) dz $$

Here, $V_r$ is the accelerating voltage with relativistic correction ($V_r = V(1 + \frac{eV}{2m_0 c^2})$).
Within this paraxial thin-lens model, the integral is nonnegative, so the idealized axial magnetic lens is converging. This result should not be generalized to every electron-optical element or system.

### 3.2 Spherical and Chromatic Aberrations
Just like optical lenses, electromagnetic lenses cannot achieve ideal point imaging and are always accompanied by "Aberrations". The main aberrations include the following.

**Spherical Aberration ($C_s$)**
This is a phenomenon in which electrons incident on the lens away from the optical axis (electrons with a large incident angle) are bent more strongly than electrons near the optical axis, forming an image in front of the ideal focal point. The radius $\Delta r_s$ of the circle of confusion on the focal plane increases sharply in proportion to the cube of the incident angle $\alpha$.
$$ \Delta r_s = C_s \alpha^3 $$
The spherical aberration coefficient $C_s$ usually has a value (a few mm) comparable to the focal length $f$ of the lens. A larger aperture angle $\alpha$ can transfer higher spatial frequencies, but it also increases spherical-aberration blur in this approximation. The wavelength is set by electron energy, not by aperture angle.

**Chromatic Aberration ($C_c$)**
As mentioned in the previous chapter, variations in the energy of the electron source $\Delta E$, fluctuations in the accelerating voltage $\Delta V$, and fluctuations in the lens current $\Delta I$ cause a spread in the electron's momentum (wavelength). Since low-energy (slow) electrons are bent strongly and high-energy (fast) electrons are bent weakly, a shift in focal length occurs.
$$ \Delta r_c = C_c \alpha \sqrt{\left(\frac{\Delta V}{V}\right)^2 + \left(\frac{2\Delta I}{I}\right)^2 + \left(\frac{\Delta E}{E}\right)^2} $$

### 3.3 Scherzer's Theorem and Its Scope
Scherzer showed that, for static, rotationally symmetric electron lenses without space charge, the spherical and chromatic aberration coefficients are positive. The theorem applies to that lens class; it does not rule out correction in systems that use additional multipole fields and symmetries. Aberration correctors can compensate aberrations, while practical resolution still depends on the source, alignment, specimen, detector, and measurement method.


## Chapter 4: Operating Principles of Scanning Electron Microscopes (SEM) and Surface Observation

Electron microscopes are broadly divided into SEM (Scanning Electron Microscope), which observes the surface structure of a material, and TEM (Transmission Electron Microscope), which observes the internal atomic arrangement by transmitting through it. Here, we first explain the physics and information extraction mechanism of SEM, which is most widely used in fields ranging from materials science to biology and the semiconductor industry.

The imaging principle of SEM is to scan a very finely focused electron beam (probe diameter: a few nm to several tens of nm) two-dimensionally (X-Y direction) on the sample surface, detect various signals generated by the interaction between electrons and matter, and visualize them by synchronizing their intensity with the brightness of the corresponding pixels on the display. The "magnification $M$" of SEM is determined solely by the ratio of the scanning width $W_d$ of the display to the actual scanning width $W_s$ of the electron beam on the sample ($M = W_d / W_s$). In other words, it is fundamentally different in concept from TEM, which magnifies and forms a real image using a lens.

### 4.1 Interaction Volume of Electrons and Matter
As primary electrons enter a solid, elastic and inelastic scattering generate signals over an interaction volume. Its size and shape depend on accelerating voltage, composition, density, and geometry; it has no single maximum depth for all specimens.
In this process, different types of signals are emitted from various depths.

### 4.2 Secondary Electrons and Topographic Contrast

Secondary electrons are low-energy electrons produced mainly by inelastic interactions. Only those generated near the surface can escape and reach the detector. Their yield and detected signal depend on surface tilt, edges, composition, beam conditions, and detector geometry; they cannot be generalized by a simple angular proportionality. At edges and sloped surfaces, electron escape and collection directions change, producing characteristic SEM topographic contrast. The resulting brightness is not simply an optical shadow, so detector geometry must be considered when interpreting the image.

### 4.3 Backscattered Electrons and Composition Contrast

Backscattered electrons are incident beam electrons that leave the specimen after elastic scattering and retain relatively high energy. Their yield generally increases with average atomic number, so under suitable detector conditions regions containing heavier elements often appear brighter. However, contrast also depends on detector direction, surface shape, crystal orientation, accelerating voltage, and specimen composition; a BSE image is not a simple composition map. EDS or other analysis may be needed for elemental identification or quantification.

### 4.4 Characteristic X-Rays and EDS Analysis
When the beam ejects an inner-shell electron, an electron from a higher-energy shell may fill the vacancy and emit an X-ray whose energy is characteristic of the element.
An energy-dispersive X-ray spectrometer (EDS) measures the energies of these photons and can identify elements. With appropriate standards, calibration, and models, concentrations can also be estimated. Scanning the beam can produce elemental maps; their spatial resolution depends on the interaction volume and measurement conditions.

## Chapter 5: TEM and STEM Image Formation and Contrast

SEM primarily uses signals emitted from a specimen surface, whereas TEM uses electrons transmitted through and scattered by a thin specimen. Suitable TEM specimen thickness depends on material, accelerating voltage, and imaging purpose; it is not universally “a few tens of nanometers or less.” Focused-ion-beam (FIB) milling and ion milling are possible specimen-preparation methods.

### 5.1 Bright-Field and Dark-Field Images
In TEM, the electron beam that has passed through the sample first forms a diffraction pattern (spatial Fourier transform image) on its back focal plane by the objective lens, and then recombines on the image plane to form a magnified image (inverse Fourier transform).
By inserting an "objective aperture" into the back focal plane and selecting only specific electron beams to form an image, a strong contrast based on diffraction phenomena can be obtained.

A representative bright-field method uses the objective aperture to select mainly the transmitted beam, although low-angle scattered electrons may also pass depending on aperture size and conditions. Signal varies with thickness, composition, and diffraction conditions, so a region may appear darker for different reasons. Image contrast can include amplitude, diffraction, and other contributions.

In dark-field imaging, the objective aperture excludes the transmitted beam and forms an image using a selected diffracted beam. Crystalline regions satisfying that diffraction condition may appear bright, but the background is not necessarily completely black. Defect and strain contrast must be interpreted with regard to crystal orientation, diffraction condition, and specimen thickness.

### 5.2 High-Resolution TEM (HRTEM) and the Mathematics of Contrast Transfer Function (CTF)
High-resolution TEM (HRTEM) can transfer lattice-scale information under suitable conditions; an image should not automatically be read as a direct map of atomic positions. Here, the transmitted wave and many diffracted waves are simultaneously passed through the aperture, and the waves interfere with each other on the image plane.
The electron wave passing through a thin sample undergoes a phase shift due to the atomic potential (weak-phase object approximation). However, electron detectors and human eyes can only perceive the "intensity (square of the amplitude)" of the wave, and tiny phase changes do not appear as contrast as they are (phase problem).

Under the weak-phase-object approximation, objective-lens spherical aberration $C_s$ and defocus $\Delta f$ produce a phase change that depends on the electron-wave spatial frequency $k$ (using the convention $k=1/d$). The following is a model for part of the phase-aberration function. The actual CTF also depends on partial coherence and detector properties, and sign conventions vary across references and instruments.

The phase shift function $\chi(k)$ of the CTF is given strictly by the following equation.
$$ \chi(k) = \pi \Delta f \lambda k^2 + \frac{1}{2} \pi C_s \lambda^3 k^4 $$

The contrast component of the image intensity due to the interference between the transmitted wave and the scattered wave is proportional to the sine component $\sin(\chi(k))$ of this phase shift. In other words, in a spatial frequency band where $\sin(\chi(k)) \approx \pm 1$, the phase shift is converted into an amplitude shift, resulting in high contrast.
The terms for defocus $\Delta f$ and spherical aberration $C_s$ can be set to have opposite signs (for example, taking underfocus $\Delta f < 0$ for $C_s > 0$), and there is an optimal defocus condition such that the CTF maintains a constant phase shift ($\sin(\chi(k)) \approx -1$) over a wide spatial frequency band. This is called the "Scherzer defocus" and is given by the following equation.

$$ \Delta f_S = -1.2 \sqrt{C_s \lambda} $$

This approximate condition is an idealized guide for an uncorrected weak-phase specimen. Lattice fringes do not always correspond one-to-one with the actual atomic arrangement; interpretation should account for specimen thickness, focus, residual aberrations, and image simulations. The approximate Scherzer point-resolution formula is $d = 0.66 C_s^{1/4} \lambda^{3/4}$.

### 5.3 Scanning Transmission Electron Microscopy (STEM) and HAADF Contrast
In STEM, a focused probe is scanned across a thin specimen and transmitted or scattered electrons are measured. High-angle annular dark-field (HAADF) STEM collects electrons scattered into the detector’s high-angle range. Probe size and detector angles vary by instrument and setup.

HAADF-STEM collects high-angle scattered electrons within the detector’s angular range. The signal is mainly contributed by high-angle elastic scattering and thermal diffuse scattering; its intensity depends approximately on $Z^{1.5}$ to $Z^2$ under particular conditions. Diffraction and phase contrast are reduced, but effects of thickness, crystal orientation, channeling, and detector angles remain, so the image is not “pure Z contrast.” Bright pixels should not be equated with atoms without qualification; image simulation or spectroscopy may be needed.

HAADF is useful for imaging columns containing heavier elements, but its sensitivity to light elements is low. Hydrogen or lithium cannot always be directly identified in HAADF images; other bright-field, annular bright-field, phase-contrast, or spectroscopic methods may be more suitable.

## Chapter 6: Aberration Correction and Cryo-EM

### 6.1 Spherical-Aberration Correctors
Scherzer’s theorem applies to static, rotationally symmetric electron lenses without space charge. Aberration correctors use multipole fields and additional symmetries to compensate aberrations in the imaging system. Corrector designs differ; some Rose-Haider-type systems use two hexapole stages with transfer optics. Their fields are tuned to reduce selected aberration terms, while residual aberrations and alignment remain relevant.

Aberration-corrected TEM/STEM instruments have reported sub-0.1 nm information transfer or resolution, and values near 0.04 nm under specific instrument, voltage, specimen, and measurement conditions. This is not a performance figure that applies to every instrument or specimen. Atomic-image interpretation also depends on thickness, orientation, residual aberrations, and detector conditions. Although light-element bonding and dopant atoms have been imaged, this does not mean hydrogen or lithium can always be directly visualized by HAADF; other imaging modes or spectroscopy may be needed.

### 6.2 Cryo-Electron Microscopy and Biomolecular Structures
Cryo-electron microscopy (cryo-EM) is an important method for determining structures of biological macromolecules. Jacques Dubochet, Joachim Frank, and Richard Henderson received the 2017 Nobel Prize in Chemistry for work that enabled vitrified biological specimens, single-particle image analysis, and high-resolution structure determination.

Biomacromolecules such as proteins and nucleic acids function in water-rich environments. Placing an unfixed specimen directly in an electron microscope’s high vacuum removes water, and the electron beam causes radiation damage. Cryo-EM with frozen-hydrated specimens enables biomolecules to be observed at low temperature and in vacuum, but the preparation does not guarantee a perfectly native state.

Research including Dubochet and colleagues’ work established methods for rapidly freezing biological specimens in aqueous solution and imaging them in vitreous rather than crystalline ice. Cooling rates depend on the specimen, support film, and equipment, so one value should not be generalized. Low temperature can help limit specimen motion and damage, but it neither eliminates radiation damage nor perfectly preserves every structure.

In single-particle analysis (SPA), images of many copies of a molecule in different orientations are classified and aligned, then combined computationally to reconstruct a three-dimensional structure. The method and its algorithms developed over time through contributions by many researchers.

Movie acquisition with direct electron detectors helps correct specimen motion during exposure. However, resolution in single-particle cryo-EM depends on specimen quality, particle count and orientations, dose, instrument, and processing. Structures near 1.5 Å are high-resolution examples reported for particular specimens, not a typical outcome. Cryo-EM does not categorically surpass X-ray crystallography; the methods are complementary and suit different specimens and questions. Vitrified ice enables observation under cryogenic and vacuum conditions, but does not eliminate radiation damage.

# Conclusion: Electron Microscopy and Its Practical Limits

Electron microscopes use electron waves and electromagnetic lenses to image surfaces, thin specimens, and biological particles. Their short wavelengths enable the transfer of fine spatial information, but resolution is also limited by lens aberrations, source properties, specimen conditions, radiation damage, detector performance, and data processing. SEM, TEM, STEM, and cryo-EM provide different kinds of information, so their images must be interpreted in light of how each signal was formed.

Ultrafast electron microscopy, time-resolved measurements, and computational reconstruction continue to develop. Their time resolution and the meaning of “4D-EM” vary by method; claims about observing atomic motion must be tied to a specific instrument, specimen, and measurement.

## References

- [JEOL: Scanning electron microscope basics and signals](https://www.jeol.com/products/science/sem.php)
- [JEOL: TEM images, bright field and dark field](https://www.jeol.com/words/emterms/20121023.072658.php)
- [JEOL: Scherzer focus and aberration-corrected TEM](https://www.jeol.com/words/emterms/20121023.040959.php)
- [Nellist et al.: HAADF-STEM Z dependence and experimental factors](https://www.nature.com/articles/s41598-018-30941-5)
- [Patwardhan et al. (2026): Single-particle cryo-EM: Theory and practice](https://doi.org/10.1017/S0033583526100249)
- [EMDB: Electron Microscopy Data Bank](https://www.ebi.ac.uk/emdb/)
