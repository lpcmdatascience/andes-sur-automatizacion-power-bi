# Automatización de cargas de datos con Power BI

Informe de ventas de Andes Sur (julio–noviembre 2026) que se actualiza solo: se copia el archivo del mes nuevo a una carpeta y se presiona **Actualizar**. No hace falta tocar Power Query.

![Informe con noviembre](02_informe_con_noviembre.png)

## Problema
Cada mes alguien agregaba el archivo de ventas a mano y repetía la limpieza. Con doce meses son doce repeticiones y doce oportunidades de error.

## Solución
- **Conector Carpeta**: lee todos los CSV de una carpeta y los junta en una sola tabla (`Ventas_Mensuales`). Un archivo nuevo entra solo.
- **Parámetro `Carpeta_Ventas`**: guarda la ruta de la carpeta en un solo lugar. Si la ruta cambia, se corrige ahí.
- **Control de calidad**: la suma de `Monto_Neto` se verifica antes de cargar y se compara con la cifra esperada.

## Cifras de control
| Periodo | Filas | Monto_Neto |
|---|---|---|
| Julio–octubre | 120 | 22.165.660 |
| Con noviembre | 150 | 26.768.830 |

## Archivos del repositorio
| Archivo | Contenido |
|---|---|
| `Andes_Sur_Tema3.pbix` | Informe de Power BI |
| `ventas_2026_07.csv` a `ventas_2026_11.csv` | Datos mensuales (julio a noviembre 2026) |
| `01_...png` a `04_...png` | Pantallazos del proceso |

## Cómo usarlo
1. Descarga el `.pbix` y los CSV, y guárdalos juntos en una carpeta.
2. Abre `Andes_Sur_Tema3.pbix` en Power BI Desktop.
3. Inicio › Transformar datos › Editar parámetros: escribe la ruta de tu carpeta con los CSV (sin comillas).
4. Presiona **Actualizar**.

> Las consultas auxiliares (`Archivo de ejemplo`, `Transformar archivo`) guardan la ruta original de los archivos. Si cambias la carpeta de lugar, también hay que corregirlas.

## Error de ruta (DataSource.NotFound)
Cuando la carpeta no existe en la ruta indicada, Power BI muestra `DataSource.NotFound`. El mensaje dice qué ruta buscó. Se corrige en un solo lugar, el parámetro.

![Error de ruta](04_error_datasource_notfound.png)

## Aprendizajes
- Un error `DataSource.NotFound` casi siempre es una ruta que cambió.
- Un parámetro permite corregir la ruta sin abrir las consultas.
- La actualización programada en el servicio Power BI con archivos locales requiere una puerta de enlace (gateway).

## Herramientas
Power BI Desktop · Power Query · Power BI Service

_Datos ficticios con fines didácticos. Proyecto del Diplomado en Gestión Estratégica con Power BI (PUCV)._
