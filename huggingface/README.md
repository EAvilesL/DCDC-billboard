---
language:
  - en
license: cc-by-4.0
pretty_name: Billboard Hot 100 Number Ones (1958-2025)
size_categories:
  - 1K<n<10K
task_categories:
  - tabular-classification
  - text-classification
source_datasets:
  - original
tags:
  - music
  - billboard
  - hot-100
  - charts
  - musicology
  - music-information-retrieval
  - lyrics
  - cultural-analysis
  - tidytuesday
  - explicit-content
  - demographics
  - tabular
configs:
  - config_name: billboard
    default: true
    data_files:
      - split: train
        path: data/raw/billboard.csv
  - config_name: topics
    data_files:
      - split: train
        path: data/raw/topics.csv
---

# Billboard Hot 100 Number Ones (1958 – 2025)

## Resumen

Este dataset reúne **información estructurada sobre cada canción que alcanzó el puesto #1 de la lista Billboard Hot 100** de Estados Unidos entre el **4 de agosto de 1958** (*"Poor Little Fool"*, de Ricky Nelson) y el **11 de enero de 2025**. Contiene **1.177 canciones y 105 variables**: metadatos de la canción, datos demográficos de artistas, compositores y productores, rasgos musicales (BPM, tonalidad, energía, "happiness"…), instrumentación, letras, tema lírico y una marca de contenido explícito.

