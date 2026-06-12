# Módulo 07 — Custom Resources: diseño orientado a datos ⭐⭐

> Modelar Pokémon, movimientos y objetos como Recursos (.tres). El módulo clave para la escalabilidad.

**Fase:** 3 · Datos y UI  
**Prerrequisitos:** Módulos 05–06  
**Estado:** ⬜ Pendiente · 🔄 En curso · ✅ Completado

---

## 🎯 Objetivos

- Crear clases `Resource` con `class_name` y `@export`.
- Crear y guardar archivos `.tres` desde el editor.
- Distinguir datos de definición (inmutables) de instancia en partida.

## 🧩 El reto (empieza aquí, sin mirar la solución)

Crea `SpeciesData` y `MoveData` como `Resource`. Da de alta 3 especies y 5 movimientos como `.tres`. Añadir una cuarta especie debe ser crear un `.tres`, **sin tocar código**.

> Intenta resolverlo tú primero. Cuando te atasques, pide a Claude Code la **explicación y el diagrama**, no el código.

## 🧠 Conceptos clave

- `class_name X extends Resource`
- `@export`, crear/guardar `.tres`
- Recursos que referencian recursos
- Definición vs instancia

## 🐍→🔷 Paralelismo con Python

Un `Resource` con `@export` ≈ una `@dataclass` serializable, pero editable en el Inspector y reutilizable entre escenas.

## 🛠️ Ejercicios prácticos

1. `SpeciesData` (nombre, tipos, stats base, movimientos aprendibles).
2. `MoveData` (nombre, tipo, potencia, precisión, PP).
3. 3 especies + 5 movimientos como `.tres`.

## 📚📊🎨 Recursos a insertar

- 📊 Modelo entidad-relación: `Species → Moves`, `Trainer → Party → PokemonInstance`.

## 🏗️ Nota de arquitectura

Separa **definición** (`SpeciesData`, inmutable) de **instancia** (`PokemonInstance`: nivel, HP actual, IVs). Es la distinción más importante del proyecto.

## ✅ Entregable

Sistema de datos `.tres` para especies y movimientos + diagrama ER.

## 📝 Devlog

Apunta tu progreso en [`notas.md`](./notas.md) (una entrada por sesión).
