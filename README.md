# Científica Inca S.A.C. · Plataforma de Análisis de Ventas

Aplicación web de una sola página (`index.html`, todo incluido) para seguir las ventas por año, por vendedor y de la empresa.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La plataforma completa (HTML + CSS + JS). Ya trae pre-cargados los datos 2025 y 2026. |
| `.nojekyll` | Archivo vacío para que GitHub Pages sirva el HTML sin procesarlo. |
| `data/backup.json` | Backup inicial con los datos 2025 y 2026 (mismo formato que "Exportar JSON"). |
| `README.md` | Este archivo. |

## CÓMO USAR LA PLATAFORMA

- Abrí la URL de GitHub Pages desde cualquier navegador.
- Los datos se guardan automáticamente en el navegador (localStorage) cada vez que editás una celda. El botón **Guardar** de cada vista fuerza el guardado y lo confirma.
- Usá **Exportar JSON** al terminar cada sesión para hacer backup.
- Guardá ese JSON en Google Drive o en este mismo repositorio (reemplazando `data/backup.json`).
- En otra computadora: abrí la URL y usá **Importar JSON** para restaurar los datos.
- **Vendedores:** con **+ Agregar vendedor** (menú lateral) se suma uno nuevo; en la vista de cada vendedor están **Renombrar** y **Eliminar**. Todo vendedor se suma automáticamente al Consolidado y al Dashboard.
- **Gráficas propias:** en el Dashboard, **+ Agregar gráfica** permite cruzar indicadores (ventas, clientes, líneas, % de realización) por mes, vendedor, año o indicador, con vista previa y plantillas. **⚙ Bloques** oculta o muestra los bloques fijos. Cada gráfica se mueve arrastrándola desde **⠿** y cambia de tamaño con **¼ ½ ¾ 1** (aparecen al pasar el mouse).
- El JSON exportado incluye datos, lista de vendedores y gráficas del dashboard.

> Importante: localStorage es propio de cada navegador y computadora. Si borrás los datos de navegación, se pierden los cambios que no hayas exportado.

## CÓMO ACTIVAR GITHUB PAGES (una sola vez)

1. Subí todos estos archivos a un repositorio en github.com.
2. Ir a **Settings → Pages**.
3. Source: **Deploy from a branch**.
4. Branch: **main → /(root) → Save**.
5. En 2-3 minutos tu plataforma queda en: `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`

## CÓMO ACTUALIZAR DATOS DESDE EXCEL

- Elegí el año en la barra lateral y usá el botón **Importar Excel** en el header.
- El archivo debe tener el mismo formato que el Excel original de Científica Inca:
  - Hoja **"Consolidad General"**: objetivo de la empresa (fila con "OBJETIVO" o "META") y, opcionalmente, filas por vendedor.
  - Hojas **"Reporte Jonny"**, **"Reporte Mafer"**, **"Reporte Georgette"**, **"Reporte Gerencia"**: detalle de cada vendedor.
  - Las columnas de meses se detectan por su encabezado (Ene/Enero … Dic/Diciembre) y las filas por su nombre (por ejemplo "VENTAS REALES", "VENTAS POR CLIENTES FIJOS", "VENTAS TOXICOLÓGICAS", "CLIENTES NUEVOS").
- Revisá el modal de confirmación antes de confirmar la importación: muestra cuántas filas se reconocieron en cada hoja, los totales y las filas que no se pudieron reconocer.
- Solo se sobrescriben las filas reconocidas; el resto de los datos del año se conserva.

## Notas sobre los datos pre-cargados

- **2025** es de solo lectura en pantalla. Tiene los datos mes a mes de la empresa completa tomados de "CONSOLIDADO DE VENTAS 2025.xlsx" (no hay detalle por vendedor). Se ven en Consolidado General.
- **2026** es editable. Todos los valores mes a mes de cada vendedor (ventas, cantidades de clientes, líneas de producto, Lima/Provincia, sectores y cierres de clientes grandes) se tomaron de "ANALISIS DE VENTA POR VENDEDOR 2026.xlsx".
- Se agregaron las filas **Ventas Estado** y **Clientes Estado** a la tabla de cada vendedor para el sector Estado (Georgette).
- Si un navegador ya tenía datos guardados de la versión anterior, al abrir la plataforma se actualizan solos: se reemplazan las filas que nadie había editado y se conservan las ediciones.
- **2027** arranca vacío. Con **+ Año** se pueden agregar años siguientes.
- Los totales de la empresa (Dashboard y Consolidado) se calculan sumando los 4 vendedores. El **objetivo de la empresa** es independiente y se edita en el Consolidado General.
