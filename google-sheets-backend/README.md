# Backend Google Sheets

Este backend usa Google Apps Script como puente entre la web estática y una hoja de Google Sheets.

## Qué guarda

Cada presupuesto se guarda como una fila con estas columnas:
- `id`
- `source`
- `createdAt`
- `fechaPresupuesto`
- `comitente`
- `trabajo`
- `ubicacion`
- `moneda`
- `total`
- `approved`

## Cómo configurarlo

1. Creá una Google Sheet nueva (por ejemplo "Presupuestos Agrimensor YA").
2. En la hoja: **Extensiones → Apps Script**.
3. Borrá lo que haya y pegá el contenido de [Code.gs](Code.gs). Guardá.
4. **Implementar → Nueva implementación → Aplicación web**:
   - Ejecutar como: **Yo**
   - Quién tiene acceso: **Cualquier usuario**
5. Autorizá los permisos y copiá la URL que termina en `/exec`.
6. Pegala en `window.PRESUPUESTOS_BACKEND_URL` dentro de `index.html`.

La pestaña `Presupuestos` se crea sola. `ACCESS_KEY` en Code.gs tiene que coincidir con la contraseña de la web.
Si cambiás Code.gs después, hay que hacer **Implementar → Gestionar implementaciones → Editar → Nueva versión** para que tome los cambios.

## Cómo conectar la web

En [app.js](../app.js) definí la URL del backend antes de cargar el script:

```html
<script>
  window.PRESUPUESTOS_BACKEND_URL = "https://script.google.com/macros/s/TU_DEPLOYMENT_ID/exec";
</script>
```

Si no está definida, la web sigue usando `localStorage` como respaldo local.

## Importante

La conexión usa JSONP por `GET` para evitar el bloqueo CORS de Apps Script desde una web estática.
