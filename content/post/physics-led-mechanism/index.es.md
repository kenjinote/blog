---
title: "La maravilla de la física: cómo funcionan los LED y el milagro del LED azul"
description: "El principio físico de la emisión de luz de los LED y la historia del desarrollo del LED azul, reconocido con el Nobel."
slug: "physics-led-mechanism"
date: "2026-09-23T02:00:00+09:00"
image: eyecatch.jpg
categories:
    - "science"
    - "physics"
tags:
    - "physics"
    - "led"
    - "semiconductor"
    - "nobel-prize"
---

## Introducción

Los LED (diodos emisores de luz) son indispensables en la vida moderna. Iluminan los semáforos y las lámparas, y están presentes en las pantallas de teléfonos inteligentes y televisores. Hasta hace unas décadas, las bombillas incandescentes y las lámparas fluorescentes dominaban la iluminación. La aparición de los LED provocó un cambio radical. ¿Cómo puede un chip semiconductor tan pequeño emitir luz con tanta intensidad y eficiencia?

Este artículo explica desde la física el mecanismo por el que los LED emiten luz. También explora el notable desarrollo del LED azul, que se consideraba imposible de lograr en el siglo XX, y la trayectoria de los investigadores japoneses que contribuyeron a él.

## 1. ¿Qué es un LED? La diferencia clave con las bombillas incandescentes y fluorescentes

Veamos primero en qué se diferencia un LED (Light Emitting Diode, diodo emisor de luz) de los dispositivos luminosos tradicionales.

### Cómo funciona una bombilla incandescente: radiación térmica

La bombilla incandescente que Edison hizo práctica hace pasar corriente por un filamento, como el de tungsteno, y lo calienta hasta unos 3.000 grados mediante calor Joule. El filamento emite luz por un fenómeno físico llamado radiación térmica (radiación de cuerpo negro). Su luz es cálida, pero más del 90 % de la energía eléctrica consumida se pierde en forma de calor, por lo que su eficiencia energética es muy baja.

### Cómo funciona una lámpara fluorescente: descarga y fluorescencia

Una lámpara fluorescente contiene vapor de mercurio dentro de un tubo de vidrio. Al aplicar una tensión alta entre los electrodos, se produce una descarga eléctrica que excita los átomos de mercurio y genera luz ultravioleta. Una sustancia fluorescente recubre el interior del tubo, absorbe esa luz ultravioleta y la convierte en luz visible: es un proceso de dos etapas. Aunque son más eficientes que las bombillas incandescentes, las lámparas fluorescentes utilizan mercurio tóxico, pueden tardar en encenderse y tienen una vida útil relativamente corta.

### Cómo funciona un LED: electroluminiscencia

Un LED aprovecha un fenómeno llamado electroluminiscencia (EL). Genera muy poco calor y convierte directamente la energía eléctrica en energía luminosa. No tiene un filamento que pueda fundirse ni utiliza mercurio. Por eso alcanza una eficiencia energética muy alta y una larga vida útil, de unas 40.000 horas en general.

## 2. El corazón del LED: física de semiconductores

Para entender el mecanismo de emisión de luz de un LED, hacen falta algunos conocimientos de semiconductores, estudiados en mecánica cuántica y física del estado sólido.

### ¿Qué es un semiconductor?

Los materiales se clasifican según lo bien que conducen la electricidad: los conductores, como los metales; los aislantes, como el vidrio y el caucho; y los semiconductores, cuyas propiedades quedan entre ambos. Entre los materiales semiconductores más comunes están el silicio (Si) y el germanio (Ge). A la temperatura del cero absoluto (-273,15 °C) no conducen electricidad, pero a temperatura ambiente o al recibir luz conducen una pequeña cantidad.

### Teoría de bandas y brecha energética

Según la teoría cuántica de bandas, los estados de energía que pueden ocupar los electrones de un cristal forman bandas energéticas. La banda llena de electrones se llama banda de valencia. La banda en la que los electrones pueden moverse libremente y transportar corriente se llama banda de conducción.

En un semiconductor es importante la diferencia de energía entre ambas, llamada brecha de banda o banda prohibida. Los electrones no pueden ocupar los niveles de energía de esa brecha. Para saltar de la banda de valencia a la de conducción, un electrón debe recibir del exterior una energía igual o superior a la brecha.

