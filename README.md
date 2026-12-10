# Minería de Datos

Portafolio del curso de Minería de Datos (CETYS). Prácticas por parcial y la competencia final en Kaggle.

## Índice

- [Competencia final](#competencia-final)
- [Parcial 1](#parcial-1)
- [Parcial 2](#parcial-2)
- [Parcial 3](#parcial-3)
- [Stack](#stack)
- [Reproducir](#reproducir)

## Competencia final

Operación Cazadores de Bots. Métrica Macro F1.

| Etapa | Reto | CV local | Kaggle |
|---|---|---|---|
| 1 | Esquema estrella, cubo OLAP y modelo base | — | _por completar_ |
| 2 | Feature engineering sobre modelo fijo | 0.9236 | _por completar_ |
| 3 | Roles en grafo multiplex | — | _por completar_ |

Hallazgos

- Etapa 1. `hook_rate` (segundos vistos entre duración) fue la mejor variable.
- Etapa 2. Ayudaron el encoding ordinal, la hora en seno y coseno, la antigüedad en días y los ratios en log.
- Etapa 3. La IP y la tarjeta compartidas separaron los roles. 10 coordinadores, 56 bots, 14 puentes y 160 humanos.
- Intervención. 10 cuentas y 3 IPs bloqueadas neutralizaron 80 cuentas y el 100 % de la desinformación, sin tocar VIPs.

Notebooks

- [Etapa 1](competencia/competencia-kaggle.ipynb)
- [Etapa 2](p3_competencias/competencia2/operacion-cazadores-de-bots-etapa-2-feature-eng/competencia-2.ipynb)
- [Etapa 3](p3_competencias/competencia3/competencia-3.ipynb)

![Red y roles](p3_competencias/competencia3/red_criminal.png)

## Parcial 1

Limpieza, sumarización y geometría de datos.

- [1 Entorno](parcial%201/Actividad%201/test_entorno.ipynb)
- [2 Datos sucios](parcial%201/Actividad%202/02-DirtyWork.ipynb)
- [3 Titanic](parcial%201/Actividad%203/03-Titanic.ipynb)
- [4 Sumarización](parcial%201/Actividad%204/04-Sumarizacion.ipynb)
- [5 Asimetría y curtosis](parcial%201/Actividad%205/05-tecnicas.ipynb)
- [6 Nulos](parcial%201/Actividad%206/06-Quirofano.ipynb)
- [7 Duplicados](parcial%201/Actividad%207/07-casoPlaystore.ipynb)
- [8 Parser de unidades](parcial%201/Actividad%208/08-parser.ipynb)
- [9 Escalamiento](parcial%201/Actividad%209/05-DataGeometry_2.ipynb)
- [10 Transformaciones no lineales](parcial%201/Actividad%2010/06-DataGeometry-2.ipynb)

## Parcial 2

Modelo multidimensional, data warehouses, OLAP y reglas de asociación.

- [1 Modelo multidimensional](parcial%202/Actividad%201/01-MultidimensionaModel.ipynb)
- [2 Scouting](parcial%202/Actividad%202/02-scouting.ipynb)
- [5 Esquema estrella](parcial%202/Actividad%205/02-DataWarehouses.ipynb)
- [6 Data warehouse](parcial%202/Actividad%206/02-DataWarehouse_homework.ipynb)
- [7 OLAP](parcial%202/Actividad%207/03-OLAP_operations_exercise.ipynb)
- [8 Feature engineering](parcial%202/Actividad%208/04-Feat_eng_workclass.ipynb)
- [9 Apriori](parcial%202/Actividad%209/01-Association_rules_spotify.ipynb)
- [10 Recomendador](parcial%202/Actividad%2010/14_Octubre_mineriadedatos.ipynb)
- [11 Reglas con restricciones](parcial%202/Actividad%2011/03-Constraints_workclass.ipynb)

## Parcial 3

Grafos.

- [5 Red de influencers](parcial%203/Actividad%205/actividad5_grafos.ipynb)
- [6 Grafos multiplex](parcial%203/Actividad%206/04-Muplitex_graphs.ipynb)
- [6 Granja de trolls](parcial%203/Actividad%206/actividad6_granja_trolls.ipynb)

## Stack

Python, Jupyter, Pandas, NumPy, Scikit-Learn, mlxtend, NetworkX, Matplotlib.

## Reproducir

```bash
conda create -n mineria_datos python=3.10 -y
conda activate mineria_datos
pip install numpy pandas scikit-learn mlxtend networkx matplotlib jupyter
```

Abre cada notebook desde su carpeta y ejecútalo de arriba a abajo.
