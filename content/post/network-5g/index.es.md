---
title: "Comunicación de próxima generación: Mecanismo y características del 5G - El futuro creado por la «ultravelocidad, latencia ultrabaja y conexiones múltiples simultáneas»"
description: "El «5G», el sistema de comunicación móvil de 5ª generación del que se espera que sirva de infraestructura no solo para smartphones, sino también para la conducción autónoma y la telemedicina. Explicamos las tecnologías clave que lo hacen posible, como las ondas milimétricas, el beamforming y el edge computing."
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

## 1. Tres escenarios de uso representativos de IMT-2020

El «**5G (comunicaciones móviles de quinta generación)**» sucede al 4G/LTE. Además de ofrecer banda ancha móvil más rápida, está diseñado para admitir distintos requisitos de rendimiento según el uso.

Los [requisitos técnicos de rendimiento de IMT-2020 de la UIT-R](https://www.itu.int/en/ITU-R/study-groups/rsg5/rwp5d/imt-2020/Documents/S01-1_Requirements%20for%20IMT-2020_Rev.pdf) incluyen estos escenarios representativos. Las cifras son objetivos o requisitos bajo condiciones de prueba definidas, no valores que todos los usuarios vayan a obtener de forma constante.

1. **Banda ancha móvil mejorada (eMBB)**: Uno de los requisitos de velocidad máxima es 20 Gbit/s de bajada. La velocidad real depende de la banda de frecuencia, el ancho de banda, las condiciones de radio, el dispositivo, la congestión y otros factores.
2. **Comunicaciones ultrafiables y de baja latencia (URLLC)**: En condiciones especificadas, se establece un requisito de fiabilidad para transmitir un paquete de capa 2 de 32 bytes en 1 ms. Es un objetivo para la interfaz radio, no una garantía de que el tiempo de ida y vuelta hasta una aplicación sea de 1 ms.
3. **Comunicaciones masivas de tipo máquina (mMTC)**: Un objetivo de densidad de conexión es de 1 millón de dispositivos por km². No significa que todos puedan intercambiar grandes volúmenes de datos a la vez ni garantiza evitar la congestión en un estadio.

## 2. Tecnologías clave que hacen posible el 5G

Estos escenarios se sustentan en una combinación de espectro radioeléctrico, técnicas de antena y diseño de red.

### ① Bandas de alta frecuencia «Ondas milimétricas» y «Sub6»
Disponer de más ancho de banda puede permitir mayores velocidades de datos. Según las asignaciones de espectro locales, 5G NR utiliza bandas inferiores a 6 GHz (Sub-6) y bandas superiores a 24 GHz, incluidas las ondas milimétricas. Estas pueden ofrecer bandas anchas, pero suelen sufrir más pérdidas de propagación y apantallamiento que Sub-6. El alcance y la cobertura en interiores dependen de la frecuencia, los materiales de construcción y el despliegue. La combinación de bandas varía según la región, el operador y el diseño de red.

### ② Beamforming y Massive MIMO
El «**beamforming**» ajusta las señales de varios elementos de antena para reforzar la transmisión o recepción en direcciones determinadas. Combinado con Massive MIMO, puede mejorar los enlaces radio y admitir multiplexación espacial; no elimina las pérdidas causadas por la distancia ni los obstáculos.

```mermaid
graph LR
    Antenna["Antena de la estación base (Massive MIMO)"] --> |"Enfoca y dirige las ondas de radio"| Smartphone1["Smartphone A"]
    Antenna --> |"Enfoca y dirige las ondas de radio"| Smartphone2["Smartphone B"]
```

Las estaciones base pueden coordinar varias antenas para ajustar la dirección de las señales transmitidas o recibidas. El beamforming basado en la ubicación del dispositivo y las condiciones radioeléctricas puede mejorar la recepción, pero el resultado depende del despliegue, la frecuencia, los obstáculos y las interferencias. Massive MIMO también se utiliza con 5G Sub-6; no es exclusivo de las ondas milimétricas.

### ③ Edge Computing (MEC)
La **computación en el borde multiacceso (MEC)** puede situar aplicaciones o recursos informáticos más cerca de los usuarios o de la red de acceso radio, y acortar algunas rutas hacia la red central o una nube remota. Esto puede reducir la latencia, pero no garantiza 1 ms de extremo a extremo: también influyen el acceso radio, el encaminamiento, el procesamiento y la congestión.

## 3. Casos de uso futuros que el 5G cambiará

El 5G puede servir tanto a los smartphones como a usos industriales; su idoneidad depende de cada caso y del diseño de red.

- **Vehículos conectados (V2X)**: La comunicación entre vehículos e infraestructura vial puede complementar la información compartida del entorno. Los usos de seguridad requieren infraestructura adecuada y características suficientes de fiabilidad y latencia; no sustituyen los sensores ni los controles de seguridad del vehículo.
- **Telemedicina**: Los enlaces estables y de baja latencia pueden ayudar a la telemedicina y al control remoto. La cirugía asistida por robot también requiere ingeniería de seguridad, redundancia, preparación operativa y autorización normativa.
- **Fábricas inteligentes**: El 5G privado es una opción para conectar sensores y equipos industriales. La capacidad depende del diseño y las condiciones radioeléctricas; la optimización con IA requiere sistemas adicionales y no forma parte del 5G por sí solo.

## 4. Resumen

El 5G es una plataforma móvil diseñada para escenarios como eMBB, URLLC y mMTC. Las funciones, bandas de frecuencia y cobertura disponibles varían según el país, el operador, el dispositivo y el despliegue. Las posibles aplicaciones deben evaluarse también en función de la seguridad, el coste y las necesidades operativas, no solo del rendimiento radioeléctrico.