### Semiconductores de tipo P y tipo N

Los semiconductores intrínsecos puros conducen mal la electricidad. Sus propiedades eléctricas pueden modificarse añadiendo una pequeña cantidad de impurezas, proceso llamado dopaje.

- **Semiconductor de tipo N (negativo)**: al añadir fósforo o arsénico (grupo 15) al silicio (grupo 14), queda un electrón sobrante. Este electrón libre transporta carga negativa y actúa como portador.
- **Semiconductor de tipo P (positivo)**: al añadir boro o galio (grupo 13) al silicio, falta un electrón y queda un espacio vacío llamado «hueco». El hueco se comporta como una partícula con carga positiva y actúa como portador.

## 3. El instante en que nace la luz: unión PN y recombinación

Un LED tiene una estructura llamada unión PN, formada al unir un semiconductor de tipo P con uno de tipo N. Es allí donde se produce la luz.

### Qué ocurre cuando circula corriente (polarización directa)

Se aplica tensión positiva al lado P y negativa al lado N; esto se denomina polarización directa. Los electrones del semiconductor N son repelidos por el terminal negativo y se desplazan hacia la unión, el límite entre las regiones P y N. Los huecos del semiconductor P también son repelidos por el terminal positivo y se dirigen hacia la unión.

```mermaid
graph LR
    Electron["Electrón (semiconductor N)"] --> Junction["Unión PN (recombinación)"]
    Hole["Hueco (semiconductor P)"] --> Junction
    Junction --> Photon["Fotón (emisión de luz)"]
```

### Recombinación y liberación de energía

En la unión, un electrón de alta energía que se desplaza por la banda de conducción se encuentra con un hueco, un estado vacío de menor energía en la banda de valencia. El electrón cae en ese hueco. Este proceso se denomina recombinación.

Al pasar de un estado de energía alto a otro más bajo, se libera el exceso de energía. La diferencia sale del material en forma de luz (un fotón). Este es el mecanismo fundamental por el que brilla un LED.

### La ecuación que determina el color de la luz

El color (la longitud de onda) de la luz emitida por un LED depende de la energía de la brecha de banda ($E_g$) del semiconductor. Se expresa mediante esta ecuación fundamental, basada en la hipótesis de los cuantos de luz de Einstein y la ley de Planck:

$$
E = h \nu = \frac{hc}{\lambda}
$$

Donde:

- $E$: energía de la brecha de banda, en eV o julios (J).
- $h$: constante de Planck ($6.626 \times 10^{-34} \text{ J}\cdot\text{s}$).
- $\nu$: frecuencia de la luz.
- $c$: velocidad de la luz ($3 \times 10^8 \text{ m/s}$).
- $\lambda$: longitud de onda de la luz, que determina su color.

Al despejar, se obtiene $\lambda = \frac{hc}{E}$. Un semiconductor con una brecha de banda mayor (un valor de $E$ más alto) emite luz de menor longitud de onda, como la azul o la violeta. Si la brecha es menor (un valor de $E$ más bajo), la longitud de onda es mayor, como en la luz roja o infrarroja.

## 4. La barrera del siglo XX: ¿por qué era tan difícil crear un LED azul?

La historia de los LED es más antigua de lo que suele pensarse: los LED rojos y verdes se inventaron sucesivamente en la década de 1960. Su desarrollo con materiales como el GaAsP (fosfuro de arseniuro de galio) resultó relativamente sencillo.

Sin embargo, el LED azul era imprescindible para combinar los tres colores primarios de la luz (rojo, verde y azul) y producir luz blanca, o para crear pantallas a todo color. Como la luz azul tiene una longitud de onda corta y mucha energía, se necesitaba un semiconductor con una brecha energética muy grande, de unos 2,6 eV o más.

### Tres materiales candidatos

En aquella época se consideraban tres materiales como posibles emisores de luz azul:

1. Seleniuro de zinc (ZnSe)
2. Carburo de silicio (SiC)
3. **Nitruro de galio (GaN)**

