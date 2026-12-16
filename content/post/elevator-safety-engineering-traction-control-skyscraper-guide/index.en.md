---
title: "Elevator Safety and How It Works: Traction, Braking, Dispatch, and High-Speed Travel"
description: "From Otis’s 1854 safety-device demonstration to counterweights, braking, overspeed protection, group dispatch, and high-speed operation: how elevators work and where designs differ."
date: 2026-10-12T00:00:00+09:00
image: "eyecatch.jpg"
slug: "elevator-safety-engineering-traction-control-skyscraper-guide"
categories:
  - "mechanical-engineering"
  - "urban-technology"
  - "control-systems"
tags:
  - "elevator"
  - "skyscraper"
  - "safety-engineering"
  - "traction-machine"
  - "control-engineering"
  - "fluid-dynamics"
math: true
---

## Introduction: How elevators manage risk

Elevators rely on multiple mechanical, electrical, and control functions, together with inspection and maintenance, to manage risk. Car construction and ventilation vary by equipment and installation.

Suspension means, machine brakes, overspeed detection, safety gear, and terminal protection serve different roles. No machine is guaranteed to be failure-free; safety depends on appropriate design, installation, inspection, maintenance, and the applicable code.

Comparing elevator accidents with other forms of transport requires consistent definitions, periods, jurisdictions, and exposure data. This article avoids unsupported rankings and focuses on what the protective systems do and what their limits are.

Elevator safety devices helped make passenger elevators practical, but the growth of tall buildings also depended on structural, power, control, fire-safety, and regulatory developments. The sections below introduce traction elevators, friction drive, braking and overspeed protection, group dispatch, and challenges associated with high-speed travel. Values and configurations vary by product, building, and jurisdiction. For design or safety decisions, consult the manufacturer documentation and applicable local requirements.

```mermaid
flowchart TD
    subgraph ElevatorStructure["Basic Mechanical Architecture of a Traction Elevator"]
        direction TB
        MachineRoom["Machine room or hoistway overhead<br/>Permanent-magnet synchronous motor (PMSM) and brake"]
        TractionSheave["Traction Sheave (Drive Sheave)"]
        Governor["Governor (where fitted)"]
        
        MachineRoom --> TractionSheave
        MachineRoom -.-> Governor
        
        TractionSheave -->|Suspension means (configuration varies)| Car["Car frame and passenger cab<br/>Door operator"]
        TractionSheave -->|Counterbalance side| CWT["Counterweight frame<br/>Car mass plus a design-dependent portion of rated load"]
        
        Governor -.->|Governor Steel Wire Cable| SafetyGear["Safety Gear (Under-Car Safety Clamps)<br/>Wedge-Based Rail Braking System"]
        SafetyGear -.-> Car
        
        GuideRail["Vertical Structural Guide Rails (Machined Steel T-Rails)"]
        Car --- GuideRail
        CWT --- GuideRail
        
        Buffer["Pit Buffers (Hydraulic Oil Buffers)"]
        Car -.->|Bottom Terminal Runby| Buffer
        CWT -.->|Bottom Terminal Runby| Buffer
    end
    
    style MachineRoom fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style SafetyGear fill:#ffebee,stroke:#b71c1c,stroke-width:2px
    style CWT fill:#fff3e0,stroke:#e65100,stroke-width:2px
```

---

## Chapter 1: Elisha Otis's safety device and elevator history

### 1.1 The 1854 demonstration at the Crystal Palace

Elisha Graves Otis designed a safety device intended to stop a lifting platform on its guide rails if its hoisting rope failed. Records from the Library of Congress and the Smithsonian identify Otis's public demonstration at the New York Crystal Palace exposition in 1854. The exposition opened in 1853; that opening date should not be confused with the demonstration date.

Accounts of the demonstration describe Otis riding the platform and having its hoisting rope cut. His early safety device used a change in rope tension to engage a mechanism. It differed in design and operating conditions from modern governors and safety gear.

### 1.2 How the early safety device worked

