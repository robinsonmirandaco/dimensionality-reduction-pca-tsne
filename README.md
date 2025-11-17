# 📉 Dimensionality Reduction: PCA & t-SNE

Este repositorio contiene el desarrollo de la actividad académica orientada al análisis y comparación de técnicas de **reducción de dimensionalidad** aplicadas sobre un dataset previamente procesado. El enfoque principal se centra en **PCA (Principal Component Analysis)** y **t-SNE (t-Distributed Stochastic Neighbor Embedding)**; adicionalmente, se aplica **LDA (Latent Dirichlet Allocation)** como técnica complementaria para análisis temático.

---

## 📂 Contenido del repositorio

- Notebook principal con el análisis completo
- Resultados gráficos (si se desean almacenar)
- Archivos exportados por LDA (temas por etiqueta)

---

## 🧾 Objetivos de la actividad

1. Comprender el funcionamiento teórico y práctico de **PCA** y **t-SNE**.
2. Reducir la dimensionalidad del dataset a representación **2D**.
3. Visualizar y comparar los resultados obtenidos por cada técnica.
4. Evaluar la utilidad práctica de cada método en contexto analítico.
5. Implementar **LDA** para análisis temático basado en contenido textual.

---

## 🧪 Técnicas aplicadas

| Técnica | Tipo | Objetivo | Resultado obtenido |
|--------|------|-----------|--------------------|
| PCA | Lineal | Identificar componentes principales | Retuvo ~71% de la varianza |
| t-SNE | No lineal | Visualizar agrupamientos en espacio reducido | Mejor separación visual |
| LDA | NLP / Topic Modeling | Extraer temas latentes | Resultados dominados por un macrotema |

---

## 📊 Resultados clave

- **PCA** no presentó una separación clara entre clases, aunque explicó una porción significativa de la varianza.
- **t-SNE** logró una mejor separación visual, pero **no es recomendable como input para modelos supervisados**.
- **LDA** evidenció baja correspondencia entre temas y etiquetas reales, por lo que su rol fue principalmente exploratorio.

---

## 📌 Conclusión general

Cada técnica aporta valor desde una perspectiva diferente:  
**PCA** para compresión y análisis estructural, **t-SNE** para exploración visual no lineal y **LDA** para interpretación semántica. Su combinación permite una visión más completa del comportamiento interno del dataset, aunque **ninguna es suficiente por sí sola para clasificación supervisada**.

> El enfoque aprendido será utilizado en mi TFM, específicamente como soporte previo al uso de **K-Means para segmentación no supervisada**, fortaleciendo la capacidad analítica y metodológica del proyecto.

---

## 🛠️ Librerías principales utilizadas

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `sklearn`
- `nltk`

---

## 📧 Autor

**Nombre**: Robinson Miranda  
**Programa**: Máster en Inteligencia Artificial – UNIR  
**Año**: 2025  

---

## 🏷️ Licencia

MIT License (puedes cambiarla si deseas otra)

