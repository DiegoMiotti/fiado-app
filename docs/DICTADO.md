# Cuenta por audio original e IA

Fiado permite leer cuentas por foto o dictarlas con **Grabar audio**. El micrófono graba un archivo AAC en contenedor MP4 (`audio/mp4`): se envían sus bytes originales al backend, sin reconocimiento de voz ni interpretación local.

1. Verificá el estado del audio en el backend según los pasos de abajo y configurá la conexión y el token del teléfono en la app.
2. Tocá **Grabar audio**, permití el acceso al micrófono y tocá **Grabar**.
3. Dictá una cuenta ficticia. Por ejemplo, «Leo me debe 4000 de la cerveza más 300 de las salchichas».
4. Tocá **Detener** y después **Usar audio**. La solicitud consume cuota de lectura.
5. Verificá que se muestren dos cargos, de $4.000 y $300, con un total de $4.300. Si querés seguir hasta WhatsApp, revisá la cuenta, corregí si hace falta y elegí un contacto de prueba.
6. Comprobá el mensaje antes de abrir WhatsApp. El envío se confirma allí.

La lectura del audio reemplaza la cuenta cuando el backend devuelve una respuesta válida; conserva la foto, si había una, como referencia. Foto y audio se consultan por separado: la foto no se envía junto al audio en la misma solicitud. Cancelar el diálogo no modifica la cuenta. Si falla la consulta, la cuenta anterior se conserva y se puede reintentar explícitamente. El audio no se adjunta al mensaje de WhatsApp.

El mensaje usa el formato de Complicados con detalle al lado de cada importe:

```text
+      $ 4.000  cerveza
+      $   300  salchichas
--------------
TOTAL  $ 4.300
```

## Contrato y backend

`POST /api/v1/readings`, con el mismo Bearer token que las fotos:

```json
{"audio":{"mimeType":"audio/mp4","base64":"ARCHIVO_ORIGINAL_EN_BASE64"},"clients":[]}
```

La respuesta mantiene el esquema de lecturas existente: `clientes[].operaciones[]`, con `importe`, `detalle`, `tipo`, indicadores de revisión y total calculado por el servidor. La app no calcula movimientos a partir de una transcripción: solamente valida y suma los movimientos recibidos.

El soporte para audio M4A está integrado en `master` de [Fiado Backend](https://github.com/DiegoMiotti/fiado-backend/pull/3).

El audio se envía directamente a la API nativa de Gemini con `inlineData`, siguiendo la [documentación de entrada de audio](https://ai.google.dev/gemini-api/docs/generate-content/audio). Configurar en el servidor:

- `AUDIO_API_KEY`: clave de Gemini, guardada únicamente en el servidor.
- `AUDIO_MODEL`: identificador de un modelo disponible en esa cuenta con entrada de audio y salida JSON.

El proveedor de fotos/texto conserva su configuración `AI_*`. El audio usa la misma autenticación, cuotas, validación de resultados y cálculo exacto del backend. Si falta configuración de audio, devuelve `503 AUDIO_NOT_CONFIGURED` antes de reservar cuota.

Si la configuración de fotos ya apunta al dominio oficial `generativelanguage.googleapis.com`, el backend reutiliza `AI_API_KEY` y `AI_MODEL` cuando no se especifican las variables `AUDIO_*`, siempre que el modelo también acepte audio. No reutiliza claves de otros proveedores.

## Verificar el backend desplegado

1. Consultá `GET /api/health` en la misma URL configurada en la app.
2. Confirmá que `capabilities.audio` y `audio_configured` sean `true`. Si la capacidad está ausente, revisá qué versión se desplegó. Si el audio figura sin configurar, revisá las variables de Gemini en el servidor y redesplegá si las cambiaste.
3. Hacé el dictado de prueba desde el teléfono. El chequeo de salud solo informa que la configuración está presente. El dictado comprueba la llamada a Gemini y permite revisar la extracción.

Más detalles en la [guía de audio de Fiado Backend](https://github.com/DiegoMiotti/fiado-backend/blob/master/docs/AUDIO.md).

## Límites y comprobación

Máximo 60 segundos por grabación, 2.000.000 bytes de audio y 4.000.000 bytes de cuerpo HTTP. El archivo temporal se elimina al preparar el audio o cerrar el diálogo. Al salir de la app o girar la pantalla durante la grabación, se descarta la toma y se libera el micrófono. Una consulta ya enviada mantiene su audio en memoria para permitir un reintento; cancelar la cuenta lo descarta. No hay historial ni reintentos automáticos.

Las pruebas usan respuestas y archivos simulados sin consumir IA. Cubren envío de bytes originales, detalles junto al precio, suma 4.300, errores, límites, cancelación, configuración ausente y conservación de la foto. La grabación real y la respuesta del modelo quedan pendientes de probar en teléfono con el backend configurado.

Verificaciones locales: 52 pruebas unitarias de Android, lint y compilación del APK y de las pruebas instrumentadas; 22 pruebas del backend y comprobación de sintaxis. No se ejecutaron pruebas instrumentadas en teléfono.
