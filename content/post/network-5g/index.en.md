---
title: "Next-Generation Communication: The Mechanisms and Features of 5G - The Future Created by 'Ultra-High Speed, Ultra-Low Latency, and Massive Connectivity'"
description: "We explain the element technologies such as millimeter waves, beamforming, and edge computing that realize '5G', the fifth-generation mobile communication system expected to be the infrastructure for autonomous driving and remote medicine, not just smartphones."
slug: "network-5g"
date: "2026-09-23T10:00:00+09:00"
image: "eyecatch.jpg"
categories:
    - "technology"
    - "computer-science"
tags:
    - "network"
    - "5g"
    - "mobile"
    - "infrastructure"
---

## 1. Three Representative IMT-2020 Usage Scenarios

"**5G (fifth-generation mobile communications)**" follows 4G/LTE. It is designed to support different performance requirements for different uses, in addition to faster mobile broadband.

The [ITU-R IMT-2020 technical performance requirements](https://www.itu.int/en/ITU-R/study-groups/rsg5/rwp5d/imt-2020/Documents/S01-1_Requirements%20for%20IMT-2020_Rev.pdf) include these representative usage scenarios. Their figures are targets or requirements under defined test conditions, not measurements that every user will consistently experience.

1. **Enhanced mobile broadband (eMBB)**: One peak-rate requirement is 20 Gbit/s downlink. Real-world speed depends on spectrum, bandwidth, radio conditions, device, congestion, and other factors.
2. **Ultra-reliable and low-latency communications (URLLC)**: Under specified conditions, a reliability requirement applies to transmitting a 32-byte Layer 2 packet within 1 ms. This is a radio-interface target, not a guarantee of 1 ms end-to-end application round-trip time.
3. **Massive machine-type communications (mMTC)**: A connection-density target is 1 million devices per km². It does not mean every device can exchange large amounts of data simultaneously or guarantee congestion-free service in a stadium.

## 2. Core Technologies That Realize 5G

These scenarios are supported by a combination of radio spectrum, antenna techniques, and network design.

### ① High Frequency Bands "Millimeter Wave" and "Sub6"

More available bandwidth can support higher data rates. Depending on local spectrum allocations, 5G NR uses bands below 6 GHz (Sub-6) and higher-frequency bands above 24 GHz, including millimeter wave. Millimeter wave can provide wide bandwidth, but propagation loss and blockage are generally greater than at Sub-6 frequencies. Range and indoor coverage depend on frequency, building materials, and deployment. Whether bands are combined varies by region, operator, and network design.

### ② Beamforming and Massive MIMO

"**Beamforming**" adjusts signals across antenna elements to strengthen transmission or reception in selected directions. Combined with Massive MIMO, it can improve radio links and support spatial multiplexing. It does not remove attenuation caused by distance or obstacles.

```mermaid
graph LR
    Antenna["Base Station Antenna (Massive MIMO)"] --> |"Aim radio waves pinpoint"| Smartphone1["Smartphone A"]
    Antenna --> |"Aim radio waves pinpoint"| Smartphone2["Smartphone B"]
```

Base stations can coordinate multiple antennas to adjust the direction of transmitted or received signals. Beamforming based on device location and radio conditions may improve reception, but results depend on deployment, frequency, blockage, and interference. Massive MIMO is also used with Sub-6 5G; it is not specific to millimeter wave.

### ③ Edge Computing (MEC)

**Multi-access edge computing (MEC)** can place application services or computing resources closer to users or the radio access network, shortening some routes to a core network or distant cloud. This may reduce latency, but does not guarantee 1 ms end-to-end: radio access, routing, processing time, and congestion also matter.

## 3. Future Use Cases Transformed by 5G

5G can support industrial uses as well as smartphones; its suitability depends on each use case and network design.

- **Connected vehicles (V2X)**: Communication between vehicles and road infrastructure can supplement shared awareness. Safety use requires suitable infrastructure and reliability and latency characteristics; it does not replace onboard sensing or safety controls.
- **Remote medicine**: Stable, low-latency links may support telemedicine and remote operation. Robot-assisted surgery also requires safety engineering, redundancy, operational readiness, and regulatory approval.
- **Smart factories**: Private 5G can be one option for connecting industrial sensors and equipment. Capacity depends on network design and radio conditions; AI optimization requires separate systems and is not provided by 5G itself.

## 4. Conclusion

5G is a mobile communications platform designed for scenarios such as eMBB, URLLC, and mMTC. Available features, spectrum, and coverage vary by country, operator, device, and deployment. Potential applications should be assessed alongside safety, cost, and operational requirements, not on radio performance alone.
