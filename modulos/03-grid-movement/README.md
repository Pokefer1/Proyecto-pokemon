# Módulo 03 — Grid Movement (núcleo de Pokémon) ⭐

> Movimiento por celdas tipo Pokémon: te mueves de tile en tile, no en píxeles libres.

**Fase:** 1 · Mundo 2D  
**Prerrequisitos:** Módulo 02  
**Estado:** ⬜ Pendiente · 🔄 En curso · ✅ Completado

---

## 🎯 Objetivos

- Convertir posición ↔ celda.
- Interpolar el paso con `Tween` y bloquear input durante el movimiento.
- Detectar colisión por celda y "encarar" sin moverse.

## 🧩 El reto (empieza aquí, sin mirar la solución)

El personaje se mueve exactamente una celda por pulsación, enganchado a la rejilla, y si la celda destino está bloqueada solo gira a mirarla (encarar), como en Pokémon.

> Intenta resolverlo tú primero. Cuando te atasques, pide a Claude Code la **explicación y el diagrama**, no el código.

## 🧠 Conceptos clave

- Matemática de grid (posición/celda, `snapped`)
- `Tween` para el desplazamiento
- Bloqueo de input durante el paso
- Colisión por celda (raycast o consulta al tilemap)

## 🐍→🔷 Paralelismo con Python

La lógica de grid es matemática y estructuras de datos puras: terreno familiar desde Python.

## 🛠️ Ejercicios prácticos

1. Mover exactamente una celda por pulsación, alineado a la rejilla.
2. Mantener pulsado = pasos discretos continuos.
3. Encarar si la celda destino está bloqueada.

## 📚📊🎨 Recursos a insertar

- 📊 Deconstruye el ciclo de un paso (input → comprobar celda → tween → fin) como diagrama de flujo.
- 🎨 Observa el timing del movimiento en Pokémon Emerald como referencia.

## 🏗️ Nota de arquitectura

Hazlo como **componente reutilizable** (`GridMovement`): lo usarán jugador y NPCs. No lo metas todo dentro de `player.gd`.

## ✅ Entregable

Componente `GridMovement` con colisión y "encarar".

## 📝 Devlog

Apunta tu progreso en [`notas.md`](./notas.md) (una entrada por sesión).
