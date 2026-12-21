---
title: "Is Sand a Solid or a Liquid? The Strange Physics of Granular Matter and the Jamming Transition"
date: 2026-10-14T01:00:00+09:00
slug: "granular-matter-physics-jamming-transition-friction-sand-rheology"
image: "eyecatch.jpg"
math: true
draft: false
categories:
  - "Science"
  - "Physics"
tags:
  - "Granular Matter"
  - "Jamming Transition"
  - "Force Chains"
  - "Hourglass Rheology"
  - "Dilatancy"
  - "Nonlinear Physics"
---

Scoop up a handful of dry beach sand, and the tiny grains slip smoothly through your fingers like water. Yet, heap that very same sand into a mound and stand upon it, and it supports your full body weight as rigidly as a slab of reinforced concrete. Pour sand into a funnel or an hourglass, and it flows like a viscous fluid—yet, unlike water escaping a reservoir, its drainage rate remains perfectly constant from the moment the top bulb is full until the very last grain drops, completely oblivious to the height of the column above it. Vibrate a container of mixed grains, and instead of sinking according to density, the largest and heaviest Brazil nuts spontaneously rise to the surface.

Sand, grain, sugar, pharmaceutical powders, coal heaps, and cosmic regolith blanketing distant asteroids—all of these macroscopic collections of discrete particles are known in physics as <strong>granular matter</strong>.

Granular materials defy simple classification into the classical states of matter (solid, liquid, or gas). Because individual macroscopic grains have thermal energies ($k_B T$) that are completely negligible compared to their gravitational potential energy, and because mechanical energy is irreversibly dissipated through friction and inelastic collisions, granular matter constitutes an inherently non-thermal, far-from-equilibrium system. The Nobel laureate Pierre-Gilles de Gennes famously championed granular physics as the "fourth state of matter," heralding it as one of the most intellectually fertile frontiers of modern condensed matter physics.

In this comprehensive treatise, we delve deep into the counterintuitive mechanics of granular media. We will trace the rigorous mathematical derivation of the Janssen effect and stress saturation in silos, visualize the invisible skeleton of force chains via photoelasticity, dissect Reynolds dilatancy and the Beverloo law of hourglass discharge, explore the revolutionary Liu-Nagel Jamming Transition, unravel the mechanisms of the Brazil nut effect, and survey how self-organized criticality shapes everything from sand avalanches to planetary exploration.

---

## 1. The Fourth State of Matter: Athermal Nature and Dissipation

### 1.1 Thermal Fluctuations Are Negligible at the Grain Scale

In conventional molecular fluids and gases governed by classical equilibrium thermodynamics, absolute temperature $T$ dictates a characteristic thermal kinetic energy scale $k_B T$, where $k_B$ is the Boltzmann constant (at room temperature $300\,\text{K}$, $k_B T \approx 4.14 \times 10^{-21}\,\text{J}$). This energy drives perpetual Brownian motion, molecular diffusion, and entropic elasticity.

Now consider a single, modest grain of quartz sand with diameter $d = 1\,\text{mm}$ and density $\rho = 2.5 \times 10^3\,\text{kg/m}^3$. Its individual mass $m$ is given by:
$$m = \frac{\pi}{6} \rho d^3 \approx \frac{3.1416}{6} \times 2500 \times (10^{-3})^3 \approx 1.31 \times 10^{-6}\,\text{kg} = 1.31\,\text{mg}$$

To elevate this grain vertically by a distance equal to its own diameter ($h = 1\,\text{mm}$), the gravitational potential energy required is:
$$\Delta E_g = m g h = (1.31 \times 10^{-6}\,\text{kg}) \times (9.8\,\text{m/s}^2) \times (10^{-3}\,\text{m}) \approx 1.28 \times 10^{-8}\,\text{J}$$

