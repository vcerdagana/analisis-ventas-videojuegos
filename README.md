# Análisis de ventas de videojuegos

Análisis exploratorio, visualización y modelamiento de ventas de videojuegos por región (Norteamérica, Europa y Japón), plataforma y género.

Proyecto de la especialidad *Ciencia de Datos* de Talento Digital para Chile (2026).

![Ventas globales promedio por género](img/ventas_por_genero_personalizado.png)

## Datos

100 videojuegos con plataforma, género, ventas por región y puntaje de la crítica (`data/videojuegos.csv`, dataset de apoyo del curso).

## Resultados principales

- El puntaje de la crítica tenía 10 valores nulos, que se imputaron con la mediana.
- La correlación entre el puntaje de la crítica y las ventas globales es prácticamente nula (Pearson r = -0.054).
- Una regresión lineal simple confirma que la crítica no predice las ventas: R² = 0.003 y coeficiente no significativo (p = 0.591).

## Contenido

| Notebook | Qué hace |
|---|---|
| `01_analisis_exploratorio.ipynb` | Estructura, nulos, estadística descriptiva, histogramas, boxplots y frecuencias |
| `02_visualizacion_de_datos.ipynb` | Gráfico de pares, violín, mapa de calor y ventas promedio por género |
| `03_correlacion_y_regresion.ipynb` | Imputación, correlación de Pearson y regresión lineal con `statsmodels` |

## Herramientas

Python · pandas · matplotlib · seaborn · scipy · statsmodels

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
jupyter notebook
```

## Autora

**Valentina Paz Cerda Gana**: enfermera con especialidad en Ciencia de Datos (Talento Digital para Chile, 2026).
[LinkedIn](https://www.linkedin.com/in/valentina-paz-cerda-gana-73a887364/) · [GitHub](https://github.com/vcerdagana)
