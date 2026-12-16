---
title: "Cómo funcionan los trenes eléctricos: Conversión de energía a propulsión"
description: "Ferrocarriles modernos impulsados por tecnología de motores e inversores."
date: 2026-10-01T21:35:52+09:00
slug: electric-train-mechanism
categories: ["technology", "infrastructure"]
tags: ["tech", "train", "engineering", "transportation"]
image: eyecatch.jpg
---

En la sociedad moderna, los trenes son un medio de transporte indispensable en nuestras vidas. Los ferrocarriles transportan a millones de personas todos los días y funcionan como las arterias de las ciudades, pero detrás de ellos se esconde una cristalización de ingeniería y física extremadamente avanzadas. Todo el mundo sabe que "los trenes funcionan con electricidad", pero ¿cómo se convierte exactamente la energía obtenida de las líneas de transmisión en la "propulsión" capaz de impulsar la carrocería de un vagón que pesa cientos de toneladas a velocidades de más de 100 kilómetros por hora?

Este artículo profundiza en los mecanismos técnicos del funcionamiento de los trenes. Explicaremos en detalle las tecnologías centrales que sustentan los ferrocarriles modernos, desde el viaje de la electricidad desde el pantógrafo hasta el motor, la última tecnología de control del inversor VVVF y el frenado regenerativo ecológico.

## 1. Suministro de energía y toma de corriente: El papel del pantógrafo

La fuente de energía para que un tren funcione es la electricidad suministrada desde el exterior. En muchos casos, la energía se toma de un "cable aéreo (hilo de contacto)" tendido sobre las vías. El dispositivo crucial que guía esta energía hacia el vehículo es el "pantógrafo".

### Contacto entre el cable aéreo y el pantógrafo
Corriente continua o corriente alterna de alto voltaje (por ejemplo, 1500 V CC, 20000 V CA) fluye a través del cable aéreo. El pantógrafo es presionado constantemente contra el cable aéreo con una cierta presión por presión neumática o fuerza de resorte. Durante el viaje, la parte del pantógrafo llamada "zapata de contacto" roza intensamente contra el cable aéreo, pero la zapata de contacto utiliza materiales especiales a base de carbono o de metal para mantener un contacto eléctrico confiable mientras previene el desgaste.

En los trenes de alta velocidad como el Shinkansen, se produce un "fenómeno de onda" en el que el cable aéreo ondula, por lo que se requiere una alta capacidad de seguimiento para evitar la "pérdida de contacto", donde el pantógrafo se separa del cable aéreo.

```mermaid
graph TD
    A["Subestación"] -- "Corriente de Alto Voltaje" --> B["Cable Aéreo (Hilo de Contacto)"]
    B -- "Contacto" --> C["Pantógrafo (Zapata de Contacto)"]
    C -- "Cableado Interno" --> D["Dispositivo de Control (Inversor, etc.)"]
    D -- "Energía Acondicionada" --> E["Motor (Motor Eléctrico Principal)"]
    E -- "Fuerza Rotacional" --> F["Ruedas"]
```

## 2. El corazón de la propulsión: Motor de CA y control de inversor VVVF

Los trenes más antiguos (coches con motor de CC) controlaban la velocidad ajustando el voltaje mediante resistencias, pero esto tenía inconvenientes como "gran pérdida de energía (calor)" y "difícil mantenimiento de las escobillas del motor". Los trenes modernos utilizan "motores de inducción de CA trifásicos (o motores síncronos)", que son más eficientes y no requieren mantenimiento.

Sin embargo, si la electricidad enviada desde el cable aéreo es corriente continua, no puede hacer girar un motor de CA tal cual. Aquí es donde entra en juego el "Inversor VVVF (Inversor de Voltaje Variable y Frecuencia Variable)".

### Cómo funciona el inversor VVVF
VVVF significa "Voltaje Variable, Frecuencia Variable". Un inversor es un dispositivo que convierte la corriente continua en corriente alterna, pero el inversor VVVF no solo puede convertirla, sino también **controlar libremente el nivel de voltaje y la frecuencia**.

La velocidad de rotación de un motor de CA es proporcional a la "frecuencia", y la fuerza (par) que genera depende de la "relación de voltaje a frecuencia". Al girarlo lentamente y con gran fuerza a baja frecuencia y bajo voltaje al arrancar, y luego aumentar la frecuencia y el voltaje a medida que aumenta la velocidad, se logra una aceleración extremadamente suave y altamente eficiente.

Los últimos inversores emplean semiconductores de potencia de próxima generación, como SiC (carburo de silicio) y GaN (nitruro de galio), que reducen significativamente la pérdida de energía y contribuyen a hacer que el equipo sea más pequeño y liviano.

## 3. Del motor a las ruedas: Mecanismo de transmisión de potencia

Cuando la energía controlada adecuadamente por el inversor se envía al motor, el eje giratorio del motor comienza a girar a alta velocidad. Sin embargo, incluso si la rotación del motor se transmite directamente a las ruedas, no hay suficiente fuerza y el tren no se moverá. Aquí es donde se necesita un mecanismo de desaceleración que utiliza "engranajes".

