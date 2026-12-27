---
title: "The Code That Led Humanity to the Moon: Margaret Hamilton and the Software Engineering of Apollo 11"
date: "2026-09-24T19:44:38+09:00"
description: "In 1969, Apollo 11 succeeded in humanity's first lunar landing. Behind this was the robust software developed by Margaret Hamilton and her team. We examine her contributions to software engineering and provide an overview of the digitized Apollo Guidance Computer (AGC) program listings."
slug: "history-apollo-11-margaret-hamilton"
categories: ["history"]
tags: ["apollo", "margaret-hamilton", "software-engineering"]
image: "eyecatch.jpg"
---

## 1. Introduction: The Unprecedented Challenge of a Lunar Landing

On July 20, 1969, Eastern Daylight Time, Apollo 11’s lunar module landed in the Sea of Tranquility, and Commander Neil Armstrong made the first step onto the lunar surface. [NASA mission records](https://nssdc.gsfc.nasa.gov/planetary/lunar/apollo11info.html) document the landing and the lunar excursion.

The Apollo Guidance Computer (AGC) guided the lunar and command modules and used integrated circuits, then a relatively new technology. Margaret Hamilton led flight-software development at MIT’s Instrumentation Laboratory, where the work was carried out by a broader team that included her colleagues. [MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007) [Computer History Museum](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton) [NASA computing history](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

This article looks at the AGC, its flight software, and the work of Hamilton and her colleagues. Hamilton advocated for software development to be recognized as engineering work, while the Apollo team built practices for that work. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

***

## 2. What is the Apollo Guidance Computer (AGC)?

Apollo’s guidance, navigation, and control system used sensor and other data to determine the spacecraft’s position and velocity and, when needed, send control signals to propulsion systems. Ground stations sent commands and data by radio and received spacecraft telemetry. For real-time processing and time-critical control onboard, an AGC was installed in both the command module and the lunar module. [NASA Apollo News Reference](https://www.nasa.gov/wp-content/uploads/static/history/alsj/LM08_Guidance-Navigation-Control_ppGN1-48.pdf#page=41)

### Hardware Limitations and a Unique Architecture

The AGC was one of the earliest computers to extensively adopt integrated circuits (ICs). Its specifications were astonishingly meager by modern standards.

- **Clock Frequency**: 1.024 MHz (master oscillator: 2.048 MHz)
- **RAM (Erasable Memory)**: 2,048 words (each 16-bit word has 15 data bits and 1 odd-parity bit; about 4 KiB total)
- **ROM (Fixed Memory)**: 36,864 words (about 72 kilobytes)
- **Weight**: Approximately 32 kg
[AGC specifications and NASA computing history](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

With these limited resources, it had to simultaneously handle real-time orbit calculations, thruster control, display rendering, and processing input from astronauts.

### Core Rope Memory: Physically Woven Code

Skilled workers at Raytheon threaded the wires by hand. AGC project participants later recalled that some engineers referred to the women workers as “Little Old Ladies.” [MIT AGC conference recording](https://infinite.mit.edu/video/apollo-guidance-computer-project-mit-conference-series-part-3-11302001/)

Software for fixed memory had to be delivered months before a mission so the ropes could be manufactured and tested. Changing a sealed module was difficult and required rewiring, though errors found before manufacturing was complete could be corrected at the factory. The difficulty of changing the ropes therefore put pressure on teams to verify software early; it did not amount to a literal guarantee of perfection. [NASA history of computing in space](https://ntrs.nasa.gov/api/citations/19880069935/downloads/19880069935_Optimized.pdf#page=47)
***

## 3. Margaret Hamilton and Software Engineering

Hamilton studied mathematics at Earlham College and earned her bachelor’s degree in 1958. She then worked at MIT with Edward Lorenz on weather-prediction software and joined the SAGE effort at Lincoln Laboratory in 1961. She entered the Apollo project as a programmer in 1965 and later led the flight-software team for crewed missions. [MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007) and [Computer History Museum](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton).

### Hamilton and the Recognition of Software Engineering

In Apollo’s early years, software development did not yet have the same professional standing as hardware engineering. Hamilton later described how her team developed methods and tools for real-time flight software. That experience informed her argument that software development should be recognized as engineering work. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering).

Hamilton argued that software development deserved recognition as an engineering discipline. She said she began using the phrase “software engineering” to distinguish this work from hardware engineering and to make that case. Methods and tools for Apollo flight software were developed by larger teams. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering).

A well-known photograph shows Hamilton standing beside a stack of Apollo software printouts. It offers a glimpse of the documentation involved in the flight-software effort.

***

## 4. The Full Picture of the Apollo 11 Source Code

The source for the Command Module program Comanche 055 and Lunar Module program Luminary 099 was digitized through Virtual AGC and the MIT Museum and is available on GitHub. These transcriptions offer a view of the engineers’ working methods and practical solutions. [Apollo 11 AGC source repository](https://github.com/chrislgarry/Apollo-11).

### AGC Assembly and the Interpreter

Alongside assembly language, the AGC used a higher-level interpretive language developed at MIT. The Interpreter executed its instructions through linked basic subroutines, allowing compact descriptions of operations such as vector and matrix calculations. This saved storage compared with direct machine-code implementation, at the cost of longer execution time. [NASA computing history](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-6.html)

### Scheduling with the Executive and Waitlist

The AGC Executive and Waitlist coordinated different kinds of work. The Executive managed up to seven pending jobs by priorities assigned in advance and ran the highest-priority job. The Waitlist managed up to six time-scheduled tasks in the near term; when a task became due, it interrupted a less urgent job. [AGC Executive/Waitlist technical memo](https://www.ibiblio.org/apollo/Documents/dg_memo_88.pdf#page=3)

### Error Handling and the Restart Mechanism (BAILOUT Function)

During an overload, restart handling reinitialized the computer and restarted selected programs at defined restart points in their execution. This let essential work continue without restarting the jobs that caused the overload.

Source: [NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html).

## 5. Apollo 11 Program Alarms: 1202 and 1201

During the final descent, the AGC displayed program alarm 1202 and later 1201. Both indicated that the Executive could not allocate the required memory area.

### Cause of the Alarms

Misconfigured rendezvous-radar mode switches caused the AGC to schedule repeated jobs for radar data that was not actually available. When no core set remained available, alarm 1202 was triggered. Alarm 1201 came later when a request for a VAC area could not be fulfilled. These alarms were not CPU-usage readings.

### Restart Handling and Crew Response

For each alarm, the AGC rebooted and reinitialized, then resumed selected programs at defined restart points in their execution. It did not restart the radar jobs that caused the problem. Jack Garman, who had prepared a list of alarm codes, recognized 1202 and advised that the descent could continue; Steve Bales gave the “Go.” [NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html).

```mermaid
sequenceDiagram
    participant R as "Rendezvous Radar"
    participant A as "AGC"
    participant E as "Executive"
    participant S as "Restart logic"
    participant D as "Guidance and crew display"

    R->>A: "Switch configuration repeats radar-data jobs"
    A->>E: "Job requests allocate core sets until none remain"
    E->>A: "No core set available: alarm 1202"
    E->>A: "Later VAC request cannot get space: alarm 1201"
    A->>S: "Reboot and reinitialize AGC"
    S->>D: "Resume selected programs at restart points, omit radar jobs"
    D->>A: "Resume guidance and crew display"
```

## 6. Impact on Modern Software Development

The Apollo 11 code left us with more than just the fact that we went to the moon.

### Pioneering Asynchronous Processing and Fail-Safe Design

A 2003 NASA announcement described asynchronous software, priority scheduling, end-to-end testing, and human-in-the-loop decisions from Hamilton’s team as building blocks for modern reliable software design. These examples illustrate ways to manage work under resource constraints; they do not establish a direct lineage to every modern system. [NASA announcement](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11Hamilton.html).

### Open Source and Community Reaction

The code was online before Chris Garry’s GitHub repository drew wider attention in 2016. The files include playful names and comments, such as BURN_BABY_BURN and a Shakespeare quotation. [Virtual AGC FAQ](https://www.ibiblio.org/apollo/faq.html) and [Apollo 11 repository](https://github.com/chrislgarry/Apollo-11).

***

## 7. Conclusion: Hamilton’s Work and Legacy

Hamilton led the team that developed Apollo’s onboard flight software and advocated for software development to be recognized as engineering work. Many engineers and researchers contributed to Apollo’s methods and to the development of software engineering. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

In 2016, President Barack Obama awarded her the Presidential Medal of Freedom, the highest civilian honor in the United States. [White House announcement](https://obamawhitehouse.archives.gov/the-press-office/2016/11/16/president-obama-names-recipients-presidential-medal-freedom/)

Apollo 11’s AGC had 36,864 words of fixed memory and 2,048 words of erasable memory. The history of designing and testing flight software within those constraints shows the collaboration of Hamilton, her colleagues, and many others in supporting real-time operations. [NASA AGC specifications](https://ntrs.nasa.gov/api/citations/19700015154/downloads/19700015154.pdf?attachment=true#page=29)
