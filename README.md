# Predicción de Consumo Energético en Edificaciones 

Este repositorio contiene el desarrollo completo de un modelo predictivo enfocado en estimar el consumo de energía primaria (`CONSUMO_EP_VALOR`) en edificios de la Comunidad Valenciana. El proyecto abarca desde la ingesta de datos brutos con altos índices de ruido, pasando por un pipeline riguroso de ingeniería de características, hasta la evaluación final en un conjunto de datos ciego mediante la plataforma Kaggle.

---

## 1. Descripción del Problema y Objetivos

El objetivo principal es construir un modelo robusto y altamente interpretable capaz de predecir la eficiencia energética de un inmueble basándose en variables estructurales, registrales y geográficas. 

* **Variable Objetivo**: `CONSUMO_EP_VALOR` (Valor numérico continuo de consumo energético).
* **Variables Predictoras**: Año de construcción, uso específico del edificio, tipo de registro, municipio y provincia.
* **Enfoque Estratégico**: Optimización bajo un modelo lineal transparente, priorizando la ingeniería de datos sobre la complejidad opaca de modelos "caja negra".

---

## 2. Tecnologías y Versiones Utilizadas

El proyecto se ha desarrollado utilizando el núcleo del ecosistema de Data Science en Python, asegurando la compatibilidad de las siguientes versiones:

* **Python**: `3.12.13` (Entorno base de ejecución)
* **Pandas**: `2.2.2` Gestión avanzada de tipos extendidos (Int64), strings y categorías.
* **NumPy**: `2.0.2` Soporte matemático y manejo de matrices vectorizadas.
* **Scikit-Learn**: `1.6.1` Pipeline de Machine Learning (StandardScaler, LinearRegression, MLPRegressor).
* **Matplotlib `3.10.0` & Seaborn `0.13.2`**: Visualización estática y análisis exploratorio gráfico.

---

## 3. Estructura del Repositorio

Para facilitar la reproducibilidad del análisis, el proyecto se organiza de la siguiente manera:

```text
prediccion-consumo-energetico/
├── data/
│   ├── train.csv                            # Dataset de entrenamiento original
│   └── test.csv                             # Dataset de evaluación ciego (Kaggle)
├── notebooks/
│   └── prediccion-consumo-energetico.ipynb  # Jupyter Notebook con el flujo completo
├── .gitignore                               # Filtros de exclusión para Git (datos y caché)
├── README.md                                # Documentación del proyecto
└── requirements.txt                         # Dependencias del entorno virtual
```

---

## 4. Aspectos Clave del Proyecto (Highlights)

### A. Imputación Geográfica en Cascada

Para evitar el sesgo de usar medias globales, los valores faltantes se rellenaron mediante consistencia local cruzada (`groupby` + `transform`). El municipio se recuperó mediante la moda de su Código Postal, mientras que los años y usos se imputaron utilizando la mediana y moda específica de su propio municipio.

### B. El "Punto Dulce" de la Cardinalidad (0.2%)

Las variables de localización y uso presentaban una estructura de "Larga Cola" (Long Tail). Se diseñó un filtro dinámico que conserva la identidad de las categorías con una representación $\ge$ 0.2% en el dataset, enviando el resto a `"otros"`. Este umbral exacto otorgó la granularidad ideal para que la regresión lineal aprendiera de ciudades medianas (como Ibi u Ontinyent) sin caer en overfitting por culpa de micropueblos con apenas registros.

### C. Resultados y Brecha de Generalización

El modelo final se evaluó tanto en validación local como en la plataforma ciega de Kaggle:

* **RMSE Local (Train Split 20%)**: 63.77
* **RMSE Kaggle (Leaderboard)**: 74.25

La diferencia de 10 puntos es matemáticamente consistente: el entrenamiento local filtró outliers (percentiles 1% y 99%) para estabilizar la recta, mientras que Kaggle conserva los consumos extremos reales. Al evaluar con la métrica RMSE (que penaliza de forma cuadrática los errores grandes), la presencia de estas colas eleva el indicador en producción, validando que el modelo generaliza correctamente ante datos reales nunca vistos.

---

## 5. Instalación y Uso

1. Clonar el repositorio y entrar en la carpeta:

```bash
git clone https://github.com/intVand/prediccion-consumo-energetico.git
cd prediccion-consumo-energetico
```

2. Configurar el entorno virtual e instalar las dependencias:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

3. Ejecutar el Notebook:

El Notebook se encuentra en el directorio `notebooks` bajo el nombre de `prediccion-consumo-energetico.ipynb`.
