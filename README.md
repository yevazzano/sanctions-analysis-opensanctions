# Análisis de sanciones internacionales – OpenSanctions

Proyecto de análisis exploratorio de datos aplicado al ámbito legal y de compliance, utilizando datos abiertos del proyecto OpenSanctions.

## 🎯 Objetivo
Identificar patrones en sanciones internacionales a partir de:
- tipo de entidad sancionada
- distribución geográfica
- evolución temporal
- principales programas sancionatorios

El análisis busca aportar una mirada basada en datos para áreas de compliance, legal ops y gestión de riesgos regulatorios.

## 📂 Dataset
Debido al tamaño del archivo, el dataset procesado no se incluye en este repositorio.

Puede descargarse desde la fuente original:

👉 https://www.opensanctions.org/

El análisis se realizó sobre el archivo:
targets.simple.csv

## 🛠️ Herramientas
- Python (pandas, matplotlib)
- Google Colab
- Looker Studio (dashboard interactivo)

## 🔍 Análisis realizado
- Exploración y limpieza de datos
- Normalización de países
- Análisis de tipos de entidades sancionadas
- Evolución temporal de sanciones
- Clasificación de programas sancionatorios (EU, UN, Global Magnitsky, US Executive Orders)

## 📊 Dashboard
El dataset procesado fue utilizado para construir un dashboard interactivo en Looker Studio.

👉 https://lookerstudio.google.com/u/0/reporting/912975c2-d59a-44ba-9854-54df3a627010/page/J4jmF

## 📈 Principales hallazgos

- Las sanciones se concentran principalmente en determinados tipos de entidades, con predominio de individuos sobre organizaciones.
- Algunos países presentan una mayor cantidad de entidades sancionadas, lo que refleja focos geopolíticos de riesgo.
- Se observa un aumento de registros en determinados períodos, asociado a eventos regulatorios o conflictos internacionales.
- Los programas sancionatorios más frecuentes incluyen medidas de la Unión Europea, Naciones Unidas y órdenes ejecutivas de EE. UU.

Estos patrones pueden resultar útiles para áreas de compliance, evaluación de riesgos y due diligence internacional.

