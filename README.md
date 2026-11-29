# Quillca: leer quipus como textos

Equipo Quillca (Fabián R. Vega y Agustín Somacal). Hackatón Global del Quipu 2026.

*Quillca* es la palabra quechua que se usó para nombrar el libro y la escritura.

Presentación: [`slides.pdf`](slides.pdf). Video de la demo (1 minuto): [`demo_1min.mp4`](demo_1min.mp4). Presentación completa narrada (7 minutos): [`video.mp4`](video.mp4).

## Pregunta

Respondemos la pregunta de **nivel 2**: ¿cuáles son los cinco quipus arqueológicos del corpus que mejor representan el género del modelo etnohistórico de Huánuco (1549)?

## Idea

Tratamos cada quipu como un **documento** y cada grupo de cuerdas como una **palabra**, como se hace en el topic modeling (Alammar y Grootendorst 2024, cap. 5). No intentamos leer qué registra cada quipu: comparamos **cómo organiza la información**, es decir, cuántos grupos tiene, de qué tamaño, qué parte del total lleva cada uno y de qué color son. El orden de los grupos no se tiene en cuenta.

1. Cada grupo de cuerdas se describe con tres rasgos: cantidad de cuerdas, porcentaje del total del quipu y color dominante.
2. K-means agrupa los 5948 grupos del corpus en un **vocabulario** de tipos de grupo. Un grupo de 4 cuerdas con el 20 % del total y otro con el 18 % son la misma palabra.
3. Cada quipu queda como una **bolsa de palabras**: qué proporción de sus grupos es de cada tipo.
4. La cercanía entre quipus se mide con la **distancia de Hellinger** entre sus bolsas. Los vecinos de Huánuco son los 10 quipus más cercanos.
5. UMAP se usa solo para dibujar el mapa. Las distancias se calculan en el espacio original.

![Un quipu leído como texto](figuras/2_quipu_como_texto.png)

## Validación

El tamaño del vocabulario es una decisión, como el número de temas en un topic model, y el modelo de Huánuco es una reconstrucción a partir de un documento de 1549. Por eso repetimos la búsqueda variando las dos cosas:

- **170 vocabularios**: de 8 a 24 palabras, con 10 semillas cada uno.
- **8500 Huánucos perturbados**: 50 por vocabulario. Los porcentajes de sus grupos varían hasta un 30 %, y a veces cambia una cuerda, un color o se unen dos grupos.

Contamos en qué proporción de esas pruebas cada quipu está entre los 10 vecinos de Huánuco. Por azar, esa proporción sería del 2 %.

Como control positivo, en una prueba exploratoria con el vocabulario de 16 palabras (no incluida en el notebook), 100 copias perturbadas de Huánuco quedaron, en la mediana, como el quipu más cercano al original entre 516, y el 92 % cayó entre sus 10 vecinos.

## Resultado

| Quipu | Procedencia | Colgantes | Grupos | Vecino con Huánuco original | Vecino con Huánuco perturbado |
| :-- | :-- | --: | --: | --: | --: |
| QU0467 | Pachacamac | 34 | 8 | 57 % | 39 % |
| QU0377 | sin dato | 51 | 13 | 51 % | 32 % |
| QU0228 | sin dato | 20 | 6 | 39 % | 38 % |
| QU0072 | sin dato | 16 | 8 | 47 % | 26 % |
| QU0338 | Paracas | 13 | 7 | 37 % | 31 % |

Los cinco son vecinos de Huánuco entre 15 y 25 veces más de lo que daría el azar. No hay un corte nítido entre ellos y los siguientes: el resultado es un gradiente. Además, cada uno se parece a Huánuco a una escala distinta. QU0467 y QU0377 se parecen en la forma general (vocabularios de 10 a 13 palabras), y QU0228 en el detalle (de 16 a 20 palabras).

![Vecinos de Huánuco según el tamaño del vocabulario](figuras/4_vecinos_de_huanuco.png)

![Mapa UMAP del corpus](figuras/3_mapa_umap.png)

## Uso del corpus

- **Corpus:** Open Quipu, edición Medium (600 entradas y 52 706 cuerdas), derivada de Open Khipu Repository 2.1.0.
- **Filtro:** usamos solo las cuerdas colgantes (nivel 1) y los quipus con al menos 5 colgantes y 5 valores legibles. Quedan **515 quipus**. Los grupos son los registrados en la base (`okr_group_id`); los que no tienen color registrado quedan afuera.
- **Modelo:** cuerdas y grupos de Huánuco publicados por la organización (`cords.csv`, `model_group_spacing.csv`).
- **Colores:** diccionario de colores de Ascher (`okr_ascher_color_dc.csv`, edición Large), para pasar cada código a RGB.
- **Evidencia:** `resultados/quipus.csv` (ranking completo), `resultados/vecindad_por_tamano.csv` (vecindad según el tamaño del vocabulario) y `resultados/vocabulario.csv` (los tipos de grupo).

Los datos no se incluyen en este repositorio. El notebook los descarga de sus fuentes al correrlo.

## Límites

- El parecido es de **forma** (tamaño, reparto y color de los grupos), no de contenido. Que un quipu esté organizado como Huánuco no prueba que registre lo mismo.
- Huánuco es una reconstrucción hecha a partir de un texto. Sus grupos son una hipótesis del modelo.
- Los grupos del corpus los marcaron quienes documentaron cada quipu.
- Los candidatos son una lista para que la revise un especialista, no un desciframiento.

## Cómo reproducirlo

Requiere Python 3 con `pandas`, `matplotlib`, `scikit-learn`, `scipy` y `umap-learn`.

```
pip install pandas matplotlib scikit-learn scipy umap-learn
```

Abrir `quillca.ipynb` en Jupyter Lab, cambiar la ruta del `%cd` de la Celda 1 por la carpeta del repositorio y correr todo (*Run → Run All*). La primera vez descarga unos 8 MB de datos en `datos/`. El barrido de validación (Celda 10) tarda unos 3 minutos. Las figuras se guardan en `figuras/` y las tablas en `resultados/`.

## Declaración de uso de IA

Usamos Claude (Anthropic), a través de Claude Code, como **agente de programación**: escribió y ejecutó el código y propuso alternativas técnicas.

Las decisiones de diseño y de interpretación fueron del equipo:

- abordar los quipus con un análisis de tipo textual (topic modeling) y desde la organización de la información;
- no tener en cuenta el orden de los grupos al comparar quipus;
- usar UMAP para la reducción de dimensionalidad;
- perturbar el propio modelo de Huánuco como control;
- ampliar el barrido de vocabularios de 8 a 24 palabras;
- descartar las propuestas que no convencieron, como priorizar los números redondos o seleccionar los candidatos por un "encaje" grupo a grupo con pesos arbitrarios.

Las propuestas técnicas de la IA (el vocabulario aprendido con k-means, la distancia de Hellinger, los controles de estabilidad) fueron revisadas, aceptadas o descartadas por el equipo. Podemos explicar cada parte del código.

## Fuentes

- Open Quipu: https://github.com/open-quipu/quipus (MIT).
- Open Khipu Repository 2.1.0: https://doi.org/10.5281/zenodo.18025748
- Modelo etnohistórico de Huánuco: Alejo Rojas, materiales de la Hackatón Global del Quipu 2026.
- Alammar, J., y Grootendorst, M. (2024). *Hands-On Large Language Models: Language Understanding and Generation*. O'Reilly.

## Licencia

Código bajo licencia MIT. Ver `LICENSE`.
