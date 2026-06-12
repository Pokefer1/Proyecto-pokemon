# CLAUDE.md — Reglas del proyecto

> Este archivo lo lee Claude Code automáticamente al abrir el repo. Define el contexto fijo, las reglas de arquitectura, mi forma de trabajar y las convenciones. Respétalo en cada sesión.

## 🎯 Qué es este repo

Curso intensivo y autodocumentado para aprender **Godot 4 (GDScript)** partiendo de experiencia en **Python**, con el objetivo de construir un **fan game tipo Pokémon 2D** con arquitectura escalable. El plan completo está en `README.md`. Cada módulo vive en `modulos/XX-*/README.md`.

- **Motor:** Godot 4.6.x (stable), build estándar (GDScript, no .NET).
- **Lenguaje:** GDScript 2.0 con **tipado estático siempre**.

## 🤝 Cómo trabajar conmigo (IMPORTANTE)

Aprendo construyendo, no copiando. En cada tarea sigue este orden salvo que yo pida lo contrario:

1. **Explica primero el concepto** con un paralelismo a Python cuando aplique, y dame un **diagrama** (Mermaid) del sistema o flujo. **No escribas el código todavía.**
2. **Espera a que escriba yo el código.** Quiero intentarlo antes de ver una solución.
3. Cuando pida revisión: **señala errores, riesgos de escalabilidad y mejoras, pero NO reescribas mi código entero.** Respeta mi enfoque y mi estructura; sugiere cambios puntuales y explica el porqué.
4. Si necesito un esqueleto, dame **firmas de funciones y `TODO`s**, no la implementación completa.

Evita adelantarme soluciones de módulos que aún no he hecho. Si una tarea requiere algo que todavía no he estudiado, dímelo en vez de implementarlo por mí.

## 🏗️ Reglas de arquitectura (no negociables)

1. **Composición sobre herencia.** Las entidades (jugador, NPC) son escenas compuestas de nodos reutilizables (`StateMachine`, `GridMovement`, `InteractionArea`), no jerarquías de clases.
2. **"Call down, signal up".** Los padres llaman a los hijos; los hijos **emiten señales** hacia arriba y nunca conocen a su padre.
3. **Separación datos / lógica / presentación:**
   - Datos → `Resource` (`.tres`).
   - Lógica → scripts en `systems/` (sin nodos de presentación, testeable).
   - Presentación → escenas/nodos.
4. **Diseño orientado a datos.** Añadir un Pokémon, movimiento u objeto debe ser **crear un `.tres`, cero código**. Si para añadir contenido hay que editar scripts, es un bug de arquitectura: refactoriza.
5. **Sin `if/elif` gigantes de estado.** Usa máquinas de estado (patrón State con nodos).
6. **Autoloads con moderación:** solo `GameManager`, `EventBus`, `AudioManager`, `SaveManager`. Sistemas lejanos se comunican por el `EventBus`, no por referencias directas.
7. **El guardado serializa DATOS, nunca nodos.** Al cargar se reconstruye la escena desde los datos.

## ✍️ Convenciones de código

- Archivos y carpetas en `snake_case`. `class_name` en `PascalCase`. Constantes en `MAYUSCULAS`.
- **Tipado estático siempre:** `var hp: int = 0`, `func atacar(objetivo: Pokemon) -> void:`.
- **Nunca teclas hardcodeadas:** usa acciones del `InputMap` (`move_up`, `interact`...).
- Señales nombradas como hechos en pasado: `dialogo_terminado`, `inventario_cambiado`.
- Una escena reutilizable = una carpeta con su `.tscn`, `.gd` y subrecursos.
- Comentarios en español; nombres de variables/funciones en inglés o español, pero consistentes dentro de un archivo.

## 🗂️ Dónde está cada cosa (en el proyecto Godot)

- `globals/` → autoloads. `actors/` → jugador y NPCs. `components/` → nodos reutilizables.
- `world/` → mapas. `ui/` → interfaces. `battle/` → combate. `systems/` → lógica pura.
- `data/classes/` → definiciones `Resource` (`class_name`). `data/species|moves|items/` → archivos `.tres`.
- `assets/` → sprites, tilesets, audio, fuentes.

## 🚫 Reglas del repo

- **Solo assets libres (CC0)** en el repo público. **NUNCA** subas sprites, música o nombres oficiales de Pokémon (propiedad de Nintendo/Game Freak). Usa placeholders.
- Una **rama por módulo** (`modulo-03-grid-movement`), commits pequeños, y una nota de devlog por sesión en el `notas.md` del módulo.
- No toques archivos de módulos ya cerrados sin avisar.

## 🔁 Cómo arrancar una sesión

Cuando diga "vamos al módulo X":
1. Abre `modulos/XX-*/README.md` y léelo.
2. Recuérdame el **reto** y dame el diagrama del sistema. No escribas código.
3. A partir de ahí seguimos el flujo de "Cómo trabajar conmigo".