Un engranaje pequeño (piñón) está unido al eje giratorio del motor, y un engranaje grande (engranaje principal) está unido al eje de la rueda. Al girar el engranaje grande con el engranaje pequeño, la velocidad de rotación disminuye, pero el "par (fuerza de rotación)" aumenta en consecuencia. A través de este mecanismo, la rotación a alta velocidad del motor se convierte en la propulsión masiva necesaria para mover la pesada carrocería del tren.

Además, para evitar que las vibraciones del motor se transmitan directamente al eje, se utilizan acoplamientos especiales (acoplamientos flexibles) como los "acoplamientos WN" y los "acoplamientos TD", que mejoran la comodidad de marcha y reducen el ruido.

## 4. Tecnología para detenerse: Frenado regenerativo y frenado neumático

Para los trenes, es más importante no solo correr sino detenerse de forma segura y confiable. Los trenes modernos se detienen principalmente coordinando dos tipos de frenos.

### Frenado regenerativo (Frenado eléctrico)

Al frenar, el motor de tracción actúa como generador. Su par electromagnético se opone al giro y desacelera el tren, convirtiendo energía cinética en energía eléctrica. Esta puede devolverse a la red y aprovecharse si la red puede recibirla; de lo contrario, puede disiparse en resistencias o complementarse con frenos de fricción. El ahorro depende del tren y de la operación.

### Frenado neumático (Frenado por fricción)

Los frenos de fricción reducen la velocidad al presionar pastillas o zapatas contra las ruedas o los discos. Algunos trenes utilizan frenos neumáticos o electroneumáticos, pero el equipo varía según el vehículo. También varían la capacidad del frenado eléctrico a baja velocidad y el método para mantener el tren detenido. Los frenos de fricción complementan el frenado eléctrico cuando hace falta.

Algunos trenes combinan el frenado eléctrico y el de fricción según la fuerza solicitada y la capacidad de regeneración disponible. La estrategia, la terminología y la prioridad de la regeneración dependen del vehículo.

## Variaciones según el sistema y la operación

Las descripciones anteriores son ejemplos representativos, no reglas universales. La tensión de línea y la captación de corriente varían según el país y la ruta; algunos ejemplos son 1,5 kV CC y 15 o 25 kV CA. En líneas de CA, los transformadores y convertidores a bordo suelen crear un enlace de CC antes de que el inversor de tracción alimente el motor. El circuito concreto depende del tren y del sistema de alimentación.

La velocidad síncrona del campo de un motor de inducción depende de la frecuencia y del número de polos; el deslizamiento también afecta a la velocidad del rotor y al par. El control tensión/frecuencia es un método habitual en cierta zona de funcionamiento, pero no describe por completo el control del par. Algunos trenes usan dispositivos SiC; su adopción y el ahorro dependen del vehículo y del servicio. Los engranajes y acoplamientos también varían. Los diseños sin escobillas reducen el mantenimiento de escobillas y colectores, pero no hacen que el equipo de tracción esté libre de mantenimiento. No debe suponerse que GaN sea una opción estándar en los inversores de tracción ferroviaria.

La devolución y el aprovechamiento de la energía regenerada dependen de la receptividad de la red, de las cargas cercanas, del almacenamiento o de subestaciones reversibles. Si no hay un destino para la energía, unas resistencias pueden disiparla como calor. El frenado eléctrico a baja velocidad, la combinación con frenos de fricción y los sistemas neumáticos varían según el tren.

## Conclusión

Los trenes alimentados por línea aérea combinan captación de corriente, conversión de potencia, motores de tracción, engranajes y frenos eléctricos y de fricción. La configuración varía según el tren y la ruta, y la energía de frenado que puede recuperarse depende del sistema de alimentación y de la operación.

Estas tecnologías continúan evolucionando en la actualidad, y los desafíos de los ingenieros continúan hacia la realización del sistema de transporte definitivo que sea más silencioso, tenga una mejor comodidad de viaje y tenga un menor impacto ambiental.

## References

- [Federal Railroad Administration: Cost and Benefit Risk Framework for Modern Railway Electrification Options](https://railroads.dot.gov/sites/fra.dot.gov/files/2025-01/CB%20Framework%20Rail%20Electrification%20Options.pdf)
- [JRTR: Railway Electric Power Feeding Systems](https://www.ejrcf.or.jp/jrtr/jrtr16/f48_technology.html)
- [Control Strategies for Induction Motors in Railway Traction Applications](https://www.mdpi.com/1996-1073/13/3/700)
- [IEEJ: Analysis of Energy-Saving Effect for Applying a SiC Switching Device to Inverters for Railway Vehicles Drives](https://doi.org/10.1541/ieejjia.22008551)
- [UNECE: Innovation for Sustainable Inland Transport](https://unece.org/sites/default/files/2023-10/ECE-TRANS-SC.2-2023-10e%20%281%29.pdf)
- [Toyo Denki: Driving Gear Unit/Coupling](https://www.toyodenki.co.jp/english/product/railway/gear.html)
