<h1 align="center">🤖 Aprendizaje Automático · UGR</h1>

<p align="center">
  Prácticas de la asignatura de Aprendizaje Automático del Doble Grado en Informática y Matemáticas (Universidad de Granada).<br>
  Cada práctica es un cuaderno de Jupyter con el código, las gráficas y las conclusiones razonadas.
</p>

---

## 🗂️ Prácticas

| | Práctica | Contenido | Herramientas |
|:-:|---|---|---|
| 🎯 | [**P1** · Aprendizaje supervisado](./P1.ipynb) | Clasificación de la gama de móviles y regresión de la resistencia del hormigón | scikit-learn · KNN · Random Forest · regresión lineal · SVR |
| 🧩 | [**P2** · Aprendizaje no supervisado](./P2.ipynb) | Segmentación de clientes de un centro comercial y reglas de asociación en la cesta de la compra | K-Means · DBSCAN · Apriori · FP-Growth |
| 🧠 | [**P3** · Deep Learning](./P3.ipynb) | Análisis de sentimientos en reseñas de cine y eliminación de ruido en imágenes | TensorFlow · Keras · redes densas · autoencoder convolucional |

---

## 🎯 P1 · Aprendizaje supervisado

<p align="center">
  <img src="assets/p1_matrices_confusion.png" alt="Matrices de confusión de KNN y Random Forest" width="80%">
</p>

**Clasificación (Mobile Price):** predice el rango de precio de un móvil a partir de sus características. La memoria RAM resulta ser la variable más influyente.

| Modelo | Accuracy |
|---|:-:|
| KNN | 60 % |
| 🏆 **Random Forest** | **89,5 %** |

**Regresión (resistencia del hormigón):**

| Modelo | MAE | R² |
|---|:-:|:-:|
| Regresión lineal | 7,75 | 0,628 |
| 🏆 **SVR (kernel RBF)** | **7,57** | **0,648** |

---

## 🧩 P2 · Aprendizaje no supervisado

<p align="center">
  <img src="assets/p2_kmeans_dbscan.png" alt="Segmentación de clientes con K-Means y DBSCAN" width="90%">
</p>

- 🛍️ **Clustering de clientes:** perfiles por ingresos anuales y nivel de gasto. Con el método del codo, **K-Means con k = 5** encuentra la segmentación más clara (silueta **0,555**, frente a **0,415** de DBSCAN, que además marca algunos clientes como ruido).
- 🧺 **Reglas de asociación:** itemsets frecuentes y reglas (soporte, confianza y lift) sobre transacciones de supermercado, comparando **Apriori** y **FP-Growth**.

---

## 🧠 P3 · Deep Learning

<p align="center">
  <img src="assets/p3_autoencoder.png" alt="Autoencoder eliminando ruido de dígitos MNIST" width="80%">
</p>

- 🎬 **Sentimiento en reseñas (IMDB):** perceptrón multicapa con one-hot encoding de 10 000 palabras. Alcanza una **precisión de 87,5 %** en test con un ligero sobreajuste en las últimas épocas.
- 🖼️ **Autoencoder convolucional (MNIST):** recibe dígitos con ruido y los reconstruye limpios, como se ve arriba.

---

## 🚀 Cómo abrirlo

Los cuadernos están hechos para **Google Colab**: súbelos a [colab.research.google.com](https://colab.research.google.com) o ábrelos directamente desde GitHub. Los datasets se descargan dentro del propio cuaderno.

---
