# Proyecto 07 — Factores asociados a la soledad percibida

CD2201 · Módulo Interdisciplinario · 2026

## Descripción

Análisis de los factores sociodemográficos y sociales asociados a la soledad percibida en personas de 15 a 28 años, utilizando la Encuesta Nacional de Calidad de Vida y Salud (ENCAVI) 2023–2024 de Chile.

## Objetivos

1. Caracterizar los niveles de soledad percibida.
2. Analizar la asociación entre apoyo familiar y soledad, considerando diferencias según sexo y zona de residencia.
3. Examinar la relación entre participación en organizaciones sociales y comunitarias y soledad percibida.

## Archivos

- `regresion_lineal_multivariable.ipynb`: limpieza, construcción de indicadores, análisis descriptivo, modelo OLS y modelo con interacciones. Contiene las salidas agregadas guardadas del análisis original.
- `requirements.txt`: dependencias de Python para ejecución local.
- `.gitignore`: excluye archivos de datos y archivos temporales del control de versiones.

## Datos y ejecución

Fuente oficial: [ENCAVI 2023–2024 — Portal de Datos Abiertos](https://datos.gob.cl/dataset/encavi-2023-24).

Descargar la base Stata utilizada en el estudio (`20250808_encavi_data.dta`). Los microdatos no se redistribuyen en este repositorio.

### Google Colab

1. Abrir el notebook desde GitHub o descargarlo y cargarlo en [Google Colab](https://colab.research.google.com/).
2. Subir el archivo `.dta` al entorno de ejecución de Colab mediante el panel Archivos.
3. Ejecutar todas las celdas en orden. Si falta alguna biblioteca, instalarla con `%pip install pandas numpy matplotlib statsmodels`.

### Ejecución local

1. Descargar los archivos del repositorio.
2. Colocar la base `.dta` junto al notebook o en la carpeta Descargas/Downloads del usuario.
3. Desde la carpeta del repositorio, instalar las dependencias con `python -m pip install -r requirements.txt`.
4. Abrir Jupyter con `python -m notebook` y ejecutar todas las celdas en orden.

## Resultados principales (salidas guardadas)

- Base original: 16.590 personas; submuestra de 15 a 28 años: 2.016; casos completos: 1.930.
- Índice de soledad: media 3,945; mediana 3; 60,47 % obtuvo el mínimo.
- Apoyo familiar: coeficiente −0,2030; p < 0,001; IC 95 % [−0,2284; −0,1775].
- Participación social: coeficiente 0,0192; p = 0,6883; IC 95 % [−0,0745; 0,1129].
- R² del modelo base: 0,115; R² del modelo con interacciones: 0,117.

## Alcances y reproducibilidad

Estudio transversal y asociativo. Los modelos no incorporaron ponderaciones ni el diseño muestral complejo y no se realizó validación predictiva externa ni una partición entrenamiento/prueba. No constituyen herramientas de diagnóstico clínico.

La copia del notebook conserva las salidas originales; se adaptó únicamente la ruta de lectura de datos y se corrigió el rango etario en una celda de texto para que coincida con el filtro implementado. La ejecución completa con la base original debe verificarse antes de la entrega. Las versiones originales de las bibliotecas no fueron registradas; las dependencias no están fijadas a versiones específicas.

## Autoría

Grupo Proyecto 07 — CD2201. Trabajo académico grupal.