Muchas grandes empresas e instituciones de investigación invirtieron enormes sumas en el seleniuro de zinc, cuyo crecimiento cristalino parecía relativamente sencillo. El nitruro de galio tenía la brecha ideal de 3,4 eV, pero era extremadamente difícil obtener cristales de alta calidad. La dificultad era tal que se decía que desarrollar un LED azul durante el siglo XX era imposible. El GaN tiene un punto de fusión muy alto y no existía un sustrato adecuado para cultivarlo, por lo que solo se obtenían cristales de mala calidad con superficies llenas de grietas.

## 5. La perseverancia y los avances de los investigadores japoneses

Investigadores japoneses aceptaron el desafío, aparentemente imposible, de cultivar cristales de nitruro de galio. Sus métodos originales y su perseverancia cambiaron la historia.

### Isamu Akasaki y Hiroshi Amano: la capa amortiguadora a baja temperatura

El profesor Isamu Akasaki, de la Universidad de Nagoya, y Hiroshi Amano, entonces estudiante de posgrado, continuaron con tenacidad sus investigaciones sobre el nitruro de galio. En 1986 idearon un método revolucionario: en lugar de hacer crecer GaN directamente sobre un sustrato de zafiro, intercalaron una fina «almohadilla» de nitruro de aluminio (AlN), llamada capa amortiguadora de baja temperatura. Esta redujo la tensión causada por la falta de coincidencia de las redes cristalinas y les permitió producir, por primera vez en el mundo, cristales de GaN de alta calidad.

En 1989 añadieron magnesio al GaN y lo irradiaron con un haz de electrones. Así lograron el primer GaN de tipo P del mundo y completaron la base para una unión PN emisora de luz azul.

### Shuji Nakamura: MOCVD de doble flujo e InGaN

Shuji Nakamura, investigador de Nichia Corporation, inició por su cuenta sus estudios sobre GaN. En 1990 construyó un aparato pionero de «MOCVD de doble flujo» (deposición química de vapor metalorgánica), que dirigía los gases precursores al sustrato desde arriba y desde un lateral. Así estableció un método para producir cristales de GaN de altísima calidad a gran escala.

Nakamura también desarrolló una estructura de doble heterounión con InGaN (nitruro de galio e indio), incorporando indio (In) a la capa emisora de luz. Finalmente, en 1993 consiguió comercializar un LED azul de alto brillo y luminosidad excepcional para uso práctico, lo que asombró al mundo.

### Premio Nobel de Física de 2014

Isamu Akasaki, Hiroshi Amano y Shuji Nakamura recibieron conjuntamente el Premio Nobel de Física de 2014 por la invención de diodos emisores de luz azul eficientes, que hicieron posible una luz blanca brillante y de bajo consumo. Fue un momento en que la tecnología japonesa, desde la investigación básica hasta su aplicación práctica, iluminó el mundo.

## 6. El futuro que abren los LED

Con la aparición del LED azul se completaron los tres colores primarios de la luz: rojo, verde y azul. Al combinarlos se pudo crear luz blanca con LED y la humanidad obtuvo una fuente de luz completamente nueva por primera vez en miles de años.

Hoy, el método más extendido para producir luz blanca consiste en hacer incidir un LED azul sobre un fósforo amarillo. Se utiliza ampliamente, desde las luces de techo domésticas hasta la retroiluminación de los teléfonos inteligentes. Los LED producen el mismo brillo con aproximadamente una décima parte de la electricidad que consume una bombilla incandescente, por lo que contribuyen mucho a reducir las emisiones mundiales de dióxido de carbono y a afrontar los problemas energéticos.

Los LED UV, que emiten luz ultravioleta, se aplican cada vez más a la esterilización y la medicina. Los LED infrarrojos se utilizan, entre otras cosas, en sensores LiDAR para vehículos autónomos.

## Conclusión

Los LED brillan porque los electrones y los huecos se recombinan y liberan su diferencia de energía en forma de fotones: un fenómeno especialmente bello de la mecánica cuántica. La pasión y la capacidad técnica de los investigadores japoneses que dominaron esas leyes físicas y lograron el LED azul, considerado imposible, son dignas de un verdadero milagro moderno.

Detrás de la luz que ilumina una habitación cuando encendemos el interruptor cada noche están las leyes del universo (la física) y una larga historia de investigación humana. La próxima vez que veas la luz intensa de un LED, piensa en la danza de electrones y fotones que ocurre en ese mundo microscópico.
