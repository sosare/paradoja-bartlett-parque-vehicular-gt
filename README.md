# 🚗📈 La Paradoja de Albert Bartlett y la "Botella Llena" del Parque Vehicular en Guatemala (2006–2026)


## 📌 Descripción del Proyecto

En su conferencia _"Arithmetic, Population and Energy"_, el físico **Albert Bartlett** demostró que el crecimiento exponencial constante implica un **tiempo de duplicación fijo**, lo que provoca que en cada nuevo ciclo se añada una cantidad física igual a toda la historia acumulada previa.

Este proyecto aplica **sociofísica, modelado matemático y aprendizaje automático (Machine Learning)** sobre las series históricas oficiales del parque vehicular de Guatemala (**Diciembre 2006 – Octubre 2026**) para analizar la expansión de la flota (de **1.30M a 7.02M** de vehículos), medir el punto de saturación vehicular y segmentar geográficamente los polos de crecimiento en los **22 departamentos**.

---

## 📊 Fuentes de Datos Oficiales

- **Estadísticas del Parque Vehicular:** Sistema de Recaudación – [Superintendencia de Administración Tributaria (SAT Guatemala)](https://sat.gob.gt).
- **Indicadores Tributarios - ** ([Indicadores Tributarios | Parque Vehicular](https://portal.sat.gob.gt/portal/estadisticas-indicadores-tributarios/#1506924610997-43de15cc-b0d8))
  - `pvtipo.xlsx`: Serie histórica por tipo de vehículo.
  - `pvdepartamento.xlsx`: Serie histórica por región y departamento.
  - `pvmodelo.xlsx`: Distribución por año de fabricación (cohortes).
  - `pvcombustible.xlsx`: Clasificación por tipo de combustible.
  - `edadparque.xlsx`: Antigüedad promedio por categoría, combustible y departamento.

- **Cartografía Oficial:** Límites departamentales de Guatemala (proyección GTM reproyectada a WGS84 / EPSG:4326).
- **IDEG SEGEPLAN - ** ([Mapa Base República de Guatemala | Límites Departamentales](https://ideg.segeplan.gob.gt/geoportal/))

---

## 🧹 Ingeniería y Limpieza de Datos (ETL & QA)

Se construyó un pipeline modular en Python (`cargar_serie_sat`) sometido a cuatro pruebas de integridad:

1. **Extracción y Transposición:** Limpieza de encabezados institucionales, desacoplamiento de las tres pestañas de `edadparque.xlsx` y conversión a series longitudinales (`21 periodos anuales`).
2. **Homologación Temporal:** Creación de una escala continua `t` donde `Dic - 2006` equivale a `t = 0` y el corte parcial de `Oct - 2026` equivale a `t = 20.83 años`.
3. **Validación Contable (`0 errores`):** Verificación automatizada de que la suma de las partes (22 departamentos, categorías vehiculares, combustibles y modelos) coincide exactamente con la columna `TOTAL` reportada por la SAT.
4. **Control de Anomalías Administrativas:**
   - Documentación de la depuración fiscal de **2018** (caída neta de `-31,277` vehículos por inactivación administrativa de unidades morosas).
   - Interpolación lineal del registro faltante (`"x"`) en Retalhuleu (2011) en la serie de edad promedio.

---

## 🧮 Metodología Matemática y Machine Learning

### 1. La Regla del 70 y Conteo de Duplicaciones (Bartlett)

Para medir la velocidad real de expansión por tipo de vehículo y departamento, se calculó la Tasa de Crecimiento Anual Compuesta (`CAGR`), el tiempo de duplicación y el número exacto de duplicaciones acumuladas:

- **Tasa Compuesta:** `CAGR = (V_final / V_inicial)^(1 / Δt) - 1`
- **Regla del 70:** `Tiempo de Duplicación (Td) = 70 / CAGR (%)`
- **Duplicaciones Ocurridas:** `n = log2(V_final / V_inicial)`

### 2. Optimización No Lineal: Exponencial vs. Curva Logística (`scipy.optimize.curve_fit`)

Se entrenaron dos modelos sobre la flota total (2006–2026) proyectados al año **2040**:

- **Modelo Exponencial Puro:** `N(t) = N0 * e^(r * t)`
- **Modelo Logístico (Curva S):** `N(t) = K / (1 + A * e^(-r * t))` _(acotando la capacidad máxima `K` entre 8M y 25M según la demografía nacional)._

### 3. Análisis Actuarial de Cohortes Post-2018

Tomando **Dic-2018 (`3,504,405` vehículos)** como línea base limpia tras la depuración de la SAT, se midió el ingreso neto por generación (`Pre-1987` hasta `2020–2027`) para separar la ola de unidades nuevas de la importación continua de vehículos usados (_rodados_).

### 4. Segmentación Geográfica (`K-Means Clustering`)

Mediante `StandardScaler` y `KMeans (k=4)`, se agruparon los **22 departamentos** según tres variables: volumen actual en escala logarítmica (`log10(Flota_2026)`), tasa de crecimiento compuesta (`CAGR`) y edad promedio de la flota (`Edad_Promedio_2026`).

---

## 📈 Síntesis de Hallazgos Principales

### Tabla Resumen: Velocidad de Crecimiento por Categoría Principal (2006 – Oct. 2026)

| Categoría Vehicular     | Flota Dic-2006 | Flota Oct-2026 | Multiplicador | Duplicaciones | CAGR Anual | Tiempo Duplicación | Participación 2026 |
| :---------------------- | :------------: | :------------: | :-----------: | :-----------: | :--------: | :----------------: | :----------------: |
| **Motocicletas**        |    259,541     |   3,633,104    |    14.00x     |   3.81 dup.   |   13.51%   |    **5.2 años**    |     **51.8%**      |
| **Camionetas / Panel**  |    146,663     |    984,819     |     6.71x     |   2.75 dup.   |   9.57 %   |    **7.3 años**    |       14.0%        |
| **Transporte de Carga** |     83,676     |    281,521     |     3.36x     |   1.75 dup.   |   6.00%    |   **11.7 años**    |        4.0%        |
| **Pick-up**             |    319,912     |    892,992     |     2.79x     |   1.48 dup.   |   5.05%    |   **13.9 años**    |       12.7%        |
| **Automóviles**         |    384,366     |    981,422     |     2.55x     |   1.35 dup.   |   4.60%    |   **15.2 años**    |       14.0%        |
| **TOTAL PARQUE**        | **1,302,272**  | **7,021,099**  |   **5.39x**   | **2.43 dup.** | **8.42%**  |    **8.3 años**    |     **100.0%**     |

Nota: Se omiten en la tabla anterior las categorías menos representativas, razón por la cual los datos no suman la totalidad del parque vehicular

### Conclusiones Clave:

1. **La Paradoja de Bartlett en Movimiento:** El parque vehicular total sigue una trayectoria exponencial pura (`R² = 0.9959`, tasa continua `r = 7.48%` y `CAGR = 8.42%`), duplicándose cada **~8 a 9 años**. Mientras el primer ciclo (2006–2014) sumó `+1.30M` de vehículos y el segundo (2014–2023) sumó `+2.60M`, el tercer ciclo proyectado hacia **2031–2033** añadirá **`+5.21M`** adicionales en el mismo lapso de tiempo.
2. **El "Crossover" de las Motocicletas:** Con una tasa compuesta del **13.51% anual** (duplicación cada **~5.2 años**), las motocicletas superaron a todos los vehículos ligeros de 4 ruedas combinados y hoy representan el **51.8%** del parque nacional (`3.63 millones`).
3. **Acumulación sin Reemplazo e Importación de Usados:** Tras la depuración de 2018 (`3.50M`), el parque sumó `+3.52M` de unidades. Aunque el **79.1%** proviene de modelos recientes (`2020–2027`), las cohortes de `2000–2019` continuaron creciendo por la importación de vehículos usados (_rodados_), mientras que **235,786 vehículos** de `1986 ó Menor` siguen fiscalmente activos tras cuatro décadas.
4. **Descentralización del Colapso Vial (`K-Means`):** El crecimiento más acelerado ocurre fuera de la capital (que crece al `7.02%` anual), liderado por el clúster de **Expansión Acelerada** (**Alta Verapaz, Petén, Quiché, Sololá y Chimaltenango**), donde flotas jóvenes (7 a 9 años de edad media) se duplican cada **5.8 a 6.1 años**.

---

## 📂 Estructura del Repositorio

```text
├── datos/
│   ├── edadparque.xlsx
│   ├── pvcombustible.xlsx
│   ├── pvdepartamento.xlsx
│   ├── pvmodelo.xlsx
│   ├── pvtipo.xlsx
│   └── guatemala_deptos.json
├── notebooks/
│   └── parque_vehicular_gt.ipynb
├── graficos/
│   ├── 01_escalera_duplicaciones_bartlett.png
│   ├── 02_proyeccion_exponencial_vs_logistica.png
│   ├── 03_crossover_motocicletas_4ruedas.png
│   ├── 04_variacion_cohortes_post2018.png
│   ├── 05_mapa_clustering_presion_vial.png
│   └── 06_paradoja_del_envejecimiento
└── README.md
```



## 🛠️ Stack Tecnológico

• Lenguaje: Python 3.13
• Manipulación y Geoprocesamiento: pandas, numpy, geopandas, shapely
• Modelado y Machine Learning: scipy.optimize (curve_fit), scikit-learn (StandardScaler, KMeans)
• Visualización: plotly (graph_objects, express, choropleth_map)

## ✒️ Autor

Rigoberto Efraín Sosa Soto
• Estudiante de Maestría en Ciencia de Datos e Inteligencia Artificial  
• ([Conecta conmigo en LinkedIn](https://www.linkedin.com/in/efra%C3%ADnsosasoto/))
