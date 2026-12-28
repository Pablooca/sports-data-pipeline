# ⚽ Football Event Data Pipeline

![CI Pipeline](https://img.shields.io/github/actions/workflow/status/Pablooca/sports-data-pipeline/ci.yml?branch=main&label=CI%20Pipeline&logo=github)
![Code Style](https://img.shields.io/badge/code%20style-black-000000.svg)

[Español](#español) | [English](#english)

---

## Español

Pipeline ETL en Python que descarga los eventos de un partido de fútbol desde StatsBomb Open Data y genera dos tablas en Parquet: los tiros limpios (**Silver**) y las métricas de pase y xG por jugador (**Gold**).

### Cómo funciona

```text
StatsBomb Open Data ──> extract.py ──┬──> transform.py ──> *_silver.parquet  (tiros)
                                     └──> aggregate.py ──> *.parquet         (métricas por jugador)
```

1. **Extracción** (`src/extract.py`): descarga con `statsbombpy` todos los eventos de un partido a partir de su `match_id`. Los datos crudos se procesan en memoria y no se guardan en disco.
2. **Silver** (`src/transform.py`): se queda solo con los tiros, selecciona las columnas principales (identificador, minuto, segundo, equipo, jugador, xG y resultado) y separa la posición `[x, y]` en `x_coord` e `y_coord`. Incluye los tiros de la tanda de penaltis.
3. **Gold** (`src/aggregate.py`): calcula por jugador los pases totales, los pases completados, el porcentaje de acierto y el xG acumulado.
4. **Carga** (`src/load.py`): guarda cada tabla en Parquet y lanza un error si está vacía.

**Criterio del xG:** cuenta el tiempo reglamentario y la prórroga, incluidos los penaltis pitados durante el juego. La tanda de penaltis (`period == 5`) queda fuera.

### Ejemplo de salida (Gold)

Final del Mundial 2022, Argentina - Francia (`match_id` 3869685). Los cinco jugadores con más xG; el archivo generado incluye a todos, ordenados por número de pases.

| `team` | `player` | `total_passes` | `successful_passes` | `pass_accuracy_pct` | `total_xg` |
| :--- | :--- | ---: | ---: | ---: | ---: |
| France | Kylian Mbappé Lottin | 27 | 19 | 70.37 | 1.78 |
| Argentina | Lionel Andrés Messi Cuccittini | 60 | 49 | 81.67 | 1.46 |
| Argentina | Lautaro Javier Martínez | 7 | 5 | 71.43 | 0.58 |
| Argentina | Ángel Fabián Di María Hernández | 29 | 25 | 86.21 | 0.41 |
| France | Randal Kolo Muani | 15 | 11 | 73.33 | 0.37 |

### Instalación

```bash
git clone https://github.com/Pablooca/sports-data-pipeline.git
cd sports-data-pipeline
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install -e .
```

### Uso

```bash
# Partido por defecto: final del Mundial 2022
python -m src.pipeline

# Otro partido de StatsBomb Open Data y otra ruta de salida
python -m src.pipeline --match-id <MATCH_ID> --output data/processed/partido.parquet
```

Por defecto se crean `data/processed/gold_metrics.parquet` y `data/processed/gold_metrics_silver.parquet`.

Con Docker:

```bash
docker compose up --build
```

### Tests y calidad

```bash
pytest
```

GitHub Actions ejecuta Black, Flake8 y Pytest en cada push a `main` y en cada pull request.

### Limitaciones

- Procesa un partido por ejecución.
- No calcula minutos jugados ni métricas por 90 minutos.

### Tecnologías

Python, Pandas, PyArrow, statsbombpy, Pytest, Black, Flake8, Docker y GitHub Actions.

Datos: [StatsBomb Open Data](https://github.com/statsbomb/open-data).

---

## English

Python ETL pipeline that downloads the events of a football match from StatsBomb Open Data and produces two Parquet tables: cleaned shots (**Silver**) and passing and xG metrics per player (**Gold**).

### How it works

```text
StatsBomb Open Data ──> extract.py ──┬──> transform.py ──> *_silver.parquet  (shots)
                                     └──> aggregate.py ──> *.parquet         (player metrics)
```

1. **Extract** (`src/extract.py`): uses `statsbombpy` to download every event of a match from its `match_id`. Raw data is processed in memory and is not saved to disk.
2. **Silver** (`src/transform.py`): keeps only the shots, selects the main columns (identifier, minute, second, team, player, xG, and outcome), and splits the `[x, y]` location into `x_coord` and `y_coord`. Penalty shootout shots are included.
3. **Gold** (`src/aggregate.py`): calculates total passes, completed passes, pass accuracy, and accumulated xG for each player.
4. **Load** (`src/load.py`): saves each table as Parquet and raises an error if it is empty.

**How xG is counted:** regular time and extra time count, including penalties awarded during play. The penalty shootout (`period == 5`) is excluded.

### Sample output (Gold)

2022 World Cup final, Argentina vs France (`match_id` 3869685). These are the five players with the highest xG; the generated file includes every player, sorted by number of passes.

| `team` | `player` | `total_passes` | `successful_passes` | `pass_accuracy_pct` | `total_xg` |
| :--- | :--- | ---: | ---: | ---: | ---: |
| France | Kylian Mbappé Lottin | 27 | 19 | 70.37 | 1.78 |
| Argentina | Lionel Andrés Messi Cuccittini | 60 | 49 | 81.67 | 1.46 |
| Argentina | Lautaro Javier Martínez | 7 | 5 | 71.43 | 0.58 |
| Argentina | Ángel Fabián Di María Hernández | 29 | 25 | 86.21 | 0.41 |
| France | Randal Kolo Muani | 15 | 11 | 73.33 | 0.37 |

### Installation

```bash
git clone https://github.com/Pablooca/sports-data-pipeline.git
cd sports-data-pipeline
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install -e .
```

### Usage

```bash
# Default match: 2022 World Cup final
python -m src.pipeline

# Another StatsBomb Open Data match and output path
python -m src.pipeline --match-id <MATCH_ID> --output data/processed/match.parquet
```

By default it creates `data/processed/gold_metrics.parquet` and `data/processed/gold_metrics_silver.parquet`.

With Docker:

```bash
docker compose up --build
```

### Tests and code quality

```bash
pytest
```

GitHub Actions runs Black, Flake8, and Pytest on every push to `main` and on every pull request.

### Limitations

- Processes one match per run.
- Does not calculate minutes played or per-90 metrics.

### Tech stack

Python, Pandas, PyArrow, statsbombpy, Pytest, Black, Flake8, Docker, and GitHub Actions.

Data: [StatsBomb Open Data](https://github.com/statsbomb/open-data).
