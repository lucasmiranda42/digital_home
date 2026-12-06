---
title: "ChannelMixer: un token por parche, sin importar cuántos canales"
date: 2026-12-01
summary: "Por qué a los Vision Transformers les cuestan las imágenes de microscopía y satelitales, y cómo nuestro artículo en NeurIPS 2026 los mantiene rápidos mezclando los canales dentro de cada parche."
series: ["Artículos", "Aprendizaje Automático", "Visión por Computadora", "NeurIPS"]
weight: 1
aliases: ["/blog/ChannelMixer/"]
tags: ["Artículos", "NeurIPS", "Aprendizaje Automático", "Aprendizaje Profundo", "Vision Transformers", "Microscopía", "Teledetección"]
author: ["Lucas Miranda"]
cover:
  image: /channelmixer/channelmixer_thumb.webp
  alt: "Resumen de ChannelMixer"
  hiddenInSingle: true
---

![ChannelMixer explicado en un cómic](/channelmixer/channelmixer_comic.webp "ChannelMixer explicado en un cómic")

*ChannelMixer en tres filas: por qué la microscopía necesita muchos canales, por qué eso es un problema para los Vision Transformers y cómo ChannelMixer mantiene un token por parche.*

Minerva tiene una forma peculiar de daltonismo: percibe un solo color. En una imagen natural, los canales rojo, verde y azul que procesa nuestra retina están fuertemente correlacionados, así que afuera igual reconoce los árboles alrededor de su casa y las nubes en el cielo. Si trabajara como bióloga celular, su situación sería muy distinta. En microscopía de fluorescencia, cada canal muestra una estructura distinta, como el núcleo, la membrana o el citosol, y los canales suelen estar poco correlacionados entre sí. Visto por separado, cada canal muestra solo una parte de la célula.

