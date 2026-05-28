# 🦅 Impacto de Infraestructuras en la Comunidad de Aves (Anchicayá, Colombia)

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Data-Science](https://img.shields.io/badge/Data_Science-Ecology_Analytics-green?style=for-the-badge)
![Stats](https://img.shields.io/badge/Statistics-GLM_%7C_PERMANOVA-orange?style=for-the-badge)

Este proyecto realiza un análisis estadístico y ecológico avanzado para evaluar cómo afecta la Central Hidroeléctrica del Alto Anchicayá (Valle del Cauca, Chocó Biogeográfico) a la composición, riqueza y estabilidad de las comunidades de avifauna locales, analizadas a través de un gradiente de distancia (**Cerca, Intermedia y Lejos**).

---

## 📌 Resumen del Caso de Estudio
Aunque las infraestructuras críticas en zonas protegidas (como el PNN Farallones de Cali) intervienen el entorno, el impacto biológico real suele ser sutil. Este estudio demuestra que **la infraestructura no reduce el número total de especies (Diversidad Alfa)**, pero actúa como un **filtro ambiental que altera significativamente la identidad de las especies (Diversidad Beta)** debido a procesos de recambio (*turnover*).

---

## 🛠️ Stack Tecnológico & Librerías Utilizadas
A partir del entorno de desarrollo en Python, se implementó el siguiente ecosistema de librerías para resolver el pipeline de datos:

*   **Manipulación de Datos & ETL:** `pandas`, `numpy`, `os`, `re`.
*   **Limpieza Taxonómica (Fuzzy Matching):** `fuzzywuzzy` (algoritmo de distancia de Levenshtein) para estandarizar nombres científicos y corregir *typos* de registro.
*   **Análisis Ecológico & Bioinformática:** `scikit-bio (skbio)` para el cálculo de índices biológicos, ordenación y distancias ecológicas.
*   **Modelado Estadístico:** `statsmodels` para la formulación de Modelos Lineales Generalizados (GLM).
*   **Visualización de Datos:** `plotly` (gráficos interactivos e interactividad HTML), `seaborn` y `matplotlib` (análisis estático).

---

## 📐 Metodología y Enfoque Analítico

### 1. Pipeline de Datos (ETL & Data Cleaning)
*   **Origen:** Datos en el marco del *Proyecto Gradientes Colombia*.
*   **Estandarización:** Uso de similitud de cadenas de texto para unificar IDs taxonómicos (ej. corrección de `amazilia rosembergii` a `amazilia rosenbergi`).
*   **Estructura final:** Control de variables temporales (ventanas de muestreo de 2 años), espaciales (localidades) y biológicas (familias/especies).

### 2. Validación del Esfuerzo de Muestreo
*   **Curvas de Acumulación de Especies:** Evaluación del incremento de riqueza respecto al esfuerzo (Sitios/Vueltas).
*   **Estimador Chao1:** Validación no paramétrica de representatividad. El inventario alcanzó niveles óptimos de completitud (Lejos: 84.5%, Intermedia: 79.8%, Cerca: 78.0%), validando estadísticamente las comparaciones.

### 3. Análisis de Diversidad Alfa (Números de Hill & GLM)
Se calcularon los perfiles de diversidad efectiva mediante los órdenes de Hill ($q$):
*   **$q = 0$ (Riqueza):** Conteo puro de especies.
*   **$q = 1$ (Diversidad típica):** Ponderación por abundancia (excluye rarezas).
*   **$q = 2$ (Dominancia):** Concentración de especies dominantes (*Best Sellers*).
*   **Validación:** Se aplicaron **Modelos Lineales Generalizados (GLM)** (Poisson para conteos en $q0$ y Gaussiano para $q1$/$q2$). Los modelos demostraron que numéricamente las diferencias de diversidad alfa entre distancias **no son estadísticamente significativas ($p > 0.05$)**, sugiriendo resiliencia comunitaria.

### 4. Análisis de Diversidad Beta (PCoA & PERMANOVA)
*   **Ordenación PCoA (Bray-Curtis):** Reducción de dimensionalidad para evaluar similitudes biogeográficas. El solapamiento espacial del 28% de varianza explicada evidencia la alta movilidad y conectividad de la avifauna.
*   **Prueba PERMANOVA:** Evaluación multivariada basada en 999 permutaciones. Arrojó una **diferencia estadísticamente significativa ($p = 0.019$)** en la composición de la comunidad según la distancia.

---

## 📊 Conclusiones Clave
1.  **Filtro Ambiental:** La represa no disminuye la biodiversidad en cantidad, pero sí altera la **identidad** de las aves. Las zonas cercanas seleccionan especies generalistas tolerantes a las perturbaciones físicas o acústicas de la central.
2.  **Perturbación Intermedia:** La zona *Cerca* presenta una mayor equidad y homogeneidad en las abundancias ($q2$), consistente con la hipótesis de que perturbaciones moderadas evitan la exclusión competitiva.
3.  **Resiliencia del Entorno:** La continuidad del bosque húmedo tropical del Chocó actúa como amortiguador ecológico, permitiendo el flujo de especies a través del gradiente de intervención.

---

## 📂 Contenido del Repositorio
*   📦 `Sprint 13_Margarita Cantero.ipynb`: Jupyter Notebook con todo el desarrollo del código, algoritmos de limpieza y modelado estadístico.
*   📊 `riqueza_familias_interactivo.html`: Gráfico interactivo dinámico exportable para la exploración de la riqueza taxonómica por familias.
*   📕 `Infraestructuras y comunidades_Informe.pdf`: Reporte ejecutivo en formato científico que detalla el marco teórico, metodología y bibliografía del estudio.
