#  Análisis de Rentabilidad y Política de Descuentos — Superstore US

Diagnóstico comercial en **Microsoft Excel** sobre 9,994 transacciones para identificar las causas de erosión de margen y proponer controles comerciales.

![Dashboard Ejecutivo](dashboard_superstore.png)

##  Problema de Negocio
A pesar de alcanzar **$2.29M USD** en ventas totales, el margen de utilidad global se ubica en **12%**, con ciertas líneas de producto y regiones operando con pérdidas netas.

##  Hallazgos Principales
* **Erosión por descuentos altos:** Las órdenes con descuentos mayores al **30%** generan una pérdida neta de **-$125,006.78 USD (-48% de margen)**, frente al **+30% de margen** en ventas sin descuento.
* **Subcategorías críticas:** *Tables* (-$17,748), *Bookcases* (-$3,473) y *Supplies* (-$1,205) acumulan pérdidas netas.
* **Foco geográfico:** La región **Central** registra el peor margen (**8%**) debido a un descuento promedio del **24%** (más del doble que *West*, con 11%). Los estados con mayor pérdida son **Texas (-$25,729)**, **Ohio (-$16,971)** y **Pennsylvania (-$15,560)**.

##  Recomendación
Establecer un tope máximo de descuento del **20%** para aprobaciones automáticas y auditar la política de precios en mobiliario (*Tables* y *Bookcases*) dentro de la región Central.

##  Herramientas y Técnicas Utilizadas
* **Fórmulas dinámicas:** `SUMAR.SI.CONJUNTO`, `PROMEDIO.SI.CONJUNTO`, `SI` anidado.
* **Calidad de datos:** Auditoría de duplicados, tipificación de datos y bitácora ETL documentada.
* **Visualización:** KPIs ejecutivos, formato condicional por umbrales y gráficos comparativos.

 **[Descargar el archivo de Excel completo aquí](SuperStore_Analisis_Rentabilidad.xlsx)**
