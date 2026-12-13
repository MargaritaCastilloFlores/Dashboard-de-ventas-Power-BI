# Reporte de KPIs y Análisis de Ventas — Maven Toys

## Descripción del Proyecto
Este proyecto consiste en un reporte interactivo de Business Intelligence desarrollado en **Power BI** para monitorear el desempeño comercial de **Maven Toys**, una cadena ficticia de jugueterías en México. El análisis integra múltiples tablas relacionales (ventas, productos, tiendas y calendario) a partir del caso de estudio de **Maven Analytics**.

## Objetivos del Análisis
- Integrar, limpiar y perfilar múltiples fuentes de datos en un modelo relacional limpio.
- Monitorear el desempeño mensual de órdenes, ingresos y ganancias mediante tarjetas de KPI.
- Analizar la evolución temporal de los ingresos y el comportamiento por categoría de producto.
- Facilitar la exploración dinámica por ubicación de tienda mediante filtros interactivos.

## Herramientas y Funcionalidades
- **Power Query:** conexión a archivos CSV, validación de tipos de datos, revisión de valores nulos y creación de columnas de calendario.
- **Modelado de Datos:** diseño de un esquema estrella (*Star Schema*) con relaciones 1:varios entre tablas de hechos y dimensiones, además de jerarquías de fechas.
- **DAX (Data Analysis Expressions):** creación de columnas calculadas (ingresos y ganancias por transacción) y medidas explícitas (`Total Orders`, `Total Revenue`, `Total Profit`).
- **Visualización Interactiva:** tarjetas de KPIs con tendencias mensuales, gráficos de barras y líneas con desglose jerárquico y segmentadores por ubicación.

## Capturas del Proyecto

<img src="dashboard_powerbi.png" alt="Reporte de KPIs Maven Toys - Power BI" width="800">

## Fuente de Datos
- **Dataset:** *Maven Toys Sales Data* — Proyecto guiado de [Maven Analytics](https://www.mavenanalytics.io/).
