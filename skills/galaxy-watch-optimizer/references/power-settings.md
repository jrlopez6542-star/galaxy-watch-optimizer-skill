# Ajustes de Batería, Fluidez y Restauración — Galaxy Watch

Todos los comandos se ejecutan con:
```bash
adb -s <IP>:<PUERTO> shell "<comando>"
```

---

## 1. Tabla de Ajustes Recomendados

| Ajuste | Namespace | Recomendado | Valor típico original | Qué hace |
|---|---|---|---|---|
| `window_animation_scale` | `global` | `0.5` | `1.0` | Acelera animaciones de ventanas |
| `transition_animation_scale` | `global` | `0.5` | `1.0` | Acelera transiciones entre pantallas |
| `animator_duration_scale` | `global` | `0.5` | `1.0` | Acelera animadores internos |
| `screen_off_timeout` | `system` | `15000` | `15000` o `30000` | Apaga la pantalla tras 15 s sin uso |
| `doze_always_on` | `secure` | `0` | `0` o `1` | Desactiva Always On Display (si no se usa) |
| `wifi_scan_always_enabled` | `global` | `0` | `1` | Evita escaneo Wi-Fi continuo en segundo plano |
| `auto_wifi` | `global` | `0` | `1` | Evita que Wi-Fi se reactive solo |
| `wifi_wakeup_enabled` | `global` | `0` | `1` | Evita reactivar Wi-Fi cerca de redes guardadas |
| `setting_bedtime_mode_schedule_on` | `global` | `1` | `0` | Activa horario de Modo Descanso nocturno (ej. `22:00–07:00`) |
| `ambient_touch_to_wake` | `global` | `0` | `1` | Desactiva encender pantalla al tocar (mantener levantar muñeca) |
| `double_tap_to_wake` | `secure` | `0` | `1` | Desactiva doble toque para encender |
| `setting_wake_by_turning_bezel` | `global` | `0` | `1` | Desactiva despertar girando el bisel |
| `wake_gesture_enabled` | `secure` | `1` | `1` | Conserva levantar muñeca para ver la hora |
| `haptic_feedback_enabled` | `system` | `0` | `1` | Desactiva vibración en toques del sistema (conserva notificaciones) |
| `dialing_keypad_vibrate` | `system` | `0` | `1` | Desactiva vibración en teclado numérico |
| `setting_touch_bezel_vib_feedback_on` | `global` | `0` | `1` | Desactiva vibración al girar el bisel táctil |
| `smart_replies_enabled` | `global` | `0` | `1` | Desactiva sugerencias automáticas en mensajes |
| `location_time_zone_detection_enabled` | `secure` | `0` | `1` | Evita detección de zona horaria por ubicación (se sincroniza por Bluetooth) |
| `location_mode` | `secure` | `0` (máx. batería) o `3` (Find My Device) | `3` | Controla ubicación global en el reloj |

> **Consejo:** mantener habilitados `adaptive_battery_management_enabled = 1`, `app_standby_enabled = 1` y `screen_brightness_mode = 1` (brillo automático).

---

## 2. Aplicar Perfil de Ahorro (Ejemplo Consolidado)

```bash
adb -s <IP>:<PUERTO> shell "\
settings put global window_animation_scale 0.5; \
settings put global transition_animation_scale 0.5; \
settings put global animator_duration_scale 0.5; \
settings put system screen_off_timeout 15000; \
settings put secure doze_always_on 0; \
settings put global wifi_scan_always_enabled 0; \
settings put global auto_wifi 0; \
settings put global wifi_wakeup_enabled 0; \
settings put global setting_bedtime_mode_schedule_on 1; \
settings put global ambient_touch_to_wake 0; \
settings put secure double_tap_to_wake 0; \
settings put global setting_wake_by_turning_bezel 0; \
settings put secure wake_gesture_enabled 1; \
settings put system haptic_feedback_enabled 0; \
settings put system dialing_keypad_vibrate 0; \
settings put global setting_touch_bezel_vib_feedback_on 0; \
settings put global smart_replies_enabled 0; \
settings put secure location_time_zone_detection_enabled 0"
```

---

## 3. Restringir Apps de Segundo Plano (Reversible)

Para reducir consumo de apps que actualizan con mucha frecuencia en reposo (por ejemplo, Clima):

```bash
# Limitar a bucket rare y bloquear ejecución libre en segundo plano
adb -s <IP>:<PUERTO> shell "am set-standby-bucket <paquete> rare; appops set <paquete> RUN_ANY_IN_BACKGROUND ignore"

# Revertir
adb -s <IP>:<PUERTO> shell "am set-standby-bucket <paquete> active; appops set <paquete> RUN_ANY_IN_BACKGROUND allow"
```

---

## 4. Restaurar Ajustes a Valores Originales Típicos

```bash
adb -s <IP>:<PUERTO> shell "\
settings put global window_animation_scale 1.0; \
settings put global transition_animation_scale 1.0; \
settings put global animator_duration_scale 1.0; \
settings put system screen_off_timeout 30000; \
settings put global ambient_touch_to_wake 1; \
settings put secure double_tap_to_wake 1; \
settings put global setting_wake_by_turning_bezel 1; \
settings put system haptic_feedback_enabled 1; \
settings put system dialing_keypad_vibrate 1; \
settings put global setting_touch_bezel_vib_feedback_on 1; \
settings put global smart_replies_enabled 1; \
settings put global auto_wifi 1; \
settings put secure location_time_zone_detection_enabled 1; \
wm density reset"
```
