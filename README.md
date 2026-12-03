# data-cleaning-IMDB100-python
Proyecto de limpieza de datos usando python pandas. Se trabaja una base con problemas de la página oficial de Kaggle de las mejores 100 películas de la historia.
'https://www.kaggle.com/datasets/davidfuenteherraiz/messy-imdb-dataset'
# Limpieza de Datos de Películas (IMDb Dataset) con Python y Pandas

Proyecto de limpieza y estandarización de datos desarrollado en **Google Colab** con **Python** y **pandas** a partir de un dataset público de Kaggle (`messy_IMDB_dataset.csv`). El objetivo fue diagnosticar errores de calidad de datos, corregir inconsistencias de formato y dejar una tabla confiable para análisis o modelado.

## Contexto del dataset
El archivo original contiene **101 registros y 12 columnas** (delimitado por `;`) con atributos como título, fecha de estreno, género, duración, país, clasificación por edad, dirección, recaudación, votos y puntuación (`Score`). Se cargó con codificación **UTF-8** ignorando caracteres o errores de decodificación no recuperables, y al tratarse de una base pública sin depurar presentaba registros vacíos, columnas sin datos y múltiples formatos mezclados dentro de una misma columna.

## Problemas detectados y criterios de limpieza
* **Codificación y encabezados:** Lectura con codificación **UTF-8** ignorando errores no corregibles, limpieza de espacios en los nombres de columna y depuración de encabezados o textos con caracteres residuales.
* **Filas y columnas vacías:** Eliminación de registros completamente vacíos (como la fila vacía en el índice 13) y columnas sin información (`Unnamed: 8`).
* **Fechas (`Release year`):** Normalización de formatos heterogéneos y verificación manual en fuentes externas para corregir o reemplazar fechas inválidas o inconsistentes con su valor real.
* **Clasificación por edad (`Content Rating`):** Imputación de los **24 valores nulos** con la etiqueta `"sin calificación"` para evitar pérdidas de filas y mantener trazabilidad de los registros sin clasificación asignada.
* **Puntuación (`Score`):** Mitigación y depuración de caracteres no numéricos, símbolos y separadores anómalos para convertir la columna a un tipo numérico válido.
* **Duración (`Duration`), país (`Country`) y recaudación (`Income`):** Estandarización de unidades, corrección de variantes o errores tipográficos y conversión a formatos consistentes.
* Se aplicó un ajuste complementario sobre el dataset limpio para dejar los datos consistentes para análisis:

*Escala de Score: se dividieron sucesivamente entre 10 los valores mayores a 10 y se redondearon a un decimal, dejando el rango en 7.4–9.3 (media 8.24).

*Normalización de Country: se unificaron variantes y errores tipográficos (US y US. → USA; Italy1 → Italy; New Zesland y New Zeland → New Zealand).

*Consolidación de Content_rating: se agruparon sin calificacion y Not Rated bajo la etiqueta Unrated.

*Corrección de texto en Original_title: se corrigió el residuo "La vita B9 bella" por "La vita è bella".

## Stack tecnológico
* **Google Colab**
* **Python**
* **pandas**

## Cómo reproducir el proyecto
1. Abre el notebook en Google Colab: `https://colab.research.google.com/drive/1GftZ6OZ7RalxbVH7miQdGaHTOo4MPA53?usp=sharing`
2. Asegúrate de contar con el archivo `messy_IMDB_dataset.csv` en la ruta esperada o clona este repositorio.
3. Ejecuta las celdas de arriba hacia abajo para reproducir la limpieza y generar el dataset limpio (`imdb_dataset_limpio.csv`).

## Aprendizajes clave
* Definir políticas explícitas ante datos problemáticos (ignorar errores irrecuperables en UTF-8, imputar `"sin calificación"` en nulos y validar fechas inválidas externamente) hace que el proceso sea transparente y reproducible.
* Combinar reglas automatizadas en `pandas` con comprobaciones puntuales cuando hay ambigüedad mejora la confiabilidad del dataset final.