The National Academies describes Otis's early device as a leaf spring held in tension by the hoisting rope. If the rope lost tension, the spring returned toward its unloaded shape and shoes at its ends engaged notches in the guide rails. This historical mechanism was designed for the hoisting platforms of its time; it is not a description of all modern elevator protection systems.

Modern elevators combine devices with different roles, such as machine brakes, overspeed detection, safety circuits, safety gear, and terminal protection. Their configuration and interaction vary by product and applicable code.

## Chapter 2: Traction elevator mechanics

Traction is widely used in passenger elevators, particularly in taller buildings, though elevator systems and applications vary.

In a traction elevator, the motor moves the car and counterweight through suspension means over a traction sheave. The counterweight reduces the difference in gravitational load, but the drive still handles that imbalance as well as acceleration, friction, and other system loads.

### 2.1 Counterweights and load balance

As a simplified analogy, consider two masses suspended across a pulley. A counterweight balances part of the car's load, reducing the gravitational difference the drive must handle.

A traction elevator uses suspension means that pass over a drive sheave and connect the car to a **counterweight frame**. The arrangement varies by product.

Is the counterweight mass $M_{\text{cwt}}$ set identically to the empty car mass $M_{\text{car}}$? No. Elevators carry fluctuating passenger loads, ranging from empty to maximum capacity. Some manufacturers describe a typical counterweight as the empty car mass plus a portion of rated passenger load (often about 40–50%). This overbalance factor ($\alpha$) is product-dependent, not a universal value:

$$M_{\text{cwt}} = M_{\text{car}} + \alpha \cdot Q \quad (\alpha \approx 0.40 \sim 0.50)$$

```
[Load Balance Regimes in a Traction System]
1. Empty car: the counterweight may be heavier.
2. At a design balance load: car and counterweight masses may be equal in a simplified example.
3. Fully loaded car: the car may be heavier.
```

Counterweight sizing depends on rated load and product design. The range above is an example, not a universal rule. Actual drive load also depends on passenger load, travel direction, acceleration, rope mass, friction, and auxiliary equipment.

The counterweight reduces the gravitational load difference between the car and counterweight, but it does not eliminate motor load. Required drive power depends on the masses, speed, acceleration, efficiency, and friction of the installation.

Depending on the load and direction of travel, a drive may operate regeneratively. Recovered energy may be used within the installation or returned through power-conversion equipment; the availability and effect of regeneration depend on the equipment and building electrical system.

### 2.2 Euler's Belt Friction Equation and Traction Sheaves

The steel suspension ropes of an elevator are not bolted or pinned to the drive sheave. They simply rest within grooves on the rim of the spinning traction wheel.

How does friction between the ropes and sheave transmit motion without slipping under the specified operating conditions?

The physics governing this grip is defined by **Euler's Belt Friction Equation** (the Capstan equation). For a rope wrapping around a sheave with an angle of contact $\theta$ (in radians), the maximum ratio between the tension on the tight side ($T_1$) and the slack side ($T_2$) before slip occurs is given by:

