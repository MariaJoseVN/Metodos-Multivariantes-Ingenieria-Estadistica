<div align="center">

# 🧮 Métodos Multivariantes · Ingeniería Estadística USACH

### Aplicación práctica en R de técnicas multivariantes: visualización, reducción de dimensionalidad, conglomerados y clasificación

[![R](https://img.shields.io/badge/R-4.x-276DC3?logo=r&logoColor=white)](https://www.r-project.org/)
[![ggplot2](https://img.shields.io/badge/ggplot2-visualización-00A499?logo=r&logoColor=white)](https://ggplot2.tidyverse.org/)
[![sf](https://img.shields.io/badge/sf-datos%20espaciales-5AC8AE)](https://r-spatial.github.io/sf/)
[![USACH](https://img.shields.io/badge/USACH-Taller%20I%20·%202026-EA7600)](https://www.usach.cl/)

</div>

---

## 📌 Sobre el proyecto

Este repositorio reúne el material teórico y práctico de la asignatura **Métodos Multivariantes**, desarrollado para el **Taller 1** de Ingeniería Estadística de la Universidad de Santiago de Chile (USACH), primer semestre de 2026. El Taller 1 corresponde a la primera práctica profesional de la carrera, una actividad interna supervisada por profesores.

El objetivo es reunir una implementación en R de las principales técnicas multivariantes. El análisis central se apoya en una base de **60 pacientes** con cinco variables numéricas (edad, peso, IMC, glucosa y presión arterial sistólica) y tres categóricas (sexo, estado nutricional y hábito de fumar), sobre la que se aplican técnicas de visualización, inferencia, reducción de dimensionalidad, conglomerados y clasificación. Se suman dos aplicaciones complementarias: una **nube de palabras** sobre una novela y un **mapa georreferenciado** del Índice de Prioridad Social.

## 🔬 Técnicas multivariantes aplicadas

### Visualización de datos multivariantes

El gráfico de estrellas representa a cada paciente como una figura cuyos segmentos codifican las cinco variables; perfiles muy distintos delatan posibles atípicos. La matriz de dispersión cruza todas las variables y colorea por sexo, mostrando correlaciones y distribuciones a la vez.

<table>
  <tr>
    <td width="50%" align="center"><img src="assets/estrellas.png" alt="Gráfico de estrellas"><br><sub>Gráfico de estrellas por paciente</sub></td>
    <td width="50%" align="center"><img src="assets/ggpairs.png" alt="Matriz de dispersión y correlación"><br><sub>Matriz de correlación por sexo</sub></td>
  </tr>
</table>

### Reducción de dimensionalidad y conglomerados

El análisis de componentes principales resume las cuatro variables clínicas en dos componentes que explican el **81,4 % de la varianza**. El análisis de conglomerados jerárquico (método de Ward) separa a los pacientes en tres grupos.

<table>
  <tr>
    <td width="42%" align="center"><img src="assets/pca_circulo.png" alt="Círculo de correlaciones del ACP"><br><sub>ACP: círculo de correlaciones</sub></td>
    <td width="58%" align="center"><img src="assets/dendrograma.png" alt="Dendrograma de conglomerados"><br><sub>Conglomerados jerárquicos (Ward)</sub></td>
  </tr>
</table>

### Inferencia y clasificación

Se aplicaron pruebas de normalidad multivariante (Mardia), comparación de vectores de medias (**T² de Hotelling** y **MANOVA**) y homogeneidad de matrices de covarianza (**M de Box**). Para la clasificación se ajustaron análisis discriminante lineal y cuadrático, además de una red neuronal, evaluados con la curva ROC. El discriminante lineal sobre el hábito de fumar alcanzó un **AUC de 0,628**.

<div align="center">
  <img src="assets/roc.png" alt="Curva ROC del análisis discriminante lineal" width="52%">
</div>

## 🎨 Aplicaciones complementarias

### Nube de palabras

A partir del texto completo de la novela *El nombre del viento* (Patrick Rothfuss), se procesó el corpus con minería de texto (`tm`) y se generó una nube de palabras que destaca los términos y personajes centrales del relato.

<div align="center">
  <img src="assets/nube_palabras.png" alt="Nube de palabras de El nombre del viento" width="72%">
</div>

### Mapa georreferenciado del Índice de Prioridad Social

Usando datos vectoriales (`sf`), se representó el Índice de Prioridad Social 2024 por comuna en la Región Metropolitana, con una escala de color continua.

<div align="center">
  <img src="assets/mapa_ips.png" alt="Mapa del Índice de Prioridad Social 2024 de la Región Metropolitana" width="70%">
</div>

## 🧭 Estructura del repositorio

```text
.
├── Bases de Datos/
│   ├── Base Multi/               # Base clínica de 60 pacientes (xlsx y csv)
│   ├── IPS 2024/                 # Capa SHP del Índice de Prioridad Social RM
│   └── Libro Nube de Palabras/   # Novela en formato EPUB
├── Bibliografía y Referencias/   # Material de apoyo (Carles, Figueroa, Peña)
├── RMDs/                         # Banco de preguntas, diálogo y funciones (R Markdown)
├── Scripts/
│   ├── Código Practico.R                     # Análisis multivariante principal
│   ├── Script Nube de palabras - Nombre del Viento.R
│   └── script georreferenciado IPS2024.R
├── Métodos Multivariantes - Tetrametrics.pdf # Presentación
├── assets/                       # Figuras generadas para este README
└── README.md
```

## 🖥️ Contenido principal

El script central es [Código Practico.R](./Scripts/Código%20Practico.R), que recorre de forma secuencial: gráficos multivariantes (caras de Chernoff, estrellas, curvas de Andrews), inferencia multivariante, componentes principales, análisis factorial, análisis de correspondencia múltiple, conglomerados, análisis discriminante y redes neuronales. La presentación completa está en [Métodos Multivariantes - Tetrametrics.pdf](./Métodos%20Multivariantes%20-%20Tetrametrics.pdf).

También existe un repositorio complementario centrado en el mapa del IPS: [Mapa Georreferencial IPS RM 2024](https://github.com/TamarIRC/Mapa-Georreferencial-IPS-RM-2024-).

## ⚙️ Reproducibilidad

Los scripts usan rutas relativas mediante el paquete `here`. Cada archivo `.R` indica en sus primeras líneas las librerías necesarias. Los paquetes principales son:

```r
install.packages(c("aplpack", "andrews", "GGally", "MVN", "DescTools", "biotools",
                   "psych", "factoextra", "FactoMineR", "cabootcrs", "pROC", "MASS",
                   "neuralnet", "epubr", "tm", "wordcloud", "sf", "ggplot2", "here"))
```

## ✍️ Autores

**María José Valderrama Nuñez** · [@MariaJoseVN](https://github.com/MariaJoseVN)
**Tamar Rojas Castillo** · [@TamarIRC](https://github.com/TamarIRC)

Proyecto académico de Ingeniería Estadística (USACH, Taller I, 2026), desarrollado con R y RStudio.
