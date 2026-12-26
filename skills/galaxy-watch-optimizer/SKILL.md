---
name: galaxy-watch-optimizer
description: >-
  Guía y flujo paso a paso para diagnosticar, optimizar batería y aplicar
  debloat reversible mediante ADB inalámbrico (sin root) en relojes Samsung
  Galaxy Watch con Wear OS / One UI Watch. Úsala cuando el usuario quiera
  conectar su reloj por ADB, revisar salud de batería, procesos o red,
  deshabilitar apps innecesarias de forma segura, ajustar DPI o restaurar
  configuraciones tras una actualización OTA.
---

# Galaxy Watch Optimizer (Wear OS / One UI Watch)

Procedimiento seguro, reproducible y **100% reversible** para administrar un Samsung Galaxy Watch mediante ADB inalámbrico.

## Reglas de Seguridad (Obligatorias)

1. **Sin root, sin desbloquear bootloader, sin modificar firmware.**
2. **Solo deshabilitación reversible:** usar `pm disable-user --user 0 <paquete>` y nunca `pm uninstall` de componentes del sistema.
3. **Respaldar antes de cambiar:** leer y mostrar al usuario el valor actual antes de modificar ajustes (`settings get`, `wm density`, `pm list packages -d`).
4. **Proteger siempre lo esencial:** Google Play Services, Google Play Store, Galaxy Wearable, Bluetooth, Wi-Fi, NFC, GPS/ubicación cuando el usuario la necesite, micrófono, audio, sensores, notificaciones, llamadas, teclado, actualizaciones OTA, motor de carátulas (`watchface.runtime`, `companionhelper`, `complicationhelper`, `livewallpaper`), Samsung Health, Google Wallet, Gemini/Assistant y cualquier app que el usuario indique como importante.
5. **Confirmación consolidada:** mostrar la lista propuesta y pedir aprobación antes de deshabilitar paquetes o cambiar configuraciones.

---

## Paso 1 — Preparación y Conexión ADB Inalámbrica

En el reloj:
1. Ir a **Ajustes → Acerca del reloj → Información de software** y tocar **Versión de software** 7 veces para activar **Opciones de desarrollador**.
2. Volver a **Ajustes → Opciones de desarrollador → Depuración inalámbrica → Activar**.
3. Anotar la **IP y el puerto principal** (`<IP>:<PUERTO>`).

### Primera vez (emparejamiento)
Tocar **Emparejar dispositivo nuevo** en el reloj y ejecutar en la PC:
```bash
adb pair <IP>:<PUERTO_EMPAREJAMIENTO> <CODIGO_6_DIGITOS>
```

### Conexión normal
```bash
adb connect <IP>:<PUERTO>
adb devices -l
```

### Verificar modelo y versión
```bash
adb -s <IP>:<PUERTO> shell "echo MODEL=$(getprop ro.product.model); echo ANDROID=$(getprop ro.build.version.release); echo SDK=$(getprop ro.build.version.sdk); echo BUILD=$(getprop ro.build.display.id); echo ONEUI=$(getprop ro.build.version.oneui); wm density"
```

---

## Paso 2 — Diagnóstico Inicial (Solo Lectura)

Consultar batería, memoria, procesos, almacenamiento y estado térmico sin modificar nada:

```bash
# Salud, nivel, voltaje y temperatura de batería
adb -s <IP>:<PUERTO> shell "dumpsys battery | grep -E 'level|status|health|voltage|temperature|mSavedBatteryAsoc|mSavedBatteryUsage|Charge counter'"

# Historial diario y consumo por red/pantalla/hardware
adb -s <IP>:<PUERTO> shell "dumpsys batterystats" > batterystats_backup.txt

# Memoria RAM y almacenamiento
adb -s <IP>:<PUERTO> shell "df -h /data | tail -n 1; dumpsys meminfo | grep -E 'Total RAM|Free RAM|Used RAM'"

# Top 25 procesos por consumo de RAM (KB)
adb -s <IP>:<PUERTO> shell "ps -A -o PID,RSS,NAME --sort=-rss | head -n 26"

# Servicios activos fuera del núcleo Android
adb -s <IP>:<PUERTO> shell "dumpsys activity services | grep -E 'ServiceRecord\{' | grep -vE 'com.android.|android/' | sort -u | head -n 35"

# Estado térmico y carga de CPU
adb -s <IP>:<PUERTO> shell "cat /proc/loadavg; dumpsys thermalservice | grep -E 'Thermal Status|Temperature\{' | head -n 12"

# Inventario de apps deshabilitadas actualmente
adb -s <IP>:<PUERTO> shell "pm list packages -d | sort"
```

---

