# Dashboard Gerencial de Productos

Dashboard ejecutivo interactivo desarrollado en HTML5, Tailwind CSS y Chart.js, conectado en tiempo real a **Google Sheets** mediante **Google Apps Script** y desplegado en **GitHub Pages**.

## Características Principales

* **KPIs Ejecutivos en Tiempo Real:** Cálculo automático de Valor Monetario Total, Cantidad de Registros ($N^\circ$), Ticket Promedio y Producto Líder.
* **Visualización Gerencial:**
  * **Gráfico de Barras:** Comparativa del valor monetario acumulado por cada producto (ordenado de mayor a menor).
  * **Gráfico de Dona / Torta:** Distribución porcentual de participación sobre el total monetario.
* **Filtros Dinámicos por Fecha:** Permite acotar el análisis a rangos específicos (`Desde` - `Hasta`) actualizando métricas, gráficos y tabla al instante.
* **Tabla de Detalle:** Listado completo de operaciones con formato de moneda local (`CLP`) y fecha legible (`DD/MM/YYYY`).

## Estructura del Repositorio

* `index.html`: Aplicación web completa (interfaz, estilos con Tailwind CSS, lógica de consumo de API y gráficos con Chart.js).
* `README.md`: Documentación técnica y guía de despliegue.

## Origen de Datos (Google Sheets + Apps Script)

El dashboard consume los datos desde una Web App publicada en Google Apps Script vinculada a la planilla con las columnas:
1. `n°` (Identificador correlativo)
2. `NOMBRE` (Nombre del producto)
3. `VALOR MONETARIO` (Monto en pesos)
4. `FECHA` (Fecha de registro)

## Despliegue en GitHub Pages

1. Sube `index.html` y `README.md` a la rama principal (`main`) de este repositorio.
2. Ve a **Settings** > **Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**, elige la rama `main` y la carpeta `/ (root)`.
4. Haz clic en **Save** y espera unos minutos para obtener el enlace público del dashboard.
