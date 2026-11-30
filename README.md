# Aplicación y Análisis Comparativo de Modelos de Regresión

Proyecto académico para el curso de **Estructura de Datos Avanzadas** — **Universidad Nacional del Altiplano (Puno)**, Escuela Profesional de Ingeniería de Sistemas (**EPIS**).

* **Autor:** Royer Apaza Quispe
* **Dataset:** *Concrete Compressive Strength* — UCI Machine Learning Repository (ID: `165`, `Concrete_Data.xls`)

---

## Descripción del Proyecto

Este proyecto predice la **resistencia a la compresión del concreto (MPa)** a partir de los 8 parámetros físicos de la mezcla y edad de curado (`Cemento`, `Escoria`, `Ceniza`, `Agua`, `Superplastificante`, `Agregado_Grueso`, `Agregado_Fino` y `Edad`), con el objetivo de reducir costos y tiempos de ensayos destructivos en laboratorio.

Se implementan, optimizan (`GridSearchCV` + 5-fold CV) y comparan **6 modelos de regresión**, integrando el análisis de sus **estructuras de datos subyacentes** y su **costo computacional** (tiempos de entrenamiento e inferencia en milisegundos).

---

## Resumen de Resultados (Conjunto de Prueba — 20%)

Tras auditar los 1,030 registros originales (`0` nulos, `25` duplicados exactos eliminados para prevenir *data leakage*), se trabajó con **1,005 observaciones únicas** (804 entrenamiento / 201 prueba) usando `StandardScaler` dentro de `Pipeline`.

| Modelo | MSE | RMSE (MPa) | MAE (MPa) | $R^2$ Test | $R^2$ CV (5-fold) | Entrenamiento (ms) | Inferencia (ms) | Estructura de Datos Subyacente |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| **RFR (Ensamble)** | **25.90** | **5.09** | **3.46** | **0.9132** | **0.8906** | 456.53 | 137.21 | Bosque de 300 árboles binarios |
| **ANNR (MLP)** | 31.27 | 5.59 | 3.79 | 0.8952 | 0.8859 | 2,174.14 | 1.95 | Tensores de pesos (9,473 params) + DAG |
| **DTR** | 36.49 | 6.04 | 4.17 | 0.8777 | 0.8007 | 5.45 | **1.25** | Árbol binario de partición (695 nodos) |
| **SVMR (RBF)** | 39.64 | 6.30 | 4.03 | 0.8671 | 0.8657 | 207.09 | 10.46 | Matriz de Gram + 613 Vectores de Soporte |
| **KNNR** | 65.24 | 8.08 | 5.84 | 0.7813 | 0.6980 | 5.14 | 2.86 | Árbol espacial (`kd_tree` / `ball_tree`) |
| **Linear (OLS)** | 125.27 | 11.19 | 8.90 | 0.5801 | 0.5895 | **4.06** | 1.35 | Matrices densas / SVD |

---

## Estructura del Repositorio

```text
.
├── Concrete_Data.xls                 # Dataset original (UCI ID: 165)
├── proyecto_regresion_concreto.ipynb # Notebook completo ejecutado (EDA, modelos, métricas y análisis)
├── presentacion_regresion.tex        # Código fuente LaTeX Beamer (16:9)
├── presentacion_regresion.pdf        # Presentación compilada lista para sustentar
├── requirements.txt                  # Dependencias de Python
└── figuras/                          # Gráficos en alta resolución (300 dpi)
    ├── correlacion.png
    ├── comparacion_metricas.png
    ├── costo_computacional.png
    ├── modelo_linear.png
    ├── modelo_knnr.png
    ├── modelo_dtr.png
    ├── modelo_svmr.png
    ├── modelo_annr.png
    └── modelo_rfr.png
```

---

## Ejecución Local

```bash
pip install -r requirements.txt
jupyter notebook proyecto_regresion_concreto.ipynb
```

Para recompilar la presentación LaTeX Beamer:

```bash
pdflatex presentacion_regresion.tex
pdflatex presentacion_regresion.tex
```
