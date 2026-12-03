# Fiado · Del cuaderno a WhatsApp

Mi papá vende fiado. Cuando llega el momento de cobrar, vuelve al cuaderno, suma lo que se llevó cada cliente, descuenta lo que ya pagó y escribe el detalle por WhatsApp. Hice **Fiado** para que pueda seguir anotando como siempre y ahorrarse la segunda transcripción.

Con una foto del cuaderno o un audio de hasta un minuto, la app arma una cuenta editable. Mi papá revisa los movimientos, elige a quién cobrarle y abre WhatsApp con el mensaje listo. Él decide cuándo enviarlo.

**Android nativo** · Kotlin · Jetpack Compose · Material 3 · Coroutines y StateFlow

## Una cuenta de $11.200, de principio a fin

| Así se revisa la cuenta | Así queda el mensaje |
| :--- | :--- |
| <img src="docs/screenshots/fiado-revision.png" width="360" alt="Cuenta de Leo con saldo anterior de $10.000, mercadería por $3.200 y un pago de $2.000. El total es $11.200."> | <img src="docs/screenshots/fiado-mensaje.png" width="360" alt="Mensaje para Leonardo con los tres movimientos, el total de $11.200 y el botón para abrir WhatsApp."> |

<details>
<summary>Ver cómo se carga una cuenta por foto o por voz</summary>

| Cámara o galería | Dictado de hasta un minuto |
| :--- | :--- |
| <img src="docs/screenshots/fiado-inicio.png" width="360" alt="Pantalla inicial con las opciones Sacar foto, Elegir foto y Grabar audio."> | <img src="docs/screenshots/fiado-audio.png" width="300" alt="Diálogo Grabar cuenta antes de iniciar la grabación."> |

</details>

Capturas de Fiado en un Motorola Edge 50 Fusion con Android 16. La cuenta y el contacto son ficticios. La prueba simula la respuesta del servicio de lectura.

## Qué pasa cuando la lectura se equivoca

Supongamos que en el cuaderno figuran **$10.000 de saldo**, **$3.200 de mercadería** y **$2.000 de pago**. El cliente debe **$11.200**. Si el servicio interpreta bien los tres renglones pero devuelve un total de $15.200, Fiado detecta la diferencia antes de preparar el mensaje. Si interpreta mal un renglón y la suma igual cierra, la persona puede comparar el detalle con la foto y corregirlo.

| Decisión | Cómo funciona en el código |
| --- | --- |
| Calcular el cobro en el teléfono | Kotlin recalcula saldo + cargos − pagos con `BigDecimal`. Si falta el total del servidor o difiere del local, la app pide revisar y guardar la cuenta. También comprueba que haya un solo saldo anterior como máximo y que el total sea positivo. [Reglas de cobro](app/src/main/java/ar/com/fiado/readings/AutomaticMessageRules.kt) |
| Mantener cada cuenta ligada a su destinatario | Si una foto contiene varios clientes, hay que elegir uno. Cambiar de cuenta limpia el contacto anterior. Una corrección guardada solo vale para el cliente revisado. [Pruebas de selección y corrección](app/src/test/java/ar/com/fiado/ReadingViewModelTest.kt) |
| Darle una salida a una lectura fallida | Se puede completar la cuenta mirando la foto. El editor trabaja sobre una copia y recalcula en el teléfono. Descartar los cambios recupera el borrador anterior y guardarlos evita pagar otra consulta. [Flujo de revisión](docs/FLUJO_AUTOMATICO.md) |

## Cómo se prueba

Una prueba del `ReadingViewModel` deja una respuesta del servidor pendiente y pide la lectura dos veces. Comprueba que salga una sola solicitud. Después cancela la operación y libera la respuesta pendiente para verificar que esa cuenta no reaparezca en pantalla. El servicio simulado permite reproducir ese orden de eventos en una prueba unitaria. [Ver la prueba](app/src/test/java/ar/com/fiado/ReadingViewModelTest.kt)

Las pruebas de interfaz corren en una copia con su propio identificador de Android. Así, al terminar, el ejecutor puede desinstalarla sin tocar la app que se usa en el negocio ni sus credenciales. [Configuración de Gradle](app/build.gradle.kts) · [Registro de validación en dispositivo](VALIDACION.md)

## Compilar y probar

Esta rama contiene **Fiado 0.3.0-rc1** y requiere **Android 12 o posterior**. Para usar la lectura asistida, configurá la URL HTTPS y el token en **Conexión del backend**. El token se guarda cifrado con una clave de Android Keystore. La opción de audio requiere que el servidor admita ese tipo de entrada. La selección de contactos está orientada a celulares argentinos del área 11.

Con JDK 17 y Android SDK 36, ejecutá desde PowerShell:

```powershell
.\gradlew.bat testDebugUnitTest lintDebug assembleDebug
```

El APK de depuración se genera en `app/build/outputs/apk/debug/app-debug.apk`.

[Configuración del entorno](docs/DESARROLLO.md#preparar-el-entorno) · [Flujo por foto](docs/FLUJO_AUTOMATICO.md) · [Contrato y configuración de audio](docs/DICTADO.md)
