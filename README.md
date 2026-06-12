# 🎮 Godot 4 desde Python: Curso intensivo hacia un Fan Game de Pokémon

> Curso modular, práctico y autodocumentado para aprender **Game Development 2D en Godot 4 (GDScript)** partiendo de experiencia previa en **Python**, con el objetivo final de construir un **fan game tipo Pokémon** con arquitectura escalable.

[![Godot](https://img.shields.io/badge/Godot-4.6.x-478CBF?logo=godotengine&logoColor=white)](https://godotengine.org/)
[![GDScript](https://img.shields.io/badge/GDScript-2.0-355570)]()
[![Licencia](https://img.shields.io/badge/Licencia-MIT-green)]()

---

## 📑 Tabla de contenidos

1. [Filosofía del curso](#-filosofía-del-curso)
2. [Cómo usar este repositorio (y Claude Code)](#-cómo-usar-este-repositorio-y-claude-code)
3. [Stack y configuración inicial](#-stack-y-configuración-inicial)
4. [GDScript para Pythonistas (cheatsheet)](#-gdscript-para-pythonistas-cheatsheet)
5. [Principios de arquitectura (desde el día 1)](#-principios-de-arquitectura-desde-el-día-1)
6. [Metodologías de aprendizaje](#-metodologías-de-aprendizaje)
7. [Estructura de carpetas del repositorio](#-estructura-de-carpetas-del-repositorio)
8. [Hoja de ruta (roadmap)](#-hoja-de-ruta-roadmap)
9. [Plan de estudios por módulos](#-plan-de-estudios-por-módulos)
10. [Mini-proyectos](#-mini-proyectos-intercalados)
11. [Proyecto final (Capstone)](#-proyecto-final-capstone-vertical-slice)
12. [Plantilla de estructura interna del proyecto Godot](#-plantilla-de-estructura-interna-del-proyecto-godot)
13. [Seguimiento de progreso](#-seguimiento-de-progreso)
14. [Recursos](#-recursos)

---

## 🧭 Filosofía del curso

Este no es un curso de "ver vídeos y copiar". Está diseñado sobre tres ideas:

1. **Apalancar Python.** Ya sabes programar. No volvemos a explicar qué es un `if`. En su lugar, cada concepto nuevo de Godot se introduce con un **paralelismo directo a Python** y el foco se pone en lo que es *distinto*: el árbol de nodos, las señales, los recursos y el ciclo de vida del motor.
2. **Aprender construyendo el juego que quieres.** Cada módulo aporta una pieza real del fan game. Al final no tienes "ejercicios sueltos", tienes los sistemas de un Pokémon.
3. **Arquitectura primero.** Un fan game de Pokémon es un proyecto *grande*. Si no separas datos, lógica y presentación desde el principio, el código colapsa hacia el módulo 8. Aquí enseñamos los patrones (FSM, EventBus, diseño orientado a datos) **antes** de que el desorden aparezca, no después.

> **Regla de oro:** primero entiendes el *qué* y el *por qué* (con un diagrama), luego escribes tú el código, y solo después pides una revisión que respete tu enfoque. Ver código terminado sin haberlo intentado es la forma más rápida de no aprender nada.

---

## 🤖 Cómo usar este repositorio (y Claude Code)

Cada módulo vive en su carpeta con un `README.md` propio que contiene **objetivos, conceptos, retos y entregable**. La idea es avanzar módulo a módulo, una rama de Git por módulo.

### Flujo de trabajo recomendado por sesión

```
1. Lee el README del módulo y plantéate el RETO inicial sin mirar la solución.
2. Pídele a Claude Code una EXPLICACIÓN conceptual + un DIAGRAMA del sistema.
3. Escribe TÚ el código del reto.
4. Pide una REVISIÓN: "respeta mi enfoque, señala errores y mejoras, no lo reescribas entero".
5. Haz commit con una nota de devlog (qué aprendiste, qué te costó).
```

### Prompts útiles para Claude Code

- *"Estoy en el módulo X. Explícame [concepto] con un paralelismo a Python y dame un diagrama Mermaid del flujo. No escribas el código todavía."*
- *"Aquí está mi `player.gd`. Lo escribí yo. Revísalo: ¿qué está mal, qué huele a problema de escalabilidad y qué falta? Mantén mi estructura."*
- *"Quiero deconstruir cómo Pokémon gestiona [encuentros aleatorios / cajas de diálogo / turnos]. Descompón la mecánica en subsistemas antes de implementar nada."*
- *"Genera los esqueletos de archivos (sin lógica, solo firmas y comentarios `TODO`) para el módulo X siguiendo la estructura de carpetas del repo."*

### Estrategia de ramas

```bash
git checkout -b modulo-03-grid-movement
# ...trabajas, commits pequeños y frecuentes...
git checkout main && git merge modulo-03-grid-movement
git tag modulo-03   # marca tu progreso
```

---

## ⚙️ Stack y configuración inicial

| Herramienta | Versión / Recomendación | Notas |
|---|---|---|
| **Godot** | 4.6.x (stable) | Usa la build estándar, no la .NET, salvo que quieras C#. GDScript es suficiente. |
| **Git + GitHub** | — | Una rama por módulo. |
| **Editor externo** (opcional) | VS Code + extensión *godot-tools* | El editor integrado de Godot es excelente; el externo ayuda con Git/Copilot. |
| **Diagramas** | [Excalidraw](https://excalidraw.com/), draw.io o **Mermaid** | Mermaid se renderiza directo en los `.md` de GitHub. Úsalo. |
| **Assets libres** | [Kenney](https://kenney.nl/), itch.io (CC0) | Para aprender no necesitas arte propio. **No uses sprites oficiales de Pokémon en un repo público.** |

> ⚠️ **Aviso legal sobre fan games:** este curso te enseña a *construir los sistemas*. Para el repo público usa placeholders y assets libres. Los sprites, nombres y música de Pokémon son propiedad de Nintendo/Game Freak; no los subas a GitHub.

### `.gitignore` inicial

```gitignore
# Godot 4
.godot/
.import/
export.cfg
export_presets.cfg
*.translation
# Sistema
.DS_Store
Thumbs.db
```

---

## 🐍 GDScript para Pythonistas (cheatsheet)

> Guarda esto también en `docs/00-cheatsheet-gdscript.md`. Es tu mapa de traducción mental.

| Python | GDScript | Diferencia clave |
|---|---|---|
| `def foo(x):` | `func foo(x):` | `func` en vez de `def`. |
| `# comentario` | `# comentario` | Idéntico. |
| `True` / `False` / `None` | `true` / `false` / `null` | Minúsculas. |
| `elif`, `else`, `for`, `while` | igual | Indentación significativa, como Python. |
| `print(f"hola {x}")` | `print("hola %s" % x)` o `print("hola ", x)` | **No hay f-strings.** Usa `%` o `str.format()`. |
| `len(lista)` | `lista.size()` | Método, no función global. |
| `x: int = 5` (hint opcional) | `var x: int = 5` | El tipado estático aquí **mejora rendimiento y autocompletado**. Úsalo siempre. |
| `lista: list[int]` | `var lista: Array[int]` | Arrays tipados. |
| `dict = {}` | `var dict := {}` | `:=` infiere el tipo. |
| `import modulo` | `preload("res://x.gd")` / `load(...)` | Cargas escenas/scripts por ruta `res://`. |
| `class Foo:` | `class_name Foo` + `extends Node` | Toda clase **hereda de un Nodo** (o `RefCounted`/`Resource`). |
| `__init__(self)` | `func _init():` | Constructor. |
| `@property` / decoradores | Anotaciones: `@export`, `@onready`, `@export_range` | `@export` expone la variable en el Inspector. |
| list comprehension | No nativa | Usa bucles, o `.map()` / `.filter()` con `Callable`. |
| `self` | `self` (rara vez necesario) | Acceso a miembros sin `self.` la mayoría del tiempo. |
| `raise Exception` | No hay excepciones | Se usa `assert()`, valores de retorno o `push_error()`. |
| Decoradores de eventos | **Señales** (`signal`, `emit`, `connect`) | El gran cambio mental: el patrón Observer es de primera clase. |

**Los 3 conceptos que NO existen en Python y debes interiorizar:**
1. **Árbol de nodos / escenas** — tu programa *es* un árbol de objetos vivos.
2. **Señales** — comunicación desacoplada basada en eventos (Observer nativo).
3. **Recursos (`Resource`)** — datos serializables reutilizables (`.tres`). La clave del diseño orientado a datos de Pokémon.

---

## 🏗️ Principios de arquitectura (desde el día 1)

Estos principios se enseñan progresivamente, pero los enuncio aquí para que tengas la brújula desde el inicio:

1. **Composición sobre herencia.** En Godot, una "entidad" (jugador, NPC) es una *escena* compuesta de nodos pequeños y reutilizables (`StateMachine`, `Hitbox`, `Inventory`), no una jerarquía de clases gigante.
2. **"Call down, signal up".** Un nodo padre puede llamar métodos de sus hijos. Un hijo nunca conoce a su padre: **emite señales hacia arriba**. Esto mantiene los componentes reutilizables.
3. **Una escena = una responsabilidad.** Si una escena hace dos cosas, sepárala.
4. **Separación datos / lógica / presentación:**
   - **Datos** → `Resource` (`.tres`): qué es un Pokémon, qué hace un movimiento, qué es un objeto.
   - **Lógica** → scripts/sistemas: cómo se calcula el daño, cómo se resuelve un turno.
   - **Presentación** → escenas y nodos: cómo se ve y suena.
5. **Autoloads (Singletons) con moderación.** Para estado verdaderamente global: `GameManager`, `EventBus`, `AudioManager`, `SaveManager`. No para todo.
6. **EventBus (bus de señales global).** Para que sistemas lejanos (combate ↔ inventario ↔ UI) se comuniquen sin acoplarse directamente.
7. **Diseño orientado a datos.** Añadir un Pokémon nuevo debe ser crear un `.tres`, **no** tocar código. Este es *el* principio que hace escalable un juego tipo Pokémon.

> 📊 **Diagrama recomendado:** crea en `docs/diagramas/` un esquema de las tres capas (Datos / Lógica / Presentación) con flechas de dependencia. Lo actualizarás a medida que crezca el proyecto.

---

## 🧠 Metodologías de aprendizaje

Combina estas según el módulo (cada módulo indica cuál usar):

| Metodología | En qué consiste | Cuándo usarla |
|---|---|---|
| **Aprendizaje basado en problemas (PBL)** | El módulo empieza con un **RETO** que no sabes resolver aún. Luego buscas la teoría. | Todos los módulos abren con su reto. |
| **Deconstrucción de mecánicas** | Coger una mecánica real (ej. encuentros en hierba alta) y descomponerla en subsistemas **en un diagrama** antes de codear. | Módulos de sistemas (combate, encuentros, inventario). |
| **Replicación dirigida (no copia)** | Sigues un tutorial pero lo adaptas a tu arquitectura y escribes el código de memoria después. | Mecánicas con buenos tutoriales (grid movement, diálogos). |
| **Devlog / diario de aprendizaje** | Una nota por sesión: qué hiciste, qué te costó, qué dudas quedan. | Siempre. Va en el commit y/o en `notas.md`. |
| **Explicar con diagramas (rubber duck)** | Antes de implementar un sistema, dibuja su FSM o su flujo de datos. Si no puedes dibujarlo, no lo entiendes. | Antes de cada sistema complejo. |
| **Recombinación espaciada** | Los mini-proyectos te obligan a reusar lo de módulos anteriores. | En cada mini-proyecto. |

### Dónde insertar cada tipo de recurso

- 📚 **Lectura** → al introducir un concepto nuevo (docs oficiales de Godot, sección concreta).
- 📊 **Diagrama** → antes de implementar cualquier sistema con estados o flujo de datos.
- 🎨 **Visual / referencia de juego** → al deconstruir una mecánica (capturas de Pokémon Emerald/FireRed como referencia de diseño, no como assets).

> 💡 Mermaid se renderiza en GitHub. Ejemplo que puedes pegar en cualquier `README.md`:
> ```mermaid
> stateDiagram-v2
>   [*] --> Idle
>   Idle --> Moving: input direccional
>   Moving --> Idle: llega a la celda
>   Idle --> Interacting: botón A frente a NPC
>   Interacting --> Idle: fin del diálogo
> ```

---

## 📂 Estructura de carpetas del repositorio

```
godot-pokemon-course/
├── README.md                      ← este documento (esqueleto del curso)
├── .gitignore                     ← plantilla Godot 4
├── docs/
│   ├── 00-cheatsheet-gdscript.md  ← tabla Python→GDScript
│   ├── arquitectura.md            ← decisiones de diseño, evoluciona contigo
│   ├── glosario.md                ← términos del motor que vas aprendiendo
│   └── diagramas/                 ← .excalidraw / .png / .drawio exportados
│
├── modulos/
│   ├── 00-fundamentos/
│   │   ├── README.md              ← objetivos, retos, recursos, entregable
│   │   ├── notas.md               ← tu devlog del módulo
│   │   └── proyecto/              ← proyecto Godot del módulo (si aplica)
│   ├── 01-nodos-escenas-senales/
│   ├── 02-input-movimiento/
│   ├── 03-grid-movement/
│   ├── 04-tilemaps-camara/
│   ├── 05-maquinas-de-estados/
│   ├── 06-autoloads-eventbus/
│   ├── 07-resources-datos/
│   ├── 08-ui-ux/
│   ├── 09-dialogos/
│   ├── 10-guardado-carga/
│   ├── 11-inventario-items/
│   ├── 12-sistema-de-turnos/
│   ├── 13-encuentros-party/
│   └── 14-optimizacion-escalabilidad/
│
├── mini-proyectos/
│   ├── 01-explorador-de-pueblo/   ← tras módulos 02-04
│   ├── 02-jugador-con-fsm/        ← tras módulos 05-06
│   ├── 03-npc-dialogo-menu/       ← tras módulos 07-09
│   └── 04-combate-1v1/            ← tras módulos 10-12
│
├── capstone/                      ← proyecto final: vertical slice del fan game
│   └── (proyecto Godot completo)
│
└── recursos/
    ├── enlaces.md
    └── assets-libres.md
```

> Cada carpeta de módulo contiene un proyecto Godot independiente (o comparte uno acumulativo, tú decides). Recomendación: módulos 00–09 con proyectos pequeños y aislados; a partir del 10, trabaja sobre un único proyecto que crecerá hasta el capstone.

---

## 🗺️ Hoja de ruta (roadmap)

```mermaid
flowchart LR
  subgraph F0["Fase 0 · Cimientos"]
    M0[00 Fundamentos] --> M1[01 Nodos y Señales]
  end
  subgraph F1["Fase 1 · Mundo 2D"]
    M2[02 Movimiento] --> M3[03 Grid Movement] --> M4[04 TileMaps y Cámara]
  end
  subgraph F2["Fase 2 · Arquitectura"]
    M5[05 FSM] --> M6[06 Autoloads y EventBus]
  end
  subgraph F3["Fase 3 · Datos y UI"]
    M7[07 Resources] --> M8[08 UI/UX] --> M9[09 Diálogos]
  end
  subgraph F4["Fase 4 · Sistemas Pokémon"]
    M10[10 Guardado] --> M11[11 Inventario] --> M12[12 Turnos] --> M13[13 Encuentros]
  end
  M1 --> M2
  M4 --> MP1((Mini 1))
  MP1 --> M5
  M6 --> MP2((Mini 2))
  MP2 --> M7
  M9 --> MP3((Mini 3))
  MP3 --> M10
  M13 --> MP4((Mini 4))
  MP4 --> M14[14 Escalabilidad] --> CAP{{Capstone}}
```

---

## 📚 Plan de estudios por módulos

> **Leyenda de cada módulo:** 🎯 Objetivos · 🧠 Conceptos · 🐍→🔷 Paralelismo · 🛠️ Retos · 📚/📊/🎨 Recursos a insertar · 🏗️ Nota de arquitectura · ✅ Entregable

---

### FASE 0 · Cimientos

#### Módulo 00 — Fundamentos del motor y GDScript

- 🎯 **Objetivos:** instalar Godot, dominar el editor, entender el ciclo de vida del juego y traducir tu Python mental a GDScript.
- 🧠 **Conceptos:** editor, escena vs nodo, `_ready()`, `_process(delta)` vs `_physics_process(delta)`, `print`/debugger, `@export`, tipado estático.
- 🐍→🔷 **Paralelismo:** repasa la cheatsheet completa. `_init()` ≈ `__init__`, `_ready()` ≈ "se ejecuta cuando el objeto ya está en el árbol".
- 🛠️ **Retos:**
  1. "Hola mundo" que imprima en consola y muestre una `Label`.
  2. Un script que cuente segundos con `delta` y los muestre en pantalla.
  3. Una variable `@export var velocidad: float` y comprobar que aparece en el Inspector.
- 📚 *Lectura:* Godot Docs → "Step by step / Scripting" + "GDScript reference".
- 🏗️ **Arquitectura:** crea ya `docs/00-cheatsheet-gdscript.md` y el `.gitignore`.
- ✅ **Entregable:** proyecto que muestra un contador en pantalla + cheatsheet commiteada.

#### Módulo 01 — Nodos, escenas y señales

- 🎯 **Objetivos:** entender el árbol de nodos, instanciar escenas y usar **señales** (el cambio mental más grande respecto a Python).
- 🧠 **Conceptos:** `Node`, `Node2D`, escenas (`.tscn`), instanciar (`preload` + `instantiate`), `add_child`, `signal`/`emit`/`connect`, `get_node`/`$`, `@onready`.
- 🐍→🔷 **Paralelismo:** una señal es como un sistema de callbacks/observer, pero nativo. `connect` ≈ suscribir una función a un evento.
- 🛠️ **Retos:**
  1. Botón que, al pulsarse, **emite una señal** que otro nodo escucha para cambiar un texto.
  2. Una escena "moneda" que emite `recogida` y un contador global que la escucha.
  3. Instanciar 5 monedas por código en posiciones aleatorias.
- 📊 *Diagrama:* dibuja el árbol de escena de tu mini-mundo.
- 🏗️ **Arquitectura:** practica "signal up": la moneda **no** sabe quién la cuenta; solo emite.
- ✅ **Entregable:** mini-escena con monedas recogibles vía señales.

---

### FASE 1 · Mundo 2D

#### Módulo 02 — Input y movimiento

- 🎯 **Objetivos:** leer input y mover un sprite con física 2D.
- 🧠 **Conceptos:** `Input`, `InputMap` (acciones personalizadas), `CharacterBody2D`, `velocity`, `move_and_slide()`, `_physics_process`.
- 🛠️ **Retos:**
  1. Mover un sprite libremente en 4/8 direcciones con acciones del `InputMap` (no teclas hardcodeadas).
  2. Cambiar la animación/sprite según la dirección.
  3. Añadir un sprint con un modificador de velocidad.
- 📚 *Lectura:* Docs → "Using CharacterBody2D" + "InputEvent".
- 🏗️ **Arquitectura:** define acciones en el InputMap desde ya (`move_up`, `move_down`...), nunca teclas literales.
- ✅ **Entregable:** personaje con movimiento libre y animaciones direccionales.

#### Módulo 03 — Grid Movement (núcleo de Pokémon) ⭐

- 🎯 **Objetivos:** movimiento por celdas tipo Pokémon (te mueves de tile en tile, no en píxeles libres).
- 🧠 **Conceptos:** matemática de grid (posición ↔ celda), `Tween` para interpolar el desplazamiento, bloqueo de input durante el movimiento, detección de colisión por celda (raycast o consulta al tilemap).
- 🐍→🔷 **Paralelismo:** la lógica de grid es pura matemática y estructuras de datos — terreno familiar desde Python.
- 🛠️ **Retos:**
  1. El personaje se mueve exactamente una celda por pulsación y se "engancha" a la rejilla.
  2. Mantener pulsado mueve en pasos discretos continuos.
  3. Encarar (girar sin moverse) si la celda destino está bloqueada — comportamiento clásico de Pokémon.
- 📊 *Diagrama:* deconstruye el ciclo de un paso (input → comprobar celda → tween → fin) como diagrama de flujo.
- 🎨 *Referencia:* observa cómo se mueve el jugador en Pokémon Emerald (timing, encarar).
- 🏗️ **Arquitectura:** este será un componente reutilizado por jugador y NPCs. Piénsalo ya como módulo aislado.
- ✅ **Entregable:** `GridMovement` funcional con colisión y "encarar".

#### Módulo 04 — TileMaps, capas y cámara

- 🎯 **Objetivos:** construir mapas con TileMaps, capas de colisión y cámara que sigue al jugador.
- 🧠 **Conceptos:** `TileMapLayer` (Godot 4.4+), tilesets, capas de colisión/navegación, `Camera2D` con límites y suavizado, capas Y-sort para profundidad.
- 🛠️ **Retos:**
  1. Pintar un pequeño pueblo con colisiones (casas, vallas).
  2. Cámara que sigue al jugador con `limit_*` para no salir del mapa.
  3. Y-sort para que el jugador pase por delante/detrás de objetos.
- 📚 *Lectura:* Docs → "Using TileMaps" + "Camera2D".
- ✅ **Entregable:** mapa jugable con colisiones y cámara.

> 🎮 **→ MINI-PROYECTO 1: "Explorador de Pueblo"** (ver sección de mini-proyectos)

---

### FASE 2 · Arquitectura

#### Módulo 05 — Máquinas de Estados Finitos (FSM) ⭐

- 🎯 **Objetivos:** implementar el patrón **State** para que el jugador (y luego NPCs y combate) no sea un `if/elif` gigante.
- 🧠 **Conceptos:** patrón State, FSM basada en nodos (cada estado es un nodo hijo de un `StateMachine`), transiciones, `enter()/exit()/update()`.
- 🐍→🔷 **Paralelismo:** es el patrón State clásico de POO; lo que cambia es implementarlo con nodos.
- 🛠️ **Retos:**
  1. Refactoriza al jugador a estados: `Idle`, `Moving`, `Interacting`.
  2. Añade un estado `Frozen` (sin control, p. ej. durante diálogos).
  3. Garantiza que el input solo se procesa en los estados que corresponde.
- 📊 *Diagrama:* **obligatorio** — diagrama de estados del jugador en Mermaid, pégalo en el README del módulo.
- 🏗️ **Arquitectura:** esta FSM es reutilizable. La volverás a usar en NPCs y en el combate por turnos.
- ✅ **Entregable:** jugador gobernado por FSM de nodos + diagrama.

#### Módulo 06 — Autoloads (Singletons) y EventBus

- 🎯 **Objetivos:** gestionar estado global y comunicación desacoplada entre sistemas.
- 🧠 **Conceptos:** Autoload, `GameManager`, **EventBus** (un Autoload que solo declara señales globales), cuándo usar un singleton y cuándo NO.
- 🐍→🔷 **Paralelismo:** un Autoload ≈ un módulo singleton importable desde cualquier sitio.
- 🛠️ **Retos:**
  1. `GameManager` que guarda estado de la partida (nombre del jugador, posición).
  2. `EventBus` con señal `dialogo_iniciado` / `dialogo_terminado`, y que el jugador entre en estado `Frozen` al escucharla.
  3. `AudioManager` para reproducir SFX desde cualquier parte.
- 📊 *Diagrama:* flujo de señales del EventBus (quién emite, quién escucha).
- 🏗️ **Arquitectura:** regla — el EventBus desacopla, pero no abuses; demasiadas señales globales también es deuda técnica.
- ✅ **Entregable:** trío `GameManager` + `EventBus` + `AudioManager`.

> 🎮 **→ MINI-PROYECTO 2: "Jugador con FSM + Managers"**

---

### FASE 3 · Datos y UI

#### Módulo 07 — Custom Resources: diseño orientado a datos ⭐⭐

- 🎯 **Objetivos:** modelar los datos de Pokémon (especies, movimientos, objetos) como **Recursos** (`.tres`). **El módulo más importante para la escalabilidad.**
- 🧠 **Conceptos:** `class_name X extends Resource`, `@export`, crear/guardar `.tres` desde el editor, cargar recursos, recursos que referencian otros recursos.
- 🐍→🔷 **Paralelismo:** un `Resource` con `@export` ≈ una `@dataclass` serializable. Pero aquí es editable visualmente en el Inspector y reusable entre escenas.
- 🛠️ **Retos:**
  1. Clase `SpeciesData` (nombre, tipos, stats base, lista de movimientos aprendibles).
  2. Clase `MoveData` (nombre, tipo, potencia, precisión, PP).
  3. Crea 3 especies y 5 movimientos como archivos `.tres`. **Sin tocar código** para añadir el cuarto.
- 📊 *Diagrama:* modelo entidad-relación de tus datos (Species → Moves, Trainer → Party → PokemonInstance).
- 🏗️ **Arquitectura:** distingue **datos de definición** (`SpeciesData`, inmutable) de **instancia en partida** (`PokemonInstance`: nivel, HP actual, IVs). Es la separación clave.
- ✅ **Entregable:** sistema de datos `.tres` para especies y movimientos + diagrama ER.

#### Módulo 08 — UI/UX con nodos Control

- 🎯 **Objetivos:** construir interfaces con el sistema de UI de Godot.
- 🧠 **Conceptos:** nodos `Control`, anclas y contenedores (`VBoxContainer`, `MarginContainer`), `Theme`, `Label`, `TextureProgressBar` (barras de HP), menús navegables con mando/teclado (`focus`).
- 🛠️ **Retos:**
  1. HUD con barra de HP que lee de un `PokemonInstance`.
  2. Menú principal navegable solo con teclado/mando.
  3. Un `Theme` reutilizable con la fuente y colores del juego.
- 📚 *Lectura:* Docs → "Control nodes / GUI / Size and anchors".
- 🏗️ **Arquitectura:** la UI **escucha** datos vía señales; no calcula lógica de juego.
- ✅ **Entregable:** menú principal + HUD de combate (maqueta).

#### Módulo 09 — Sistema de diálogos

- 🎯 **Objetivos:** cajas de texto tipo Pokémon, con efecto máquina de escribir e interacción con NPCs.
- 🧠 **Conceptos:** `RichTextLabel`, efecto typewriter con `Tween`/`Timer`, recurso `DialogueData`, área de interacción, integración con el EventBus (`dialogo_iniciado`).
- 🛠️ **Retos:**
  1. Caja de diálogo que muestra texto letra a letra y avanza con el botón A.
  2. NPC con el que interactúas al estar enfrente y pulsar A (usa el "encarar" del módulo 03).
  3. Diálogos como `Resource` (`.tres`), no hardcodeados.
- 📊 *Diagrama:* flujo de interacción (jugador encara NPC → detecta → emite señal → FSM a `Interacting` → diálogo → fin → `Idle`).
- 🏗️ **Arquitectura:** reutiliza FSM (estado `Interacting`), EventBus (congelar al jugador) y Resources (texto del diálogo). Aquí ves cómo encajan las piezas.
- ✅ **Entregable:** NPC con diálogo data-driven y efecto máquina de escribir.

> 🎮 **→ MINI-PROYECTO 3: "NPC, Diálogo y Menú"**

---

### FASE 4 · Sistemas tipo Pokémon

#### Módulo 10 — Guardado y carga (persistencia)

- 🎯 **Objetivos:** guardar y cargar la partida.
- 🧠 **Conceptos:** `FileAccess`, serialización (JSON o `var_to_bytes`/`ResourceSaver`), qué se guarda (posición, party, inventario, flags de progreso), slots de guardado, `SaveManager` (Autoload).
- 🐍→🔷 **Paralelismo:** muy cercano a Python — abrir archivo, serializar dict/objeto, escribir, leer. `FileAccess` ≈ `open()`.
- 🛠️ **Retos:**
  1. Guardar y restaurar posición y nombre del jugador.
  2. Serializar la party (lista de `PokemonInstance`).
  3. Sistema de 3 slots de guardado con metadatos (tiempo jugado, badges).
- 📊 *Diagrama:* qué campos se serializan y cómo se reconstruyen al cargar.
- 🏗️ **Arquitectura:** nunca guardes nodos; guarda **datos**. Reconstruye la escena a partir de los datos al cargar.
- ✅ **Entregable:** `SaveManager` con slots funcionales.

#### Módulo 11 — Inventario y sistema de objetos

- 🎯 **Objetivos:** mochila de objetos (pociones, poké balls...) con cantidades y categorías.
- 🧠 **Conceptos:** `ItemData` (Resource), inventario como estructura de datos, señales de cambio de inventario, integración con UI.
- 🛠️ **Retos:**
  1. `ItemData` con nombre, descripción, categoría, efecto.
  2. Inventario que añade/quita objetos y emite `inventario_cambiado`.
  3. UI de mochila por categorías que se actualiza vía señal.
- 🏗️ **Arquitectura:** patrón de "efecto" — cada objeto define qué hace, el sistema lo ejecuta. Evita un `match` gigante de nombres de objeto.
- ✅ **Entregable:** inventario data-driven con UI.

#### Módulo 12 — Sistema de turnos (combate) ⭐⭐

- 🎯 **Objetivos:** el combate por turnos, corazón de Pokémon.
- 🧠 **Conceptos:** **FSM de combate** (reutilizas el módulo 05), cola de acciones, orden por velocidad, cálculo de daño (tipos, STAB), animaciones secuenciadas, integración con UI de combate.
- 🛠️ **Retos:**
  1. Combate 1v1: elegir movimiento, resolver por orden de velocidad, aplicar daño, comprobar K.O.
  2. Tabla de efectividad de tipos como dato (no como `if` anidados).
  3. Flujo de turno como máquina de estados (`SelectAction → ResolveTurn → CheckEnd → ...`).
- 📊 *Diagrama:* **obligatorio** — FSM del flujo de combate + fórmula de daño descompuesta.
- 🎨 *Referencia:* deconstruye el flujo de un turno en Pokémon (selección, prioridad, daño, mensajes).
- 🏗️ **Arquitectura:** el combate consume `PokemonInstance` y `MoveData` (módulo 07), usa FSM (05), señales (06) y UI (08). Es la integración mayor del curso.
- ✅ **Entregable:** combate por turnos 1v1 funcional con tipos.

#### Módulo 13 — Encuentros, party y captura

- 🎯 **Objetivos:** encuentros aleatorios en hierba, gestión de party y mecánica de captura.
- 🧠 **Conceptos:** zonas de encuentro (tablas de probabilidad por zona como Resource), transición mapa→combate→mapa preservando estado, captura, gestión de los 6 de party.
- 🛠️ **Retos:**
  1. Pisar hierba alta tiene probabilidad de iniciar combate (tabla de encuentros data-driven).
  2. Transición a la escena de combate y vuelta sin perder el estado del mundo.
  3. Mecánica de captura con fórmula y party limitada a 6.
- 📊 *Diagrama:* flujo de transición de escenas (mundo ↔ combate) y qué estado persiste.
- 🏗️ **Arquitectura:** patrón de transición de escenas; el `GameManager` orquesta, las escenas no se conocen entre sí.
- ✅ **Entregable:** encuentros funcionales con captura.

> 🎮 **→ MINI-PROYECTO 4: "Combate 1v1 con encuentros"**

---

### FASE 5 · Integración

#### Módulo 14 — Optimización, organización y escalabilidad

- 🎯 **Objetivos:** preparar el código para crecer sin colapsar.
- 🧠 **Conceptos:** organización final de carpetas, naming conventions, `class_name` para todo lo reutilizable, pooling de objetos, profiling con el debugger, testing básico (GUT opcional), gestión de dependencias entre Autoloads.
- 🛠️ **Retos:**
  1. Auditar el proyecto: ¿hay lógica en la presentación? ¿`if` que deberían ser datos?
  2. Documentar las decisiones de arquitectura en `docs/arquitectura.md`.
  3. Escribir 2-3 tests de la fórmula de daño (lógica pura, fácil de testear).
- 📊 *Diagrama:* el árbol completo de Autoloads y sus dependencias.
- ✅ **Entregable:** proyecto auditado, documentado y listo para el capstone.

---

## 🎮 Mini-proyectos (intercalados)

Cada mini-proyecto **recombina** habilidades de los módulos previos. Vive en `mini-proyectos/` con su propio README y devlog.

| # | Nombre | Tras módulos | Combina | Entregable |
|---|---|---|---|---|
| **1** | **Explorador de Pueblo** | 02–04 | Grid movement + TileMaps + cámara + colisiones | Pueblo jugable donde caminas por celdas con colisiones. |
| **2** | **Jugador con FSM + Managers** | 05–06 | FSM + Autoloads + EventBus | Refactor del explorador: jugador gobernado por estados y managers globales. |
| **3** | **NPC, Diálogo y Menú** | 07–09 | Resources + UI + diálogos + EventBus | Pueblo con NPCs que hablan (texto data-driven) y menú de pausa. |
| **4** | **Combate 1v1 con encuentros** | 10–13 | Turnos + datos + guardado + transiciones | Caminas por hierba, salta un combate por turnos, guardas la partida. |

> Regla de los mini-proyectos: **no añadas dependencias nuevas**, solo recombina lo que ya sabes. Si necesitas algo que no has visto, es señal de que falta un módulo.

---

## 🏆 Proyecto final (Capstone): Vertical Slice

Un **vertical slice** es una porción jugable que demuestra *todos* los sistemas, aunque sea pequeña en contenido. No es "el juego entero": es la prueba de que tu arquitectura aguanta.

### Alcance mínimo del slice

- 🗺️ **1 pueblo + 1 ruta** conectados, con grid movement y colisiones.
- 💬 **2-3 NPCs** con diálogo data-driven (uno te da tu primer Pokémon).
- 🌿 **Encuentros** en la hierba de la ruta (tabla de 2-3 especies).
- ⚔️ **Combate por turnos** completo con tipos, captura y K.O.
- 🎒 **Inventario** con pociones y poké balls usables en combate.
- 💾 **Guardado/carga** en 1 slot.
- 🎵 **Música y SFX** vía `AudioManager`.

### Criterios de "arquitectura sana"

- [ ] Añadir una especie/movimiento/objeto nuevo = crear un `.tres`, **cero código**.
- [ ] Ningún `if/elif` gigante de control de estado (todo en FSMs).
- [ ] Sistemas lejanos se comunican por EventBus, no por referencias directas.
- [ ] Datos, lógica y presentación están separados.
- [ ] El guardado serializa datos, nunca nodos.

> 📊 Diagrama final recomendado: la **arquitectura global** del slice (capas, autoloads, flujo de una partida de principio a fin). Es tu "carta de presentación" del repo.

---

## 🧩 Plantilla de estructura interna del proyecto Godot

Para el capstone (y desde el módulo 10), organiza el *proyecto Godot* así:

```
proyecto-godot/
├── project.godot
├── globals/                 # Autoloads (singletons)
│   ├── game_manager.gd
│   ├── event_bus.gd
│   ├── audio_manager.gd
│   └── save_manager.gd
│
├── actors/                  # entidades como escenas autocontenidas
│   ├── player/
│   │   ├── player.tscn
│   │   ├── player.gd
│   │   └── states/          # estados de la FSM del jugador
│   └── npc/
│
├── components/              # nodos reutilizables (composición)
│   ├── grid_movement/
│   ├── state_machine/
│   └── interaction_area/
│
├── world/                   # mapas
│   ├── pueblo_inicial/
│   └── ruta_01/
│
├── ui/                      # interfaces
│   ├── hud/
│   ├── dialogue_box/
│   ├── menus/
│   └── themes/
│
├── battle/                  # sistema de combate
│   ├── battle_scene.tscn
│   ├── battle_state_machine/
│   └── battle_ui/
│
├── systems/                 # lógica pura (sin presentación)
│   ├── damage_calculator.gd
│   ├── type_chart.gd
│   └── encounter_system.gd
│
├── data/                    # diseño orientado a datos
│   ├── classes/             # definiciones Resource (class_name)
│   │   ├── species_data.gd
│   │   ├── move_data.gd
│   │   ├── item_data.gd
│   │   └── pokemon_instance.gd
│   ├── species/             # *.tres
│   ├── moves/               # *.tres
│   └── items/               # *.tres
│
├── assets/
│   ├── sprites/
│   ├── tilesets/
│   ├── audio/{music,sfx}/
│   └── fonts/
│
└── tests/                   # opcional (GUT) — lógica pura testeable
```

**Convenciones:**
- Archivos y carpetas en `snake_case`; `class_name` en `PascalCase`.
- Una escena reutilizable = una carpeta con su `.tscn`, su `.gd` y sus sub-recursos.
- `systems/` no contiene nodos de presentación: es lógica pura, fácil de testear.
- `data/classes/` define *qué son* las cosas; `data/species|moves|items/` son las *instancias* `.tres`.

---

## ✅ Seguimiento de progreso

> Marca cada casilla al cerrar su entregable. Útil como checklist y como evidencia de avance en el repo.

**Fase 0 · Cimientos**
- [ ] 00 — Fundamentos y cheatsheet
- [ ] 01 — Nodos, escenas y señales

**Fase 1 · Mundo 2D**
- [ ] 02 — Input y movimiento
- [ ] 03 — Grid movement ⭐
- [ ] 04 — TileMaps y cámara
- [ ] 🎮 Mini-proyecto 1 — Explorador de Pueblo

**Fase 2 · Arquitectura**
- [ ] 05 — Máquinas de estados ⭐
- [ ] 06 — Autoloads y EventBus
- [ ] 🎮 Mini-proyecto 2 — Jugador con FSM

**Fase 3 · Datos y UI**
- [ ] 07 — Resources / datos ⭐⭐
- [ ] 08 — UI/UX
- [ ] 09 — Diálogos
- [ ] 🎮 Mini-proyecto 3 — NPC, diálogo y menú

**Fase 4 · Sistemas Pokémon**
- [ ] 10 — Guardado y carga
- [ ] 11 — Inventario
- [ ] 12 — Sistema de turnos ⭐⭐
- [ ] 13 — Encuentros y party
- [ ] 🎮 Mini-proyecto 4 — Combate 1v1

**Fase 5 · Integración**
- [ ] 14 — Escalabilidad
- [ ] 🏆 Capstone — Vertical slice

---

## 🔗 Recursos

> Mantén una lista viva en `recursos/enlaces.md`. Punto de partida:

**Documentación oficial (tu fuente primaria)**
- Godot Docs — `https://docs.godotengine.org/` (sección 2D, GDScript reference, "Your first 2D game").
- GDScript style guide oficial (para naming y formato consistente).

**Tutoriales de calidad (replicación dirigida)**
- **GDQuest** — patrones, FSM y buenas prácticas de arquitectura en Godot 4.
- **HeartBeast** — series de RPG por tiles (muy cercano a Pokémon).
- **Brackeys** — fundamentos de Godot 4 (ahora cubre Godot).
- **KidsCanCode / Godotneers** — recetas concretas (grid movement, diálogos).

**Específico tipo Pokémon (deconstrucción)**
- Busca tutoriales de "Godot 4 Pokémon-style / grid-based RPG / turn-based battle".
- Proyectos open source en GitHub de RPGs por tiles en Godot para leer arquitectura real.

**Assets libres (CC0)**
- Kenney.nl, itch.io (filtro CC0), OpenGameArt — para placeholders del repo público.

**Herramientas**
- Mermaid (diagramas en Markdown), Excalidraw, draw.io.

---

### 📌 Recordatorios finales

- **Diagrama antes de codear** cada sistema con estados o flujo de datos.
- **Datos en `.tres`, no en código.** Si añadir contenido te obliga a editar scripts, refactoriza.
- **Una rama por módulo, commits pequeños, una nota de devlog por sesión.**
- **Assets libres en el repo público.** Nada oficial de Pokémon en GitHub.
- Cuando algo "se siente desordenado", probablemente falta una **señal**, un **Resource** o un **estado** de FSM.

---

*Plan de estudios generado como documento de planificación. Adáptalo, recórtalo o amplíalo según tu ritmo: es un esqueleto, no un dogma.*
