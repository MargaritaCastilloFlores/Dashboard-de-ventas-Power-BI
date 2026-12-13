# Reporte de KPIs y Análisis de Ventas — Maven Toys

## Descripción del Proyecto
Este proyecto consiste en un reporte interactivo desarrollado en **Power BI** para monitorear el desempeño comercial de **Maven Toys**, una cadena ficticia de jugueterías en México. 
El análisis se realizó a partir de un conjunto de datos relacional proveniente de la plataforma **Maven Analytics**, transformando archivos planos en un modelo de datos estructurado que permite evaluar el volumen de órdenes, ingresos, ganancias y tendencias temporales por ubicación y categoría de producto.

## Objetivos del Análisis
- Integrar, limpiar y perfilar múltiples fuentes de datos en un modelo relacional.
- Monitorear el desempeño mensual de órdenes, ingresos y ganancias mediante tarjetas de KPI.
- Analizar la evolución temporal de los ingresos y el comportamiento por categoría de producto.
- Facilitar la exploración dinámica por ubicación de tienda mediante filtros interactivos.

## Herramientas y Funcionalidades
- **Power Query:** conexión a archivos CSV, validación de tipos de datos, revisión de valores nulos y creación de columnas de calendario.
- **Modelado de Datos:** diseño de un esquema estrella (*Star Schema*) con relaciones 1:varios entre tablas de hechos y dimensiones, además de jerarquías de fechas.
- **DAX :** creación de medidas (`Ventas Totales`, `Ingresos Totales`, `Ganancias Totales`).
- **Visualización Interactiva:** tarjetas de KPIs con tendencias mensuales, gráficos de barras y segmentadores por ubicación.
- **Diseño+(PowerPoint):** diseño de fondo personalizado (tarjetas, contenedores y jerarquía visual) exportado como lienzo para mejorar la legibilidad del dashboard en Power BI.

## Capturas del Proyecto

### Vista General (Todas las sucursales)
<img src="dashboard_general.png" alt="Reporte de KPIs Maven Toys - Vista General de Todas las Sucursales" width="800">

### Vista Filtrada (Sucursales CDMX — Diciembre 2022)
<img src="dashboard_cdmx_dic.png" alt="Reporte de KPIs Maven Toys - Sucursales en CDMX Diciembre 2022" width="800">

## Fuente de Datos
- **Dataset:** *Toy Store KPI Report* — Proyecto guiado de [Maven Analytics](https://www.mavenanalytics.io/).
