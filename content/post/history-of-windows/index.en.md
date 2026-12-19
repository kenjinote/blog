---
title: "The History of Windows: From MS-DOS to the NT Architecture"
description: "How Windows evolved from a command-line environment to a modern operating system built on NT"
slug: "history-of-windows"
date: "2026-09-23T02:00:00+09:00"
image: "eyecatch.jpg"
categories:
    - "technology"
    - "computer-science"
tags:
    - "windows"
    - "microsoft"
    - "os"
    - "history"
---

Windows has played a defining role in personal computing. It is used around the world for office work, PC games, and software development. This article follows Windows from the command-line era to graphical interfaces and the NT architecture that underpins modern Windows.

## 1. Early days: MS-DOS and the birth of Windows

To understand Windows, it helps to begin with MS-DOS. In the early 1980s, people usually operated personal computers by typing commands at a keyboard through a character-based user interface (CUI). IBM asked Microsoft to supply an operating system for the IBM PC. Microsoft licensed 86-DOS, developed by Seattle Computer Products, and worked with IBM to adapt it as PC DOS 1.0. Microsoft later acquired the operating-system rights and licensed it to IBM-compatible PC makers as MS-DOS. As those PCs spread, MS-DOS became a widely used PC operating system.

Apple’s Lisa (1983) and Macintosh (1984) demonstrated the potential of mouse-driven graphical interfaces on personal computers. Microsoft had already announced Windows in 1983, so competition around graphical interfaces began before the Macintosh reached the market.

### Windows 1.0 (1985)

Released in 1985, Windows 1.0 was a graphical operating environment that ran on MS-DOS. Its windows could not overlap and were arranged side by side. It provided a mouse-driven interface and limited multitasking for existing MS-DOS programs, but its capabilities were modest compared with later Windows versions.

### Windows 2.0 (1987) and Windows 3.0 (1990)

Windows 2.0 allowed windows to overlap, improving the graphical environment. Excel for Windows appeared in 1987, followed by Word for Windows in 1989. These applications helped make Windows useful for business tasks.

Windows 3.0, released in 1990, supported VGA graphics and offered a more polished interface. The Computer History Museum describes it as the first commercially successful version of Windows. Its adoption helped broaden the use of Windows as a graphical PC environment.

### Windows 3.1 (1992)

Windows 3.1 introduced TrueType font support. In Japan, the arrival of DOS/V and the spread of Windows were part of a broader move toward common platforms. The domestic market, where NEC’s proprietary PC-9800 series held a strong position, also began to change.

## 2. A revolution: Windows 95 and the dawn of the internet era

The technology industry remembers 1995 as an unusually exciting year. Windows 95 was at the center of it.

### A completely new user interface

Windows 95 replaced Program Manager and File Manager with interface concepts that remain familiar today: the Start button, taskbar, and desktop. These changes made it easier for new users to launch applications and manage files.

### Plug and Play and the move to 32-bit computing

Windows 95 expanded support for Plug and Play (PnP), which aimed to identify compatible devices, configure resources, and load available drivers automatically. This made it easier to add supported peripherals, but depended on compatible hardware and drivers. Windows 95 also advanced 32-bit support and provided preemptive multitasking to 32-bit applications. It retained compatibility with 16-bit applications, so not all programs ran under the same model.

### Connecting to the internet

Internet Explorer 1 was bundled with the first OEM version of Windows 95; Internet Explorer 2 followed with OSR1. Bundling the browser helped expand web access on PCs.

```mermaid
graph TD
    DOS["MS-DOS"] --> W95["Windows 95 (9x kernel)"]
    W95 --> W98["Windows 98"]
    W98 --> WME["Windows Me (last 9x release)"]
    VMS["VMS OS concepts"] --> NT["Windows NT (NT Kernel)"]
    NT --> W2K["Windows 2000"]
    W2K --> WXP["Windows XP (NT-based convergence)"]
```

## 3. The end of the 9x line and the rise of NT

After the success of Windows 95, Microsoft developed two Windows families in parallel: the consumer-oriented 9x line and the business-oriented NT line.

### Windows 98 (1998) and Windows Me (2000)

Windows 98 built on Windows 95 with broader USB support and closer integration with the internet, including features such as Active Desktop. Windows Me (Millennium Edition) added consumer features such as System Restore and an improved media player.

The 9x line preserved compatibility with existing software, including MS-DOS and 16-bit Windows code. Windows 95 improved stability over Windows 3.1, but 16-bit applications still shared an address space and used cooperative multitasking, unlike 32-bit applications, which had separate address spaces and preemptive scheduling. Faults in applications or drivers could affect the whole system, so stability remained a challenge.

