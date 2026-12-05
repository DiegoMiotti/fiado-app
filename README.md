<div align="center">

# Fiado · Cliente Android

**Digitalización de cuentas corrientes manuscritas o dictadas por voz con validación determinística local y salida a WhatsApp**

[![Kotlin](https://img.shields.io/badge/Kotlin-2.1.20-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Android](https://img.shields.io/badge/Android-12%2B%20API%2031--36-3DDC84?logo=android&logoColor=white)](app/build.gradle.kts)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)](app/src/main/java/ar/com/fiado/readings/ReadingPanel.kt)
[![Version](https://img.shields.io/badge/Versi%C3%B3n-0.3.0--rc1-186048)](docs/VERSION_CANDIDATA.md)
[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Backend](https://img.shields.io/badge/Backend-fiado--backend-111827?logo=github)](https://github.com/DiegoMiotti/fiado-backend)

[Arquitectura](#arquitectura-y-flujo-de-datos) · [Decisiones técnicas](#decisiones-t%C3%A9cnicas-y-trade-offs) · [Seguridad y contrato API](#seguridad-y-contrato-con-el-backend) · [Flujo en pantalla](#flujo-en-pantalla) · [Compilar y probar](#entorno-local-compilaci%C3%B3n-y-pruebas)

</div>

---

> **Ecosistema del sistema:** Este repositorio (`ar.com.fiado`) contiene exclusivamente el **cliente Android nativo**. El servicio HTTP (`POST /api/v1/readings`), la gestión de cuotas en Redis y la integración con proveedores de IA residen en **[DiegoMiotti/fiado-backend](https://github.com/DiegoMiotti/fiado-backend)**. El soporte para audio M4A está integrado en `master` del backend.

## El problema real y el enfoque

En comercios de cercanía que trabajan con cuenta corriente ("fiado"), cobrar implica volver al cuaderno, sumar saldos y mercadería, descontar pagos y redactar cada detalle por WhatsApp. **Fiado** elimina la segunda transcripción sin reemplazar el cuaderno ni delegar el cálculo financiero a un LLM.

El diseño parte de una premisa operativa estricta: **la IA solo extrae estructura; nunca decide cuánto se cobra ni envía mensajes por su cuenta.**

- **Cálculo determinístico en cliente:** El servidor devuelve movimientos tipados y un total calculado; la app recalcula `Saldo + Cargos − Pagos` con `BigDecimal` y bloquea WhatsApp ante cualquier inconsistencia o importe inválido.
- **Protección de cuota y costo:** Las consultas al backend consumen cuota compartida por intento. El cliente aplica exclusión de solicitudes concurrentes y **cero reintentos automáticos** en errores o timeouts.
- **Privacidad por diseño:** No pide `READ_CONTACTS` ni acceso amplio a almacenamiento. El payload enviado al servidor manda `"clients": []` sin nombres ni teléfonos reales de la agenda.

---

## Arquitectura y flujo de datos

```mermaid
flowchart TD
    subgraph UI["Capa UI · Jetpack Compose / Material 3"]
        MA["MainActivity"] --> RP["ReadingPanel"]
        RP --> AD["AudioDialog"]
        RP --> CD["CorrectionDialog"]
        RP --> CFG["ConnectionDialog (FLAG_SECURE)"]
    end

    subgraph State["Estado y Concurrencia"]
        VM["ReadingViewModel\nStateFlow + Job cancelable + session generation"]
        RP <--> VM
        AD -->|"ByteArray AAC/MP4 (máx. 2 MB)"| VM
        CD -->|Copia aislada| VM
        CFG -->|HTTPS Origin + Bearer Token| VM
    end

    subgraph Media["Captura y Limpieza Local"]
        CAM["CameraPhotos\nFileProvider + limpieza en finally"]
        PP["AndroidPhotoPreparer\nEXIF + max 2400px + JPEG <= 2.8 MB"]
        AR["AudioRecording\nMediaRecorder 60s AAC/MP4"]
        CAM --> PP
        AD --> AR
    end

    subgraph Domain["Dominio Determinístico (Sin IA)"]
        AMR["AutomaticMessageRules & ReviewRules\nBigDecimal + control vs serverTotal"]
        MR["MessageRules + libphonenumber\nNormalización +54 9 11 y wa.me"]
        AMR --> MR
    end

    subgraph SecNet["Seguridad y Red"]
        KCS["KeystoreConnectionStore\nAES/GCM + Android Keystore + AtomicFile"]
        GW["HttpReadingGateway\nPOST sin redirects ni reintentos (65s timeout)"]
        RJ["ReadingJson\nContrato estricto y mapeo de errores"]
        GW --> RJ
    end

    subgraph External["Sistemas Externos"]
        BE["fiado-backend (Vercel / Redis / LLM)\nPOST /api/v1/readings"]
        CONT["Android Contacts\nIntent.ACTION_PICK"]
        WA["WhatsApp / WA Business\nConfirmación manual"]
    end

    VM --> PP
    VM --> KCS
    VM --> GW
    VM --> AMR
    GW <-->|HTTPS + Bearer Token| BE
    RP <-->|Solo contacto elegido| CONT
    MA -->|https://wa.me/...| WA
```

### Mapa de módulos principales

| Componente | Responsabilidad | Código |
|---|---|---|
| Orquestación de estado | Exclusión de requests duplicados, timeout `65s`, cancelación de socket y control de sesión por `generation` | [`ReadingViewModel.kt`](app/src/main/java/ar/com/fiado/readings/ReadingViewModel.kt) |
| Cliente HTTP acotado | `POST` sin redirects, `setFixedLengthStreamingMode`, cancelación cooperativa y lectura limitada a `2 MB` | [`ReadingBackend.kt`](app/src/main/java/ar/com/fiado/readings/ReadingBackend.kt) |
| Contrato JSON y errores | Validación de esquema estricto (`ARS`, `pesos_enteros`) y mapeo de códigos de error de dominio | [`ReadingJson.kt`](app/src/main/java/ar/com/fiado/readings/ReadingJson.kt) |
| Almacenamiento cifrado | URL + token cifrados con AES/GCM en `AndroidKeyStore` y escritura atómica en `noBackupFilesDir` | [`ConnectionStore.kt`](app/src/main/java/ar/com/fiado/readings/ConnectionStore.kt) |
| Reglas de cobro y sanitización | Recálculo `BigDecimal`, bloqueo de discrepancias, control de saldo único y escape de backticks | [`AutomaticMessageRules.kt`](app/src/main/java/ar/com/fiado/readings/AutomaticMessageRules.kt) |
| Normalización telefónica | Parseo y validación AMBA (`+54 9 11`) con `libphonenumber` y armado de URL `wa.me` | [`MessageRules.kt`](app/src/main/java/ar/com/fiado/MessageRules.kt) |
| Preparación multimedia | Rotación EXIF, downscale a `2400 px`, compresión JPEG iterativa y grabación AAC/MP4 `60s` con borrado de temporales | [`PhotoPreparer.kt`](app/src/main/java/ar/com/fiado/readings/PhotoPreparer.kt) · [`AudioRecording.kt`](app/src/main/java/ar/com/fiado/readings/AudioRecording.kt) |

---

## Decisiones técnicas y trade-offs

| Decisión | Cómo funciona | Por qué se eligió así |
|---|---|---|
| **Cero confianza en la suma del servidor** | `AutomaticMessageRules.problem()` compara `ReviewRules.total(client)` (`BigDecimal`) contra `serverTotal`. Si falta o difiere, bloquea WhatsApp. | Los modelos de visión/audio pueden transcribir bien los renglones y sumar mal (o devolver `null`). Corregir en [`CorrectionDialog`](app/src/main/java/ar/com/fiado/readings/ReadingPanel.kt#L214) trabaja sobre una copia aislada y evita pagar otra consulta al backend. |
| **Sin reintentos automáticos en red** | `HttpReadingGateway` falla rápido tras `65_000 ms` (`withTimeout` + `HttpURLConnection`) y deja la decisión al botón **Reintentar**. | El backend descuenta cuota en Redis apenas inicia la consulta al proveedor de IA. Reintentar en segundo plano ante latencia alta duplicaría consumo y costos sin control del usuario. |
| **Lectura de stream acotada contra OOM** | [`readBackendResponse()`](app/src/main/java/ar/com/fiado/readings/ReadingBackend.kt#L72-L81) lee como máximo `2_000_001` bytes y corta la lectura si se supera el umbral de `2 MB`. | Evita que una respuesta anómala o truncada/maliciosa sature el heap de la app antes de validar el JSON. Verificado en [`BackendResponseTest`](app/src/test/java/ar/com/fiado/BackendResponseTest.kt). |
| **Token monotónico `generation` en ViewModel** | Cada nueva lectura, cambio de cliente seleccionado, edición guardada o cancelación incrementa `generation`. | Previene race conditions si el selector de contactos devuelve un resultado tardío perteneciente a una cuenta o foto anterior (`ReadingViewModel.contact(session, ...)`). |
| **Sanitización de texto IA para WhatsApp** | `movement.detail` reemplaza `` [\s`]+ `` por espacio antes de armar el bloque monoespaciado (```` ``` ````). | Impide que un detalle dictado o devuelto por el modelo con acentos graves rompa el formato de la tabla en WhatsApp. |
| **Restricción explícita a `+54 9 11`** | [`MessageRules.internationalPhone()`](app/src/main/java/ar/com/fiado/MessageRules.kt#L75-L99) acepta variantes locales (`15`, `011`, `1115`, 8 dígitos) y rechaza otros códigos de área. | En una prueba piloto en Buenos Aires, es más seguro rechazar un prefijo desconocido que truncar dígitos y enviar un cobro a un destinatario equivocado. |

---

## Flujo en pantalla

Capturas reales en **Motorola Edge 50 Fusion (Android 16)** con cuenta y contacto ficticios (respuesta del servicio simulada):

| 1. Entrada (Foto o Voz) | 2. Dictado AAC/MP4 | 3. Revisión y cálculo local | 4. Salida a WhatsApp |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/fiado-inicio.png" width="205" alt="Pantalla inicial: Sacar foto, Elegir foto, Grabar audio y Conexión"> | <img src="docs/screenshots/fiado-audio.png" width="205" alt="Diálogo Grabar cuenta con límite de 60 segundos"> | <img src="docs/screenshots/fiado-revision.png" width="205" alt="Detalle con Saldo anterior $10.000, Cargo $3.200 y Pago $2.000 = $11.200"> | <img src="docs/screenshots/fiado-mensaje.png" width="205" alt="Mensaje formateado para WhatsApp con botón de confirmación"> |

<details>
<summary>Evidencia visual del guardrail anti-alucinación y el editor de corrección manual</summary>

| Bloqueo por discrepancia (`serverTotal` ≠ `BigDecimal`) | Editor aislado (`Corregir cuenta`) |
| :---: | :---: |
| <img src="docs/screenshots/fiado-guardrail.png" width="240" alt="Bloqueo cuando el total del backend difiere del cálculo local"> | <img src="docs/screenshots/fiado-correccion.png" width="240" alt="Editor aislado para corregir movimientos sin repetir consulta al backend"> |

- Si el backend devuelve un `total_calculado` nulo o distinto al recálculo local (`$15.200` vs `$11.200`), la app bloquea el contacto y el botón **Confirmar y abrir WhatsApp**.
- **Corregir cuenta** (o **Completar a mano**) opera sobre una copia temporal (`ReadingCorrection`): **Cancelar** conserva el borrador previo intacto; **Guardar** habilita el total recalculado únicamente para ese cliente y esa captura (`correctedClients`) sin consumir otra llamada a la IA.
- Si la foto contiene múltiples clientes, se exige selección explícita (`selectedExplicitly`) y cambiar de bloque limpia el contacto anterior.

</details>

---

## Seguridad y contrato con el backend

### Manejo de credenciales y datos sensibles
- **Cifrado en reposo:** [`KeystoreConnectionStore`](app/src/main/java/ar/com/fiado/readings/ConnectionStore.kt) guarda URL y token en `noBackupFilesDir/reading-connection` mediante `AtomicFile`, cifrados con **`AES/GCM/NoPadding`** (IV de 12 bytes + tag de 128 bits) usando una clave no exportable en **Android Keystore** (`fiado.reading.connection.v1`).
- **Superficie de exposición reducida:** `android:allowBackup="false"` en el manifiesto, exclusión total en [`data_extraction_rules.xml`](app/src/main/res/xml/data_extraction_rules.xml), `SecureFlagPolicy.SecureOn` en `ConnectionDialog` (bloquea capturas/grabación de pantalla) y `Connection.toString()` con token redactado.
- **Anti-exfiltración por cambio de host:** [`backendUrl()`](app/src/main/java/ar/com/fiado/readings/ConnectionStore.kt#L25-L32) solo acepta origen `https://` sin `userinfo`, path, query ni fragment. Cambiar la URL obliga a ingresar un token nuevo para no enviar el Bearer token actual a otro servidor.
- **Sin redirecciones HTTP ni leaks en memoria:** `instanceFollowRedirects = false` en `HttpURLConnection`; el token nunca pasa por `SavedStateHandle` ni `BuildConfig`; fotos de cámara y grabaciones `.m4a` temporales se eliminan en `finally` al finalizar la preparación (con limpieza de huérfanos > 24h).

### Contrato HTTP (`POST /api/v1/readings`)

<details>
<summary>Ver payloads, límites de tamaño y mapeo de errores</summary>

**Límites aplicados antes de enviar (`ReadingJson.kt`):**
- Imagen JPEG: `<= 2.800.000` bytes (máximo `2400 px` de lado mayor, orientación EXIF aplicada).
- Audio AAC/MP4 (`audio/mp4`): `<= 60` segundos, `96 kbps`, `<= 2.000.000` bytes.
- Cuerpo JSON total: `<= 4.000.000` bytes (`clients` siempre `[]`).

**Request (ejemplo foto o audio):**
```json
{
  "image": { "mimeType": "image/jpeg", "base64": "<BASE64_SIN_SALTOS>" },
  "clients": []
}
```
```json
{
  "audio": { "mimeType": "audio/mp4", "base64": "<BASE64_SIN_SALTOS>" },
  "clients": []
}
```

**Response validado por [`ReadingJson.parse()`](app/src/main/java/ar/com/fiado/readings/ReadingJson.kt#L29-L54):**
```json
{
  "request_id": "req_123",
  "moneda": "ARS",
  "unidad": "pesos_enteros",
  "requiere_confirmacion": true,
  "clientes": [
    {
      "cliente": "Leo",
      "cliente_requiere_revision": false,
      "coincidencia": { "estado": "coincidencia_exacta", "candidatos": [] },
      "operaciones": [
        { "tipo": "saldo_anterior", "referencia": null, "detalle": null, "importe": 10000, "requiere_revision": false },
        { "tipo": "cargo", "referencia": null, "detalle": "Mercadería", "importe": 3200, "requiere_revision": false },
        { "tipo": "pago", "referencia": null, "detalle": null, "importe": 2000, "requiere_revision": false }
      ],
      "total_calculado": 11200,
      "requiere_revision": false,
      "advertencias": []
    }
  ],
  "advertencias": []
}
```

**Códigos de error manejados en UI (`ReadingJson.error()`):**
`UNAUTHORIZED` (`401` token del teléfono), `RATE_LIMIT` (`429`), `MONTHLY_LIMIT`, `AI_TIMEOUT` (`504`), `AI_AUTH_FAILED`, `AI_INSUFFICIENT_BALANCE`, `AI_REQUEST_REJECTED`, `AUDIO_NOT_CONFIGURED`, `AUDIO_TOO_LARGE` (`413`), `502`/`503` (backend, proveedor o Redis no disponibles).

</details>

---

## Entorno local, compilación y pruebas

### Requisitos
- **JDK 17** (`JAVA_HOME` configurado)
- **Android SDK Platform 36** y **Build Tools 36.0.0** (`ANDROID_HOME` o `local.properties`)
- **Dispositivo Android 12+ (`minSdk = 31`)** para ejecución física (opcional para unit tests)

### Compilar y correr suite unitaria + Lint
```powershell
.\gradlew.bat testDebugUnitTest lintDebug assembleDebug --console plain
```
*(En Linux/macOS: `./gradlew testDebugUnitTest lintDebug assembleDebug --console plain`)*  
El APK de depuración se genera en `app/build/outputs/apk/debug/app-debug.apk`.

### Pruebas instrumentadas en dispositivo físico (aisladas)
Las tareas `connected*` (o `-PisolatedDeviceTests=true`) cambian automáticamente el identificador a `ar.com.fiado.ocrtest` (**Fiado (pruebas OCR)**) para que Android/UTP no desinstale ni borre credenciales de la app habitual en uso:

```powershell
.\gradlew.bat connectedDebugAndroidTest -PisolatedDeviceTests=true --console plain --max-workers=2
```

### Conectar contra el backend
1. En la app, abrir **Conexión** (por defecto apunta a `https://fiado-backend.vercel.app`).
2. Cargar la URL HTTPS raíz de tu instancia de [`fiado-backend`](https://github.com/DiegoMiotti/fiado-backend) y el Bearer token configurado en el servidor.
3. Para usar audio, consultá `GET /api/health` en esa misma instancia. Si `capabilities.audio` está ausente o es `false`, verificá qué versión del backend está desplegada. Si `audio_configured` es `false`, revisá `AUDIO_API_KEY` y `AUDIO_MODEL` en el servidor o la configuración heredada de Gemini. Si falta esa configuración, el endpoint devuelve `503 AUDIO_NOT_CONFIGURED` antes de consumir cuota.
4. Con ambos indicadores en `true`, probá un dictado ficticio desde **Grabar audio** y verificá los movimientos y el total en la pantalla de revisión. La prueba consulta a Gemini y consume cuota. Seguí el [paso a paso de dictado](docs/DICTADO.md) para hacerla desde el teléfono.

---

## Estrategia de testing, estado actual y próximos pasos

- **Pruebas unitarias (`app/src/test/java/ar/com/fiado/`):** 55 casos `@Test` determinísticos (sin red ni consumo de IA) usando `StandardTestDispatcher` y `CompletableDeferred` para validar concurrencia, deduplicación, cancelación en vuelo, lectura HTTP fragmentada, sanitización de Markdown/WhatsApp, aritmética `BigDecimal` y normalización `+54 9 11`.
- **Pruebas instrumentadas (`app/src/androidTest/java/ar/com/fiado/`):** 16 casos `@Test` en dispositivo real validando cifrado en `AndroidKeyStore`, rotación EXIF y limpieza de `FileProvider`, accesibilidad con `fontScale = 2f`, y flujo UI Compose con gateway simulado.
- **CI/CD:** [`.github/workflows/build-apk.yml`](.github/workflows/build-apk.yml) ejecuta `testDebugUnitTest lintDebug assembleDebug` en cada push a `master`.

### Pendientes técnicos identificados
1. **Validación de audio de punta a punta:** Confirmar la configuración de la instancia desplegada y verificar con un dictado real desde el teléfono que Gemini devuelva los movimientos esperados.
2. **Alineación de workflows:** Actualizar `.github/workflows/release.yml` (actualmente fijado a `v0.2.1`) para publicar releases `0.3.x` y disparar CI también sobre ramas activas / PRs.
3. **Limpieza de código legado:** Retirar [`FiadoViewModel.kt`](app/src/main/java/ar/com/fiado/FiadoViewModel.kt) y las rutas del flujo manual anterior una vez cerrada la transición a `0.3.0`.

---

[Guía de desarrollo](docs/DESARROLLO.md) · [Flujo automático por foto](docs/FLUJO_AUTOMATICO.md) · [Contrato de audio](docs/DICTADO.md) · [Registro de validación en dispositivo](VALIDACION.md) · [Licencia MIT](LICENSE)
