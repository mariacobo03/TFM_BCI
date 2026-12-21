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
- **PhysioNet EEG Motor Movement/Imagery Dataset** (external validation): 109 subjects and 64 EEG channels in the full dataset, with hand and foot motor-imagery tasks; used to evaluate inter-subject generalization. We use a **nine-subject, two-class subset**: the first nine subjects and the two hand motor-imagery classes, **left hand vs. right hand** ([TODO: confirm the exact subject IDs if you want to list them explicitly]). [Dataset page](https://physionet.org/content/eegmmidb/1.0.0/).

## Methodology

- Standard EEG preprocessing (filtering and normalization).
- Within-subject evaluation: train/test split per subject.
- Inter-subject evaluation (LOSO): train on all other subjects and test on the held-out one, with no calibration data from the target subject.
- Comparison of the two architectures under homogeneous conditions: one shared pipeline for preprocessing, training and evaluation.

Pipeline details: 4th-order band-pass filter at **4–40 Hz**; epochs of about **4 s** aligned to each trial; **per-trial, per-channel z-score** normalization (no ICA). Within-subject evaluation uses a **stratified 80/20 train/test split**. Training: **100 epochs**, Adam optimizer (learning rate **1e-3** for EEGNet and **2e-4** for EEG Conformer), **batch size 32**, a fixed **random seed (42)** and **no early stopping**, so both models are compared under identical conditions.

## Key results

Mean accuracy over participants.

| Dataset (task) | Setting | EEGNet | EEG Conformer | EEGNet minus EEG Conformer |
|---|---|---|---|---|
| BCI Competition IV 2a (4-class, chance 25%) | Within-subject | 63.70% | 60.92% | +2.78 pp |
| BCI Competition IV 2a (4-class, chance 25%) | LOSO | 42.92% | 43.44% | -0.52 pp |
| PhysioNet, nine-subject subset (2-class, chance 50%) | Within-subject | 61.73% | 51.85% | +9.88 pp |
| PhysioNet, nine-subject subset (2-class, chance 50%) | LOSO | 61.23% | 63.21% | -1.98 pp |

What the results show:

- Within subject, EEGNet reaches 63.70% on BCI IV 2a and leads EEG Conformer by 9.88 points on the PhysioNet subset.
- On held-out subjects, EEGNet falls from 63.70% to 42.92% on BCI IV 2a, and the ranking depends on the dataset: the two models are nearly tied on BCI IV 2a (-0.52 points), while EEG Conformer leads by 1.98 points on PhysioNet.
- The Transformer's advantage is **data-dependent**: EEG Conformer only overtakes EEGNet in the setting with the most aggregated training data (PhysioNet LOSO), where it even improves over its own within-subject result; with little data per subject it matches or trails the compact CNN.
- Decoder selection should therefore be tested under the calibration setup the application will actually use.

## Contributions

- Maria Cobo: [TODO: confirm] implemented and trained EEGNet; led the leave-one-subject-out evaluation of both models.
- Alba Mas: [TODO: confirm] implemented and trained EEG Conformer; led the within-subject evaluation, the robustness analysis and the interpretability study.

## Repository structure

- `código/`: source code. [TODO: list the main scripts or notebooks and what each does.]
- `resultados/`: results.
- `images/`: figures, including the pipeline diagram.

## Reproducing the results

[TODO: replace each placeholder with the real command; each step should run from a clean clone.]

1. **Environment:** Python [TODO: version]; `pip install -r requirements.txt` ([TODO: add the file with the PyTorch version and the other libraries: PyTorch, MOABB, MNE-Python, scikit-learn, NumPy, pandas, Matplotlib]).
2. **Data:** download both datasets (links above) into `[TODO: data folder]`.
3. **Preprocessing:** `[TODO: command]`.
4. **Training and evaluation:** `[TODO: command]` for within-subject and `[TODO: command]` for LOSO, for each model and dataset.
5. **Results and figures:** written to `[TODO: folder]`; `[TODO: command]` rebuilds the results table.

Hardware, runtime and random seeds: trained on GPU (Google Colab); fixed random seed 42 for reproducibility. [TODO: add the GPU model and approximate runtime.]

## Model interpretation

We inspect what each model learns on a representative subject. **EEGNet** learns temporal filters whose frequency response peaks in the **mu (8–13 Hz)** and **beta (13–30 Hz)** sensorimotor bands, and spatial filters that contrast channels much like classical Common Spatial Patterns (CSP) — evidence that it captures neurophysiologically meaningful activity (ERD/ERS) rather than noise. **EEG Conformer**, in contrast, shows an almost **uniform attention map** (~0.016 ≈ 1/62), indicating that its self-attention does not specialise under limited data. [TODO: link the specific figures in `images/` (EEGNet spectral/spatial filters and EEG Conformer attention maps).]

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
Dataset de validación externa con 109 sujetos, 64 canales EEG y tareas de imaginería motora de manos y pies. Se utiliza para evaluar la generalización inter-sujeto. En este trabajo se emplea un subconjunto de nueve sujetos y una tarea de dos clases: **mano izquierda frente a mano derecha** ([TODO: confirmar los IDs exactos de los sujetos si quieres listarlos]).

---

### Metodología

- Preprocesado estándar EEG: filtro paso banda de 4.º orden a 4–40 Hz y normalización z-score por ensayo y canal (sin ICA)
- Evaluación intra-sujeto: partición aleatoria estratificada 80/20 por sujeto
- Evaluación inter-sujeto (LOSO)
- Comparación entre arquitecturas bajo condiciones homogéneas: 100 épocas, Adam (lr 1e-3 para EEGNet y 2e-4 para EEG Conformer), batch 32, semilla fija (42) y sin early stopping

---

### Resultados principales

Accuracy media sobre los participantes.

| Dataset (tarea) | Escenario | EEGNet | EEG Conformer |
|---|---|---|---|
| BCI Competition IV 2a (4 clases, azar 25%) | Intra-sujeto | 63.70% | 60.92% |
| BCI Competition IV 2a (4 clases, azar 25%) | LOSO | 42.92% | 43.44% |
| PhysioNet, subconjunto de 9 sujetos (2 clases, azar 50%) | Intra-sujeto | 61.73% | 51.85% |
| PhysioNet, subconjunto de 9 sujetos (2 clases, azar 50%) | LOSO | 61.23% | 63.21% |

La ventaja del Transformer es **dependiente de los datos**: el EEG Conformer solo supera a EEGNet en el escenario con más datos de entrenamiento agregados (PhysioNet LOSO); con pocos datos por sujeto iguala o queda por detrás de la CNN compacta.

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
