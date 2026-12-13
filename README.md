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
- **Diseño (PowerPoint):** diseño de fondo (tarjetas, contenedores y jerarquía visual) exportado como lienzo para mejorar la legibilidad del dashboard en Power BI.

## Capturas del Proyecto

### Vista General (Todas las sucursales)
<img src="dashboard_general.png" alt="Reporte de KPIs Maven Toys - Vista General de Todas las Sucursales" width="800">

### Vista Filtrada (Sucursales CDMX — Diciembre 2022)
<img src="dashboard_cdmx_dic.png" alt="Reporte de KPIs Maven Toys - Sucursales en CDMX Diciembre 2022" width="800">

## Principales Insights
A partir del análisis visual del periodo comprendido entre **enero de 2022 y julio de 2023**, se identificaron los siguientes hallazgos clave:

1. **Cierre del último mes (julio de 2023):** En el corte más reciente del periodo, la cadena registró **41,830 órdenes**, **$658,194 USD** en ingresos y **$180,445 USD** en ganancias, alcanzando un **margen de ganancia neto del 27.42%**.
2. **Estacionalidad y picos de venta:** El mes con mayor desempeño comercial en todo el histórico fue **marzo de 2023**, con **$883,516 USD** en ingresos y **$231,909 USD** en ganancias; en contraste, **agosto de 2022** presentó el punto más bajo con **$489,423 USD** en ingresos.
3. **Productos estrella:** Los artículos con mayor demanda en volumen de ventas fueron **Colorbuds**, **Deck of Cards**, **PlayDoh Can**, **Barrel O' Slime** y **Action Figure**.
4. **Rendimiento geográfico:** En el cierre mensual analizado, **Monterrey** lideró las ventas con **$64,180 USD** en ingresos (**$17,693 USD** de ganancia), mientras que **La Paz** registró el menor volumen con **$9,234 USD** en ingresos (**$2,658 USD** de ganancia), señalando una oportunidad para reforzar estrategias de publicidad en las sucursales con menor número de ventas.
   
## Fuente de Datos
- **Dataset:** *Toy Store KPI Report* — Proyecto guiado de [Maven Analytics](https://www.mavenanalytics.io/).
