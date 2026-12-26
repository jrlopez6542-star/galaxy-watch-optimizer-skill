# Galaxy Watch Optimizer Skill (Wear OS / One UI Watch)

Skill reutilizable y guía paso a paso para **diagnosticar, optimizar batería y hacer debloat reversible** en relojes **Samsung Galaxy Watch** (Wear OS 5 / 6 / 7 — One UI 6 / 8 / 9 Watch) mediante **ADB inalámbrico**, **sin root**, **sin modificar firmware** y **sin acciones irreversibles**.

---

## Qué incluye

- [`skills/galaxy-watch-optimizer/SKILL.md`](skills/galaxy-watch-optimizer/SKILL.md) — Flujo completo paso a paso (conexión, diagnóstico, debloat seguro, optimización de batería, DPI, recuperación post-OTA, restauración y cierre limpio).
- [`skills/galaxy-watch-optimizer/references/packages-matrix.md`](skills/galaxy-watch-optimizer/references/packages-matrix.md) — Matriz de paquetes protegidos vs. deshabilitables de forma reversible (`pm disable-user --user 0`).
- [`skills/galaxy-watch-optimizer/references/power-settings.md`](skills/galaxy-watch-optimizer/references/power-settings.md) — Ajustes recomendados de pantalla, gestos, vibración, Wi-Fi, animaciones y comandos exactos para revertir cada cambio.

---

## Cómo instalarla como Skill en Antigravity

### Opción 1 — Global (disponible en todas tus conversaciones)
Copia la carpeta `skills/galaxy-watch-optimizer` en:

- **Windows:** `%USERPROFILE%\.gemini\config\skills\galaxy-watch-optimizer\`
- **macOS / Linux:** `~/.gemini/config/skills/galaxy-watch-optimizer/`

### Opción 2 — Por proyecto / workspace
Copia la carpeta `skills/galaxy-watch-optimizer` en:

```text
<tu-proyecto>/.agents/skills/galaxy-watch-optimizer/
```

Una vez instalada, pídele al agente algo como:
> *"Conéctate a mi Galaxy Watch, revisa la batería y procesos, y aplica la optimización reversible."*

---

## Requisitos

- PC con **ADB** (`platform-tools` de Android) en la misma red Wi-Fi que el reloj.
- Reloj **Samsung Galaxy Watch** con **Opciones de desarrollador → Depuración inalámbrica** activada.
- No se requiere root, desbloqueo de bootloader ni restablecimiento de fábrica.

---

## Seguridad y Reversibilidad

- Todos los cambios de aplicaciones usan `pm disable-user --user 0 <paquete>` (reversible con `pm enable <paquete>`).
- No incluye datos personales, IPs, seriales, contraseñas ni certificados.
- Antes de aplicar cambios, la skill recomienda guardar el estado actual y verificar las apps esenciales del usuario.
