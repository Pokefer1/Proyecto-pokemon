# Cheatsheet · Python → GDScript

Tu mapa de traducción mental. Amplíalo a medida que descubras más diferencias.

| Python | GDScript | Diferencia clave |
|---|---|---|
| `def foo(x):` | `func foo(x):` | `func` en vez de `def`. |
| `True` / `False` / `None` | `true` / `false` / `null` | Minúsculas. |
| `print(f"hola {x}")` | `print("hola %s" % x)` | **No hay f-strings.** Usa `%` o `str()`. |
| `len(lista)` | `lista.size()` | Método, no función global. |
| `x: int = 5` | `var x: int = 5` | El tipado estático mejora rendimiento y autocompletado. Úsalo siempre. |
| `lista: list[int]` | `var lista: Array[int]` | Arrays tipados. |
| `dict = {}` | `var dict := {}` | `:=` infiere el tipo. |
| `import modulo` | `preload("res://x.gd")` / `load(...)` | Cargas por ruta `res://`. |
| `class Foo:` | `class_name Foo` + `extends Node` | Toda clase hereda de un Nodo / Resource / RefCounted. |
| `__init__(self)` | `func _init():` | Constructor. |
| `@property` / decoradores | `@export`, `@onready`, `@export_range` | Anotaciones. `@export` expone en el Inspector. |
| list comprehension | (no nativa) | Bucles, o `.map()` / `.filter()` con `Callable`. |
| `raise Exception` | (no hay excepciones) | `assert()`, valores de retorno, `push_error()`. |
| callbacks / observer | `signal` + `emit` + `connect` | El patrón Observer es de primera clase. |

## Los 3 conceptos que no existen en Python

1. **Árbol de nodos / escenas** — tu programa *es* un árbol de objetos vivos.
2. **Señales** — comunicación desacoplada por eventos (Observer nativo).
3. **Recursos (`Resource`, `.tres`)** — datos serializables reutilizables. Un `Resource` con `@export` ≈ una `@dataclass` serializable y editable en el Inspector.

## Ciclo de vida útil

- `_init()` → al crear el objeto (antes de entrar al árbol).
- `_ready()` → cuando el nodo y sus hijos ya están en el árbol. Aquí va la inicialización.
- `_process(delta)` → cada frame (lógica visual).
- `_physics_process(delta)` → paso de física fijo (movimiento, colisiones).
