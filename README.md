# Portafolio de Minería de Datos

Portafolio del curso de **Minería de Datos** (CETYS Universidad). Reúne las prácticas del semestre, organizadas por parcial, y la competencia final en Kaggle, **Operación Cazadores de Bots**.

El curso va de la limpieza y la sumarización de datos a la geometría de datos, los data warehouses, el modelado OLAP, las reglas de asociación y el análisis de grafos. Cada carpeta tiene los notebooks y los datos de una actividad.

---

## Índice

1. [Resultados de la competencia final](#resultados-de-la-competencia-final)
2. [Parcial 1: preparación y geometría de datos](#parcial-1-preparación-y-geometría-de-datos)
3. [Parcial 2: modelo multidimensional, data warehouses y reglas de asociación](#parcial-2-modelo-multidimensional-data-warehouses-y-reglas-de-asociación)
4. [Parcial 3: análisis de grafos](#parcial-3-análisis-de-grafos)
5. [Competencias](#competencias)
6. [Stack tecnológico](#stack-tecnológico)
7. [Cómo reproducir los notebooks](#cómo-reproducir-los-notebooks)

---

## Resultados de la competencia final

**Operación Cazadores de Bots** es una competencia en Kaggle por etapas para detectar cuentas falsas en una red social. La métrica es el **Macro F1-Score**.

| Etapa | Reto | Técnica principal | CV local (Macro F1) | Kaggle (Macro F1) |
|---|---|---|---|---|
| 1 | Viralidad en el FYP: esquema estrella, cubo OLAP y modelo base | Normalización, agregación OLAP, regresión logística | — | _por completar_ |
| 2 | Feature engineering sobre un modelo caja negra fijo | Encoding ordinal y one-hot, codificación cíclica, log1p, ratios, distancias a centroides KMeans | **0.9236 ± 0.0318** | _por completar_ |
| 3 | Análisis topológico de una red multiplex | `nx.MultiDiGraph`, slicing por capa, PageRank, betweenness, grados de infraestructura | — | _por completar_ |

### Hallazgos clave

- **Etapa 1.** Separar las dimensiones de creadores y audios de la tabla de hechos y agregar por video solo el tráfico orgánico pasó los dos checkpoints del evaluador. La variable `hook_rate` (segundos vistos entre duración del video) fue la señal más útil.
- **Etapa 2.** El modelo estaba fijo, así que todo el avance vino de las variables. Las que más ayudaron fueron el nivel de verificación como escala ordinal, la hora en forma de seno y coseno, la antigüedad de la cuenta en días y los ratios de actividad en escala logarítmica. El vector final tiene 37 variables.
- **Etapa 3.** Los bots ya eran estadísticamente iguales a los humanos en sus atributos tabulares, así que la señal salió de la infraestructura compartida. Compartir tarjeta identificó a los **10 coordinadores**, compartir IP con más de 30 cuentas a los **56 bots de granja**, y compartir IP con entre 10 y 30 cuentas a los **14 puentes**. Los 160 usuarios restantes son humanos. El par de roomies que comparte una IP se quedó como humano.
- **Intervención de negocio (Etapa 3).** Con el presupuesto de Legal (10 cuentas y 3 bloqueos de infraestructura) se suspendieron los 10 coordinadores y se bloquearon las 3 IPs de la granja. Esto neutralizó **80 cuentas** y el **100 %** del flujo de desinformación, con **0 VIPs** y **0 usuarios orgánicos** afectados.

![Red social y roles detectados](p3_competencias/competencia3/red_criminal.png)

---

## Parcial 1: preparación y geometría de datos

| # | Notebook | Tema |
|---|---|---|
| 1 | [test_entorno.ipynb](parcial%201/Actividad%201/test_entorno.ipynb) | Configuración del entorno |
| 2 | [02-DirtyWork.ipynb](parcial%201/Actividad%202/02-DirtyWork.ipynb) | Datos sucios y percentiles |
| 3 | [03-Titanic.ipynb](parcial%201/Actividad%203/03-Titanic.ipynb) | Exploración del Titanic |
| 4 | [04-Sumarizacion.ipynb](parcial%201/Actividad%204/04-Sumarizacion.ipynb) | Sumarización y agregación |
| 5 | [05-tecnicas.ipynb](parcial%201/Actividad%205/05-tecnicas.ipynb) | Asimetría, curtosis y tablas cruzadas |
| 6 | [06-Quirofano.ipynb](parcial%201/Actividad%206/06-Quirofano.ipynb) | Valores nulos en Google Play Store |
| 7 | [07-casoPlaystore.ipynb](parcial%201/Actividad%207/07-casoPlaystore.ipynb) | Limpieza y duplicados en Play Store |
| 8 | [08-parser.ipynb](parcial%201/Actividad%208/08-parser.ipynb) | Parseo de unidades mixtas |
| 9 | [05-DataGeometry_1.ipynb](parcial%201/Actividad%209/05-DataGeometry_1.ipynb), [05-DataGeometry_2.ipynb](parcial%201/Actividad%209/05-DataGeometry_2.ipynb) | Escalamiento y discretización |
| 10 | [06-DataGeometry-1.ipynb](parcial%201/Actividad%2010/06-DataGeometry-1.ipynb), [06-DataGeometry-2.ipynb](parcial%201/Actividad%2010/06-DataGeometry-2.ipynb) | Transformaciones no lineales y reducción de dimensionalidad |

## Parcial 2: modelo multidimensional, data warehouses y reglas de asociación

| # | Notebook | Tema |
|---|---|---|
| 1 | [01-MultidimensionaModel.ipynb](parcial%202/Actividad%201/01-MultidimensionaModel.ipynb) | El modelo multidimensional |
| 2 | [02-scouting.ipynb](parcial%202/Actividad%202/02-scouting.ipynb) | Matriz multidimensional de jugadores |
| 4 | [Presentación (PDF)](parcial%202/Actividad%204/) | Jerarquía de operaciones |
| 5 | [02-DataWarehouses.ipynb](parcial%202/Actividad%205/02-DataWarehouses.ipynb) | Esquema estrella y ETL en memoria |
| 6 | [02-DataWarehouse_homework.ipynb](parcial%202/Actividad%206/02-DataWarehouse_homework.ipynb) | Data warehouse de una liga de fútbol |
| 7 | [03-OLAP_operations_exercise.ipynb](parcial%202/Actividad%207/03-OLAP_operations_exercise.ipynb) | Operaciones OLAP con datos de Spotify |
| 8 | [04-Feat_eng_workclass.ipynb](parcial%202/Actividad%208/04-Feat_eng_workclass.ipynb) | Feature engineering y encoding |
| 9 | [01-Association_rules_spotify.ipynb](parcial%202/Actividad%209/01-Association_rules_spotify.ipynb) | Apriori sobre colaboraciones de artistas |
| 10 | [14_Octubre_mineriadedatos.ipynb](parcial%202/Actividad%2010/14_Octubre_mineriadedatos.ipynb) | Motor de recomendación de una tienda de videojuegos |
| 11 | [03-Constraints_workclass.ipynb](parcial%202/Actividad%2011/03-Constraints_workclass.ipynb) | Minería de reglas con restricciones |

## Parcial 3: análisis de grafos

| # | Notebook | Tema |
|---|---|---|
| 5 | [actividad5_grafos.ipynb](parcial%203/Actividad%205/actividad5_grafos.ipynb) | Construcción de una red de influencers |
| 6 | [04-Muplitex_graphs.ipynb](parcial%203/Actividad%206/04-Muplitex_graphs.ipynb) | Grafos multiplex |
| 6 | [actividad6_granja_trolls.ipynb](parcial%203/Actividad%206/actividad6_granja_trolls.ipynb) | Detección de una granja de trolls |
| — | [Exposición (PDF)](parcial%203/exposicion%20modelo/) | Gaussian Mixture Models |

## Competencias

| Etapa | Notebook | Archivos de apoyo |
|---|---|---|
| 1 | [competencia-kaggle.ipynb](competencia/competencia-kaggle.ipynb) | `datasets/`, `submission.csv` |
| 2 | [competencia-2.ipynb](p3_competencias/competencia2/operacion-cazadores-de-bots-etapa-2-feature-eng/competencia-2.ipynb) | `caja_negra_p2.py` |
| 3 | [competencia-3.ipynb](p3_competencias/competencia3/competencia-3.ipynb) | `simulador_negocio_p3.py`, `submission_p3.csv`, `red_criminal.png` |

---

## Stack tecnológico

- **Python 3.10+**
- **Jupyter** en VS Code
- **Pandas** y **NumPy** para manipulación y cálculo
- **Scikit-Learn** para escalamiento, KMeans, regresión logística y validación cruzada
- **mlxtend** para Apriori y reglas de asociación
- **NetworkX** para grafos y grafos multiplex
- **Matplotlib** para visualización

## Cómo reproducir los notebooks

1. Clonar el repositorio.

   ```bash
   git clone <url-del-repositorio>
   cd mineria-datos
   ```

2. Crear y activar el entorno.

   ```bash
   conda create --name mineria_datos python=3.10 -y
   conda activate mineria_datos
   ```

3. Instalar las dependencias.

   ```bash
   pip install numpy pandas scikit-learn mlxtend networkx matplotlib jupyter
   ```

4. Abrir la carpeta en VS Code, elegir el kernel `mineria_datos` y ejecutar cada notebook de arriba hacia abajo. Cada notebook lee sus datos con rutas relativas, así que hay que abrirlo desde su propia carpeta.
