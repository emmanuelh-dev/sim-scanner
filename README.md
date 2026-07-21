# sim-scanner

Escáner de códigos de barras de SIMs (ICCID) con la cámara, directo en el navegador.

- Un solo archivo, sin dependencias externas (motor de escaneo [ZXing](https://github.com/zxing-js/library) embebido).
- Solo lee códigos numéricos (Code128 / ITF) y valida que parezcan un ICCID (15–22 dígitos).
- Doble confirmación por lectura para evitar falsos positivos.
- Lista con copiar individual / copiar todas, contador y log de lecturas en vivo.

## Uso
Ábrelo en un navegador con cámara (requiere HTTPS o `localhost`). Presiona **Iniciar cámara** y apunta al código de barras de la SIM.

## Deploy
Sitio estático: cualquier host sirve. En Vercel, importar el repo y desplegar sin configuración.