Los Vision Transformers (ViTs) tienen el mismo problema que Minerva cuando una imagen no es RGB. Este post trata sobre nuestro artículo en NeurIPS 2026, [*ChannelMixer: A Pretrainable Tokenizer for Scalable Multi-Channel Vision Transformers*](https://openreview.net/pdf?id=Wrq9Wj3xln), un trabajo conjunto con Lukas Miklautz (compartimos la primera autoría), Nikola Bulat, Armin Lambacher, Dexiong Chen y Karsten Borgwardt. El artículo se presenta en NeurIPS 2026 en Sídney.

### Más allá de RGB

Una imagen de microscopía o satelital puede tener cualquier número de canales, y en cada conjunto de datos un canal significa algo distinto: una tinción, un patrón de iluminación o un sensor. Trabajamos con seis conjuntos de datos de este tipo, de 3 a 29 canales.

![Los seis conjuntos de datos del artículo](/channelmixer/es/CM_1_datasets.png "Los seis conjuntos de datos del artículo")

**Figura 1.** Un ejemplo por conjunto de datos, una imagen por canal (células en viridis, la imagen satelital en inferno). Los números a la derecha de cada fila cuentan los canales que no se muestran. Imágenes: CHAMMI (CC BY 4.0), PBMC (Severin et al., CC BY-SA 4.0), BSCCM (CC0), So2Sat LCZ42 (CC BY 4.0).

### Tokenizar un número variable de canales

Un ViT corta una imagen con *K* canales en *N* parches de *S* × *S* píxeles, y un tokenizador los convierte en tokens de dimensión *D* para el transformer. El tokenizador estándar de un ViT aplica una sola transformación lineal a los *K* × *S*² píxeles de un parche, así que el número de canales queda fijo al construir el modelo. Los ViTs adaptativos a canales actuales, de [ChannelViT](https://arxiv.org/abs/2309.16108) a [ChA-MAEViT](https://arxiv.org/abs/2503.19331), en cambio *desenrollan* los canales (*rolling out*, en inglés): una transformación lineal compartida por todos los canales convierte cada canal de cada parche en su propio token, al que se le suma un embedding que identifica el canal. Así el modelo maneja cualquier número de canales, pero tiene que atender sobre *KN* tokens. ChannelMixer mantiene un token por parche. Un transformer poco profundo mezcla los *K* canales de cada parche en un único token de mezcla de canales (CMT, por sus siglas en inglés), cuya salida **t**ᵢ = CMᵩ(**X**ᵢ) pasa a ser el token del parche.

![Tokenización estándar y desenrollada](/channelmixer/es/CM_2_tokenization.gif "Tokenización estándar y desenrollada")

**Figura 2.** Cómo un tokenizador estándar (arriba) y uno desenrollado (en el medio) convierten la misma célula de tres canales en tokens, en paralelo. El tokenizador estándar genera un token por parche; el desenrollado, un token por canal y parche. La fila de abajo compara el largo de las secuencias resultantes. Imagen de la célula: HPA, de CHAMMI (CC BY 4.0).

### Los tokenizadores desenrollados no escalan

La autoatención es cuadrática en el largo de la secuencia. Como un tokenizador desenrollado hace la secuencia *K* veces más larga, su costo de atención crece con (*KN*)². Una imagen de 224 × 224 con 29 canales y parches de 16 × 16 ya da 5684 tokens, contra 196 de un ViT estándar. Con 100 canales, un ViT-Small desenrollado necesita 3965,6 GFLOPs para una pasada hacia adelante, mientras que ChannelMixer necesita 58,9, 67 veces menos. El tiempo de entrenamiento medido sigue la misma tendencia.

![GFLOPs y tiempo de entrenamiento](/channelmixer/es/CM_3_scaling.png "GFLOPs y tiempo de entrenamiento")

**Figura 3.** GFLOPs por pasada hacia adelante (izquierda) y tiempo de entrenamiento por imagen (derecha) de un ViT-Small con cada tokenizador, de 1 a 100 canales (escala logarítmica).

Probalo: elegí un número de canales y un tamaño de imagen, y compará el largo de la secuencia que cada tokenizador le pasa al ViT.

{{< scaling-calculator lang="es" >}}

**Figura 4.** Interactiva. Los tokens y los pares de atención salen del tamaño de parche (16 × 16) y del número de canales *K*; los GFLOPs a 224 × 224 son los valores medidos de la Figura 3, ajustados entre los números de canales medidos; para imágenes más grandes se extrapolan, escalando el costo por token con el número de parches y el de la atención con su cuadrado.

### ChannelMixer mezcla los canales dentro de cada parche

Para cada parche espacial *i*, cada canal se proyecta primero por separado con una capa lineal compartida. A esos *K* tokens de canal se les antepone un token de mezcla de canales, y un transformer poco profundo procesa la secuencia resultante de largo *K* + 1, de forma parecida al token CLS de un ViT. Tras algunas capas de atención, el CMT de salida pasa a ser el único token de ese parche. Como después se suma el embedding posicional habitual, el ViT que sigue ve *N* tokens, igual que con una imagen RGB, y no necesita cambios. La mezcla de canales ocurre localmente, sobre secuencias cortas, así que el costo de atención baja de O((*KN*)²) a O(*NK*² + *N*²).

![Resumen de ChannelMixer](/channelmixer/es/CM_5_overview.gif "Resumen de ChannelMixer")

**Figura 5.** Cada canal de un parche recibe el mismo embedding de parche compartido. El token de mezcla de canales atiende a todos ellos y se convierte en el único token del parche, *t*ᵢ. La grilla de CMTs pasa después a un ViT estándar.

### El tokenizador se puede preentrenar y reutilizar entre conjuntos de datos

El codificador de ChannelMixer no usa embeddings específicos de cada canal, así que nunca necesita saber qué canal es cuál. Por eso se puede entrenar a la vez con conjuntos de datos que tienen canales distintos. Lo preentrenamos como un pequeño autoencoder: el CMT de cada parche se copia una vez por canal, a cada copia se le suma un embedding posicional de canal (CPE), y un decodificador poco profundo reconstruye cada canal. Para que el codificador sea robusto ante canales faltantes, en cada muestra descartamos al azar hasta la mitad de los canales de entrada, pero el decodificador igual tiene que reconstruirlos todos. Después del preentrenamiento, descartamos el decodificador y usamos el codificador como tokenizador, ya sea congelado o ajustado junto con el resto del modelo. Ajustar el tokenizador preentrenado mejora respecto de entrenar desde cero en 4,6 puntos de F1 en CHAMMI dentro de distribución y en 5,2 en So2Sat, para el que preentrenamos un tokenizador aparte.

![Preentrenamiento de ChannelMixer](/channelmixer/es/CM_6_pretraining.png "Preentrenamiento de ChannelMixer")

**Figura 6.** Un paso de preentrenamiento. **(A)** Embedding de parche compartido. **(B)** Codificador del CMT. **(C)** Copiar el CMT *K* veces. **(D)** Sumar los embeddings posicionales de canal (CPE). **(E)** Reconstruir cada canal.

Como cada parche pasa por un único token, las reconstrucciones muestran cuánto de cada canal conserva el CMT. Arrastrá el control sobre una célula de test de HPA que el modelo nunca vio para comparar el canal original con su reconstrucción.

{{< recon-viewer lang="es" >}}

**Figura 7.** Interactiva. Cada parche se reconstruye solo a partir de su CMT, sin información espacial. El autoencoder preentrenado recupera la forma general de cada canal; el ajuste en HPA, con la pérdida de reconstrucción como regularizador, conserva mucho más detalle. Imágenes: células de test de HPA, del artículo.

### Igual o mejor que métodos adaptativos más costosos

Comparamos CM-ViT (el tokenizador ChannelMixer más un ViT-Small) con tres métodos adaptativos a canales (ChannelViT, DiChaViT y ChA-MAEViT) y con un tokenizador estándar y uno desenrollado, siempre con un ViT-Small como base. CM-ViT quedó primero o segundo en las siete tareas dentro de distribución, y tuvo el mejor promedio en las siete tareas fuera de distribución de CHAMMI, 2,5 puntos por encima del siguiente método.

**Tabla 1.** Resultados principales, una selección de las tareas (la tabla completa está en el artículo). F1 macro (%), promedio de 3 semillas, ViT-Small. **Negrita**: mejor; *cursiva*: segundo mejor. CHAMMI OOD es el promedio de 7 tareas fuera de distribución.

| Método | PBMC | BSCCM 10 cls | So2Sat | CHAMMI OOD |
|---|---:|---:|---:|---:|
| Standard-ViT | 95,92 | 50,92 | 47,36 | 49,10 |
| Rolled-Out-ViT | 96,82 | 47,77 | 50,68 | 53,46 |
| ChannelViT | 96,47 | 47,86 | 50,06 | 53,47 |
| DiChaViT | 95,65 | *52,91* | 48,81 | *55,80* |
| ChA-MAEViT | **97,40** | 48,79 | *55,82* | 54,46 |
| **CM-ViT (nuestro)** | *96,88* | **53,38** | **58,52** | **58,29** |

La secuencia más corta también ayuda en el entrenamiento autosupervisado. DINOv2 es más estable con lotes grandes, y en BSCCM, con 29 canales, el tokenizador desenrollado solo entra con 16 imágenes por GPU, y con ese tamaño su entrenamiento divergió. ChannelMixer entra con el lote completo, entrena de forma estable, y su F1 de sondeo lineal en la tarea de 10 clases es 51,26, contra 48,61 del tokenizador estándar.

### Robusto ante canales faltantes

También removimos canales en el momento de evaluar. En PBMC sacamos todos los subsets posibles de canales, y en BSCCM, con 29, subconjuntos al azar de tamaño creciente. En ambos casos ChannelMixer se degrada más lentamente que el tokenizador estándar. Mientras que la ventaja sobre estándar es relativamente poca para PBMC (donde todos los canales son esenciales), CM retiene un F1 de 37,72 contra 3,62 del tokenizador estándar en BSCCM incluso removiendo 25 de los 29 canales.

![Robustez ante canales faltantes](/channelmixer/es/CM_8_robustness.png "Robustez ante canales faltantes")

**Figura 8.** F1 macro a medida que se quitan canales en la evaluación. **Izquierda:** PBMC (5 canales), cada subconjunto de *k* canales quitado; las líneas grises unen ambos modelos en el mismo subconjunto (prueba *t* pareada, \* *p* < 0,05, \*\*\* *p* < 0,001). **Derecha:** BSCCM (29 canales), canales quitados al azar.

### Limitaciones y próximos pasos

Como ChannelMixer reduce *K* canales a un token por parche, dos canales en parches lejanos solo pueden interactuar a través del ViT, después de la mezcla. Si una tarea depende de un intercambio fino entre canales específicos en partes alejadas de la imagen, una atención explícita entre canales podría funcionar mejor, a un costo mucho mayor. No vimos que esto pasara con hasta 29 canales, así que la pregunta sigue abierta para imágenes con muchos más canales. Las tareas de predicción densa, como la segmentación, también necesitarían más de un token por parche. Por otro lado, el tokenizador no depende de los canales, lo que significa que se podría preentrenar con colecciones de imágenes mucho más grandes y variadas, o aplicar a otros datos multimodales.

El código está en [GitHub](https://github.com/BorgwardtLab/ChannelMixer). Si estás en NeurIPS en Sídney, pasá por nuestro póster.
