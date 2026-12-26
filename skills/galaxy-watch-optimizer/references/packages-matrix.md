# Matriz de Paquetes — Samsung Galaxy Watch (Wear OS / One UI Watch)

> **Importante:** No asumir que un paquete es prescindible solo por su nombre. Verificar siempre que esté instalado, revisar su función real y confirmar con el usuario antes de deshabilitarlo. Usar siempre `pm disable-user --user 0 <paquete>`.

---

## 1. Paquetes ESTRICTAMENTE Protegidos (NO deshabilitar)

| Categoría | Paquetes / Ejemplos |
|---|---|
| Servicios Google | `com.google.android.gms`, `com.android.vending`, `com.google.wear.services`, `com.google.android.partnersetup` |
| Salud y sensores | `com.samsung.android.wear.shealth`, `com.samsung.android.service.health`, `com.google.android.wearable.healthservices`, `com.android.healthconnect.controller` |
| Carátulas y motor WFF | `com.samsung.wear.watchface.runtime`, `com.samsung.android.watch.watchface.companionhelper`, `com.samsung.android.watch.watchface.complicationhelper`, `com.samsung.android.watch.watchface.livewallpaper` |
| Interfaz y sistema | `com.google.android.apps.wearable.systemui`, `com.samsung.android.wearable.sysui`, `com.google.android.apps.wearable.settings`, `com.samsung.android.honeyboard` |
| Conectividad y llamadas | `com.android.bluetooth`, `com.android.nfc`, `com.android.server.telecom`, `com.samsung.android.dialer`, `com.samsung.android.incallui` |
| Actualizaciones OTA | `com.wssyncmldm`, `com.sec.android.soagent`, `com.samsung.android.wearable.setupwizard.fota` |
| Seguridad / Pagos / IA | `com.google.android.apps.walletnfcrel` (Google Wallet), `com.google.android.wearable.assistant` (Gemini/Assistant), `com.sds.emm.cloud.knox.samsung` (Knox) |
| Utilidades de usuario frecuentes | `com.samsung.android.watch.findmywatch` (Buscar mi teléfono por Bluetooth), `com.samsung.android.calendar`, `com.samsung.android.gallery.watch`, `com.sec.android.app.samsungapps` (Galaxy Store), `com.spotify.music`, apps de mensajería y apps propias del usuario |

> **Nota sobre localización:** Google **Encontrar mi dispositivo / Find Hub** funciona a través de `com.google.android.gms` (`findmydevice.spot` / `mdm`), incluso si **Samsung Find** está deshabilitado y aunque el celular no sea Samsung.

---

## 2. Grupo A — Bloatware y Promocionales (Seguros para deshabilitar)

| Paquete | Función |
|---|---|
| `com.google.android.apps.wearable.retailattractloop` | Demo de tienda |
| `com.microsoft.office.outlook` | Microsoft Outlook |
| `com.samsung.android.samsungpay.gear` | Samsung Pay (si se usa Google Wallet) |
| `com.samsung.android.bixby.agent` | Bixby |
| `com.samsung.android.bixby.wakeup` | Activación por voz de Bixby |
| `com.samsung.sree` | Samsung Global Goals |
| `com.samsung.sree.classic` / `countdown` / `digital` / `spin` | Carátulas de Global Goals |
| `com.samsung.android.watch.runestone.app` | Personalización / telemetría Samsung |
| `com.sec.android.diagmonagent` | Agente de diagnóstico / telemetría |
| `com.samsung.android.dqagent` | Telemetría de calidad de dispositivo |
| `com.samsung.android.watch.selfdiagnostics` | Autodiagnóstico Samsung Members |
| `com.samsung.android.aircommandmanager` | Componente residual Air Command |

---

## 3. Grupo B — Funciones Exclusivas de Ecosistema Samsung / Respaldo

*(Especialmente seguras si el reloj está emparejado con un celular **no Samsung** y el usuario no usa copias en Samsung Cloud.)*

| Paquete | Función / Advertencia |
|---|---|
| `com.samsung.android.watch.cameracontroller` | Control remoto de cámara (solo teléfonos Galaxy) |
| `com.samsung.android.mdecservice` | Llamar/mensajear en otros dispositivos Galaxy |
| `com.samsung.android.app.find` | Samsung Find (no afecta *Buscar mi teléfono* por Bluetooth ni Google Find My Device) |
| `com.samsung.android.scloud` | Samsung Cloud (no afecta el enlace Bluetooth ni la sincronización diaria con el celular) |
| `com.samsung.android.wear.smartswitchassistant` | Asistente de Smart Switch |
| `com.sec.android.easyMover` | Smart Switch |
| `com.samsung.android.messagebackuprestore` | Respaldo de mensajes Samsung |
| `com.samsung.android.oneconnect` | SmartThings |
| `com.samsung.android.watch.budscontroller` | Controles avanzados de Galaxy Buds (otros audífonos Bluetooth funcionan sin esta app) |

---

## 4. Grupo C — Utilidades Opcionales (Solo si el usuario no las usa)

| Paquete | Función |
|---|---|
| `com.samsung.android.wearable.music` | Samsung Music (no afecta Spotify) |
| `com.samsung.android.wear.musictransfer` | Transferencia de MP3 a Samsung Music (no afecta Spotify) |
| `com.samsung.android.video.wearable` | Reproductor de video |
| `com.samsung.android.wear.voicerecorder` | Grabadora de voz |
| `com.samsung.android.app.reminder` | Recordatorios Samsung |
| `com.samsung.android.app.routines` | Rutinas Samsung |
| `com.samsung.android.messaging` | Mensajes Samsung |
| `com.samsung.android.watch.compass` | Brújula |
| `com.samsung.android.watch.worldclock` | Reloj mundial |
| `com.samsung.android.calendar` | Calendario Samsung |
| `com.samsung.android.sdk.handwriting.watch` | Escritura a mano dibujando letras |
| `com.google.android.marvin.talkback` | TalkBack (lector de pantalla por voz) |
| `com.monotype.android.font.chococooky` / `cooljazz` / `foundation` / `rosemary` | Fuentes decorativas extra (conservar `samsungone`) |

---

## 5. Carátulas de Fábrica de Samsung (Opcionales)

Siempre conservar los motores (`runtime`, `companionhelper`, `complicationhelper`, `livewallpaper`) y **nunca** deshabilitar la carátula actualmente activa.

- **Decorativas / de relleno habituales:** `animal`, `aremoji`, `bitmoji`, `endangeredanimal`, `superfiction`, `together`, `flowergarden`, `photosticker`, `mypebble`, `mystyle`, `bespoke`.
- **Números / Analógicas / Informativas:** reactivar o deshabilitar según preferencia del usuario (ej. `InteractiveNumber`, `activitynumber`, `dynamicfont`, `analogmodular`, `simpleanalogue`, `simpleclassic`, `premiumanalog`, `spatialnumber`, `spherenumber`, `stretchindex`, `digitalfont`, `analoguefont`, `gradientfont`, `boldindex`, `typography`, `basicclock`, `simpledigital`, `large`, `myphoto`).
