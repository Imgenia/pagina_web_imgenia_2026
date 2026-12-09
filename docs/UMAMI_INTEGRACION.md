# Integración de Umami en la web IMGENIA

## Configuración en producción

- Web: `https://imgenia.es`
- Umami: `https://web-imgenia-umami.mxqsnn.easypanel.host`
- Website ID: `9ac65e6b-926d-46bd-bc02-f2d149448605`
- EasyPanel: proyecto `web_imgenia`, servicio `umami`, puerto interno HTTP `3000`.

`index.html` carga directamente el script de Umami. Esta integración no necesita variables de entorno para activarse. El componente `src/components/UmamiAnalytics.tsx` conserva la integración mediante variables de Vite y evita insertar otro script con el mismo Website ID.

El Website ID identifica las estadísticas existentes. No se debe cambiar ni crear otro sitio para resolver un problema de dominio o certificado.

## Cambio de servidor del 9 de diciembre de 2026

La web apuntaba al dominio antiguo `web-imgenia-umami.i7rmns.easypanel.host`, que resolvía a `31.97.199.217` y presentaba un certificado HTTPS no válido.

El dominio configurado en EasyPanel es `web-imgenia-umami.mxqsnn.easypanel.host`, que resuelve a `46.202.130.20`. Su endpoint `/script.js` responde con HTTP 200 y un certificado aceptado por el navegador. La corrección actualiza el dominio del script y conserva el Website ID.

## Despliegue

1. Publicar los cambios de `index.html` en la rama `master` del repositorio.
2. En EasyPanel, abrir el servicio `web_imgenia` del proyecto `web_imgenia` y desplegar la versión actualizada si el despliegue no se inicia automáticamente.
3. Comprobar que la página publicada contiene el dominio actual de Umami.
4. Abrir la web, navegar a otra página y comprobar la recepción de las visitas en Umami.

No hace falta reiniciar la base de datos ni recrear el servicio de Umami para cambiar el dominio del script.

## Variables de entorno opcionales

`.env.example` conserva los valores de la integración de Vite:

```env
VITE_UMAMI_URL=https://web-imgenia-umami.mxqsnn.easypanel.host
VITE_UMAMI_WEBSITE_ID=9ac65e6b-926d-46bd-bc02-f2d149448605
```

Las variables `VITE_*` se incorporan durante la compilación. Cambiarlas solo en el entorno de ejecución del contenedor nginx no modifica una web ya compilada. En producción, el script explícito de `index.html` es el punto de configuración principal.

## Comprobaciones

- El dominio de Umami abre por HTTPS sin advertencias de certificado.
- `/script.js` devuelve JavaScript con HTTP 200.
- La web publicada usa el mismo dominio y Website ID que este documento.
- Las herramientas de red del navegador muestran el script y el envío de visitas a `/api/send` sin errores.
- El panel de Umami muestra la visita de prueba y sus páginas.

Si falla el certificado, revisar primero que el dominio del script coincide con el dominio configurado en EasyPanel y que su DNS apunta al servidor correcto. No desactivar la validación TLS ni cambiar el script a HTTP.
