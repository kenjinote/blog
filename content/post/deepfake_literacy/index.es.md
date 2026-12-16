---
title: 'Deepfakes e alfabetización informativa: métodos de detección y sus límites'
slug: 'deepfake-info-literacy'
date: "2026-09-12T12:00:00+09:00"
image: 'img/eyecatch.jpg'
math: true
mermaid: true
categories: ["security", "ai", "society"]
tags: ["Deepfake", "GAN", "C2PA", "Information Literacy"]
description: 'Introducción a los medios sintéticos, la investigación sobre detección por frecuencia y rPPG, los límites de la forensia digital y el papel de la procedencia C2PA.'
---

# Introducción: Una era en la que se disuelve la frontera entre la realidad y la ficción

La IA generativa se utiliza hoy ampliamente para crear y editar texto, audio, imágenes y video. Estas tecnologías apoyan el trabajo creativo, pero su uso indebido también conlleva riesgos, como medios sintéticos que suplantan a una persona o se confunden con hechos reales. Este artículo aborda la tecnología detrás de los deepfakes, incluidos los medios sintéticos y manipulados, y los métodos de detección y sus límites.

Entre los usos indebidos se encuentran discursos suplantados, estafas que se hacen pasar por directivos de empresas e imágenes o videos sexuales no consentidos. Los efectos, como la difusión de información falsa, varían según cada caso y contexto; no se debe suponer que los medios sintéticos por sí solos causaron un resultado político o social concreto.

Una imagen o un video de apariencia realista no demuestra por sí solo su procedencia ni la veracidad de lo que afirma. Este artículo presenta cómo se crean los medios sintéticos, métodos forenses en investigación y sus límites, además del papel de la información de procedencia como C2PA, con ejemplos de fórmulas y código. El resultado de un detector tampoco permite determinar por sí solo si un medio es auténtico.

---

# 1. El mecanismo de la IA generativa detrás de los deepfakes

Para entender los deepfakes, primero debemos conocer el funcionamiento de la IA generativa que los sustenta. Las dos arquitecturas principales utilizadas actualmente para generar imágenes y videos de alta definición son las "GAN" (Generative Adversarial Networks: Redes Generativas Antagónicas) y los "Diffusion Models" (Modelos de Difusión).

## 1.1 Redes Generativas Antagónicas (GAN)

Propuestas por Ian Goodfellow y sus colegas en 2014, las GAN fueron las precursoras de la tecnología deepfake. Las GAN utilizan dos redes neuronales que asumen los roles de "falsificador" y "policía", compitiendo entre sí (aprendizaje antagónico) para generar datos extremadamente realistas.

- **Generador (Generator, $G$)**: Toma un ruido aleatorio (variable latente $z$) como entrada y genera datos (como imágenes) que parecen reales.
- **Discriminador (Discriminator, $D$)**: Determina si los datos de entrada son "reales" (Real), provenientes del conjunto de datos auténtico, o "falsos" (Fake), creados por el generador.

Estas dos redes avanzan en su aprendizaje optimizando una función de pérdida formulada como el siguiente juego minimax (Minimax):

$$
\min_G \max_D V(D, G) = \mathbb{E}_{x \sim p_{data}(x)}[\log D(x)] + \mathbb{E}_{z \sim p_{z}(z)}[\log(1 - D(G(z)))]
$$

Aquí, $x$ representa los datos reales y $z$ una variable latente (ruido). El discriminador $D$ maximiza el objetivo y el generador $G$ intenta minimizarlo para engañar al discriminador. La ecuación describe el objetivo de entrenamiento; no garantiza la convergencia a un equilibrio de Nash ni que los resultados generados sean siempre indistinguibles de los datos reales.

```mermaid
flowchart LR
    Z["Vector Latente Z"] --> G["Generador"]
    G --> F["Imagen Falsa"]
    R["Imagen Real"] --> D["Discriminador"]
    F --> D
    D --> O["Evaluación de Veracidad (Real/Falso)"]
    O -.->|"Retroalimentación de Pérdida"| G
    O -.->|"Retroalimentación de Pérdida"| D
```

## 1.2 Modelos de Difusión (Diffusion Models)