Los datos fueron compilados por **Chris Dalla Riva** mientras escribía su libro *Uncharted Territory: What Numbers Tell Us about the Biggest Hit Songs and Ourselves* (alimentan también su newsletter *Can't Get Much Higher*). La versión tabular fue curada por **Jen Richmond (R-Ladies Sydney)** y publicada en el proyecto **[TidyTuesday del 26 de agosto de 2025](https://github.com/rfordatascience/tidytuesday/tree/main/data/2025/2025-08-26)**.

Los ficheros se publican **sin modificar**. Las variables derivadas del proyecto (sentimiento, entropía léxica, tópicos…) no están aquí: se calculan en el repositorio de código ([EAvilesL/DCDC-billboard](https://github.com/EAvilesL/DCDC-billboard)).

## Contenido del repositorio

| Fichero | Descripción | Filas × columnas |
| :--- | :--- | :--- |
| `data/raw/billboard.csv` | Una fila por canción #1. Configuración `billboard`. | 1.177 × 105 |
| `data/raw/topics.csv` | Lista de temas líricos del diccionario original (pestaña *Lyrical Topics*), usada por `lyrical_topic`. Configuración `topics`. | 97 × 1 |

## Cómo cargarlo

```python
from datasets import load_dataset

billboard = load_dataset("EAvilesL/Billboard_Songs", "billboard", split="train")
topics = load_dataset("EAvilesL/Billboard_Songs", "topics", split="train")

print(billboard.num_rows, len(billboard.column_names))   # 1177 105
print(billboard[0]["song"], billboard[0]["artist"])
```

Con `pandas` directamente:

```python
import pandas as pd

url = "https://huggingface.co/datasets/EAvilesL/Billboard_Songs/resolve/main/data/raw/billboard.csv"
df = pd.read_csv(url, parse_dates=["date"])
```

## Estructura de los datos

Cada fila es una canción que llegó al #1. Las 105 columnas se agrupan así:

| Grupo | Variables principales |
| :--- | :--- |
| **Identificación y listas** | `song`, `artist`, `date` (primera semana en el #1), `weeks_at_number_one`, `non_consecutive`, `double_a_side`, `topped_the_charts_by_multiple_artist` |
| **Valoración** | `rating_1`, `rating_2`, `rating_3`, `overall_rating`, `divisiveness` |
| **Género y sello** | `cdr_genre`, `cdr_style`, `discogs_genre`, `discogs_style`, `label`, `parent_label` |
| **Artista** | `artist_structure`, `featured_artists`, `artist_place_of_origin`, `front_person_age`, `artist_male`, `artist_white`, `artist_black` |
| **Compositores y productores** | `songwriters`, `songwriter_male`, `songwriter_white`, `producers`, `producer_male`, `producer_white`, `artist_is_a_songwriter`, `artist_is_a_producer`… |
| **Rasgos musicales** | `bpm`, `keys`, `simplified_key`, `time_signature`, `energy`, `danceability`, `happiness`, `loudness_d_b`, `acousticness`, `length_sec`, `song_structure` |
| **Instrumentación** | `vocally_based`, `guitar_based`, `piano_keyboard_based`, `saxophone`, `violin`, `handclaps_snaps`… (variables 0/1) |
| **Letra** | `lyrics`, `lyrical_topic`, `lyrical_narrative`, `explicit`, `foreign_language`, `spoken_word`, `instrumental` |
| **Origen de la canción** | `cover`, `sample`, `interpolation`, `inspired_by_a_different_song`, `live` |
| **Asociaciones culturales** | `written_for_a_film`, `written_for_a_t_v_show`, `written_for_a_play`, `eurovision_entry`, `associated_with_dance`, `u_s_artwork` |

### Variables importantes para el análisis

- **`explicit`** (0/1; 237 de 1.177 canciones son explícitas, el 20,1 %). Según el diccionario original, vale 1 si Spotify marca la canción como explícita, si contiene alguna palabra de una lista de palabrotas o si es *excesivamente sexual, violenta o relacionada con drogas **para la época de su lanzamiento***. Es una variable binaria y su criterio es relativo a cada época.
- **`artist_male`**: 0 = artista o grupo solo de mujeres; 1 = solo de hombres; 2 = grupo mixto; 3 = al menos una persona no binaria.
- **`artist_white`**: 0 = no blanco; 1 = blanco; 2 = grupo con miembros blancos y no blancos.
- **`weeks_at_number_one`**: semanas totales en el #1, consecutivas o no.

### Valores ausentes

Los valores ausentes aparecen como celdas vacías. Algunas variables tienen muchos: `featured_in_a_then_contemporary_play` (99,8 %), `talent_contestant` (99,2 %), `double_a_side` (99,0 %) o `featured_artists` (83,9 %, donde vacío suele significar "sin artista invitado"). Hay 35 canciones sin letra (24 instrumentales). En `u_s_artwork`, el texto `Cannot Locate` (411 canciones) indica que no se pudo localizar la portada.

## Idiomas

El texto está mayoritariamente en **inglés**. La variable `foreign_language` marca las **22 canciones** con alguna parte de la letra en otro idioma, por ejemplo:

- **Italiano:** *Nel Blu Dipinto Di Blu* (Domenico Modugno, 1958).
- **Japonés:** *Sukiyaki* (Kyu Sakamoto, 1963).
- **Francés:** *Dominique* (The Singing Nun, 1963).
- **Alemán:** *Rock Me Amadeus* (Falco, 1986).
- **Español:** *La Bamba* (Los Lobos, 1987), *Macarena* (Los del Río, 1996), *Despacito* (Luis Fonsi & Daddy Yankee, 2017).
- **Coreano:** *Life Goes On* (BTS, 2020).

## Usos previstos

| Tarea | Descripción |
| :--- | :--- |
| Análisis de series temporales | Evolución por trimestre o década del contenido explícito, BPM, energía, duración, etc. |
| Clasificación de contenido explícito | Predecir `explicit` a partir de rasgos musicales, demográficos y temporales. |
| Análisis de éxito comercial | Modelar `weeks_at_number_one` u `overall_rating`. |
| Análisis demográfico | Representación de género y raza de artistas, compositores y productores a lo largo del tiempo. |
| Procesamiento de letras | Sentimiento, tópicos y riqueza léxica sobre `lyrics`. |

## Proyecto en el que se usa

El dataset se usa en un proyecto de la asignatura *Descubrimiento de Conocimiento en Datos Complejos* sobre **la evolución del contenido explícito en los #1 del Billboard**. Las preguntas de investigación son:

1. **Evolución temporal.** ¿Cómo ha cambiado la proporción de #1 con contenido explícito desde 1958? ¿Hay un aumento sostenido por década?
2. **Género del artista.** ¿Difiere la proporción de canciones explícitas entre artistas masculinos, femeninos y mixtos? ¿Se ha reducido esa brecha?
3. **Raza del artista.** ¿Es más probable que los artistas negros tengan #1 explícitos que los blancos? ¿Cómo ha evolucionado?
4. **Productores.** ¿Se relaciona el perfil demográfico de los productores con el contenido explícito?
5. **Éxito comercial.** ¿Rinden distinto las canciones explícitas en `weeks_at_number_one`, `overall_rating` y `divisiveness`?
6. **Interacciones.** ¿Interactúan década, demografía y contenido explícito al predecir el éxito comercial?
7. **Temas líricos.** ¿Qué `lyrical_topic` se asocian más con contenido explícito y cómo cambian por década?
8. **Eventos culturales.** ¿Cómo afectan la aparición del hip-hop y la era del streaming al contenido explícito y al perfil de artistas y productores?

El análisis temporal (series trimestrales, ARIMA/SARIMAX, punto de inflexión y contrastes de hipótesis) está en el [repositorio de GitHub](https://github.com/EAvilesL/DCDC-billboard).

## Limitaciones y sesgos

- **Solo canciones #1**: es una muestra del éxito comercial, no de toda la música popular, y solo del mercado estadounidense.
- **Pocas canciones por trimestre** (de 3 a 5), por lo que cualquier porcentaje trimestral es muy sensible a una sola canción.
- **`explicit` es binaria** y su criterio depende de la época; no mide el grado de contenido.
- **Variables demográficas** (género, raza) asignadas por el autor original; no deben leerse como autoidentificación de los artistas.
- **Datos incompletos**: 35 canciones sin letra y 22 con partes en otros idiomas, que limitan el análisis de texto.

## FAIR

| Principio | Cómo se aplica |
| :--- | :--- |
| **Findable** | Repositorio público en Hugging Face con tarjeta de metadatos (YAML), etiquetas y descripción de la fuente. |
| **Accessible** | Descarga abierta por HTTPS y con `datasets`; formato CSV sin autenticación. |
| **Interoperable** | CSV UTF-8 con cabecera, una fila por canción, nombres de columna en `snake_case` y variables binarias codificadas 0/1. |
| **Reusable** | Licencia explícita, procedencia documentada (autor original y curaduría) y ficheros sin modificar. |

## Licencia y créditos

- Licencia: **CC BY 4.0**.
- **Datos originales**: Chris Dalla Riva (*Uncharted Territory*, <https://bio.site/uncharted_territory>).
- **Curaduría**: Jen Richmond (R-Ladies Sydney), TidyTuesday, 2025-08-26.
- Si usas este dataset, cita también la fuente original y el proyecto TidyTuesday.
