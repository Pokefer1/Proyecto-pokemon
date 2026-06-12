# Módulo 00 — Fundamentos del motor y GDScript

> Instalar Godot, dominar el editor y traducir tu Python mental a GDScript.

**Fase:** 0 · Cimientos  
**Prerrequisitos:** Ninguno  
**Estado:** ⬜ Pendiente · 🔄 En curso · ✅ Completado

---

## 🎯 Objetivos

- Instalar Godot 4.6.x y conocer el editor.
- Entender el ciclo de vida (`_init`, `_ready`, `_process`, `_physics_process`).
- Escribir GDScript con tipado estático apoyándote en tu base de Python.

## 🧩 El reto (empieza aquí, sin mirar la solución)

Haz un proyecto que muestre en pantalla un contador de segundos que sube usando `delta`, y que tenga una variable de velocidad **exportada** y editable desde el Inspector. Sin mirar tutoriales paso a paso.

> Intenta resolverlo tú primero. Cuando te atasques, pide a Claude Code la **explicación y el diagrama**, no el código.

## 🧠 Conceptos clave

- Editor, escena vs nodo
- `_ready()` y `_process(delta)`
- `@export` y tipado estático
- Consola y debugger

## 🐍→🔷 Paralelismo con Python

`_init()` ≈ `__init__`. `_ready()` = "ya estoy en el árbol, inicialízame". El resto de sintaxis: ver `docs/00-cheatsheet-gdscript.md`.

## 🛠️ Ejercicios prácticos

1. "Hola mundo" que imprime en consola y muestra una `Label`.
2. Contador que suma `delta` y lo muestra en pantalla.
3. `@export var velocidad: float` que aparezca en el Inspector.

## 📚📊🎨 Recursos a insertar

- 📚 Godot Docs → "Step by step / Scripting" + "GDScript reference".
- 📊 Esquema del árbol de tu primera escena.

## 🏗️ Nota de arquitectura

Crea ya `docs/00-cheatsheet-gdscript.md` (si no existe) y el `.gitignore`.

## ✅ Entregable

Proyecto con un contador en pantalla + cheatsheet commiteada.

## 📝 Devlog

Apunta tu progreso en [`notas.md`](./notas.md) (una entrada por sesión).
