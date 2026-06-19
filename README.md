## Modelos de Deep Learning para Interfaces Cerebro-Computador (BCI) basadas en EEG

Este repositorio contiene el trabajo desarrollado para el **Trabajo Fin de Máster (TFM)** del *Máster Universitario en Inteligencia Artificial* (UNIR).

---
## Descripción del proyecto

Este trabajo estudia y compara distintos **modelos de aprendizaje profundo aplicados a la decodificación de señales EEG en Interfaces Cerebro-Computador (BCI)**.

Las señales EEG permiten registrar la actividad cerebral de forma no invasiva, pero presentan retos importantes como su baja relación señal-ruido, su naturaleza no estacionaria y la alta variabilidad entre sujetos.

El objetivo principal es analizar el rendimiento de distintas arquitecturas de deep learning en tareas de **imaginería motora**, evaluadas bajo escenarios intra-sujeto e inter-sujeto (LOSO).

![Pipeline del experimento](images/pipeline.png)

---
## Modelos evaluados

- EEGNet (arquitectura convolucional compacta)
- EEG Conformer (arquitectura híbrida CNN + Transformer)

---

## Conjuntos de datos

Se utilizan dos bases de datos públicas ampliamente empleadas en la literatura de BCI:

### BCI Competition IV – Dataset 2a
Dataset principal con 9 sujetos sanos, 22 canales EEG y 4 clases de imaginería motora (mano izquierda, derecha, pies y lengua). Es uno de los benchmarks más utilizados en la comunidad científica.

### PhysioNet EEG Motor Movement/Imagery Dataset
Dataset de validación externa con 109 sujetos, 64 canales EEG y tareas de imaginería motora de manos y pies. Se utiliza para evaluar la generalización inter-sujeto.

---

## Metodología

- Preprocesado estándar EEG (filtrado y normalización)
- Evaluación intra-sujeto (train/test por sujeto)
- Evaluación inter-sujeto (LOSO)
- Comparación entre arquitecturas bajo condiciones homogéneas

---


## Información del proyecto

**Título:**  
Modelos de Deep Learning para Interfaces Cerebro-Computador (BCI) basadas en EEG

**Autores:**  
Alba Mas & Maria Cobo  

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
