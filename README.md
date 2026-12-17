# Evolución del contenido explícito en las canciones #1 del Billboard Hot 100 (1958-2024)

Proyecto de la asignatura **Descubrimiento de Conocimiento en Datos Complejos**. Estudia, con series temporales, si el contenido explícito de las canciones que llegan al número 1 del Billboard Hot 100 ha aumentado desde 1958 y cuándo cambia el patrón.

- **Dataset (Hugging Face):** <https://huggingface.co/datasets/EAvilesL/Billboard_Songs>
- **Código (GitHub):** <https://github.com/EAvilesL/DCDC-billboard>
- **Informe final:** [`report/`](report/)

## Hipótesis

> La presencia de contenido explícito en los #1 del Billboard no sigue una distribución aleatoria en el tiempo, sino que presenta un punto de inflexión a partir de los años 90. Además, este crecimiento estaría relacionado con factores sociodemográficos y con un cambio en su relación con la permanencia en el #1 (`weeks_at_number_one`) y la riqueza léxica en el siglo XXI.

El análisis de series temporales (Entrega 3) contrasta tres partes: **H1** (la serie no es aleatoria), **H2** (hay un punto de inflexión desde los 90) y **H3** (relación con la riqueza léxica). Los factores sociodemográficos y la permanencia en el #1 requieren otro análisis, a nivel de canción.

## Resultados principales

| Parte | Resultado |
| :--- | :--- |
| **Evolución** | El porcentaje de #1 explícitos pasa de 0 % en los 50 a 60,1 % en los 2000 y 58,0 % en los 2020. |
| **H0** («el % de explícitas no cambia con el tiempo») | **Se rechaza** con todos los métodos probados. Regresión logística por canción: OR = 2,15 por década (IC 95 %: 1,95–2,37; p ≈ 5·10⁻⁵⁴). Regresión trimestral con errores HAC: +10,4 puntos por década (p ≈ 4·10⁻²¹). Mann-Kendall modificado: p ≈ 3·10⁻⁵. |
| **H1** | Apoyada. La serie no es ruido aleatorio y el ARIMA(0,1,2) deja residuos de ruido blanco. |
| **H2** | Apoyada con matiz. Los 90 son una etapa de transición (media 18,6 %); el cambio se consolida en **2001** (R² = 0,476 frente a 0,354 del corte en 1990), y simulando series sin cambio ese quiebre no es un artefacto de buscarlo (p < 0,0002). |
| **H3** | Parcial. La entropía léxica se asocia con el % de explícitas, pero depende de la longitud de las letras (las explícitas tienen ~500 palabras frente a ~280). |
| **Predicción** | El ARIMA no mejora al baseline «último valor» en predicción multipaso (RMSE 36,88 frente a 31,60). El valor del análisis está en contrastar la hipótesis, no en predecir. |

**Veredicto: la hipótesis se matiza.** El aumento es real y no atribuible al azar, pero se consolida en torno a 2001 y no en 1990, y la relación con la riqueza léxica no puede separarse de la longitud de las letras.

## Datos

