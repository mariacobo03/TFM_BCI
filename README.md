<!--
Instrucciones para Maria (borra este comentario antes de hacer push):
1. Rellena cada [TODO] con datos de tu memoria y de tu código; no escribas nada que no puedas comprobar.
2. Comprueba las cifras ya rellenadas contra las tablas de la memoria (son las del ejemplo 1 del formulario).
3. El título en inglés es una traducción del tuyo; cámbialo si el oficial es otro.
4. Añade un archivo LICENSE y un requirements.txt o environment.yml.
-->

# Deep Learning Models for EEG-Based Brain-Computer Interfaces (BCI)

English first. [Versión en español más abajo](#español).

M.Sc. thesis (TFM) of the Máster Universitario en Inteligencia Artificial (M.Sc. in Artificial Intelligence), Universidad Internacional de La Rioja (UNIR), 2026.
Authors: Maria Cobo and Alba Mas. Supervisor: Mikel Fernández Allende.

## Overview

This work studies and compares deep-learning models for decoding EEG signals in brain-computer interfaces (BCI). EEG records brain activity non-invasively, but it is hard to decode: the signal-to-noise ratio is low, the signals are non-stationary and variability between subjects is high.

The main goal is to analyse how two deep-learning architectures perform on **motor-imagery** tasks, evaluated both **within subject** and **across subjects (leave-one-subject-out, LOSO)**.

![Experiment pipeline](images/pipeline.png)

## Models

- **EEGNet**: compact convolutional architecture.
- **EEG Conformer**: hybrid CNN + Transformer architecture.

## Datasets

- **BCI Competition IV 2a** (main dataset): 9 healthy subjects, 22 EEG channels and four motor-imagery classes (left hand, right hand, feet, tongue). One of the most widely used benchmarks in the BCI community. [Dataset page](https://www.bbci.de/competition/iv/).
- **PhysioNet EEG Motor Movement/Imagery Dataset** (external validation): 109 subjects and 64 EEG channels in the full dataset, with hand and foot motor-imagery tasks; used to evaluate inter-subject generalization. We use a **nine-subject, two-class subset** ([TODO: subject IDs and the two classes]). [Dataset page](https://physionet.org/content/eegmmidb/1.0.0/).

## Methodology

- Standard EEG preprocessing (filtering and normalization).
- Within-subject evaluation: train/test split per subject.
- Inter-subject evaluation (LOSO): train on all other subjects and test on the held-out one, with no calibration data from the target subject.
- Comparison of the two architectures under homogeneous conditions: one shared pipeline for preprocessing, training and evaluation.

[TODO: add the filter band, epoch window, normalization and the within-subject split or cross-validation protocol.]

## Key results

Mean accuracy over participants. [TODO: check every number against the thesis tables.]

| Dataset (task) | Setting | EEGNet | EEG Conformer | EEGNet minus EEG Conformer |
|---|---|---|---|---|
| BCI Competition IV 2a (4-class, chance 25%) | Within-subject | 63.70% | [TODO] | [TODO] |
| BCI Competition IV 2a (4-class, chance 25%) | LOSO | 42.92% | 43.44% | -0.52 pp |
| PhysioNet, nine-subject subset (2-class) | Within-subject | [TODO] | [TODO] | +9.88 pp |
| PhysioNet, nine-subject subset (2-class) | LOSO | [TODO] | [TODO] | -1.98 pp |

What the results show:

- Within subject, EEGNet reaches 63.70% on BCI IV 2a and leads EEG Conformer by 9.88 points on the PhysioNet subset.
- On held-out subjects, EEGNet falls from 63.70% to 42.92% on BCI IV 2a, and the ranking depends on the dataset: the two models are nearly tied on BCI IV 2a (-0.52 points), while EEG Conformer leads by 1.98 points on PhysioNet.
- Decoder selection should therefore be tested under the calibration setup the application will actually use.

## Contributions

- Maria Cobo: [TODO: confirm] implemented and trained EEGNet; led the leave-one-subject-out evaluation of both models.
- Alba Mas: [TODO: describe].

## Repository structure

- `código/`: source code. [TODO: list the main scripts or notebooks and what each does.]
- `resultados/`: results.
- `images/`: figures, including the pipeline diagram.

## Reproducing the results

[TODO: replace each placeholder with the real command; each step should run from a clean clone.]

1. **Environment:** Python [TODO: version]; `pip install -r requirements.txt` ([TODO: add the file with the PyTorch version and the other libraries]).
2. **Data:** download both datasets (links above) into `[TODO: data folder]`.
3. **Preprocessing:** `[TODO: command]`.
4. **Training and evaluation:** `[TODO: command]` for within-subject and `[TODO: command]` for LOSO, for each model and dataset.
5. **Results and figures:** written to `[TODO: folder]`; `[TODO: command]` rebuilds the results table.

Hardware, runtime and random seeds: [TODO].

## Model interpretation

[TODO: one or two sentences and links to the figures in `images/` that show the learned spectral and spatial filters (EEGNet) and the attention maps (EEG Conformer).]

## License

[TODO: add a LICENSE file; the datasets keep their own terms.]

## References

- Lawhern, V. J. et al. (2018). EEGNet: a compact convolutional neural network for EEG-based brain-computer interfaces. *Journal of Neural Engineering*, 15(5), 056013. https://doi.org/10.1088/1741-2552/aace8c
- Song, Y., Zheng, Q., Liu, B., Gao, X. (2023). EEG Conformer: Convolutional Transformer for EEG Decoding and Visualization. *IEEE Transactions on Neural Systems and Rehabilitation Engineering*, 31, 710-719. https://doi.org/10.1109/TNSRE.2022.3230250
- Tangermann, M. et al. (2012). Review of the BCI Competition IV. *Frontiers in Neuroscience*, 6, 55.
- Schalk, G. et al. (2004). BCI2000: a general-purpose brain-computer interface (BCI) system. *IEEE Transactions on Biomedical Engineering*, 51(6), 1034-1043.
- Schalk, G. (2009). EEG Motor Movement/Imagery Dataset (version 1.0.0). PhysioNet. https://doi.org/10.13026/C28G6P

---

## Español

### Modelos de Deep Learning para Interfaces Cerebro-Computador (BCI) basadas en EEG

Este repositorio contiene el trabajo desarrollado para el **Trabajo Fin de Máster (TFM)** del *Máster Universitario en Inteligencia Artificial* (UNIR).

---
### Descripción del proyecto

Este trabajo estudia y compara distintos **modelos de aprendizaje profundo aplicados a la decodificación de señales EEG en Interfaces Cerebro-Computador (BCI)**.

Las señales EEG permiten registrar la actividad cerebral de forma no invasiva, pero presentan retos importantes como su baja relación señal-ruido, su naturaleza no estacionaria y la alta variabilidad entre sujetos.

El objetivo principal es analizar el rendimiento de distintas arquitecturas de deep learning en tareas de **imaginería motora**, evaluadas bajo escenarios intra-sujeto e inter-sujeto (LOSO).

![Pipeline del experimento](images/pipeline.png)

---
### Modelos evaluados

- EEGNet (arquitectura convolucional compacta)
- EEG Conformer (arquitectura híbrida CNN + Transformer)

---

### Conjuntos de datos

Se utilizan dos bases de datos públicas ampliamente empleadas en la literatura de BCI:

#### BCI Competition IV – Dataset 2a
Dataset principal con 9 sujetos sanos, 22 canales EEG y 4 clases de imaginería motora (mano izquierda, derecha, pies y lengua). Es uno de los benchmarks más utilizados en la comunidad científica.

#### PhysioNet EEG Motor Movement/Imagery Dataset
Dataset de validación externa con 109 sujetos, 64 canales EEG y tareas de imaginería motora de manos y pies. Se utiliza para evaluar la generalización inter-sujeto. En este trabajo se emplea un subconjunto de nueve sujetos y una tarea de dos clases ([TODO: indicar los IDs de los sujetos y las dos clases]).

---

### Metodología

- Preprocesado estándar EEG (filtrado y normalización)
- Evaluación intra-sujeto (train/test por sujeto)
- Evaluación inter-sujeto (LOSO)
- Comparación entre arquitecturas bajo condiciones homogéneas

---


### Información del proyecto

**Título:**  
Modelos de Deep Learning para Interfaces Cerebro-Computador (BCI) basadas en EEG

**Autores:**  
Maria Cobo & Alba Mas

**Máster:**  
Máster Universitario en Inteligencia Artificial  
Universidad Internacional de La Rioja (UNIR)

**Director/a del TFM:**  
Mikel Fernández Allende  

**Institución:**  
UNIR – Universidad Internacional de La Rioja  
<img src="images/Logo_UNIR.png" alt="UNIR logo" width="120"/>


**Año:**  
2026  
