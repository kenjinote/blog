---
title: "AR (Augmented Reality) and VR (Virtual Reality) Rendering Technologies"
description: "Displays and tracking systems designed to deceive the human brain."
slug: "augmented-reality-ar-virtual-reality-vr"
date: "2026-09-28T00:16:09+09:00"
categories: ["software-development", "graphics"]
tags: ["tech", "ar", "vr", "computer-graphics", "hardware"]
image: "eyecatch.jpg"
---

# The Forefront of Rendering Technologies Behind Immersive Experiences

Augmented Reality (AR) and Virtual Reality (VR) are no longer technologies confined to the realm of science fiction. From industrial applications, healthcare, and entertainment, all the way to our daily routines, they are fundamentally transforming our world. A convincing sense of immersion depends on suitable image rendering and accurate spatial tracking, though the experience varies with the device, software, and environment.

This article introduces core rendering and spatial-tracking techniques used in AR and VR, along with approaches for reducing computational work. Actual performance depends on the hardware and rendering pipeline.

## The Mechanism of Binocular Stereopsis (Stereo Rendering) in VR

One of the primary factors enabling humans to perceive three-dimensional depth is "binocular disparity." Because our right and left eyes are separated by a few centimeters, each eye views the world from a slightly different angle. VR headsets artificially replicate this binocular disparity to create a profound sense of depth on what are essentially flat 2D displays.

### The Stereo Rendering Pipeline

In traditional stereo rendering, a system is fundamentally required to render the exact same scene twice: once for the left eye, and once for the right eye.

```mermaid
graph TD
    A["Preparation of Scene Data"] --> B["Left Eye Camera Setup"]
    A --> C["Right Eye Camera Setup"]
    B --> D["Left Eye Rendering Pass"]
    C --> E["Right Eye Rendering Pass"]
    D --> F["Lens Distortion Correction (Post-processing)"]
    E --> F
    F --> G["Display Output"]
```

Stereo rendering requires work for both eyes, but the extra cost is not always double. Techniques such as Single Pass Stereo and Multiview can share parts of scene setup or geometry processing. Projection and shading still include per-eye work, so savings depend on the graphics API, engine, and scene; left-right differences are not always handled solely in the pixel shader.

## The Importance of Motion-to-Photon Latency and VR Sickness

One of the most critical metrics in VR performance is "Motion-to-Photon Latency." This refers to the time delay from the exact moment a user moves their head to the precise instant the updated image reflecting that movement reaches their eyes via the display (as photons).

### The Mechanism of VR Sickness (Simulator Sickness)

When there is a noticeable discrepancy between a human's vestibular system (the sense of balance governed by the inner ear) and the visual information presented to the eyes, the brain experiences confusion. This sensory conflict triggers "VR sickness," characterized by symptoms like nausea and dizziness. More latency can affect stability and comfort, but there is no single threshold for every person or situation. Twenty milliseconds is sometimes cited as a rough design target; perception also depends on motion, refresh rate, prediction, and individual factors.

To aggressively mitigate latency, the following specialized techniques are widely utilized:

- **Asynchronous Timewarp (ATW)**: Reprojects a previously rendered image using the latest estimate of head rotation. This can reduce visual mismatch during rotation, but does not remove the full system latency and may introduce artifacts during motion or scene changes.
- **Asynchronous Spacewarp (ASW)**: Some systems use motion estimates and previous frames to synthesize intermediate frames when the frame rate drops. This can smooth motion, but depends on prediction quality and can produce artifacts; accurate prediction of head position is not guaranteed.

## SLAM and Environmental Mapping in AR

While VR renders entirely artificial virtual worlds, AR superimposes digital information onto the actual physical world. To achieve this convincingly, the AR device must precisely understand "where it is currently located within the real world." The core technology making this possible is SLAM (Simultaneous Localization and Mapping).

### The Fundamental Principles of SLAM

SLAM is a complex algorithmic process that simultaneously estimates the device's own position (Localization) and creates a comprehensive map of the surrounding environment (Mapping) while moving through an unknown space.

```mermaid
graph LR
    A["Sensor Input (Camera, IMU, LiDAR)"] --> B["Feature Point Extraction"]
    B --> C["Feature Point Matching and Tracking"]
    C --> D["Pose Estimation (Self-Localization)"]
    D --> E["Environment Map Update"]
    E -- "Feedback" --> B
```

Many systems combine camera images with acceleration and angular-velocity measurements from an inertial measurement unit (IMU), a method known as visual-inertial SLAM. Sensor fusion supports motion estimation but does not guarantee consistent accuracy in every environment. LiDAR can provide additional depth measurements, including in some low-texture scenes. Performance in darkness and on difficult surfaces depends on the sensor, range, materials, and software; stable mapping is not automatic.

## Eye Tracking and Foveated Rendering

As the number of pixels to render grows, pixel-processing work can also increase; scene and shader complexity matter too. Foveated rendering can reduce work in areas expected to be less sensitive to detail, but it does not generally eliminate the cost of high-resolution rendering.

### Optimization Leveraging Human Visual Characteristics

The retina contains a central region called the fovea, where visual acuity is typically higher than in peripheral vision. Detail sensitivity falls away from the point of gaze, while peripheral vision remains important for motion and context. Perceptual boundaries vary; one to two degrees is only an approximation.

Foveated rendering uses these differences by allocating more quality near the gaze center and reducing it toward the periphery. The falloff can be fixed or gaze-contingent. In gaze-contingent rendering, eye-tracking accuracy and latency affect where the high-quality region appears.

1. **Eye Tracking**: Some headsets use cameras, including infrared cameras, to estimate gaze direction. Accuracy, update rate, and response time depend on the device and calibration.
2. **Variable Rate Shading (VRS)**: On supported hardware, shading rates can be adjusted across regions. Gaze-contingent foveated rendering may use eye-tracking data to guide those regions; VRS itself does not always require eye tracking. How pixel shading work is grouped depends on the hardware.

Foveated rendering can reduce shading work in some scenes and on some hardware. Savings vary with content, device, and shading rate; an imperceptible loss in visual quality is not guaranteed.

## Conclusion

The rendering technologies fueling AR and VR are rapidly evolving through an intimately entwined relationship between hardware advancements and software optimizations. Together, stereo rendering, latency reduction, SLAM, and gaze-aware rendering can support more consistent AR and VR experiences. Perceived immersion also depends on the display, motion, content, and user comfort.

Research in AI-based neural rendering and lighter, more energy-efficient displays could expand AR and VR use cases. Wider adoption will depend on technical maturity, cost, comfort, privacy, and practical applications.
