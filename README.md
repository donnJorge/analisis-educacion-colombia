# Análisis de indicadores educativos en Colombia
## Deserción escolar y cobertura en secundaria — 2023

## Descripción
Análisis de datos educativos a nivel municipal en Colombia usando datos abiertos 
del Ministerio de Educación Nacional. El objetivo es identificar patrones 
territoriales de deserción escolar y cobertura en secundaria que sirvan como 
insumo para decisiones de política pública.

## Herramientas
- SQL (PostgreSQL / DBeaver) — procesamiento y consultas
- Power BI — visualización
- Datos: datos.gov.co — MEN Estadísticas en educación preescolar, básica y media

## Hallazgos principales
1. Los departamentos con mayor deserción escolar en secundaria en 2023 y peor cobertura pertenecen a las regiones de la amazonia y la orinoquia, regiones en las que la baja inversión en infraestructura vial, educativa y en recurso humano, la dispersión geográfica y la incidencia del conflicto armado afectan la oferta educativa y dificultan la capacidad de los niños y jóvenes de asistir a una institución educativa.

2. El valle del cauca es un departamento que se caracteriza por su alto desarrollo económico y  resulta llamativo se encuentre entre los que cuentan con peores resultados en deserción y más baja cobertura, también llama la atención que durante los últimos 10 años no evidencia mejoría en el indicador de deserción y su cobertura ha venido desmejorando.

## Recomendaciones
Se recomienda realizar una revisión más profunda de los resultados del valle del cauca para identificar si las cifras obtenidas corresponden a una alta variabilidad de los datos municipales que podrían estar por debajo de lo deseado en algunos municipios y por encima de la media en otros, o si es un fenómeno consistente para todos los municipios del departamento. También se recomienda focalizar presupuestos específicos para inversión en los municipios con peor desempeño y revisar la inversión en educación en el periodo analizado para determinar la efectividad de los programas municipales y departamentales, con el objetivo de asegurar que la inversión a futuro se ejecute de forma efectiva y buscando resultados tangibles.


## Archivos
- `desercion_departamentos_2023.csv` — Top 10 departamentos con mayor deserción
- `cobertura_secundaria_departamentos_2023.csv` — Top 10 departamentos con menor cobertura
- `tendencia_valle_cauca.csv` — Evolución 2011-2024 Valle del Cauca
- `Analisis_Desercion_y_Cobertura.pdf` — Documento completo con visualizaciones

## Fuente de datos
Ministerio de Educación Nacional — [datos.gov.co](https://datos.gov.co)