## Paso 3 — Debloat Inteligente y Reversible

Consultar la matriz detallada en [`references/packages-matrix.md`](references/packages-matrix.md).

1. Listar primero qué paquetes están **realmente instalados y activos**:
   ```bash
   adb -s <IP>:<PUERTO> shell "pm list packages -e | sed 's/package://' | sort"
   ```
2. Verificar cuál es la **carátula activa** para jamás deshabilitarla:
   ```bash
   adb -s <IP>:<PUERTO> shell "dumpsys wallpaper | grep -E 'mWallpaperComponent|ComponentName'"
   ```
3. Deshabilitar únicamente los paquetes aprobados por el usuario:
   ```bash
   adb -s <IP>:<PUERTO> shell "pm disable-user --user 0 <paquete>"
   ```
4. **Regla especial para teléfonos NO Samsung:** apps exclusivas del ecosistema Galaxy (`cameracontroller`, `mdecservice`, `app.find`, `oneconnect`, `scloud` si no se usan copias Samsung) no suelen aportar valor con otras marcas, pero confirmar siempre antes de deshabilitarlas.

---

## Paso 4 — Optimización de Batería y Fluidez

Consultar todos los ajustes, valores originales y comandos de reversión en [`references/power-settings.md`](references/power-settings.md).

Resumen del perfil equilibrado recomendado:
- Animaciones en `0.5x` (sensación más ágil sin romper transiciones).
- Apagado de pantalla en `15 s` (`15000 ms`).
- Always On Display desactivado (si el usuario no lo usa).
- Escaneo Wi-Fi en segundo plano desactivado (`wifi_scan_always_enabled = 0`).
- Reactivación automática de Wi-Fi desactivada (`auto_wifi = 0`).
- Modo Descanso nocturno programado (ej. `22:00` a `07:00`).
- Tocar pantalla y bisel para encender desactivados (mantener **levantar muñeca** activo).
- Vibración háptica desactivada en toques, teclado y bisel (manteniendo vibración en **notificaciones y llamadas**).
- Respuestas inteligentes desactivadas (`smart_replies_enabled = 0`) si no se utilizan.
- Restringir apps de actualización periódica innecesarias (ej. Clima en reposo `rare` y `RUN_ANY_IN_BACKGROUND ignore`).

---

## Paso 5 — Personalización de DPI (Opcional y Reversible)

```bash
# Consultar DPI físico y actual
adb -s <IP>:<PUERTO> shell "wm density"

# Probar un DPI distinto (ejemplo: 300 para mostrar más contenido)
adb -s <IP>:<PUERTO> shell "wm density 300"

# Restaurar al DPI original de fábrica (ej. 340 en modelos 44 mm)
adb -s <IP>:<PUERTO> shell "wm density reset"
```

---

## Paso 6 — Verificación Después de una Actualización OTA

Las actualizaciones mayores de Wear OS / One UI Watch suelen **reactivar algunos paquetes** (p. ej. Grabadora, Samsung Music, Global Goals) y **restablecer algunos ajustes** (p. ej. `ambient_touch_to_wake`, `wifi_scan_always_enabled`, `location_mode`).

Después de cada actualización:
1. Revisar versión nueva (`ro.build.version.release`, `ro.build.version.sdk`, `ro.build.version.oneui`).
2. Comparar `pm list packages -e` contra la lista deseada de paquetes deshabilitados.
3. Revisar los ajustes clave de [`references/power-settings.md`](references/power-settings.md).
4. Reaplicar solo lo necesario tras confirmación del usuario.

---

## Paso 7 — Restauración Individual

Para reactivar cualquier aplicación o carátula:
```bash
adb -s <IP>:<PUERTO> shell "pm enable <paquete>"
```

Para devolver una app restringida a su comportamiento normal en segundo plano:
```bash
adb -s <IP>:<PUERTO> shell "am set-standby-bucket <paquete> active; appops set <paquete> RUN_ANY_IN_BACKGROUND allow"
```

---

## Paso 8 — Cierre Limpio (Ahorro Real de Batería)

La **Depuración inalámbrica** y el **Wi-Fi encendido** son uno de los mayores consumos en reposo. Al terminar:

```bash
adb -s <IP>:<PUERTO> shell "settings put global wifi_scan_always_enabled 0"
adb -s <IP>:<PUERTO> shell "nohup sh -c 'sleep 1; settings put global adb_wifi_enabled 0; svc wifi disable; settings put global wifi_on 0' >/dev/null 2>&1 &"
adb disconnect <IP>:<PUERTO>
```

> **Consejo:** verificar con `adb connect <IP>:<PUERTO>` que el puerto ya no responda.