Comparing this gravitational scale to the ambient thermal energy:
$$\frac{\Delta E_g}{k_B T} \approx \frac{1.28 \times 10^{-8}\,\text{J}}{4.14 \times 10^{-21}\,\text{J}} \approx 3.1 \times 10^{12}$$

Gravitational energy dominates room-temperature thermal fluctuations by <strong>more than twelve orders of magnitude (over three trillion times)</strong>! 

This comparison shows that thermal fluctuations are usually negligible for rearranging grains about 1 mm across on the grain-size scale. It does not mean that the thermodynamic temperature, or every quantity called an “effective temperature,” is absolute zero. In driven granular systems, a granular temperature may instead describe velocity fluctuations; its meaning and value depend on the state and on the definition used.（[Baldassarri et al. (2005)](https://arxiv.org/abs/cond-mat/0501488); [Bi et al. (2015)](https://arxiv.org/abs/1404.1854)）

```mermaid
flowchart TD
    subgraph ThermodynamicParadigm ["Molecular Systems vs Granular Systems"]
        Molecular["Molecular Matter (Fluids/Gases)<br>Thermal energy k_B T ≫ Gravity<br>Spontaneous Brownian motion & entropy"]
        Granular["Granular Matter (Sand/Powder)<br>Gravity mgh ≫ k_B T (10^12 ratio)<br>Thermal rearrangement negligible at grain scale"]
    end
    Molecular --> Boltz["Governed by Boltzmann Equilibrium Statistics"]
    Granular --> NonEq["Governed by Non-Equilibrium Mechanics & Frictional History"]
```

### 1.2 Energy dissipation in inelastic collisions

Collisions between dry grains often dissipate some kinetic energy through friction or grain deformation. A simplified collision model represents this with a coefficient of restitution $e<1$. The coefficient depends on the material and collision conditions; one value does not apply to every system or collision.

In a granular gas with no external energy input, repeated collisions reduce velocity fluctuations. Particles may cluster under some conditions, but this does not mean that the system must solidify in finite time. Systems driven by vibration or shear can remain out of equilibrium when energy input balances dissipation (see this [experimental study of a freely cooling granular gas](https://arxiv.org/abs/0803.3567)).

---

## 2. The Janssen model: silo stress saturation and its assumptions

### 2.1 Difference from hydrostatic pressure

For a stationary liquid of density $\rho_f$, the gauge pressure at depth $z$ is $P(z)=\rho_f g z$. Granular material can behave differently because friction against a cylindrical silo wall supports part of the load. Janssen’s 1895 model is an idealization describing vertical-stress saturation in a silo.

### 2.2 Force balance and model assumptions

Measure depth $z$ downward from the free surface in a cylindrical silo of radius $R$. Let bulk density be $\rho_b$, vertical stress be $\sigma_v$, and wall shear stress be $\tau_w$. Force balance on a thin horizontal slice gives
$$\frac{d\sigma_v}{dz}=\rho_b g-\frac{2}{R}\tau_w.$$
The Janssen model assumes sufficiently mobilized wall friction, $\tau_w=\mu_w\sigma_h$, and a constant stress ratio $K=\sigma_h/\sigma_v$, where $\mu_w$ is the wall-friction coefficient and $\sigma_h$ is horizontal stress. These are model assumptions; the stress ratio and friction state can vary with depth in real silos.

With $\lambda=R/(2K\mu_w)$ and the free-surface condition $\sigma_v(0)=0$, the model gives
$$\sigma_v(z)=\rho_b g\lambda\left(1-e^{-z/\lambda}\right).$$
It predicts $\sigma_v\approx\rho_bgz$ near the top and an approach to $\rho_b g\lambda$ at large depth. Measured profiles can depart from this simple exponential form (see this [commentary on Janssen’s original paper](https://arxiv.org/abs/cond-mat/0511618)). This equation alone does not explain a nearly height-independent hourglass discharge rate: outlet flow also depends on opening and grain size, friction, and flow regime, and basal stress alone does not explain the observed rate (see this [study of hourglass flow](https://arxiv.org/abs/2104.08186)).
## 3. Force chains: heterogeneous load transfer in granular materials

### 3.1 Force networks in photoelastic experiments

Contact forces in a granular material are not necessarily shared uniformly by all grains. Experiments on nearly two-dimensional packings of photoelastic particles show loads concentrated at some contacts in branched, chain-like networks. These patterns are called force chains or force networks. Their structure depends on particle arrangement, friction, loading, and observation scale; individual contact forces are not the same as the macroscopic stress field.

### 3.2 Contact-force distributions

A contact force can be normalized as $f=F/\langle F\rangle$. In many static granular packings, studies report an approximately exponential tail at large forces. The low-force part and the detailed distribution vary with material, packing, friction, boundary conditions, and measurement method. The shape or decay rate is therefore not a universal constant for every granular system, and weak contacts do not carry no load.

### 3.3 Rearrangement of load paths

When loading or boundary conditions change, the contact network and strong-force paths can rearrange. Local contact changes can affect the bulk response, but force chains should not be treated as simple slender columns with a universal buckling rule. Nor does movement of a small fixed fraction of grains necessarily trigger collapse. Soil liquefaction and slope failure involve multiple factors, including pore pressure, density, drainage, and interparticle forces.

Examples of photoelastic measurements and force-network statistics are given by [Kollmer and Daniels (2017)](https://arxiv.org/abs/1703.09169). The distinction between grain-scale forces and coarse-grained stress is discussed by [Goldenberg and Goldhirsch (2003)](https://arxiv.org/abs/cond-mat/0308603).
## 4. Reynolds dilatancy: volume change under shear

### 4.1 Why wet sand can briefly look pale and dry

Stepping on saturated sand near the waterline can leave a temporarily pale, apparently dry area around a footprint. When dense sand dilates under shear, the pore space increases and local water pressure falls. Water then moves from nearby saturated sand into the newly opened pore space; until it arrives, the surface can look dry. As the grains settle and water returns, the appearance changes again. This familiar example depends on saturation and drainage conditions.

### 4.2 Dense packing under shear

Particles cannot overlap. When a dense frictional assembly is sheared, grains may move up and over their neighbors, increasing the packing volume. This is Reynolds dilatancy. A loose assembly may instead compact during shear. Whether a material dilates or contracts depends on its initial density, confining pressure, particle shape, and stress path.

### 4.3 Critical state and shear strength

At the critical state in soil mechanics, continued shear proceeds at steady volume and stress, and the rate of dilatancy approaches zero. The density at that state depends on confining pressure and material. Dense sand can dilate early in shear and develop a peak strength, but the relation between stress and dilatancy depends on material, density, stress path, and constitutive model; it is not captured by one universal equation.

For the temporary drying of wet beach sand and the competition between dilation and flow-induced compaction, see [Kabla and Senden (2009)](https://doi.org/10.1103/PhysRevLett.102.228301). An example of particle-shape-dependent shear response is given in this study of [quasistatic rheology](https://arxiv.org/abs/0805.0178).
## 5. Beverloo's Law and Granular Discharge

For an idealized liquid draining through a small opening, Torricelli's relation $v=\sqrt{2gH}$ makes the efflux speed depend on the liquid depth $H$. By contrast, steady granular discharge through a sufficiently large outlet can be only weakly dependent on the fill height. The rate is not perfectly constant in every setup: particle properties, outlet shape, wall friction, packing, and transients can all matter.

For three-dimensional discharge through a circular opening, the Beverloo law is an empirical fit to observed mass flow:

$$W = C \rho_b g^{1/2} (D - k d)^{5/2}$$

Here $W$ is mass flow rate, $\rho_b$ is bulk density, $g$ is gravitational acceleration, $D$ is outlet diameter, and $d$ is a representative particle diameter. The dimensionless coefficients $C$ and $k$ depend on the particles, outlet, and flow conditions; they are not universal constants. This form is mainly used for sufficiently large circular outlets where persistent clogging does not occur. Other outlet shapes, such as slots, need not follow the same exponent.

The $D^{5/2}$ scaling is consistent with an effective area of order $D^2$ multiplied by a characteristic speed of order $\sqrt{gD}$, estimated from gravity and the opening scale. This dimensional argument is a rationale for the scaling, not a unique proof of the microscopic flow mechanism. The term $(D-kd)$ is an empirical finite-particle correction. The “empty annulus” is one way to picture that correction; it does not require a sharply defined empty region to form ([Beverloo, Leniger and van de Velde (1961)](https://doi.org/10.1016/0009-2509(61)85030-6)).

As the opening becomes small relative to the particles, temporary or persistent arches can obstruct it and stop the flow. Clogging likelihood depends on more than the size ratio: particle shape and friction, outlet geometry, deformability, and vibration can also matter. There is therefore no single universal critical value of $D/d$ ([Wang et al. (2021)](https://arxiv.org/abs/2102.00958)).

---
## 6. Jamming: Models and Scope

Jamming describes a disordered collection of particles becoming able to support stress and resist flow without crystallizing. Liu and Nagel proposed a conceptual phase diagram with density, stress, and temperature axes to compare jamming in granular materials, colloids, foams, and emulsions. The diagram is a framework for comparing systems; it does not show that they share one mechanism or that each undergoes the same thermodynamic phase transition. Treating room-temperature sand as $T=0$ is an athermal modeling limit in which thermal fluctuations are neglected ([Liu and Nagel (1998)](https://www.nature.com/articles/23819)).

“Point J” refers to a jamming boundary for repulsive particles in the limit of zero temperature and applied stress. For three-dimensional, frictionless, nearly monodisperse spheres, standard preparation protocols can give a boundary packing fraction near $0.64$. That value depends on particle distributions and preparation, and “random close packing” (RCP) has no unique universal definition. In frictional sphere packings, the jamming fraction and mean contact number vary with friction and preparation history; the contact number is not always six ([O’Hern et al. (2003)](https://doi.org/10.1103/PhysRevE.68.011306); [Silbert (2010)](https://doi.org/10.1039/C001973A); [Kamien and Liu (2007)](https://arxiv.org/abs/cond-mat/0701343)).

The coordination number $Z$ is the mean number of contacts per particle. At the ideal jamming threshold of frictionless spheres, constraint counting gives the isostatic value $Z_c=2D$ in the thermodynamic limit, where $D$ is spatial dimension; in three dimensions, $Z_c=6$. This is not a rule that applies unchanged to every frictional packing or finite system. Power-law behavior of coordination and elastic moduli near jamming also depends on the interaction potential, preparation protocol, and measured quantity, so exponents and modulus jumps should not be presented as universal constants ([O’Hern et al. (2003)](https://doi.org/10.1103/PhysRevE.68.011306)).

---

## 7. Vibration-Induced Segregation: The Brazil Nut Effect

In a vibrated mixture, large particles can collect above smaller ones, a size-segregation pattern known as the Brazil nut effect. Large or heavy particles do not always rise: the direction depends on vibration strength and frequency, particle density, shape and friction, and container geometry.

Proposed mechanisms include small particles percolating into gaps opened by vibration, buoyancy-like effects caused by particle motion, and granular convection driven by container walls. These processes may compete or act together, and their relative importance depends on conditions. They do not form a universal two-mechanism explanation, nor are large particles always trapped permanently at the surface ([Knight et al. (1993)](https://doi.org/10.1103/PhysRevLett.70.3728)).

Under some conditions, large particles instead move downward, producing the reverse Brazil nut effect. Changing the vibration can change the segregation direction even for the same mixture ([Huerta and Ruiz-Suárez (2003)](https://doi.org/10.1103/PhysRevLett.90.014302); [Ellenberger et al. (2006)](https://doi.org/10.1016/j.powtec.2006.03.012)).

---

## 8. Avalanches, Slope Angles, and Self-Organized Criticality (SOC)

### 8.1 Slope angles in static and flowing states

Friction and interlocking can let a granular slope remain at rest up to a threshold inclination, beyond which an avalanche may begin. Once grains are moving, the slope may stop at a lower angle. The names and measured values for starting and stopping angles depend on factors such as grain-size distribution, moisture, container, preparation, and experimental protocol. There is no single fixed angle that applies to all sand.

### 8.2 The BTW sandpile model and self-organized criticality

The sandpile model proposed by Bak, Tang, and Wiesenfeld in 1987 is a well-known lattice model for studying self-organized criticality (SOC). Grains are added slowly to a lattice. When a local height exceeds a threshold, grains are redistributed to neighboring sites; further threshold crossings can trigger an avalanche. In versions that lose grains at the boundary, slow input and avalanche-driven relaxation repeat.

Depending on its assumptions, the model can produce a range of avalanche sizes with power-law behavior. The exponent and distribution depend on the model, dimension, and boundary conditions. SOC is not an established general law that explains every complex phenomenon, such as earthquakes or market fluctuations. Identifying SOC in a real system requires independent evidence and testing. See the original model by [Bak, Tang, and Wiesenfeld (1987)](https://doi.org/10.1103/PhysRevLett.59.381).
## 9. Engineering applications and planetary exploration

Granular mechanics matters in engineering that handles powders and particles, as well as in Earth and planetary science. Flow, segregation, compaction, and clogging depend on the material, equipment geometry, moisture, and operating conditions. They are therefore assessed using experiments, numerical models, and field data together.

| Field | Examples of granular-material problems |
|---|---|
| Pharmaceutical and chemical processing | Powder flow, segregation during mixing, compaction, and reliable feeding |
| Civil and hazard engineering | Motion and deposition in debris flows, slope failures, and avalanches |
| Construction and materials | Aggregate gradation and packing; flow and shaping of powders and concrete constituents |
| Mining, storage, and transport | Conveying crushed material, silo and hopper discharge, and arching/clogs |
| Planetary science | Regolith motion, impacts, and sampling in low-gravity environments |

### 9.1 Asteroid Ryugu and regolith mechanics

Hayabusa2 made its first touchdown on asteroid Ryugu in February 2019 and collected surface material. In April, it operated the Small Carry-on Impactor (SCI), which formed an artificial crater; in July, a second touchdown collected material from below the surface. These were separate operations ([JAXA: first touchdown](https://www.isas.jaxa.jp/en/topics/002051.html); [JAXA: artificial crater formed by the SCI](https://www.isas.jaxa.jp/en/topics/002146.html)).

Spacecraft observations found that Ryugu is covered with boulders and has high porosity, consistent with a rubble-pile structure. Because gravity is very weak at an asteroid’s surface, the relative roles of gravity, grain contacts, collisions, and cohesion differ from those on Earth. Which forces matter most depends on grain size, surface conditions, and motion. See [Watanabe et al. (2019)](https://doi.org/10.1126/science.aav8032) for Ryugu’s shape and internal-structure interpretation and [Arakawa et al. (2020)](https://doi.org/10.1126/science.aaz1701) for the impact experiment.

---

## 10. Conclusion: granular materials respond according to their state

At rest, sand supports loads through a network of contacts. In flow, grains rearrange; under strong agitation, they undergo repeated collisions. Describing these states as solid-like, fluid-like, or gas-like captures aspects of their behavior, but granular matter is a nonequilibrium system whose response changes with conditions.

Particle shape and packing, friction, inelastic collisions, and external driving all matter. To understand sandpiles, silos, or asteroid surfaces, we need to establish the conditions of each case and compare models with observations.
