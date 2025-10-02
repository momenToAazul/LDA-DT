# Estadística de Divorcios 2023 - Modelos de Clasificación  

## **Descripción**  
Este proyecto desarrolla un análisis completo a partir de la **Estadística de Divorcios 2023 (INEGI)**, con el objetivo de **predecir la duración legal del matrimonio (`dura_leg`)** utilizando distintos enfoques de clasificación supervisada.  
Se implementaron tres metodologías principales:  
1. **Regresión Logística (GLM)** – para identificar las variables más significativas.  
2. **Análisis Discriminante Lineal (LDA)** – para representar gráficamente la frontera de decisión con las dos variables más relevantes.  
3. **Árboles de Decisión con poda (CCP y validación cruzada)** – para generar un modelo interpretable y comparar su desempeño con el LDA.  

---

## **Contenido del proyecto**  
- **Paso 1:** Carga, limpieza y binarización de la variable objetivo `dura_leg` en `dura_leg_bin`.  
- **Paso 2:** División del conjunto de datos en entrenamiento (80%) y prueba (20%) manteniendo balance de clases.  
- **Paso 3:** Entrenamiento de un modelo de **Regresión Logística (GLM)** para identificar variables estadísticamente significativas.  
- **Paso 4:** Selección de las **2 variables más relevantes** (`hijos` y `dif_edad_matrimonio`) para análisis bidimensional.  
- **Paso 5:** Implementación del modelo de **LDA**, visualización de la frontera de decisión y análisis de desempeño.  
- **Paso 6:** Entrenamiento de un **Árbol de Decisión** con selección óptima de `ccp_alpha` mediante validación cruzada y posterior poda del modelo.  
- **Paso 7:** Visualización del árbol podado completo y comparación de fronteras de decisión entre modelos.  
- **Paso 8:** Evaluación final de métricas de clasificación en los datos de prueba para ambos modelos y análisis comparativo.  

---

## **Resultados principales**  

### 📊 Regresión Logística  
- La variable `dura_leg` se distribuyó en clases relativamente balanceadas: ~55% clase 0 y ~45% clase 1.  
- Las variables con mayor significancia fueron: `hijos` (coef. positivo) y `dif_edad_matrimonio` (coef. negativo).  
- El pseudo R² ≈ **0.4961** indicó que cerca del 50% de la variabilidad de la duración legal puede explicarse por las variables incluidas.

### 🔎 LDA  
- La frontera de decisión resultante mostró una separación lineal interpretable entre las clases.  
- El modelo logró un `accuracy` ≈ **0.73**, con precisión y recall equilibrados.  
- El LDA demostró ser consistente con las relaciones lineales presentes en los datos y efectivo para la visualización en dos dimensiones.

### 🌳 Árbol de Decisión  
- Se seleccionó el valor óptimo de `ccp_alpha` mediante validación cruzada en submuestras estratificadas.  
- El árbol podado alcanzó un `accuracy` ≈ **0.72**, con ligera mayor precisión pero menor recall que el LDA.  
- La estructura jerárquica del árbol permitió identificar reglas de decisión simples y explicables.  

---

## **Conclusiones**  
- Aunque la regresión logística con múltiples variables logra el mejor ajuste, la reducción a dos predictores (`hijos` y `dif_edad_matrimonio`) permite un análisis más interpretable sin perder valor predictivo.  
- El **LDA** ofrece un modelo más estable y con mejor equilibrio entre métricas cuando la separación entre clases es aproximadamente lineal.  
- El **Árbol de Decisión** es ligeramente menos preciso pero aporta mayor interpretabilidad y facilidad de explicación en términos de reglas.  
- En este caso, ambos modelos son viables, pero el **LDA** podría considerarse marginalmente superior para la tarea específica de predicción con dos variables.

---

## **Archivos del repositorio**  
- [Notebook de la tarea en formato `.ipynb`](./ED_Divorcios2023_Notebook.ipynb)  
- [Reporte en formato `.pdf`](./ED_Divorcios2023_Reporte.pdf)  
- [Reporte en formato `.html`](./ED_Divorcios2023_Page.html)  
- [Base de datos CSV](./Estadisticas_divorcios_Mexico_2023_P1.csv)  