$$\frac{T_1}{T_2} \le e^{\mu' \theta}$$

Where:
- $e$ is the base of the natural logarithm ($\approx 2.718$),
- $\theta$ is the contact wrap angle ($\theta = \pi \approx 3.14\ \text{rad}$ for single wrap; up to $2\pi$ for double wrap systems),
- $\mu'$ is the **apparent (effective) coefficient of friction**, determined by groove geometry.

Friction depends on surface materials, lubrication, condition, and contact geometry, so a single coefficient does not apply to every elevator. Sheave grooves are designed with both traction and wear in mind.

Traction-sheave grooves use different profiles, each of which affects rope contact, traction, and wear:

```
[Evolution of Sheave Groove Profiles]
1. Round Groove:
   The rope contacts a rounded groove. Contact and wear depend on the materials and design.
2. Undercut Groove:
   The bottom of the groove is relieved (undercut), pinching the rope against two lateral contact ridges.
3. V-Groove:
   A V-shaped groove. The effect of wedging depends on contact geometry and design.
```

Groove geometry affects traction, but an effective friction coefficient cannot be assigned from one universal formula or range. Applicable design methods and manufacturer specifications account for the rope or belt, groove, wear, contamination, wrap angle, and operating conditions. The ideal capstan relation above does not by itself certify an installation against slip.

### 2.3 Suspension means and safety factors

Passenger elevators use multiple wire ropes or other approved suspension means selected for the equipment, load, speed, arrangement, and applicable code. The number of ropes is not universal.

A suspension-rope safety factor is defined against specified loading conditions. It does not mean that one remaining rope is guaranteed to carry a fully loaded car safely. Minimum numbers, diameters, factors of safety, and inspection rules differ by jurisdiction and design. Designers and maintainers must follow the applicable code and manufacturer instructions.

Multiple suspension members provide redundancy, but they do not make simultaneous failure impossible. Equalizers and inspection procedures also vary among installations. Other protective devices address conditions such as overspeed and are described next.

---

## Chapter 3: Elevator protective devices

What happens after a suspension fault depends on the fault, system design, and condition of its protective devices. No single device or combination guarantees protection against every failure scenario.

```mermaid
flowchart TD
    subgraph SafetyCascade["Elevator protection functions (configuration varies)"]
        direction TB
        Normal["Normal Cruising Operation"]
        
        AbnormalSpeed{"Specified abnormal speed or condition detected<br/>(detection method varies)"}
        Normal -->|If an abnormal condition is detected| AbnormalSpeed
        
        Over115["A monitored condition reaches its specified limit"]
        AbnormalSpeed --> Over115
        Over115 --> CutPower["Control or safety circuit initiates its specified response"]
        
        BrakeSuccess{"Did Machine Brake Arrest Car?"}
        CutPower --> BrakeSuccess
        BrakeSuccess -->|Normal Deceleration| Stop1["Controlled Stop Achieved"]
        
        BrakeSuccess -->|Another protective condition is reached| Over140["Governor or other device operates at its specified condition"]
        Over140 --> GovTrip["Protective mechanism engages under specified conditions"]
        
        GovTrip --> SafetyPull["A rope or mechanism activates safety gear (design dependent)"]
        SafetyPull --> WedgeEngage["Safety gear applies force to guide rails"]
        WedgeEngage --> RailClamp["Braking force is applied to the guide rails"]
        RailClamp --> FinalStop["Stopping outcome depends on speed, load, and equipment"]
    end
    
    style AbnormalSpeed fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style WedgeEngage fill:#ffebee,stroke:#b71c1c,stroke-width:2px
    style FinalStop fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

### 3.1 Machine brake and power-loss behavior

A machine brake helps stop and hold the elevator car. Many designs apply braking force with springs and use electrical power to release the brake, but brake configuration, control, and operating conditions vary by product and code.

Applying a brake when power is lost is one fail-safe design approach. It does not mean that the brake alone can handle every fault, load, or speed. Stopping distance and holding capability depend on equipment design, load, and maintenance condition.

### 3.2 Governor and overspeed detection

A governor monitors car speed and triggers a safety circuit or safety gear when its specified overspeed condition is reached. Some mechanical governors use a dedicated rope or mechanism linked to the car.

Detection method, trip speed, and stopping sequence vary by equipment and applicable code. Mechanical centrifugal mechanisms may be combined with electrical overspeed detection. A governor does not independently prevent every fall or failure scenario; it works with other brakes and protective devices.

### 3.3 Safety gear

When the governor detects the specified overspeed, its rope or mechanism can activate safety gear on the car. The gear applies braking force to the guide rails to slow and stop the car.

Safety-gear types have different operating-speed and deceleration characteristics. Names, speed limits, and test conditions vary by code, jurisdiction, and product. Selection and inspection must follow certified equipment specifications and applicable requirements.

Stopping performance is evaluated under specified safety tests, but the device does not guarantee that occupants will be uninjured. Stopping distance and passenger effects depend on speed, load, equipment, and maintenance condition.

### 3.4 Pit buffers

Pit buffers are intended to address specified overtravel conditions when a car or counterweight reaches a buffer at the bottom of the hoistway. They are terminal protective devices, not normal stopping devices or a guarantee against injury.

Spring and oil buffers are among the available designs. Selection depends on the equipment, rated speed, installation, and applicable code.

In a simplified energy balance for a hydraulic buffer, the work absorbed over a stroke $S$ can be represented as:

$$E_k = \frac{1}{2} M v^2 = \int_0^S F_{\text{hydraulic}}(x) \, dx$$

A buffer absorbs energy over a specified stroke under defined test conditions. Its presence does not guarantee an injury-free stop; the result depends on car speed, load, equipment, and installation.

---

## Chapter 4: Elevator group dispatch and destination entry

In buildings with multiple elevators, group supervisory control assigns calls among cars. Algorithms and optimization methods vary by system.

```mermaid
flowchart LR
    subgraph ControlEvolution["Generational Evolution of Elevator Group Control Systems"]
        direction LR
        Gen1["Earlier systems<br/>Attendant operation and car switches"]
        Gen2["Relay-based group control<br/>Some fixed-zone dispatch"]
        Gen3["Microprocessor-based control"]
        Gen4["Destination-entry systems"]
        Gen5["Recent systems<br/>Product-specific group control and destination entry"]
        
        Gen1 --> Gen2
        Gen2 --> Gen3
        Gen3 --> Gen4
        Gen4 --> Gen5
    end
    
    style Gen4 fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style Gen5 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

### 4.1 Mathematical Optimization of Group Supervisory Dispatching

For example, a building with several elevator cars must assign calls from different floors. The best assignment depends on current car positions, traffic, and the system objective.

A simple nearest-car assignment can cause cars to cluster in some traffic patterns, but the effect and the mitigation depend on the building and controller.

A simplified multi-objective cost function can illustrate one way to reason about assignment:

$$J(k) = w_1 T_{\text{wait}}(k) + w_2 T_{\text{ride}}(k) + w_3 P_{\text{long}}(k) + w_4 E_{\text{energy}}(k), \qquad k^* = \arg\min_k J(k)$$

Where:
- $T_{\text{wait}}(k)$: Predicted waiting time for the passenger if assigned to car $k$
- $T_{\text{ride}}(k)$: Additional transit time imposed on passengers already aboard car $k$
- $P_{\text{long}}(k)$: An example term representing the risk of a long wait
- $E_{\text{energy}}(k)$: Power consumption incurred by the motor run
- $w_1, w_2, w_3, w_4$: Example weighting coefficients that may reflect operating objectives and traffic conditions

The equation is a schematic example of considering waiting time, ride time, long-wait risk, and energy. Actual objective functions, weights, and optimization algorithms vary by manufacturer, installation, and traffic conditions; a particular AI method is not necessarily used.

### 4.2 Destination dispatch systems

Some buildings use a destination dispatch system. Passengers enter their destination before boarding, and the controller can assign passengers with nearby destinations to the same car.

This approach gives the controller destination information earlier than a conventional arrangement in which passengers select a floor after boarding. Effects on waiting time, ride time, and throughput depend on building height, traffic demand, fleet size, system configuration, and the comparison method; a universal improvement percentage cannot be inferred.

```mermaid
flowchart TD
    Passenger["Passenger enters a destination"] --> Controller["Controller considers registered calls and car states"]
    Controller --> Assignment["System assigns a car"]
    Assignment --> Board["Passenger boards the assigned car"]
    Board --> Outcome["Stops and waiting time depend on system and traffic conditions"]
```

## Chapter 5: Engineering challenges in high-speed elevators

High-speed elevator installations must account for speed, passenger capacity, ride quality, equipment configuration, and operating conditions.

| Building (City) | Completion year | Rated maximum speed | Speed (km/h) | Travel distance |
| :--- | :--- | :--- | :--- | :--- |
| **Sunshine 60 (Tokyo)** | 1978 | 600 m/min | 36.0 km/h | About 240 m |
| **Yokohama Landmark Tower (Yokohama)** | 1993 | 750 m/min | 45.0 km/h | About 290 m |
| **Taipei 101 (Taipei)** | 2004 | 1,010 m/min | 60.6 km/h | About 382 m |
| **Shanghai Tower (Shanghai)** | 2016 | 1,230 m/min | 73.8 km/h | About 578 m |
| **Guangzhou CTF Finance Centre (Guangzhou)** | 2019 | 1,260 m/min | 75.6 km/h | About 500 m |

The table lists examples of installations with different buildings and operating conditions. Hitachi reported in 2019 that an elevator installed at Guangzhou CTF Finance Centre had a rated speed of 1,260 meters per minute (21 m/s, or 75.6 km/h). This is a value for a specific installation, not a typical operating speed or a claim about the current world record ([Hitachi](https://www.hitachi.com/en/press/articles/2019/09/0927/)).

### 5.1 The Piston Effect and Aerodynamic Shells

As a car moves quickly through a hoistway, it displaces air between the car and the shaft. The resulting pressure changes and aerodynamic drag depend on the shaft and car geometry, ventilation, and speed. This is commonly called the **piston effect**.

Aerodynamic drag force increases **with the square of velocity ($v^2$)**:

$$F_{\text{aero}} = \frac{1}{2} C_d \cdot \rho_{\text{air}} \cdot A_{\text{frontal}} \cdot v^2$$

High-speed installations account for aerodynamic drag, noise, and vibration through the design of the car and hoistway, ventilation or pressure management, and guidance systems. Specific measures, including streamlined fairings, vary by product; not every high-speed elevator uses the same arrangement.

```mermaid
flowchart TD
    subgraph UltraHighSpeed["High-speed elevator design considerations (vary by product)"]
        direction TB
        subgraph AeroAcoustic["Aerodynamics & Pressure Management"]
            UpperFairing["Aerodynamic measures<br/>(design varies)"]
            Cabin["Car and hoistway geometry"]
            AtmoPump["Pressure control<br/>(where fitted; range varies)"]
            LowerFairing["Ventilation and airflow management"]
        end
        
        subgraph VibrationControl["Active Vibration Cancellation"]
            AccelSensor["Vibration sensing<br/>(where fitted)"]
            Controller["Guide or roller control<br/>(design varies)"]
            Actuator["Active damping components<br/>(where fitted)"]
        end
        
        AeroAcoustic --- VibrationControl
    end
    
    style UpperFairing fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style AtmoPump fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style Actuator fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

### 5.2 Managing pressure changes during high-speed travel

In a tall building, rapid vertical travel can create a pressure difference between the car and its surroundings that may contribute to ear discomfort. The actual difference depends on elevation, travel time, car ventilation, and sealing.

Some high-speed elevators use cabin sealing or pressure control to reduce discomfort associated with pressure changes. The design and control range are product-specific and cannot guarantee that symptoms will be prevented.

### 5.3 Vibration reduction in high-speed elevators

At high speeds, rail condition, airflow in the hoistway, and car structure can affect ride quality.

Some high-speed elevators use active guide or roller systems to reduce vibration. Results depend on rail alignment, airflow, car structure, speed, and tuning; anecdotes such as a coin remaining upright should not be treated as a general performance guarantee.

---

## Chapter 6: Current developments and future concepts

Ropeless multi-car systems are a distinct development area alongside conventional rope-based elevators.

### 6.1 Machine-Room-Less (MRL) Elevators

Machine-room-less (MRL) installations place some drive and control equipment within or adjacent to the hoistway rather than in a separate machine room. Layout, capacity, speed, travel distance, and required building space vary by product and installation; MRL does not mean every rooftop installation is eliminated.

### 6.2 MULTI: a ropeless multi-car concept

In conventional rope-based systems, operation is generally organized around one car per hoistway. MULTI is a distinct development concept intended to circulate multiple ropeless cars.

TK Elevator’s MULTI is a proposed ropeless system using linear motors to move multiple cars. Public materials describe development and test facilities; it should be distinguished from a system widely deployed in ordinary buildings.

```mermaid
flowchart LR
    subgraph MultiSystem["Ropeless Linear Circulating Elevator Concept (MULTI)"]
        direction TB
        Shaft1["Ascending Vertical Shaft<br/>(Linear Synchronous Motor Drive)"]
        ExchangerTop["Overhead Exchanger<br/>(Guide rails rotate 90° for horizontal transit)"]
        Shaft2["Descending Vertical Shaft<br/>(Linear Synchronous Motor Drive)"]
        ExchangerBottom["Basement Exchanger<br/>(Guide rails rotate 90° for horizontal transit)"]
        
        Car1["Car #1 (Ascending)"] --> Shaft1
        Car2["Car #2 (Ascending)"] --> Shaft1
        Shaft1 --> ExchangerTop
        ExchangerTop --> Shaft2
        Car3["Car #3 (Descending)"] --> Shaft2
        Car4["Car #4 (Descending)"] --> Shaft2
        Shaft2 --> ExchangerBottom
        ExchangerBottom --> Shaft1
    end
    
    style Shaft1 fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style Shaft2 fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style ExchangerTop fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

TK Elevator has described MULTI as a concept for circulating multiple ropeless cars, with horizontal transfers in addition to vertical travel. Public descriptions and test installations should not be read as evidence of general commercial deployment; the diagram below illustrates the announced concept.

### 6.3 The space elevator concept

An Earth space elevator remains a conceptual research topic involving a tether extending from the surface beyond geostationary orbit, climbers, and environmental and operational challenges. Carbon nanotubes and other materials have been investigated as candidates, but a tether with the required strength and quality has not been manufactured at practical length and scale. Construction cost and payload price are not established estimates.

---

## Conclusion: Elevators, safety, and the built environment

Elevators combine mechanical, electrical, and control systems to move people and goods through buildings. Their development has depended on many engineering advances, including safer suspension systems, traction drives, brakes, and automatic controls.

Elevators support the use of tall buildings, while urban form also depends on transport, land use, construction, energy, and policy. Safe operation relies on appropriate design, installation, inspection, maintenance, and compliance with the requirements that apply to each installation. Protective devices reduce risk under specified conditions; they do not make failure or injury impossible.

## References

- [Library of Congress: Otis demonstration at the Crystal Palace in May 1854](https://www.loc.gov/item/today-in-history/september-20/)
- [National Academies: The history and mechanism of Otis's safety device](https://www.nationalacademies.org/read/24906/chapter/19)
- [Smithsonian: Early development of elevators and Otis's 1854 demonstration](https://www.govinfo.gov/content/pkg/GOVPUB-SI-PURL-gpo20744/pdf/GOVPUB-SI-PURL-gpo20744.pdf)
- [Otis: High-Rise Elevator Safety Systems](https://www.otis.com/tools-resources/high-rise-safety-systems)
- [TK Elevator: Counterweights](https://www.tkelevator.com/us/tools/classroom-on-demand/counterweights.html)
- [ASME: A17.1 Safety Code for Elevators and Escalators](https://www.asme.org/codes-standards/find-codes-standards/safety-code-for-elevators-and-escalators/2022)
- [Hitachi: Guangzhou CTF elevator rated at 1,260 m/min](https://www.hitachi.com/en/press/articles/2019/09/0927/)
- [Toshiba: Ultra-high-speed elevator pressure-control technology](https://www.toshiba-elevator.co.jp/elv/infoeng/technology/fastest/tec02.html)
- [TK Elevator: MULTI system announcement](https://www.tkelevator.com/global-en/newsroom/press-releases/thyssenkrupp-makes-the-future-a-reality-inauguration-of-the-worlds-first-rope-less-horizontal-vertical-elevator-system-multi-119755.html)
- [NASA NTRS: Critical Technologies for Future Space Elevator Systems](https://ntrs.nasa.gov/citations/20060000015)
- [J-STAGE: Elevator group control with destination call entry](https://www.jstage.jst.go.jp/article/ieejeiss/124/7/124_7_1471/_article/-char/en)
