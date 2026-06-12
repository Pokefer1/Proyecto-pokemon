# Módulo 08 — UI/UX con nodos Control

> Construir interfaces con el sistema de UI de Godot.

**Fase:** 3 · Datos y UI  
**Prerrequisitos:** Módulo 07  
**Estado:** ⬜ Pendiente · 🔄 En curso · ✅ Completado

---

## 🎯 Objetivos

- Usar nodos `Control`, anclas y contenedores.
- Crear un `Theme` reutilizable.
- Menús navegables con teclado/mando (`focus`).

## 🧩 El reto (empieza aquí, sin mirar la solución)

Crea un HUD con barra de HP que lee de un `PokemonInstance` y un menú principal navegable solo con teclado/mando.

> Intenta resolverlo tú primero. Cuando te atasques, pide a Claude Code la **explicación y el diagrama**, no el código.

## 🧠 Conceptos clave

- Nodos `Control`, anclas
- `VBoxContainer`, `MarginContainer`
- `Theme`, `TextureProgressBar`
- Navegación por `focus`

## 🛠️ Ejercicios prácticos

1. HUD con barra de HP ligada a un `PokemonInstance`.
2. Menú principal navegable con teclado.
3. `Theme` reutilizable (fuente + colores).

## 📚📊🎨 Recursos a insertar

- 📚 Docs → "Control nodes / GUI / Size and anchors".

## 🏗️ Nota de arquitectura

La UI **escucha** datos vía señales; no calcula lógica de juego.

## ✅ Entregable

Menú principal + HUD de combate (maqueta).

## 📝 Devlog

Apunta tu progreso en [`notas.md`](./notas.md) (una entrada por sesión).