El dataset original (1.177 canciones × 105 variables, del 4 de agosto de 1958 al 11 de enero de 2025) lo compiló Chris Dalla Riva y lo curó Jen Richmond para [TidyTuesday (2025-08-26)](https://github.com/rfordatascience/tidytuesday/tree/main/data/2025/2025-08-26). Está publicado sin modificar en Hugging Face, y su tarjeta (licencia, estructura, aplicación de los principios FAIR) está en [`huggingface/README.md`](huggingface/README.md).

```python
from datasets import load_dataset
billboard = load_dataset("EAvilesL/Billboard_Songs", "billboard", split="train")
```

| Carpeta | Contenido |
| :--- | :--- |
| `data/raw/` | `billboard.csv` (original) y `topics.csv` (lista de temas líricos). |
| `data/processed/` | Salidas de los notebooks de limpieza e indicadores, en CSV y Parquet. |

## Estructura del repositorio

```
DCDC-billboard/
├── README.md
├── requirements.txt
├── data/
│   ├── raw/                      billboard.csv, topics.csv
│   └── processed/                billboard_clean, billboard_subset, billboard_songs_enriched, billboard_weekly
├── notebooks/
│   ├── P2-01_cleaning.ipynb      Limpieza y selección de variables
│   ├── P2-02_03_indicadores.ipynb Indicadores y serie trimestral
│   ├── P3-01_temporal.ipynb      Análisis temporal y contraste de hipótesis
│   └── indicators/               CSV de indicadores (salida de P2-02_03)
├── results/                      Figuras (fig1-fig11) y tablas (tabla_*.csv) definitivas
├── report/                       Informe final
└── huggingface/README.md         Tarjeta del dataset publicada en Hugging Face
```

## Cómo reproducir los resultados

Probado con Python 3.13 (se recomienda 3.10 o superior).

```bash
git clone https://github.com/EAvilesL/DCDC-billboard.git
cd DCDC-billboard
python -m venv .venv
source .venv/bin/activate          # En Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd notebooks
jupyter notebook                   # y ejecutar los tres notebooks, en este orden
```

**Los notebooks deben ejecutarse desde la carpeta `notebooks/`**, porque leen los datos con rutas relativas (`../data/...`).

| Orden | Notebook | Entrada | Salida |
| :--- | :--- | :--- | :--- |
| 1 | `P2-01_cleaning.ipynb` | `data/raw/billboard.csv` | `data/processed/billboard_clean.*`, `billboard_subset.csv` |
| 2 | `P2-02_03_indicadores.ipynb` | `data/processed/billboard_clean.*` | `data/processed/billboard_songs_enriched.*`, `billboard_weekly.*`, `notebooks/indicators/*.csv` |
| 3 | `P3-01_temporal.ipynb` | `notebooks/indicators/indicator_quarterly.csv`, `data/processed/*` | `results/*.png` y `results/*.csv` |

Los datos procesados ya están incluidos, así que se puede ejecutar directamente el tercer notebook sin repetir los otros dos. Para ejecutarlos todos desde la terminal, sin abrir Jupyter:

```bash
cd notebooks
for nb in P2-01_cleaning P2-02_03_indicadores P3-01_temporal; do
  jupyter nbconvert --to notebook --execute --inplace $nb.ipynb
done
```

Los tres notebooks tardan alrededor de un minuto en total. Las simulaciones usan semilla fija (`default_rng(42)`) y el modelo LDA es determinista, por lo que se obtienen las mismas cifras en cada ejecución.

## Resultados (`results/`)

| Fichero | Contenido |
| :--- | :--- |
| `fig1_indicadores_tiempo.png` | Evolución trimestral de los cuatro indicadores. |
| `fig2_topicos_tiempo.png` | Proporción de tópicos LDA por trimestre. |
| `fig3_descomposicion.png` | Descomposición en tendencia, estacionalidad y residuo. |
| `fig4_acf_pacf.png` | ACF y PACF de la serie diferenciada. |
| `fig5_prediccion_vs_real.png` | Predicción multipaso del ARIMA frente al test. |
| `fig6_punto_inflexion.png` | Corte de 1990 frente al quiebre estimado (2001). |
| `fig7_heatmap_aic_bic.png` | Selección del orden (p, q) del ARIMA. |
| `fig8_anomalias_residuos.png` | Residuos estandarizados y trimestres anómalos. |
| `fig9_entropia_vs_longitud.png` | Longitud de las letras y entropía léxica. |
| `fig10_indicadores_por_decada.png` | Indicadores medios por década. |
| `fig11_comparacion_sarimax.png` | Efecto de cada variable exógena sobre AIC y RMSE. |
| `tabla_pvalores_robustos.csv` | Contrastes de H0 robustos a la autocorrelación. |
| `tabla_quiebre.csv`, `tabla_arima.csv`, `tabla_metricas.csv`, `tabla_sarimax.csv`, `tabla_anomalias.csv`, `tabla_indicadores_por_decada.csv`, `resumen_clave.csv` | Tablas de apoyo del análisis temporal. |

## Limitaciones

Solo se analizan canciones #1 (unas 3 a 5 por trimestre, por lo que los porcentajes trimestrales son muy sensibles a cada canción); `explicit` es una variable binaria cuyo criterio depende de la época; el sentimiento (VADER) y la entropía léxica son medidas imperfectas; y los factores sociodemográficos y `weeks_at_number_one` quedan fuera del análisis de series temporales. El detalle está en el informe.

## Autoría y licencia

Autores: **David Palomera Martín, Elena Avilés Llamas, Raquel Pérez Bermúdez y Paola Merino Rodrigo**.

Los datos se distribuyen bajo **CC BY 4.0**; los créditos de la fuente original del repositorio TidyTuesday del que se toman los datos funcionan con una licencia CC0 1.0.
