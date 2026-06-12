# Módulo 02 — Input y movimiento

> Leer input y mover un personaje con física 2D.

**Fase:** 1 · Mundo 2D  
**Prerrequisitos:** Módulos 00–01  
**Estado:** ⬜ Pendiente · 🔄 En curso · ✅ Completado

---

## 🎯 Objetivos

- Definir acciones en el `InputMap` (nunca teclas hardcodeadas).
- Mover un `CharacterBody2D` con `move_and_slide()`.
- Cambiar animación según la dirección.

## 🧩 El reto (empieza aquí, sin mirar la solución)

Mueve un sprite en 4/8 direcciones usando acciones del InputMap (`move_up`, `move_down`...), con animación direccional. Añade un sprint.

> Intenta resolverlo tú primero. Cuando te atasques, pide a Claude Code la **explicación y el diagrama**, no el código.

## 🧠 Conceptos clave

- `Input`, `InputMap`
- `CharacterBody2D`, `velocity`, `move_and_slide()`
- `_physics_process`

## 🛠️ Ejercicios prácticos

1. Movimiento libre con acciones del InputMap.
2. Sprite/animación según dirección.
3. Sprint con modificador de velocidad.

## 📚📊🎨 Recursos a insertar

- 📚 Docs → "Using CharacterBody2D" + "InputEvent".

## 🏗️ Nota de arquitectura

Define las acciones en el InputMap desde el principio. Nunca `Input.is_key_pressed(KEY_W)` literal.

## ✅ Entregable

Personaje con movimiento libre y animaciones direccionales.

## 📝 Devlog

Apunta tu progreso en [`notas.md`](./notas.md) (una entrada por sesión).
