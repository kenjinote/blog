---
title: "Why Geckos Can Walk Upside Down on Glass Ceilings: Van der Waals Forces, Hierarchical Nano-Setae, and Contact Mechanics"
description: "How geckos move across vertical glass walls and ceilings without glue or suction. Explores London dispersion forces, hierarchical seta and spatula structures, JKR contact mechanics, directional adhesion, and toe hyperextension during walking, based on experiments and theory."
slug: "gecko-adhesion-van-der-waals-forces-hierarchical-setae-contact-mechanics"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Science"
tags:
  - "Biophysics"
  - "Biomimetics"
  - "Contact Mechanics"
  - "Intermolecular Forces"
  - "Physics"
math: true
draft: false
---
## 1. From an Ancient Comparison to Modern Adhesion Mechanics

In Book IX, Chapter 9 of *Historia Animalium*, Aristotle (384–322 BCE) describes a woodpecker running up and down a tree, even head-down, and compares it to a gecko-lizard. The subject is the woodpecker; this is not a direct account of a gecko running upside down. We cite it here as an ancient comparison ([English translation of *Historia Animalium*, Book IX, Chapter 9](https://classics.mit.edu/Aristotle/history_anim.9.ix.html)).

The Tokay gecko (*Gekko gecko*) is a large gecko, and body size varies by sex and individual. A vertical-climbing study of another species, *Hemidactylus garnotii*, reported a maximum speed of $0.77\,\text{m/s}$ and a stride frequency of $15\,\text{Hz}$. Another study reports typical gecko step intervals of about $20\,\text{ms}$; speed and gait vary by species and conditions, so these measurements are not universal ([vertical climbing](https://pubmed.ncbi.nlm.nih.gov/16391348/), [toe adhesion and detachment](https://pmc.ncbi.nlm.nih.gov/articles/PMC1748224/)).

Gecko toe pads use dry adhesion through keratinous setae rather than a liquid glue. The often-cited estimate of roughly $130\,\text{kgf}$ assumes that about 6.5 million setae on a Tokay gecko all engage at their maximum force at once. It is a theoretical extrapolation, not a demonstration that a gecko can carry that load; actual force depends on how many setae contact the surface and their orientation ([Autumn & Peattie, 2002](https://academic.oup.com/icb/article-abstract/42/6/1081/698253)).

How can geckos climb vertical surfaces and rapidly switch between attachment and release? The sections below examine van der Waals forces, contact mechanics, and toe movement while distinguishing theoretical force estimates from observed performance.

---

## 2. Evaluating Adhesion Hypotheses Against Experiments

Explanations for gecko attachment have included suction, secretions, simple friction, mechanical interlocking, electrostatics, and capillary forces. The 2000 and 2002 studies tested specific predictions; they did not prove that every other force makes no contribution under all surfaces, humidity levels, or movements.

In 2000, a single seta, properly oriented and preloaded normal to the surface before sliding about 5 μm, produced a mean maximum adhesive force of 194 ± 25 μN (n=28). Adhesion was measured on a smooth sensor surface, and the results were consistent with intermolecular adhesion. A whole-animal force calculated by assuming every seta engages maximally at once is an extrapolation, not a force demonstrated by a gecko. These results do not rule out every possible mechanical contribution on other surfaces ([Autumn et al., 2000](https://pubmed.ncbi.nlm.nih.gov/10864324/)).

In 2002, researchers compared live Tokay gecko toes and isolated setae on highly polarizable substrates. Toe shear stress was 0.213 ± 0.007 N/mm² on strongly hydrophobic GaAs and 0.218 ± 0.008 N/mm² on Si, with no significant difference (P > 0.5). This argues against capillary water bridges being necessary and supports van der Waals adhesion under the tested conditions. It does not exclude every secondary effect of humidity ([Autumn et al., 2002](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)).

These studies indicate that suction or friction alone cannot account for the observed attachment, and that secretions are not supported as the primary mechanism. They also do not support electrostatic attraction or capillary bridges as necessary explanations. Friction can still act alongside adhesion, and the experiments do not establish that mechanical interlocking on rough surfaces or humidity effects are always zero. They support a substantial contribution from van der Waals interactions to dry adhesion under the tested conditions.

## 3. Multiscale Hierarchy of Tokay Gecko Toe Pads (Macro to Nano)

If van der Waals forces act between all materials, why can't we press a bare palm against a glass wall and stick to it like a gecko?

Van der Waals adhesion becomes important when surfaces approach near-atomic separation. Skin and rubber may look smooth, yet microscopic roughness limits contact. The real contact area depends on surface topography, load, and material compliance, so a single percentage cannot be assigned to all skin or rubber surfaces.

```mermaid
flowchart TD
    L1["Tokay gecko<br/>(Gekko gecko)"] --> L2["Subdigital lamellae<br/>4 feet · 20 toes<br/>~15–20 per toe"]
    L2 --> L3["Setae<br/>(micro-bristles)"]
    L3 --> L4["Hierarchical branching<br/>Intermediate branches<br/>~1–2 μm diameter"]
    L4 --> L5["Nanoscale spatulae"]
    L5 --> L6["β-keratin chains<br/>Quantum dipoles<br/>D₀: ~0.3–0.4 nm<br/>London forces attract<br/>substrate atoms"]
```

The hierarchy links lamellae, setae, branching structures, and spatulae. The diagram groups these into broad structural categories; studies and models may count the branch tiers differently.


Using tendon-based lateral digital tendon (LDT) boundaries, Russell et al. (2026) extrapolated a total toe-pad area of 402 mm², about 5.73 million setal stalks, and more than 2.33 billion spatulate tips across all 20 digits. These are sample-based estimates, not direct whole-animal counts; differences from earlier totals reflect toe-pad boundary definitions and extrapolation methods ([Russell et al., 2026](https://doi.org/10.1111/joa.70251)).

Within the tendon-defined LDT region, the study reported about 16,000–24,000 setal stalks/mm², with density varying along the toe pad.

In that region, reported setal lengths were about 50–130 μm and basal diameters 3.5–4.5 μm. These are measurements from the tendon-defined LDT region, not universal dimensions for every seta.

### 3.1 Anatomical Hierarchy: Scansors $\to$ Setae $\to$ Branches $\to$ Spatulae

Tracing from macroscopic anatomy to nanoscale ultrastructure reveals the hierarchical organization of the toe pad (Ruibal & Ernst, 1965; Russell, 1975; Autumn et al., 2000):

1. <strong>Subdigital Scansors / Lamellae ($\sim 1\text{–}10\,\text{mm}$)</strong>:
   Each of the gecko's four feet bears five digits, and the ventral surface of each digit has about $15\text{–}20$ overlapping, soft ridges called <strong>scansors</strong> or <strong>lamellae</strong>. An earlier projected-area estimate for all four feet was $A_{\text{total}} \approx 220\,\text{mm}^2$ ($2.2\,\text{cm}^2$). The lamellae contain a blood cushion called the <strong>vascular sinus</strong> and a <strong>lateral tendon network</strong> linked to toe flexion and extension; these structures let the pad follow large, millimeter-scale surface undulations.
2. <strong>Setae ($\sim 30\text{–}130\,\mu\text{m}$ long, $4.2\text{–}5\,\mu\text{m}$ diameter)</strong>:
   Scanning electron microscopy (SEM) of the lamellar surface reveals a dense, grid-like array of fine, hair-like projections called <strong>setae</strong> (singular: *seta*).
   - Each seta has a length of $L_s \approx 100\,\mu\text{m}$ and a shaft diameter of $d_s \approx 4.2\,\mu\text{m}$ (roughly one-twentieth the diameter of a human hair).
   - Setae are packed in regular quadrate grids at an areal density of $\rho_{\text{seta}} \approx 14,000\,\text{setae/mm}^2$.
   - The older density-area arithmetic uses about $14,000$ setae per $\text{mm}^2$ and a projected area near $220\,\text{mm}^2$. Autumn et al. (2000) reported about $500,000$ setae per foot, or about $2 \times 10^6$ across four feet. Multiplying density by area gives a rough estimate of about $3.08 \times 10^6$, so the total varies with the estimation method.
3. <strong>Branches and Nanoscale Spatulae ($\sim 200\,\text{nm}$ wide, $5\,\text{nm}$ thick)</strong>:
   At its distal end, each seta shaft bifurcates repeatedly into several levels of finer branches ($1\text{–}2\,\mu\text{m}$ in diameter), terminating in a dense brush of <strong>$100\text{ to }1,000$ nanoscale pads called spatulae</strong> (singular: *spatula*, named after their resemblance to a tiny kitchen spatula).
   - Each spatula has a stalk about $0.5\,\mu\text{m}$ ($500\,\text{nm}$) long and a triangular terminal paddle about $b_s \approx 200\,\text{nm}$ wide (smaller than the wavelength of visible light!), with a thickness of only <strong>$t_s \approx 5\text{–}10\,\text{nm}$</strong>.
   - Earlier extrapolations placed the total across four feet at <strong>$2 \times 10^8$ to $2 \times 10^9$ spatula tips</strong>; the newer estimate under a different toe-pad boundary is given above.

For the tendon-defined LDT region, Russell et al. (2026) estimated about 250–560 spatulate tips per seta, with the count increasing from the proximal to the distal toe-pad region. Isolating and counting the tips belonging to individual setae is difficult, so this estimate is approximate.

### 3.2 Effective Modulus and the Dahlquist Criterion: Model and Measurements

The Dahlquist criterion is an empirical guideline for pressure-sensitive adhesives: a Young’s modulus around 100 kPa or less at room temperature and 1 Hz is associated with tack. It is not a universal physical law or a direct test of gecko adhesion.

A simplified model treats a tilted cylindrical seta as a cantilever and the array as a continuum layer:

$$E_{\mathrm{eff}} = \frac{3\pi}{4\sin\alpha_0} E_{\mathrm{bulk}} \left(\frac{r}{L}\right)^2 \left(\frac{r}{s}\right)^2$$

With E_bulk=2 GPa, r=2.1 μm, L=100 μm, s=8.5 μm, and α₀=45°, the model gives about 179 kPa. This is an idealized estimate, not a measurement. Autumn et al. (2006) measured isolated seta arrays at 83 ± 4.0 kPa during vertical compression, 86 ± 4.4 kPa at +45° along the natural drag direction, and 110 ± 4.7 kPa at −45° against that direction. The arrays behaved as elastic solids with directional stiffness, not as viscoelastic pressure-sensitive tape. The results do not show full criterion compliance in every direction ([Autumn et al., 2006](https://pubmed.ncbi.nlm.nih.gov/16943496/)).

### 3.3 Quantitative Force Budget: Single-Seta Measurements and Theoretical Whole-Animal Extrapolations

In their 2000 *Nature* paper, Autumn, Liang (Y. A. Liang), Kenny, and Full used a microfabricated, highly sensitive dual-axis piezoresistive MEMS cantilever sensor to make the first direct measurement of the adhesive force generated by a single seta excised with tweezers.

- <strong>Maximum shear adhesion of a single seta (force parallel to the surface):</strong> After a small normal preload, the seta was dragged about $5\,\mu\text{m}$ parallel to the surface. It generated a maximum force of $F_{\parallel,\text{seta}} \approx 194 \pm 25\,\mu\text{N}$ (about $200\,\mu\text{N} \approx 20\,\text{mgf}$).
- <strong>Normal pull-off adhesion of a single seta:</strong> Autumn et al. (2002) measured about $40\,\mu\text{N}$ of normal adhesion by bringing an isolated seta into contact with a MEMS cantilever and withdrawing it. This is not an initial shear force and is a different measurement from the maximum shear force after about $5\,\mu\text{m}$ of sliding.
- <strong>Theoretical four-foot extrapolation of normal pull-off adhesion (dependent on the estimated seta count)</strong>: With $F_{\perp,\text{seta}} \approx 40\,\mu\text{N}$ and $2 \times 10^6$ setae across four feet, the product is:
  $$F_{\perp,\text{total}} = (2 \times 10^6) \times (40 \times 10^{-6}\,\text{N}) = 80\,\text{N} \quad (\text{about } 8.2\,\text{kgf})$$
  Autumn et al. (2000) estimated about 500,000 setae per foot, or about 2 million across four feet. If every seta simultaneously exerted the maximum shear force of $200\,\mu\text{N}$, the theoretical upper bound would be:
  $$F_{\parallel,\text{total,max}} = (5 \times 10^5\,\text{setae/foot} \times 4\,\text{feet}) \times 200\,\mu\text{N} = 400\,\text{N} \quad (\text{about } 41\,\text{kgf})$$
  A separate estimate by Autumn and Peattie (2002) gives $6.5 \times 10^6$ setae per Tokay gecko; under the same assumption, that would yield $1,300\,\text{N}$ (about $133\,\text{kgf}$). The published estimates of seta count differ. Both results are theoretical values that assume every seta contacts the surface in an optimal orientation at the same time; they are not measured loads.
- <strong>How to read the simple force comparison:</strong> A $50\,\text{g}$ animal weighs about $0.5\,\text{N}$. Under the arithmetic assumption that each seta supplies $200\,\mu\text{N}$ of maximum shear force, about 2,500 setae would sum to that value. This is not a measured safety factor or contact count; it assumes the forces align and add. The roughly $40\,\mu\text{N}$ normal pull-off measurement is a different force direction and is not counted as shear support for body weight.

## 4. Quantum Electrodynamics of Van der Waals Forces, London Dispersion, and Casimir-Lifshitz Theory

To understand how $10\,\text{nN}$ of force emerges at a single spatula tip without chemical bonds or electrostatic charges, we must derive the intermolecular potential from quantum mechanics and integrate it across macroscopic geometries.

### 4.1 The Three Components of Van der Waals Interactions (Keesom, Debye, and London)

In 1873, Johannes Diderik van der Waals (Nobel Prize in Physics, 1910) modified the ideal gas law to $\left(P + \frac{a}{V_m^2}\right)(V_m - b) = RT$, introducing the parameter $a$ to account for universal attractive forces between electrically neutral molecules. By the 1930s, Willem Hendrik Keesom (1915/1921), Peter Debye (1920), and Fritz London (1930) showed that in the non-retarded regime (separations much smaller than the characteristic electronic transition wavelengths), the total attractive pair potential $U_{\text{vdW}}(r)$ between two neutral molecules separated by center-to-center distance $r$ is the sum of three distinct $r^{-6}$ contributions:

$$U_{\text{vdW}}(r) = -\frac{C_{\text{total}}}{r^6} = -\frac{C_{\text{Keesom}} + C_{\text{Debye}} + C_{\text{London}}}{r^6}$$

At separations much larger than the characteristic transition wavelengths, retardation changes the asymptotic distance dependence to $r^{-7}$ (the Casimir–Polder regime).

1. <strong>Keesom Orientation Interaction (Permanent Dipole – Permanent Dipole, 1915)</strong>:
   Between two polar molecules possessing permanent electric dipole moments $p_1$ and $p_2$, thermal rotational averaging over the Boltzmann distribution $\exp(-U(\theta,\phi)/k_B T)$ favors attractive head-to-tail alignments over repulsive alignments, yielding:
   $$U_{\text{Keesom}}(r) = -\frac{2}{3 k_B T} \frac{p_1^2 p_2^2}{(4\pi\varepsilon_0)^2 r^6} \implies C_{\text{Keesom}} = \frac{2 p_1^2 p_2^2}{3 (4\pi\varepsilon_0)^2 k_B T}$$
2. <strong>Debye Induction Interaction (Permanent Dipole – Induced Dipole, 1920)</strong>:
   A molecule with permanent dipole $p_1$ generates an electric field $E \propto p_1 / (4\pi\varepsilon_0 r^3)$ that polarizes a neighboring molecule of electronic polarizability $\alpha_2$ (and vice versa):
   $$U_{\text{Debye}}(r) = -\frac{p_1^2 \alpha_2 + p_2^2 \alpha_1}{(4\pi\varepsilon_0)^2 r^6} \implies C_{\text{Debye}} = \frac{p_1^2 \alpha_2 + p_2^2 \alpha_1}{(4\pi\varepsilon_0)^2}$$
3. <strong>London Dispersion Interaction (Instantaneous Quantum Dipole – Induced Dipole, 1930)</strong>:
   Gecko setae are keratin-based, but their outermost chemistry should not be treated as a uniform non-polar β-keratin surface. Surface-sensitive studies report an ordered nanometre-thin lipid film on spatulae, while the molecular surface chemistry remains under study (Rasmussen et al., 2022; Holler et al., 2022). Live gecko toes were highly hydrophobic yet adhered similarly to strongly hydrophobic and hydrophilic polarizable surfaces (Autumn et al., 2002). For a hypothetical pair of non-polar molecules, the permanent-dipole Keesom and Debye terms vanish, while London dispersion can remain; this does not establish that gecko adhesion is exclusively a London interaction.
### 4.2 Quantum-Mechanical Derivation of the London Dispersion Formula (1930)

Consider two neutral, spherically symmetric atoms or molecules $1$ and $2$ separated by distance $r$ along the $z$-axis ($r \gg a_0$, where $a_0$ is the Bohr radius so that electronic wavefunctions do not overlap). Following London's Drude oscillator model, represent the valence electron cloud of each molecule (effective charge $-e$, mass $m_e$) as a three-dimensional isotropic quantum harmonic oscillator with displacement $\hat{\mathbf{u}}_i = (\hat{x}_i, \hat{y}_i, \hat{z}_i)$, momentum $\hat{\mathbf{p}}_i$, and characteristic resonance frequency $\omega_i$ (where $\hbar\omega_i \approx I_i$ corresponds to the first ionization potential, typically $10\text{–}15\,\text{eV}$).

In a static electric field $\mathbf{E}$, the classical restoring force $m_e \omega_i^2 \mathbf{u}_i = e\mathbf{E}$ induces a dipole moment $\mathbf{d}_i = e\mathbf{u}_i = \frac{e^2}{m_e \omega_i^2}\mathbf{E}$, so the static electronic polarizability $\alpha_i$ (in SI units where $\mathbf{d}_i = \alpha_i \mathbf{E}$) is:

$$\alpha_i = \frac{e^2}{m_e \omega_i^2}$$

The unperturbed Hamiltonian $\hat{H}_0$ of the two non-interacting oscillators is:

$$\hat{H}_0 = \sum_{i=1,2} \left( \frac{\hat{\mathbf{p}}_i^2}{2 m_e} + \frac{1}{2} m_e \omega_i^2 \hat{\mathbf{u}}_i^2 \right)$$

Its ground state $|0,0\rangle = |0_x, 0_y, 0_z\rangle_1 \otimes |0_x, 0_y, 0_z\rangle_2$ has total zero-point energy $E_{0,0}^{(0)} = \frac{3}{2}\hbar(\omega_1 + \omega_2)$.
In the ground state, the expectation value of the electric dipole operator $\hat{\mathbf{d}}_i = e\hat{\mathbf{u}}_i$ is strictly zero because the ground-state Gaussian wavefunction is parity-even:

$$\langle 0 | \hat{\mathbf{d}}_i | 0 \rangle = \mathbf{0}$$

However, by <strong>Heisenberg's Uncertainty Principle ($\Delta x_i \Delta p_{x,i} \ge \hbar / 2$)</strong>, the electron cloud cannot sit motionless at the nucleus! It undergoes perpetual <strong>quantum zero-point fluctuations</strong>, giving a non-vanishing ground-state dipole variance:

$$\langle 0 | \hat{\mathbf{d}}_i^2 | 0 \rangle = e^2 \langle 0 | \hat{x}_i^2 + \hat{y}_i^2 + \hat{z}_i^2 | 0 \rangle = 3 e^2 \left(\frac{\hbar}{2 m_e \omega_i}\right) = \frac{3}{2} \hbar \omega_i \alpha_i \neq 0$$

At any instant, this fluctuating <strong>instantaneous dipole</strong> $\hat{\mathbf{d}}_1$ on molecule 1 produces an electrostatic field $\mathbf{E}_{1\to 2}$ at molecule 2, inducing a correlated in-phase dipole $\hat{\mathbf{d}}_2$. The electrostatic dipole–dipole perturbation Hamiltonian $\hat{V}_{\text{dd}}$ along the $z$-axis is:

$$\hat{V}_{\text{dd}} = \frac{\hat{\mathbf{d}}_1 \cdot \hat{\mathbf{d}}_2 - 3(\hat{\mathbf{d}}_1 \cdot \hat{\mathbf{z}})(\hat{\mathbf{d}}_2 \cdot \hat{\mathbf{z}})}{4\pi\varepsilon_0 r^3} = \frac{e^2}{4\pi\varepsilon_0 r^3} \left( \hat{x}_1 \hat{x}_2 + \hat{y}_1 \hat{y}_2 - 2\hat{z}_1 \hat{z}_2 \right)$$

Let us apply Rayleigh–Schrödinger perturbation theory:
- <strong>First-order energy shift $\Delta E^{(1)}$</strong>:
  $$\Delta E^{(1)} = \langle 0, 0 | \hat{V}_{\text{dd}} | 0, 0 \rangle = 0$$
  since $\langle 0 | \hat{x}_i | 0 \rangle = \langle 0 | \hat{y}_i | 0 \rangle = \langle 0 | \hat{z}_i | 0 \rangle = 0$.
- <strong>Second-order energy shift $\Delta E^{(2)}$</strong>:
  $$\Delta E^{(2)} = -\sum_{(n_1, n_2) \neq (0,0)} \frac{|\langle n_1, n_2 | \hat{V}_{\text{dd}} | 0, 0 \rangle|^2}{E_{n_1, n_2}^{(0)} - E_{0,0}^{(0)}}$$
  Because the creation operator in $\hat{x}_i = \sqrt{\frac{\hbar}{2 m_e \omega_i}}(\hat{a}_{x,i} + \hat{a}_{x,i}^\dagger)$ couples the ground state $|0\rangle$ exclusively to the first excited state $|1\rangle$ with matrix element $\langle 1 | \hat{x}_i | 0 \rangle = \sqrt{\frac{\hbar}{2 m_e \omega_i}}$ and excitation denominator $E_{1,1}^{(0)} - E_{0,0}^{(0)} = \hbar(\omega_1 + \omega_2)$, only the three doubly excited intermediate states $|1_x, 1_x\rangle$, $|1_y, 1_y\rangle$, and $|1_z, 1_z\rangle$ contribute! Summing the directional coefficients $1^2 + 1^2 + (-2)^2 = 1 + 1 + 4 = 6$:

  $$U_{\text{London}}(r) = \Delta E^{(2)} = -\frac{6 e^4}{(4\pi\varepsilon_0)^2 r^6} \left(\frac{\hbar}{2 m_e \omega_1}\right) \left(\frac{\hbar}{2 m_e \omega_2}\right) \frac{1}{\hbar(\omega_1 + \omega_2)}$$

  Substituting $\frac{e^2}{m_e \omega_i} = \alpha_i \omega_i$ yields <strong>Fritz London's 1930 Dispersion Potential</strong>:

  $$U_{\text{London}}(r) = -\frac{3}{2} \frac{\hbar \omega_1 \omega_2}{\omega_1 + \omega_2} \frac{\alpha_1 \alpha_2}{(4\pi\varepsilon_0)^2 r^6}$$

  When the two interacting species have comparable characteristic UV absorption/ionization frequencies ($\omega_1 \approx \omega_2 = \omega_0$), this simplifies to the canonical form:

  $$\boxed{U_{\text{London}}(r) = -\frac{3}{4} \frac{\hbar \omega_0 \alpha_1 \alpha_2}{(4\pi\varepsilon_0)^2 r^6} \implies C_{\text{London}} = \frac{3}{4} \frac{\hbar \omega_0 \alpha_1 \alpha_2}{(4\pi\varepsilon_0)^2}}$$

Notice the profound physical consequences of this equation:
1. It is directly proportional to the reduced Planck constant $\hbar$: London dispersion is a quantum-mechanical contribution. In gecko adhesion, it is one contribution among the interactions discussed here; this pair-potential result does not by itself determine macroscopic surface adhesion or climbing ability, which also depend on the materials, separation, and contact geometry.
2. Unlike Keesom orientation forces ($\propto 1/T$), the idealized London dispersion term has no simple $1/T$ dependence. This property alone does not show that an engineered adhesive retains its performance at cryogenic temperatures; that must be established by testing the complete material and contact system.
3. In the isotropic oscillator model, the London dispersion contribution between polarizable atoms and molecules ($\alpha>0$) is attractive and orientation-independent. This does not imply the same macroscopic adhesion strength for every material pair.

### 4.3 Macroscopic Integration: Hugo C. Hamaker (1937) and the Sphere-Plane Force Law

While an isolated pair of molecules experiences a rapidly decaying $r^{-6}$ potential, condensed matter contains $\rho_1, \rho_2 \approx 3 \times 10^{28}\,\text{molecules/m}^3$. In 1937, Dutch physicist <strong>Hugo C. Hamaker</strong> (*Physica* 4:1058–1072) integrated the pairwise potential $U(r) = -C / r^6$ over the macroscopic volumes of a spherical tip of radius $R$ (modeling a gecko spatula tip, number density $\rho_1$) separated by a minimum gap $D_0 \ll R$ from a semi-infinite flat substrate (number density $\rho_2$).

We can derive the sphere-plane result in two steps, using the Derjaguin approximation for the near-contact geometry:
1. <strong>Step 1: Single Molecule at Distance $z$ Above a Semi-Infinite Flat Half-Space</strong>
   Using cylindrical coordinates $(\rho_{\text{cyl}}, \phi, z')$ with $z' \in [z, \infty)$ and $\rho_{\text{cyl}} \in [0, \infty)$, the distance from the molecule at $(0,0,0)$ to a volume element $dV = 2\pi \rho_{\text{cyl}}\,d\rho_{\text{cyl}}\,dz'$ inside the substrate is $r = \sqrt{\rho_{\text{cyl}}^2 + z'^2}$:
   $$U_{\text{mol-plane}}(z) = -\int_{z}^{\infty} dz' \int_{0}^{\infty} \frac{C \rho_2}{\left(\rho_{\text{cyl}}^2 + z'^2\right)^3} \, 2\pi \rho_{\text{cyl}}\,d\rho_{\text{cyl}} = -\pi C \rho_2 \int_{z}^{\infty} \left[ -\frac{1}{2(\rho_{\text{cyl}}^2 + z'^2)^2} \right]_0^\infty dz' = -\frac{\pi C \rho_2}{2} \int_{z}^{\infty} \frac{dz'}{z'^4} = -\frac{\pi C \rho_2}{6 z^3}$$

2. <strong>Step 2: Sphere of Radius $R$ at Gap $D_0 \ll R$ Above the Flat Half-Space (Derjaguin Chord Approximation)</strong>
   Slice the sphere of radius $R$ into thin circular disks parallel to the substrate at height $z = D_0 + h$ above the surface ($0 \le h \le 2R$). By the Pythagorean theorem, the radius $a(h)$ of a slice at depth $h$ from the bottom of the sphere satisfies $a^2(h) = R^2 - (R - h)^2 = 2Rh - h^2 \approx 2Rh$ for $h \ll R$. Thus, the volume of a slice of thickness $dh$ is $dV(h) = \pi a^2(h)\,dh \approx 2\pi R h\,dh$. Integrating over $h \in [0, \infty)$:
   $$U_{\text{sphere-plane}}(D_0) = -\int_{0}^{\infty} \frac{\pi C \rho_2}{6 (D_0 + h)^3} \rho_1 (2\pi R h\,dh) = -\frac{\pi^2 C \rho_1 \rho_2 R}{3} \int_{0}^{\infty} \frac{h\,dh}{(D_0 + h)^3} = -\frac{\pi^2 C \rho_1 \rho_2 R}{6 D_0}$$

   Defining the <strong>Hamaker Constant $A_H$</strong>:
   $$A_H \equiv \pi^2 C \rho_1 \rho_2 \approx 10^{-19}\,\text{J} \quad (100\,\text{zJ})$$

For solids, reported Hamaker constants vary by material; an illustrative range is $(0.4\text{–}4.0)\times10^{-19}\,\text{J}$. This estimate uses $10^{-19}\,\text{J}$ ($100\,\text{zJ}$) as a representative value.

   we obtain the interaction energy $U_{\text{sphere-plane}}(D_0) = -\frac{A_H R}{6 D_0}$. Differentiating with respect to gap $D_0$ yields the <strong>magnitude of the macroscopic Van der Waals attraction for a spherical tip</strong>:

   $$\boxed{|F_{\text{vdW}}(D_0)| = \left|-\frac{\partial U_{\text{sphere-plane}}}{\partial D_0}\right| = \frac{A_H R}{6 D_0^2}}$$

   Similarly, for two flat parallel plates separated by gap $D_0$, the van der Waals attractive pressure (stress per unit area) and thermodynamic work of adhesion $W_{\text{ad}}$ are:
   $$P_{\text{vdW}}(D_0) = \frac{A_H}{6\pi D_0^3}, \qquad W_{\text{ad}} = \int_{D_0}^{\infty} P_{\text{vdW}}(D)\,dD = \frac{A_H}{12\pi D_0^2}$$

<strong>Numerical Verification for a Single Gecko Spatula</strong>:
Substituting $A_H \approx 1.0 \times 10^{-19}\,\text{J}$, effective spatula tip radius of curvature $R \approx 100\,\text{nm} = 10^{-7}\,\text{m}$, and atomic contact equilibrium spacing $D_0 \approx 0.35\,\text{nm} = 3.5 \times 10^{-10}\,\text{m}$:

$$F_{\text{vdW, spatula}} = \frac{(1.0 \times 10^{-19}\,\text{J})(1.0 \times 10^{-7}\,\text{m})}{6 \times (3.5 \times 10^{-10}\,\text{m})^2} \approx 1.36 \times 10^{-8}\,\text{N} = 13.6\,\text{nN}$$

Huber et al. reported an AFM adhesion force of about $10\,\text{nN}$ for an individual spatula (2005, *Biology Letters*). The $13.6\,\text{nN}$ figure here is an illustrative sphere-plane estimate based on assumed values for the Hamaker constant, tip radius, and gap. Its agreement with the measurement is at the order-of-magnitude level; the model does not reproduce the actual contact geometry or environmental conditions.

Using the assumed values $A_H=1.0\times10^{-19}\,\text{J}$ and $D_0=0.35\,\text{nm}$ gives $W_{\text{ad}}\approx21.6\,\text{mJ/m}^2$ ($\gamma=W_{\text{ad}}/2\approx10.8\,\text{mJ/m}^2$). For an ideal Lennard–Jones 6–12 potential,
$$w(D)=-\frac{A_H}{12\pi D_0^2}\left[\left(\frac{D_0}{D}\right)^2-\frac{1}{4}\left(\frac{D_0}{D}\right)^8\right],\qquad D_{\text{inst}}=3^{1/6}D_0\approx1.201D_0$$
$$\sigma_{\text{th}}\approx\frac{4}{3\sqrt{3}}\frac{W_{\text{ad}}}{D_0}\approx0.770\frac{W_{\text{ad}}}{D_0}\approx47.5\,\text{MPa}$$
This is an idealized local theoretical strength, not a measured adhesion strength of the gecko foot.

### 4.4 Evgeny Lifshitz's Quantum Field Theory of Macroscopic Bodies (1956)

Hamaker pairwise summation is a simplified approximation and does not fully account for many-body electromagnetic effects in condensed media. Lifshitz (1956) described the interaction between medium 1 (keratin) and medium 2 (substrate) across medium 3 using their frequency-dependent dielectric responses on the imaginary Matsubara-frequency axis. A practical optical approximation presented by Israelachvili uses static dielectric constants and visible-light refractive indices:

$$A_{132} \approx \frac{3}{4} k_B T \left(\frac{\varepsilon_1 - \varepsilon_3}{\varepsilon_1 + \varepsilon_3}\right)\left(\frac{\varepsilon_2 - \varepsilon_3}{\varepsilon_2 + \varepsilon_3}\right) + \frac{3\hbar \omega_e}{8\sqrt{2}} \frac{(n_1^2 - n_3^2)(n_2^2 - n_3^2)}{\sqrt{n_1^2 + n_3^2}\sqrt{n_2^2 + n_3^2}\left(\sqrt{n_1^2 + n_3^2} + \sqrt{n_2^2 + n_3^2}\right)}$$

The first term approximates the zero-frequency electrostatic and polar contributions (Keesom and Debye). The second approximates optical dispersion (London), using a principal electronic absorption frequency of $\omega_e\approx3\times10^{16}\,\text{rad/s}$. This two-term approximation simplifies the frequency dependence; it does not replace the full dielectric response of all three media. Refractive index alone therefore cannot uniquely predict adhesion.

This framework suggests possible mechanisms, while the experiments establish only behavior under their tested conditions:

1. <strong>Why can adhesion occur on hydrophobic GaAs?</strong> GaAs repels water, yet its visible-light refractive index is roughly $n_2\approx3.3\text{–}3.8$. In the optical approximation, that contrast may contribute to the London dispersion term. This is a model explanation. Autumn et al. (2002) compared GaAs with Si, not with glass, and found no significant difference in toe shear stress: $0.213\pm0.007\,\text{N/mm}^2$ on GaAs and $0.218\pm0.008\,\text{N/mm}^2$ on Si ($P>0.5$; [primary study](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)).
2. <strong>Why is adhesion weak on dry PTFE?</strong> Weak adhesion on dry PTFE has been reported. Its low refractive index and polarizability response may contribute, but the cause cannot be assigned to those properties alone. Stark et al. (2013) reported weaker whole-animal shear adhesion on dry PTFE and stronger adhesion on PTFE underwater ([primary study](https://pmc.ncbi.nlm.nih.gov/articles/PMC3631644/); [2015 study](https://doi.org/10.1098/rsif.2015.0464)).
3. <strong>How does adhesion change underwater?</strong> Replacing air with water as medium 3 changes dielectric response and interfacial energy. Stark et al. (2013) reported lower underwater shear adhesion on hydrophilic surfaces, no significant difference on intermediate or hydrophobic test surfaces, and stronger underwater adhesion on PTFE. A 2014 study examined whether an air layer (plastron) around the superhydrophobic toe pads displaces water from the interface ([primary study](https://pubmed.ncbi.nlm.nih.gov/24944119/)). These findings show that underwater adhesion depends on the surface and test conditions; they do not establish one mechanism or strength for every hydrophobic surface.

Visible-light refractive index is a rough indicator of dispersion interactions. Without the frequency-dependent dielectric responses of all three media, the Hamaker constant or adhesion cannot be uniquely ranked across surfaces. The GaAs/Si measurements and the dry/wet PTFE results do not determine exact Hamaker constants or a single cause of sliding.

## 5. How Dividing Contact Can Strengthen Adhesion: JKR Contact Mechanics and the Contact-Splitting Principle

We now turn to the contact mechanics used to explain why subdivision can favor adhesion. If the total apparent pad area $A_0$ stays fixed, why is it distributed among so many nanoscale spatulae? Earlier estimates put their number at roughly one to two billion across all four feet.

Following microscopic wall roughness is one geometric reason. Another is the idealized result of Arzt, Gorb, and Spolenak (2003): with fixed total area and similar contacts, dividing the area into $N$ contacts can increase total pull-off force in proportion to $\sqrt{N}$. This depends on the model assumptions; it does not mean that all real spatulae bear load at the same time.

### 5.1 Derivation of the JKR Pull-Off Force (Johnson, Kendall, & Roberts, 1971)

In classical Hertzian contact mechanics (Heinrich Hertz, 1882), an elastic sphere pressed against a flat substrate by a compressive load $P$ forms a circular contact of radius $a_{\text{Hertz}} = \left(\frac{3 R P}{4 E^*}\right)^{1/3}$. Because Hertz theory omits surface adhesion, it cannot support a tensile load and predicts zero pull-off force ($P_{\text{pull-off}} = 0$).

In 1971, <strong>Kenneth L. Johnson, Kevin Kendall, and Alan D. Roberts</strong> (*Proc. R. Soc. Lond. A* 324:301–313, *"Surface energy and the contact of elastic solids"*) incorporated the thermodynamic work of adhesion $W_{\text{ad}} = \gamma_1 + \gamma_2 - \gamma_{12}$ into elastic contact theory. For van der Waals contact, the estimate used here is $W_{\text{ad}} \approx \frac{A_H}{12\pi D_0^2} \approx 30\text{–}60\,\text{mJ/m}^2$. For a sphere of radius $R$ and effective modulus $E^* = \left(\frac{1-\nu_1^2}{E_1} + \frac{1-\nu_2^2}{E_2}\right)^{-1}$ in adhesive contact of radius $a$ with a flat substrate under normal load $P$:
- The stored elastic strain energy is $U_E(a, P)$,
- The mechanical potential energy of the load is $U_M(a, P)$,
- The interfacial surface energy gained by forming contact area $\pi a^2$ is $U_S(a) = -\pi a^2 W_{\text{ad}}$.

Minimizing the total free energy $U_{\text{total}} = U_E + U_M + U_S$ with respect to contact radius $a$ ($\frac{\partial U_{\text{total}}}{\partial a} = 0$, equivalent to Griffith's fracture criterion at the contact perimeter) yields the <strong>JKR Equilibrium Contact Equation</strong>:

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

Notice that at zero applied load ($P = 0$), surface energy spontaneously pulls the sphere into a finite contact radius $a_0 = \left(\frac{9\pi W_{\text{ad}} R^2}{2 E^*}\right)^{1/3} > 0$.
When a tensile (negative) load $P < 0$ is applied to pull the sphere off the surface, the contact radius $a$ shrinks until the discriminant inside the square root reaches zero ($\frac{\partial P}{\partial a} = 0$), at which point the contact becomes mechanically unstable and detaches catastrophically:

$$6\pi W_{\text{ad}} R P_{\text{crit}} + (3\pi W_{\text{ad}} R)^2 = 0 \implies P_{\text{crit}} = -\frac{3}{2}\pi W_{\text{ad}} R$$

Thus, the <strong>JKR Pull-Off Force $F_{\text{JKR}}^{(1)}$ of a single spherical contact of radius $R$</strong> is:

$$\boxed{F_{\text{JKR}}^{(1)} = \frac{3}{2}\pi W_{\text{ad}} R}$$

*(Note: In the alternative Derjaguin–Muller–Toporov [DMT, 1975] limit applicable to stiffer, smaller-radius tips where the Tabor parameter $\mu_T = \left(\frac{R W_{\text{ad}}^2}{E^{*2} D_0^3}\right)^{1/3} \ll 1$, the pull-off force is $F_{\text{DMT}}^{(1)} = 2\pi W_{\text{ad}} R$. In both JKR and DMT limits, the pull-off force scales linearly with radius and is independent of elastic modulus. The intermediate Maugis–Dugdale (1992) regime transitions between these coefficients as its parameter changes; therefore, the same $\sqrt{N}$ contact-splitting factor cannot be assumed when subdivision moves contacts across regimes.)*

### 5.2 Proof of the Contact Splitting $\sqrt{N}$ Amplification Law (Arzt, Gorb, & Spolenak, 2003)

Consider a single macroscopic spherical pad of apparent radius $R_0$ and projected area $A_0 = \pi R_0^2$. Its JKR pull-off force is:

$$F_{\text{JKR}}^{(1)} = \frac{3}{2}\pi W_{\text{ad}} R_0$$

Now, let us split this single contact of apparent area $A_0 = \pi R_0^2$ into <strong>$N$ smaller, self-similar spherical sub-contacts</strong>, each of radius of curvature $r_N$, such that the total projected area is conserved (or occupies a constant areal packing fraction $\phi$):

$$N \cdot \pi r_N^2 = \pi R_0^2 \implies r_N = \frac{R_0}{\sqrt{N}}$$

By the JKR equation, the pull-off force $f_i$ of a single sub-contact of radius $r_N$ is reduced by $1/\sqrt{N}$:

$$f_i = \frac{3}{2}\pi W_{\text{ad}} r_N = \frac{3}{2}\pi W_{\text{ad}} \left(\frac{R_0}{\sqrt{N}}\right) = \frac{1}{\sqrt{N}} F_{\text{JKR}}^{(1)}$$

However, because there are $N$ such sub-contacts acting in parallel across the pad, the <strong>total pull-off force $F_{\text{total}}(N)$ of the entire subdivided array</strong> is:

$$F_{\text{total}}(N) = N \cdot f_i = N \cdot \frac{3}{2}\pi W_{\text{ad}} \left(\frac{R_0}{\sqrt{N}}\right) = \sqrt{N} \left(\frac{3}{2}\pi W_{\text{ad}} R_0\right)$$

$$\boxed{F_{\text{total}}(N) = \sqrt{N} \, F_{\text{JKR}}^{(1)}}$$

Let us appreciate the breathtaking power of this $\sqrt{N}$ scaling law:
- Splitting a contact into $N=100$ equal subcontacts gives an idealized tenfold increase, since $\sqrt{100}=10$.
- Splitting it into $N=10{,}000$ equal subcontacts gives an idealized hundredfold increase, since $\sqrt{10^4}=100$.
- Splitting a contact pad into $N\approx10^9$ (one billion) nanoscale spatulae—without changing apparent pad area $A_0$ or surface chemistry $W_{\text{ad}}$—<strong>gives an idealized increase of $\sqrt{10^9}\approx31{,}623$ (over thirty thousandfold)!</strong>
- Physically, why does contact splitting amplify force? Because JKR detachment is governed by perimeter crack propagation ($\propto R$), subdividing an area $\pi R_0^2$ into $N$ circles of radius $R_0/\sqrt{N}$ increases the <strong>total contact perimeter length</strong> from $2\pi R_0$ to $N \cdot 2\pi(R_0/\sqrt{N}) = \sqrt{N} \cdot 2\pi R_0$.



This is an idealized result: it assumes comparable apparent area and surface conditions, equal load sharing, and that all subcontacts remain in the same JKR contact regime. It does not guarantee simultaneous load bearing by every real contact or preserve the $\sqrt{N}$ factor across a regime change.
### 5.3 Allometric Scaling in Comparative Adhesive Structures

Arzt, Gorb, and Spolenak (2003) used the contact splitting equation to explain why heavier climbing animals evolve progressively finer and denser adhesive hairs. Under isometric geometric scaling with characteristic body length $L$:
- Animal body mass (and weight) scales with volume: $m \propto L^3$.
- Pad area scales with surface area: $A_0 \propto R_0^2 \propto L^2 \propto m^{2/3}$ (so $R_0 \propto L \propto m^{1/3}$).

Thus, the weight-to-pad-area ratio grows as $m / A_0 \propto m^{1/3}$. For the total JKR pull-off force $F_{\text{total}}(N) \propto \sqrt{N} R_0$ to keep pace with body weight $m$:

$$\sqrt{N} R_0 \propto m \implies \sqrt{N} \propto \frac{m}{R_0} \propto \frac{m}{m^{1/3}} = m^{2/3} \implies N \propto m^{4/3}$$

Dividing by the pad area $A_0 \propto m^{2/3}$ gives the required <strong>areal density of terminal adhesive contacts $\rho_A = N / A_0$</strong> as a function of body mass $m$:

$$\boxed{\rho_A = \frac{N}{A_0} \propto \frac{m^{4/3}}{m^{2/3}} = m^{2/3}, \qquad d_{\text{tip}} \propto \rho_A^{-1/2} \propto m^{-1/3}}$$

Arzt, Gorb, and Spolenak (2003) compared terminal contact-element density $N_A$ with body mass $m$ across hairy attachment systems from several animal groups, including insects, spiders, and geckos. Their reported fit was $\log N_A = 13.8 + 0.699\log m$ ($m$ in kg, $N_A$ in $\text{m}^{-2}$; $R=0.919$), close to the $2/3$ slope predicted by their self-similar contact model. The paper does not report measurements from 300 species; this is a trend in the comparative sample, not proof of a universal law for all animals.

The paper reports terminal-element diameters from $0.2$ to $5.0\,\mu\text{m}$ in the animals studied. The species-by-species body-mass, density, and adhesion-mechanism values in the previous table were not supported by the reported regression, so that table is omitted.

### 5.4 Flaw Insensitivity and Adaptation to Fractal-Rough Surfaces

How does nanoscale contact size relate to robust adhesion? One relevant quantity is the dimensionless Tabor parameter:
The nanometer-scale contact radii considered here are approximately $r_N \approx 50\text{–}100\,\text{nm}$.

$$
\mu_T = \left( \frac{R W_{\text{ad}}^2}{E^{*2} D_0^3} \right)^{1/3}
$$

Soft macroscopic spheres ($\mu_T \gg 5$) approach the JKR limit, with $F_{\text{pull}} = \frac{3}{2}\pi W_{\text{ad}}R$; hard nanoscale tips ($\mu_T \ll 0.1$) approach the DMT limit, with $F_{\text{pull}} = 2\pi W_{\text{ad}}R$. The idealized $\sqrt{N}$ relation can be derived when the subdivided contacts remain in the same model regime while projected total area and surface conditions are held fixed. In the intermediate Maugis–Dugdale regime, the coefficient depends on a transition parameter that can also change with contact size, so one coefficient or a universal $\sqrt{N}$ rule should not be assumed across regimes.

In 2004, <strong>Huajian Gao and Haimin Yao</strong> (*PNAS* 101:7851–7856, *"Shape insensitive optimal adhesion of nanoscale fibrillar structures"*) analyzed when a fiber's adhesion becomes less sensitive to tip shape. For the model and parameter values used here, the critical radius is:

$$r \le r_{\text{crit}} = \frac{8}{\pi} \frac{E^* W_{\text{ad}}}{\sigma_{\text{th}}^2} \approx 170\,\text{nm} \quad (d_{\text{crit}} \approx 340\,\text{nm})$$
$$
r_{\text{crit}} \approx \frac{8}{\pi} \frac{(2 \times 10^9\,\text{Pa})(0.03\,\text{J/m}^2)}{(3 \times 10^7\,\text{Pa})^2} \approx 1.7 \times 10^{-7}\,\text{m} = 170\,\text{nm} \quad (d_{\text{crit}} \approx 340\,\text{nm})
$$


(where $\sigma_{\text{th}} \approx W_{\text{ad}}/D_0 \approx 20\text{–}100\,\text{MPa}$ is an approximate theoretical cohesive strength). In Gao and Yao's model, the singular-shape and optimal-shape adhesion strengths converge near a critical size, making adhesion less sensitive to local tip geometry. This is a model result, not proof that cracks cannot nucleate in every real spatula or that gecko spatula dimensions evolved to match this value. The reported $100\text{–}200\,\text{nm}$ spatula width is a width, while $r_{\text{crit}}$ is a radius; they should not be compared as identical measurements.

Many natural surfaces have roughness across multiple length scales. Over a limited measured range, some self-affine surfaces can be approximated by a power spectrum $C(q) \propto q^{-2(1+H)}$; the exponent $H$ depends on the material and measurement range. Yao and Gao's 2006 hierarchical-fiber model predicts improved flaw tolerance across scales under its assumptions. It also identifies fiber fracture as a limit, so the model does not establish that detachment of one real spatula can never affect neighboring contacts or that whole-pad failure is impossible.

---

## 6. Directional Adhesion and Controlled Toe-Pad Release

Strong attachment and controlled release are separate mechanical questions. Geckos hyperextend their toes during gait to disengage the adhesive pads. For release mechanics, generic thin-film peeling models must be distinguished from the directional adhesion measured in gecko setal arrays and toes.
<strong>How does a gecko combine strong attachment with controlled release during walking?</strong>

Autumn et al. (2006) did not support explaining gecko toe detachment with a simple tape-peeling force law. Their measurements instead supported frictional adhesion, in which adhesion depends on shear. Toe hyperextension is observed during release, but that kinematic motion does not validate applying Kendall’s peel equation to predict the gecko’s force or a near-zero detachment load.

```mermaid
flowchart TD
    subgraph Attach["Attachment: shear-dependent frictional adhesion"]
        A1["Toe pad contacts substrate"] --> A2["Setal array is sheared along its natural curvature"]
        A2 --> A3["Adhesion increases with shear force"]
    end
    subgraph Detach["Release: observed toe hyperextension"]
        D1["Toe hyperextends during release"] --> D2["Mean detachment angle: live toe 25.5 ± 0.2°"]
        D2 --> D3["Isolated array: 24.6 ± 0.9°; isolated seta: 30.0 ± 0.27°"]
    end
    Attach --> Detach
```

### 6.1 Kendall’s Elastic-Film Peeling Equation (1975) as a General Model

In 1975, Kendall analyzed the peeling of an elastic film from a rigid substrate. The equation below is a general thin-film result; Autumn et al. (2006) found that a macroscopic tape-peeling force law did not explain gecko toe detachment. Do not use the equation to infer gecko toe forces or release times.

Suppose the peel front advances by an infinitesimal distance $\Delta x$:
1. <strong>Surface Energy Consumed ($\Delta U_{\text{surf}}$)</strong>:
   Creating new interface of area $b \Delta x$ requires the fracture energy $R(\dot{c})$ per unit area at crack speed $\dot{c}$. Kendall notes that this energy is not the thermodynamic work of adhesion and may include irreversible losses:
   $$\Delta U_{\text{surf}} = b R(\dot{c}) \Delta x$$
2. <strong>Elastic Strain Energy Stored in the Newly Peeled Element ($\Delta U_{\text{el}}$)</strong>:
   Once detached from the rigid substrate, the segment $\Delta x$ experiences uniaxial tensile stress $\sigma = \frac{F_{\text{peel}}}{bd}$ and longitudinal strain $\varepsilon = \frac{F_{\text{peel}}}{bdE}$. The elastic strain energy stored in volume $bd\Delta x$ is:
   $$\Delta U_{\text{el}} = \frac{1}{2} (b d \Delta x) E \varepsilon^2 = \frac{F_{\text{peel}}^2}{2 b d E} \Delta x$$
3. <strong>Mechanical Work Done by the External Force ($\Delta W_{\text{ext}}$)</strong>:
   As $\Delta x$ peels off and stretches by $(1 + \varepsilon)$, the point of application of $F_{\text{peel}}$ moves along the force direction by $\Delta s = \Delta x (1 - \cos\theta) + \varepsilon \Delta x = \Delta x \left[(1 - \cos\theta) + \frac{F_{\text{peel}}}{bdE}\right]$. Thus, the external work done is:
   $$\Delta W_{\text{ext}} = F_{\text{peel}} \Delta s = F_{\text{peel}} \Delta x (1 - \cos\theta) + \frac{F_{\text{peel}}^2}{b d E} \Delta x$$

Applying Griffith's energy conservation balance ($\Delta W_{\text{ext}} - \Delta U_{\text{el}} = \Delta U_{\text{surf}}$) and dividing through by $b \Delta x$ yields <strong>Kendall's Elastic Peel Equation</strong>:

$$\boxed{\left(\frac{F_{\text{peel}}}{b}\right)^2 \frac{1}{2 d E} + \frac{F_{\text{peel}}}{b}(1 - \cos\theta) = R(\dot{c})}$$

The limiting cases illustrate the film model only. As $\theta \to 0$, the geometric term vanishes and elastic stretching controls the force; for an inextensible film, $F/b \approx R(\dot{c})/(1-\cos\theta)$. These idealized limits are not a quantitative description of gecko setae or toe release.

### 6.2 Frictional Adhesion and Measured Detachment Angles

Autumn et al. (2006) measured isolated setal arrays and live gecko toes. Adhesion in arrays dragged along their natural curvature increased with shear force. The mean detachment angle was $25.5\pm0.2^\circ$ for a live toe ($N=181$), $24.6\pm0.9^\circ$ for isolated arrays, and $30.0\pm0.27^\circ$ for isolated setae. The near-constant angle across the tested force range supported frictional adhesion and led the authors to reject a macroscopic tape-peeling model for gecko toes.

Toe hyperextension is a release movement observed in gecko locomotion. It should not be conflated with Kendall’s elastic-film model: the 2006 force measurements do not support using peel angle alone to calculate gecko detachment force, nor do they establish a $15\,\text{ms}$ release time or a force below $0.1\,\text{mN}$.
---

## 7. Contact Self-Cleaning and Biomimetic Engineering (From Stickybot to NASA Space Grippers)

### 7.1 Dry Contact Self-Cleaning (Hansen & Autumn, 2005)

Hansen and Autumn contaminated live gecko toes and isolated seta arrays with silica–alumina microspheres of mean radius $2.5\,\mu\text{m}$, then measured shear force during repeated contacts with clean glass. After eight simulated steps, live toes recovered a mean $35.65\%$ (SD $34.09\%$) of the force lost to contamination, enough for one toe to support the animal's body weight. Isolated setal arrays recovered a mean $51.00\%$ (SD $23.64\%$) of lost force after four simulated contacts.

The authors compared interaction energies for a spherical particle with a wall and with spatulae. In their model for a particle of radius $R_p=2.5\,\mu\text{m}$ and spatula radius of curvature $R_s=0.1\,\mu\text{m}$, more than 26 simultaneous spatula contacts would be needed to make detachment from the spatulae harder than detachment from the wall, assuming comparable Hamaker constants and gap distances. If the Hamaker constants differ by up to a factor of two, the threshold is 13 contacts. The gap distance was not measured, and the authors report that relatively few spatulae contact a single particle. Transfer to a clean substrate is therefore a model-based explanation. For their estimate of a $2.5\,\mu\text{m}$ particle on the distalmost lamella at a 30-Hz step frequency, the inertial force on the particle was over two orders of magnitude below the adhesion of a single spatula. Foot motion alone therefore cannot explain the basic cleaning mechanism. Toe movements such as hyperextension may still help by sliding or rolling particles; substrate–particle interactions are needed to explain the underlying process.

### 7.2 Gecko-Inspired Adhesives and Space Grippers

1. <strong>Microfabricated pillars (Geim et al., 2003)</strong>: Andre Geim and colleagues fabricated polyimide micro-pillars and demonstrated a small Spider-Man toy held against glass.

2. <strong>Human glass-wall climbing (Hawkes et al., 2015)</strong>: Stanford researchers combined gecko-inspired adhesive patches with a load-sharing mechanism; a 70 kg person climbed vertical glass using $140\,\text{cm}^2$ of adhesive per hand ([study](https://doi.org/10.1098/rsif.2014.0675)). Separately, JPL says floating targets in a zero-gravity airplane test were released with “near-zero force”; this is the agency's description, not a claim that measured force was exactly zero ([JPL project](https://www-robotics.jpl.nasa.gov/what-we-do/research-tasks/gecko-like-adhesives-for-orbital-debris-applications/)). In a separate DARPA Z-Man demonstration, a roughly 99 kg climber ascended and descended 25 ft (about 7.6 m) of glass and carried an additional 50 lb (about 23 kg) in one trial ([DARPA report](https://www.darpa.mil/news/2014/z-man-program-demonstration)).

3. <strong>Carbon nanotube arrays (Qu et al., 2008)</strong>: Vertically aligned carbon nanotubes with curly, entangled top segments generated shear adhesion near $100\,\text{N/cm}^2$ and much weaker normal adhesion for easier release. The paper's abstract reports this shear value as almost ten times that of a gecko foot ([study](https://doi.org/10.1126/science.1159503)).

4. <strong>NASA JPL grippers and ISS Astrobee</strong>: JPL reports tests on more than 30 spacecraft surface types and in a thermal-vacuum chamber at $-60\,^{\circ}\text{C}$; it gives no percentage for retained performance ([2014 JPL report](https://www.jpl.nasa.gov/news/gecko-grippers-get-a-microgravity-test-flight/)). NASA separately reported a 2021 test of gecko-inspired adhesive with Astrobee aboard the ISS ([NASA report](https://www.nasa.gov/image-article/sticking-around-astrobee-tests-gecko-inspired-adhesives-space/)).

---

## 8. Synthesis: Gecko Adhesion Across Scales

Gecko attachment combines intermolecular forces, hierarchical structures, contact mechanics, and movements during walking. Experiments under dry conditions support van der Waals interactions as an important contribution to adhesion. They do not show that surface roughness, humidity, or other environmental effects are negligible in every setting.

1. With assumed parameters, a sphere-plane Hamaker model gives an illustrative estimate of about $13.6\,\text{nN}$ for one spatula. Huber et al. reported an AFM adhesion force of about $10\,\text{nN}$ for an individual spatula. This is agreement in order of magnitude; it does not show that the model reproduces the actual contact geometry or environment.
2. The measured effective modulus of a seta array varies with loading direction. Dahlquist’s value of about $100\,\text{kPa}$ is an empirical guideline for pressure-sensitive adhesives, not a universal condition that guarantees conformity of every gecko contact to every surface.
3. In an idealized JKR model with fixed total area, splitting contact into $N$ smaller contacts gives a pull-off force proportional to $\sqrt{N}$. This is a model result under stated assumptions; it does not mean that all real spatulae carry load simultaneously or establish a maximum whole-animal load.
4. Experiments found shear-dependent frictional adhesion and observed toe hyperextension during release. Contact self-cleaning was also measured under specific test conditions. Kendall’s thin-film peeling equation is a general model, not a measured law for gecko detachment force or release time.

Together, these findings describe a multiscale attachment system whose behavior depends on contact geometry, direction, and test conditions.

These findings also show that gecko attachment cannot be explained by a single equation or material property alone.

---

## References

1. Aristotle (c. 350 BCE). *Historia Animalium* (*History of Animals*), Book IX, Part 9.
2. Dellit, W.-D. (1934). "Zur Anatomie und Physiologie der Geckozehe." *Jenaische Zeitschrift für Naturwissenschaft*, 68, 613–656.
3. Ruibal, R., & Ernst, V. (1965). "The structure of the digital setae of lizards." *Journal of Morphology*, 117(3), 271–293.
4. London, F. (1930). "Zur Theorie und Systematik der Molekularkräfte." *Zeitschrift für Physik*, 63(3–4), 245–279.
5. Hamaker, H. C. (1937). "The London–van der Waals attraction between spherical particles." *Physica*, 4(10), 1058–1072.
6. Lifshitz, E. M. (1956). "The theory of molecular attractive forces between solids." *Soviet Physics JETP*, 2(1), 73–83.
7. Dahlquist, C. A. (1966). "Tack." In *Adhesion: Fundamentals and Practice* (pp. 143–151). McLaren and Sons, London.
8. Johnson, K. L., Kendall, K., & Roberts, A. D. (1971). "Surface energy and the contact of elastic solids." *Proceedings of the Royal Society of London. A. Mathematical and Physical Sciences*, 324(1558), 301–313. [DOI: 10.1098/rspa.1971.0141](https://doi.org/10.1098/rspa.1971.0141).
9. Kendall, K. (1971). "The adhesion and surface energy of elastic solids." *Journal of Physics D: Applied Physics*, 4(8), 1186–1195. https://doi.org/10.1088/0022-3727/4/8/320.
10. Autumn, K., Liang, Y. A., Hsieh, S. T., Zesch, W., Chan, W. P., Kenny, T. W., Fearing, R., & Full, R. J. (2000). "Adhesive force of a single gecko foot-hair." *Nature*, 405(6787), 681–685.
11. Autumn, K., Sitti, M., Liang, Y. A., Peattie, A. M., Hansen, W. R., Sponberg, S., Kenny, T. W., Fearing, R., Israelachvili, J. N., & Full, R. J. (2002). "Evidence for van der Waals adhesion in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 99(19), 12252–12256. [DOI: 10.1073/pnas.192252799](https://doi.org/10.1073/pnas.192252799).
12. Arzt, E., Gorb, S., & Spolenak, R. (2003). "From micro to nano contacts in biological attachment devices." *Proceedings of the National Academy of Sciences (PNAS)*, 100(19), 10603–10606. [DOI: 10.1073/pnas.1534701100](https://doi.org/10.1073/pnas.1534701100).
13. Geim, A. K., Dubonos, S. V., Grigorieva, I. V., Novoselov, K. S., Zhukov, A. A., & Shapoval, S. Y. (2003). "Microfabricated adhesive mimicking gecko foot-hair." *Nature Materials*, 2(7), 461–463. https://doi.org/10.1038/nmat917.
14. Gao, H., & Yao, H. (2004). "Shape insensitive optimal adhesion of nanoscale fibrillar structures." *Proceedings of the National Academy of Sciences (PNAS)*, 101(21), 7851–7856. https://doi.org/10.1073/pnas.0400757101.
15. Hansen, W. R., & Autumn, K. (2005). "Evidence for self-cleaning in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 102(2), 385–389. https://doi.org/10.1073/pnas.0408304102.
16. Huber, G., Mantz, H., Spolenak, R., Mecke, K., Jacobs, K., Gorb, S. N., & Arzt, E. (2005). "Evidence for capillarity contributions to gecko adhesion from single spatula nanomechanical measurements." *Proceedings of the National Academy of Sciences (PNAS)*, 102(45), 16293–16296.
17. Autumn, K., Dittmore, A., Santos, D., Spenko, M., & Cutkosky, M. (2006). "Frictional adhesion: a new angle on gecko attachment." *Journal of Experimental Biology*, 209(18), 3569–3579. https://doi.org/10.1242/jeb.02486.
18. Qu, L., Dai, L., Stone, M., Xia, Z., & Wang, Z. L. (2008). "Carbon nanotube arrays with strong shear binding-on and easy normal lifting-off." *Science*, 322(5899), 238–242. https://doi.org/10.1126/science.1159503.
19. Hawkes, E. W., Eason, E. V., Christensen, D. L., & Cutkosky, M. R. (2015). "Human climbing with efficiently scaled gecko-inspired dry adhesives." *Journal of the Royal Society Interface*, 12(102), 20140675. https://doi.org/10.1098/rsif.2014.0675.
20. Jiang, H., Hawkes, E. W., Fuller, C., Estrada, M. A., Suresh, S. A., Abcouwer, N., Han, A. K., Wang, S., Ploch, C. J., Parness, A., & Cutkosky, M. R. (2017). "Actuation-controlled gecko adhesive grippers for robotic manipulation on orbital debris." *Science Robotics*, 2(7), eaan4545.
21. Yao, H., & Gao, H. (2006). "Mechanics of robust and releasable adhesion in biology: Bottom–up designed hierarchical structures of gecko." *Journal of the Mechanics and Physics of Solids*, 54(6), 1120–1146. https://doi.org/10.1016/j.jmps.2006.01.002.
22. Maugis, D. (1992). "Adhesion of spheres: The JKR-DMT transition using a Dugdale model." *Journal of Colloid and Interface Science*, 150(1), 243–269. https://doi.org/10.1016/0021-9797(92)90285-T.
23. Kendall, K. (1975). "Thin-film peeling—the elastic term." *Journal of Physics D: Applied Physics*, 8(13), 1449–1452. https://doi.org/10.1088/0022-3727/8/13/005.
24. Huber, G., Gorb, S. N., Spolenak, R., & Arzt, E. (2005). “Resolving the nanoscale adhesion of individual gecko spatulae by atomic force microscopy.” *Biology Letters*, 1(1), 2–4. https://doi.org/10.1098/rsbl.2004.0254.
25. Stark, A. Y., Badge, I., Wucinich, N. A., Sullivan, T. W., Niewiarowski, P. H., & Dhinojwala, A. (2013). “Surface wettability plays a significant role in gecko adhesion underwater.” *Proceedings of the National Academy of Sciences (PNAS)*, 110(16), 6340–6345. https://doi.org/10.1073/pnas.1219317110.
26. Stark, A. Y., Dryden, D. M., Olderman, J., Peterson, K. A., Niewiarowski, P. H., French, R. H., & Dhinojwala, A. (2015). “Adhesive interactions of geckos with wet and dry fluoropolymer substrates.” *Journal of the Royal Society Interface*, 12(108), 20150464. https://doi.org/10.1098/rsif.2015.0464.
27. Russell, A. P., Delannoy, S. M., & Garner, A. M. (2026). “Integrative architecture and structural boundaries of the subdigital adhesive toe pads of Gekko gecko (Linnaeus, 1758) and guidelines for toe pad demarcation in other geckos.” *Journal of Anatomy*. First published online September 27, 2026. https://doi.org/10.1111/joa.70251.
28. Derjaguin, B. V., Muller, V. M., & Toporov, Y. P. (1975). "Effect of contact deformations on the adhesion of particles." *Journal of Colloid and Interface Science*, 53(2), 314–326. [DOI: 10.1016/0021-9797(75)90018-1](https://doi.org/10.1016/0021-9797(75)90018-1).
29. Tabor, D. (1977). “Surface forces and surface interactions.” *Journal of Colloid and Interface Science*, 58(1), 2–13. https://doi.org/10.1016/0021-9797(77)90366-6.
30. Rasmussen, M. H., Holler, K. R., Baio, J. E., Jaye, C., Fischer, D. A., Gorb, S. N., & Weidner, T. (2022). "Evidence that gecko setae are coated with an ordered nanometre-thin lipid film." *Biology Letters*, 18(7), 20220093. https://doi.org/10.1098/rsbl.2022.0093.
31. Holler, K. R., Rasmussen, M. A., Baio, J. E., Jaye, C., Fischer, D. A., Gorb, S. N., & Weidner, T. (2022). "Structure of keratins in adhesive gecko setae determined by near-edge X-ray absorption fine structure spectromicroscopy." *The Journal of Physical Chemistry Letters*, 13(9), 2193–2196. https://doi.org/10.1021/acs.jpclett.2c00004.