### The development of Windows NT

Windows NT (New Technology), first released in 1993, followed a different design from the 9x line. Microsoft hired David Cutler, who had worked on DEC’s VMS, to lead development of a new portable operating system. That work became Windows NT.

NT was designed as a 32-bit operating system with memory protection, security features, and multiprocessor support, while also aiming to run on different hardware platforms. Its initial hardware requirements limited its use on home PCs. Windows NT 4.0 adopted an interface similar to Windows 95. In February 2000, Microsoft made Windows 2000 Professional, Server, and Advanced Server available worldwide, covering business PCs and servers.

## 4. Windows XP and the move to NT

In 2001, Microsoft released Windows XP in Home Edition for home users and Professional for businesses. Microsoft described it at the time as bringing the foundation of Windows 2000 to home PCs.

Windows XP succeeded Windows Me as a consumer product, but its technical foundation came from the NT family, as did Windows 2000; it did not inherit the Me kernel. Both Home Edition and Professional were based on NT, bringing an NT-based environment to home PCs.

Windows XP featured the “Luna” interface, enhanced multimedia capabilities, and support for digital cameras and wireless networking. Microsoft extended support for Windows XP ended on April 8, 2014.

## 5. Security and modernization: from Vista to Windows 7

Microsoft continued security work during Windows XP’s lifecycle. Microsoft described Service Pack 2, released in 2004, as a major effort to raise Windows’ default security level. Windows Vista later added security features such as UAC.

### Windows Vista (2006–2007)

Volume-licensed availability for businesses began on November 30, 2006; the consumer launch followed on January 30, 2007.

Windows Vista introduced security changes such as User Account Control (UAC) and adopted the translucent Aero interface. Some users found UAC prompts intrusive, and the hardware requirements drew criticism when Vista ran slowly on some PCs of the time. Still, calling Vista a commercial failure would be misleading: Microsoft reported that more than 140 million Vista licenses had been installed a little over a year after launch.

### Windows 7 (2009)

Windows 7 revised the taskbar and aspects of the user experience. Microsoft highlighted faster startup, resuming, and shutdown, along with improved power management. Microsoft reported that Windows 7 license sales exceeded 175 million by July 2010 and cited growing enterprise adoption in 2011.

## 6. Exploring touch interfaces: Windows 8 to Windows 10

In the 2010s, tablets such as Apple’s iPad and smartphones made touch interaction a major computing trend.

### Windows 8 (2012) and Windows 8.1 (2013)

Windows 8 aimed to bring tablets and PCs together. It removed the Start button and foregrounded a full-screen tiled interface, then called Modern UI. Some traditional PC users found this change confusing. Windows 8.1 restored the Start button and adjusted the experience, but the converged design still asked users to adopt new interactions.

### Windows 10 (2015)

Windows 10 retained the traditional desktop and brought back the Start menu. It also included touch-oriented features and added virtual desktops as a built-in system feature.

Microsoft described Windows 10 as a service that would receive ongoing updates. Its initial plan called for feature updates twice a year, but the cadence changed later. Support for Windows 10 Home and Pro ended on October 14, 2025; some editions, such as long-term servicing releases, follow separate lifecycles.

WSL was added to Windows 10 with the Anniversary Update in 2016, allowing Linux command-line tools to run on Windows. WSL 2, introduced later, uses the Linux kernel. Features and implementation differ by version. Developers can use Windows and Linux tools side by side. See the [WSL development setup guide](/en/p/wsl2-ultimate-development-setup-guide/).

## 7. Today: Windows 11 and AI

Windows 11 became generally available on October 5, 2021. Microsoft revised many parts of the interface, including Start and the taskbar; the Start button is centered, and the design uses rounded corners.

Microsoft continues to add AI-related features to Windows 11. The Copilot app is available, and Copilot+ PCs offer AI features that run on the device. Feature availability varies by edition, device, region, and update.

## Conclusion

Windows began as a graphical environment running on MS-DOS and, over more than three decades, became a broad platform used by people around the world.

The move to an NT-based architecture substantially improved many of the instability issues associated with the 9x line and unified the consumer and business product lines. Windows continues to change alongside cloud services, AI, and its integration with Linux.

Windows’ history reflects changes in how people use PCs, as the system evolved its features and design while maintaining compatibility. Everyday elements such as the Start button also reflect the work of engineers addressing the needs of their time.
