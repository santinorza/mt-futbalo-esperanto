# Clasificación de textos en Esperanto · Competiciones de fútbol

Práctica de **Minería de Textos** (CUNEF, 4º INF, 2026/2027) · **Grupo 5**
Santiago Norzagaray · Miguel Santos · Alfonso Mora

Sistema completo, en un único cuaderno Jupyter ejecutable en Google Colab, que clasifica párrafos en Esperanto en tres categorías temáticas muy cercanas:

| Clase | Descripción |
|---|---|
| `internacional` | Competiciones internacionales de selecciones (Mundial, Eurocopa, Copa América...) |
| `internacional_clubes` | Competiciones internacionales de clubes (Champions, Europa League, Libertadores...) |
| `nacional` | Competiciones nacionales (ligas y copas de cada país) |

## Contenido

| Fichero | Descripción |
|---|---|
| `MT_Practica_Grupo5_Futbalo.ipynb` | Cuaderno con las tres fases (dataset, modelo NLP, clasificación) |
| `data/dataset_futbalo.csv` | Dataset etiquetado: UTF-8, separador `;`, cabecera `text;class`, un párrafo por fila |
| `data/dataset_futbalo_meta.csv` | Metadatos alineados fila a fila: artículo de origen, tipo de fuente, etiqueta del léxico y tipo de ruido |

## Fases

1. **Dataset** — párrafos de la Wikipedia en Esperanto obtenidos con su API. Los artículos sobre una competición heredan su etiqueta; los de clubes, selecciones y los encontrados por búsqueda dirigida se etiquetan con un léxico de términos semilla (supervisión débil). El léxico también se usa para medir el ruido de la herencia de etiquetas.
2. **NLP** — modelo propio basado en reglas, con API al estilo spaCy (`nlp = Esperanto()`, `Doc`, `Token`, `Span`): normalización, tokenización, segmentación en frases, etiquetado POS (Universal Dependencies) y morfológico, lematización y stop-words. Sin librerías de NLP externas.
3. **Clasificación** — vectorización BoW/TF-IDF de superficie, lemas o raíces; comparación de Naive Bayes, Regresión Logística y LinearSVC con validación cruzada agrupada por artículo; evaluación (accuracy, F1 macro, matriz de confusión), experimento de robustez y clasificación de páginas web reales (Vikinovaĵoj y Wikipedia) mediante web scraping.

## Ejecución

Abrir el cuaderno en Google Colab y ejecutar todo. Por defecto (`GENERAR_DATASET = False`) descarga el dataset de este repositorio; si la descarga falla, lo regenera automáticamente desde la API de Wikipedia (≈ 7-8 minutos). El entrenamiento y la evaluación tardan menos de un minuto sin GPU.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/santinorza/mt-futbalo-esperanto/blob/main/MT_Practica_Grupo5_Futbalo.ipynb)

Datos: Wikipedia en Esperanto y Vikinovaĵoj (licencia CC BY-SA).