En los últimos años, los modelos de difusión se utilizan ampliamente para generar imágenes y forman parte de sistemas como Midjourney y Stable Diffusion. El rendimiento varía según el modelo y la tarea. Estos modelos incluyen un proceso directo, que añade ruido gradualmente a los datos, y un proceso inverso, que genera datos a partir del ruido.

En el **proceso de difusión hacia adelante (Forward Process)**, se añade ruido gaussiano a una imagen limpia $x_0$ en cada paso de tiempo $t$. Este proceso se expresa como una cadena de Markov con la siguiente ecuación:


Para ampliar estos conceptos, consulta [ruido gaussiano](https://kenji.blog/es/p/gauss/), [cadena de Markov](https://kenji.blog/es/p/markov-chain/).

$$
q(x_t | x_{t-1}) = \mathcal{N}(x_t; \sqrt{1 - \beta_t} x_{t-1}, \beta_t \mathbf{I})
$$

Aquí, $\beta_t$ es el parámetro de programación que controla la varianza del ruido. Después de suficientes pasos $T$, $x_T$ se convierte en un ruido aleatorio completo.

En el **proceso de difusión inversa (Reverse Process)**, una red neuronal (generalmente una arquitectura U-Net) aprende a predecir el ruido a partir de la imagen ruidosa $x_t$ y a restaurar el paso anterior $x_{t-1}$. Al combinar este proceso con un condicionamiento (como un prompt de texto), es posible generar una imagen arbitraria desde cero (ruido).

---

# 2. Análisis forense digital: indicios en medios sintéticos y manipulados

La investigación sobre detección de medios sintéticos y manipulados estudia indicios como las estadísticas de píxeles, los componentes de frecuencia, la coherencia temporal y la sincronización entre audio y video. No existe un artefacto único que deba aparecer en todo contenido generado. El rendimiento depende del generador, los datos de entrenamiento, la compresión, la edición y otras condiciones; puede disminuir con métodos desconocidos o medios del mundo real. NIST señala como retos la generalización a generadores desconocidos y la resistencia al posprocesamiento.

## 2.1 Análisis en el dominio de la frecuencia y DCT (Transformada de Coseno Discreta)

El análisis de frecuencia es una de varias familias de métodos estudiadas para detectar imágenes generadas o manipuladas. Algunos métodos de generación o pasos de procesamiento pueden producir patrones de frecuencia, pero estos varían según el modelo y el procesamiento posterior, y no aparecen en todos los GAN o modelos de difusión. Las imágenes naturales también contienen componentes de alta frecuencia.

Para detectarlo, a menudo se utiliza la **Transformada de Coseno Discreta (Discrete Cosine Transform, DCT)**. La DCT representa una imagen como la suma de ondas coseno de diferentes frecuencias. La ecuación de la DCT bidimensional es la siguiente:

(Aquí se omiten los factores de normalización.)

$$
X_{k_1, k_2} = \sum_{n_1=0}^{N_1-1} \sum_{n_2=0}^{N_2-1} x_{n_1, n_2} \cos\left[\frac{\pi}{N_1}\left(n_1 + \frac{1}{2}\right)k_1\right] \cos\left[\frac{\pi}{N_2}\left(n_2 + \frac{1}{2}\right)k_2\right]
$$

En algunos conjuntos de datos, las estadísticas de frecuencia difieren entre imágenes generadas y naturales, pero el patrón depende de los datos y puede cambiar con la compresión o el redimensionamiento. El código Python siguiente calcula la suma de los valores absolutos de los coeficientes de alta frecuencia (una característica L1). No es un detector y no permite comparar directamente imágenes de distinto tamaño o preprocesamiento.

```python
import cv2
import numpy as np
import scipy.fftpack

def extract_high_frequency_features(image_path):
    # Carga de la imagen y conversión a escala de grises
    img = cv2.imread(image_path, cv2.IMREAD_GRAYSCALE)
    if img is None:
        raise ValueError("Image not found")
    
    # Aplicación de la Transformada de Coseno Discreta (DCT) bidimensional
    # Primero se aplica la DCT unidimensional a las filas, y luego a las columnas
    dct_result = scipy.fftpack.dct(scipy.fftpack.dct(img.T, norm='ortho').T, norm='ortho')
    
    # Extracción de componentes de alta frecuencia (enmascarando y poniendo a cero las bajas frecuencias arriba a la izquierda)
    rows, cols = dct_result.shape
    mask = np.ones((rows, cols))
    
    # Enmascarar el 10 % superior de las filas y columnas (aprox. el 1 % del área)
    mask[:int(rows*0.1), :int(cols*0.1)] = 0
    
    high_freq_features = dct_result * mask
    
    # Sumar los valores absolutos de los coeficientes de alta frecuencia (característica L1)
    high_freq_l1 = np.sum(np.abs(high_freq_features))
    
    return high_freq_l1


```

Las características de frecuencia son indicios que pueden evaluarse junto con otras pruebas. Esto no significa que todos los generadores omitan un patrón concreto ni que un valor sencillo permita identificar imágenes generadas.

---

# 3. Señales biológicas en vídeo: posibilidades y límites del rPPG

En video, se ha estudiado la fotopletismografía remota (rPPG), que estima una señal de pulso a partir de cambios de color en regiones faciales, como posible indicio complementario para la detección.

Los cambios del volumen sanguíneo con cada latido producen pequeñas variaciones en la luz reflejada por la piel. El rPPG es un campo de investigación que estima esta señal a partir de video captado por una cámara sin contacto. La iluminación, el movimiento de la cabeza, las características de la cámara, la compresión y el tono de piel pueden afectar la estimación; por ello, un solo canal de color no siempre proporciona una señal de pulso estable.

El modelo básico de rPPG, basado en la absorción y reflexión de la luz, se expresa según la ley de Beer-Lambert de la siguiente manera:

$$
I(t) = I_0(t) e^{-\left( \mu_{dc} + \mu_{ac}(t) \right) d}
$$

Aquí, $I(t)$ es la intensidad de la luz observada por la cámara, $I_0(t)$ es la intensidad de la fuente de luz, $\mu_{dc}$ es el coeficiente estático de absorción de la luz por los tejidos, $\mu_{ac}(t)$ es el coeficiente dinámico de absorción de la luz debido a la fluctuación del flujo sanguíneo (latido cardíaco), y $d$ es la longitud de la trayectoria de la luz.

No se garantiza que una señal de pulso facial se conserve como señal biológica coherente en un video; los resultados varían según el método de manipulación y las condiciones del video. Una señal rPPG débil por sí sola no demuestra que un video sea falso. También se han publicado ataques que engañan la estimación del pulso mediante cambios digitales periódicos en el video o iluminación periódica, por lo que las evaluaciones deben considerar la iluminación, el movimiento, la compresión y otras condiciones.

```mermaid
flowchart LR
    V["Flujo de Video"] --> F["Detección y Seguimiento Facial"]
    F --> R["Extracción de Región de Interés (ROI)"]
    R --> S["Agrupamiento Espacial (Spatial Pooling)"]
    S --> B["Filtro Pasa Banda"]
    B --> H["Señal de Latido Cardíaco"]
    H --> A["Evaluación complementaria con otras pruebas"]
```

El siguiente ejemplo crea una serie temporal sencilla de color a partir de un video. Omite el seguimiento de la región facial, la corrección de iluminación y la lectura de la frecuencia real de fotogramas de la cámara; no sirve para uso médico ni para clasificar medios como auténticos o falsos.

```python
import cv2
import numpy as np
from scipy import signal

def extract_rppg_signal(video_path):
    cap = cv2.VideoCapture(video_path)
    green_signals = []
    
    while cap.isOpened():
        ret, frame = cap.read()
        if not ret:
            break
            
        # 1. Detección facial y extracción del ROI (Región de Interés: por ejemplo, frente o mejilla)
        # roi = detect_face_and_extract_roi(frame)
        # Aquí, para simplificar, se toma la parte central del fotograma entero como ROI
        h, w = frame.shape[:2]
        roi = frame[int(h*0.3):int(h*0.6), int(w*0.4):int(w*0.6)]
        
# OpenCV usa el orden BGR por defecto; el índice 1 selecciona el canal verde
# Algunos métodos rPPG usan el canal verde; la calidad de la señal depende de las condiciones de grabación
        g_channel = roi[:, :, 1]
        
        # 3. Agrupamiento espacial (cálculo del valor medio)
        mean_g = np.mean(g_channel)
        green_signals.append(mean_g)
        
    cap.release()
    
    if len(green_signals) == 0:
        return None
        
    # 4. Eliminación de ruido mediante filtro pasa banda
    # Extracción de la banda de frecuencia del latido cardíaco humano (ej: 0.7Hz a 2.5Hz = 42 a 150 bpm)
    fps = 30.0 # Frecuencia de fotogramas (frame rate) hipotética
    nyquist = 0.5 * fps
    low = 0.7 / nyquist
    high = 2.5 / nyquist
    b, a = signal.butter(3, [low, high], btype='bandpass')
    filtered_signal = signal.filtfilt(b, a, green_signals)
    
    return filtered_signal

# No se debe usar esta serie temporal por sí sola para evaluar la salud ni decidir si un video es falso.
# Las evaluaciones de investigación usan varias señales y condiciones, incluidos datos desconocidos y tasas de falsos positivos.
```

---

# 4. El interminable juego del "gato y el ratón": Aprendizaje antagónico y técnicas de evasión

El análisis de frecuencia y el rPPG son métodos de investigación, no detectores universales. Su rendimiento puede cambiar según el método de generación, y el procesamiento habitual, como la compresión o la edición, puede debilitar los indicios. También puede intentarse un procesamiento diseñado para evadir detectores; por eso, las evaluaciones deben incluir generadores desconocidos y condiciones reales.

Se han estudiado ataques que debilitan las características usadas por los detectores o añaden otras señales. Sin embargo, incorporar un detector concreto como discriminador de un GAN no es una receta general para eludir la detección. Que un ataque funcione depende del modelo, los datos y el detector objetivo.

Por ejemplo, Speth y sus coautores describieron experimentos que engañaban la estimación rPPG mediante perturbaciones digitales periódicas en videos faciales o iluminación LED periódica. Estos resultados muestran ataques en condiciones concretas; no demuestran que todos los métodos rPPG puedan engañarse de la misma manera.

La detección y la generación están literalmente envueltas en un interminable juego del gato y el ratón (Cat-and-Mouse Game) de "el escudo y la lanza". Por este motivo, se señala que un enfoque basado únicamente en analizar los datos de salida (imágenes o videos) a posteriori para determinar su autenticidad (detección pasiva) terminará llegando a su límite.

---

# 5. Información de procedencia y el marco C2PA

C2PA (Coalition for Content Provenance and Authenticity) publica una especificación abierta para registrar y verificar la procedencia de los medios. Se distingue de la detección pasiva: C2PA trata información firmada sobre el origen y las ediciones de un recurso. La información de procedencia, por sí sola, no demuestra que el contenido sea verdadero.

Según la especificación C2PA, las declaraciones sobre el origen o los cambios de un recurso pueden reunirse en un manifiesto y vincularse al recurso mediante hashes y una firma digital. La información incluida depende de la implementación y de las declaraciones proporcionadas; no siempre contiene la identidad real del creador ni un historial completo. La firma ayuda a verificar la integridad del registro y su vínculo con el recurso, pero no garantiza que las declaraciones sean verdaderas.

## 5.1 Cómo funciona C2PA

C2PA utiliza [firmas digitales basadas en criptografía de clave pública](https://kenji.blog/es/p/modern-cryptography-public-key-hash-signature/) y hashes de contenido para vincular información de procedencia a un recurso.

1. **Creación del manifiesto**: Una cámara o un programa compatible registra en un manifiesto C2PA las declaraciones proporcionadas sobre el origen o las ediciones. Los campos varían según la herramienta y el flujo de trabajo.
2. **Firma criptográfica**: Los hashes y una [firma digital](https://kenji.blog/es/p/modern-cryptography-public-key-hash-signature/) permiten que una herramienta de verificación compruebe el vínculo entre el manifiesto y el recurso.
3. **Almacenamiento y referencia**: El manifiesto suele incrustarse en el recurso, pero según el formato o el servicio también puede almacenarse o referenciarse en otro lugar. Los metadatos también pueden eliminarse.

Una herramienta de verificación puede revisar un manifiesto disponible y su vínculo criptográfico con el recurso, e informar si la firma o el registro cambiaron desde su creación. Los datos C2PA son opcionales; pueden eliminarse o no actualizarse si se edita el recurso con una herramienta incompatible. Una firma válida no demuestra que las afirmaciones del manifiesto sean verdaderas.

```mermaid
flowchart TD
    C["Creador / Cámara"] --> M["Generación de Manifiesto"]
    M --> S["Firma Criptográfica"]
    S --> A["Activo con Manifiesto C2PA"]
    A --> P["Plataforma de Redes Sociales"]
    P --> V["Proceso de Validación"]
    V --> U["Interfaz de Credenciales de Contenido"]
```

## 5.2 Consulta de Content Credentials

Las aplicaciones y herramientas de verificación compatibles con C2PA pueden mostrar el estado de la firma y la procedencia registrada. La presentación varía según el servicio; no existe un distintivo universal en todas las publicaciones de redes sociales o imágenes. La ausencia de Content Credentials no demuestra que una imagen sea falsa. La información de procedencia es opcional y, si se eliminan los metadatos, algunos mecanismos de credenciales duraderas pueden ayudar a recuperar el registro asociado.

C2PA no certifica automáticamente que algo sea «real». Ofrece información para evaluar una firma, quién firmó el registro y qué procedencia se anotó. La procedencia por sí sola no permite saber qué muestra una imagen, si un pie de foto es exacto o si el contexto de grabación es verídico.

---

# 6. Alfabetización informacional de próxima generación: Lo que podemos hacer nosotros

Las medidas tecnológicas (detectores de deepfakes y la certificación de procedencia como C2PA) son solo una infraestructura para proteger a la sociedad. Quien finalmente decide si consumir o difundir la información es el cerebro humano.

En la era de la IA, la "alfabetización informacional" de próxima generación implica tener las siguientes actitudes:

1. **Evitar la difusión impulsiva (Stop and Think)**
   Ante imágenes impactantes o contenidos que provoquen ira, conviene detenerse antes de compartirlos y comprobar su contexto. Algunas campañas buscan provocar una reacción emocional para ampliar su difusión, pero los motivos varían según cada caso.
2. **Verificar el "origen" de la información (Verify the Source)**
   ¿Publicó la información un medio de comunicación fiable? Si hay información de procedencia, comprueba quién registró qué y si la firma se verifica; después, contrástala con fuentes independientes y fiables. No decidas la autenticidad únicamente por la ausencia de esos datos.
3. **Escepticismo saludable de que "todo podría ser falso" (Healthy Skepticism)**
   El audio, el video y el texto pueden editarse o sintetizarse, pero no conviene asumir que todo se puede falsificar fácilmente; evalúa las pruebas y la fuente de cada afirmación.

# Conclusión

A medida que se extiende el uso de la IA generativa, también es necesario abordar los riesgos de los medios sintéticos y manipulados.

La investigación sobre análisis de frecuencia y rPPG estudia indicios en condiciones concretas, mientras que C2PA proporciona información para verificar la procedencia de los medios. Ninguno de estos métodos garantiza por sí solo la verdad. Conviene combinar datos de origen, registros, información periodística independiente y fuentes primarias, distinguiendo los hechos confirmados de las incertidumbres.

Precisamente porque vivimos en una era en la que la línea entre la realidad y la ficción se desvanece, la "voluntad" humana de intentar discernir la verdad se vuelve más importante que nunca.

---

## Referencias

- National Institute of Standards and Technology (NIST), [Understanding the Gaps: A Study on Deepfake Detection Challenges](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=959128).
- C2PA, [C2PA and Content Credentials Explainer](https://spec.c2pa.org/specifications/specifications/2.4/explainer/).
- C2PA, [Frequently Asked Questions](https://c2pa.org/faqs/).
- Speth et al. (2022), [Digital and Physical-World Attacks on Remote Pulse Detection](https://openaccess.thecvf.com/content/WACV2022/papers/Speth_Digital_and_Physical-World_Attacks_on_Remote_Pulse_Detection_WACV_2022_paper.pdf).
