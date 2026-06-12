# Módulo 12 — Sistema de turnos (combate) ⭐⭐

> El combate por turnos: el corazón de Pokémon. La integración mayor del curso.

**Fase:** 4 · Sistemas Pokémon  
**Prerrequisitos:** Módulos 05, 07, 08  
**Estado:** ⬜ Pendiente · 🔄 En curso · ✅ Completado

---

## 🎯 Objetivos

- Modelar el flujo de combate como FSM (reusando el módulo 05).
- Resolver acciones por orden de velocidad.
- Calcular daño con tipos y STAB de forma data-driven.

## 🧩 El reto (empieza aquí, sin mirar la solución)

Combate 1v1: elegir movimiento, resolver por velocidad, aplicar daño con tabla de tipos (como dato, no `if` anidados), comprobar K.O. El flujo, como máquina de estados.

> Intenta resolverlo tú primero. Cuando te atasques, pide a Claude Code la **explicación y el diagrama**, no el código.

## 🧠 Conceptos clave

- FSM de combate (`SelectAction → ResolveTurn → CheckEnd`)
- Cola de acciones, orden por velocidad
- Cálculo de daño (tipos, STAB)
- Animaciones secuenciadas + UI

## 🐍→🔷 Paralelismo con Python

El cálculo de daño y la tabla de tipos son lógica pura: escríbelos en `systems/` y testéalos como harías en Python.

## 🛠️ Ejercicios prácticos

1. Combate 1v1 completo con K.O.
2. Tabla de efectividad de tipos como dato.
3. Flujo de turno como FSM.

## 📚📊🎨 Recursos a insertar

- 📊 **Obligatorio**: FSM del combate + fórmula de daño descompuesta.
- 🎨 Deconstruye un turno de Pokémon (selección, prioridad, daño, mensajes).

## 🏗️ Nota de arquitectura

Consume `PokemonInstance` y `MoveData` (07), usa FSM (05), señales (06) y UI (08). Si algo no encaja, revisa los módulos previos.

## ✅ Entregable

Combate por turnos 1v1 funcional con tipos.

## 📝 Devlog

Apunta tu progreso en [`notas.md`](./notas.md) (una entrada por sesión).
