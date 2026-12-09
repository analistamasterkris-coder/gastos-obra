# Gastos de Obra — app para celular

App web que se instala en el celular (Android o iPhone) como una app normal. **No usa servicios pagados**: la lectura de la foto (OCR) se hace dentro del mismo celular con Tesseract (software libre).

## Qué hace
1. **Capturar**: tomas una foto de la factura y la app lee fecha, N° factura, RUT y nombre del proveedor, monto neto, IVA, total y los productos (un producto por línea, con su cantidad: «12 x Saco cemento 25 kg»). Tú revisas y corriges antes de guardar.
   - **Medio de pago** (primer campo, obligatorio): Débito, CMR o Efectivo. Si la factura lo trae impreso, se marca solo.
2. **Asignar** cada factura a un **proyecto** y **centro de costo**. Una factura se puede **dividir** entre varios proyectos o centros de costo (ej.: $445.000 a Estructura y $135.000 a Terminaciones).
3. **Facturas**: lista con buscador y filtro por periodo y proyecto. Toca una factura para editarla o eliminarla.
4. **Exportar a Excel** (7 hojas): Facturas, Productos (una fila por producto), Imputaciones (una fila por proyecto/centro), Resumen por proyecto, Proyecto x Centro de costo, Resumen mensual y Por medio de pago.
5. **Dashboard**: gasto por proyecto (toca uno para ver sus centros de costo), por centro de costo, por mes, por medio de pago y por proveedor. Puedes filtrar por periodo y ver montos netos o con IVA.
6. **Proyectos**: agregar, renombrar u ocultar proyectos y centros de costo. Respaldo y restauración de datos.

La app recuerda a cada proveedor por su RUT: la próxima vez completa el nombre y sugiere el mismo proyecto y centro de costo.

## Cómo ponerla en tu celular (gratis)
La app necesita estar publicada en una dirección web (https) para abrirla desde el celular. Opción recomendada, **GitHub Pages** (gratis y permanente):

1. Crea una cuenta gratuita en github.com.
2. Crea un repositorio nuevo (por ejemplo `gastos-obra`), público.
3. Usa "Add file → Upload files" y sube los 4 archivos de esta carpeta: `index.html`, `manifest.json`, `sw.js`, `icon.svg`.
4. Ve a Settings → Pages → en "Branch" elige `main` y guarda.
5. En 1–2 minutos tendrás tu dirección: `https://TU-USUARIO.github.io/gastos-obra/`.
6. Ábrela en el celular:
   - **Android (Chrome)**: menú ⋮ → "Agregar a pantalla principal" / "Instalar app".
   - **iPhone (Safari)**: botón Compartir → "Agregar a inicio".

Alternativa: **Netlify Drop** (app.netlify.com/drop) — arrastras la carpeta y te da una dirección al instante (pide crear una cuenta gratuita para que no se borre).

## Importante
- **Primera lectura**: descarga el idioma español (~10 MB) una sola vez; requiere internet. Después es más rápido.
- **Los datos quedan guardados en el celular** (no en la nube). Usa "Descargar respaldo" en la pestaña Proyectos de vez en cuando, y "Restaurar respaldo" para pasarlos a otro celular.
- **Revisa siempre los datos leídos**: la lectura automática funciona bien con fotos nítidas, pero puede equivocarse con fotos borrosas, arrugadas o con poca luz. Si la foto salió girada usa "↻ Girar y volver a leer".
- La app avisa si el RUT no es válido, si Neto + IVA no cuadra con el total y si una factura (mismo RUT y N°) ya fue ingresada.
