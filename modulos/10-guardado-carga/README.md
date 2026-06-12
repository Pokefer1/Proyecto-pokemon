# Módulo 10 — Guardado y carga (persistencia)

> Guardar y cargar la partida serializando datos, nunca nodos.

**Fase:** 4 · Sistemas Pokémon  
**Prerrequisitos:** Módulos 07–09  
**Estado:** ⬜ Pendiente · 🔄 En curso · ✅ Completado

---

## 🎯 Objetivos

- Usar `FileAccess` para leer/escribir.
- Decidir qué se serializa (posición, party, inventario, flags).
- Implementar slots de guardado con metadatos.

## 🧩 El reto (empieza aquí, sin mirar la solución)

Crea un `SaveManager` (Autoload) con 3 slots que guarde y restaure posición, nombre y party (lista de `PokemonInstance`), con metadatos (tiempo jugado).

> Intenta resolverlo tú primero. Cuando te atasques, pide a Claude Code la **explicación y el diagrama**, no el código.

## 🧠 Conceptos clave

- `FileAccess` (≈ `open()`)
- Serialización (JSON o `ResourceSaver`)
- Slots y metadatos

## 🐍→🔷 Paralelismo con Python

Muy cercano a Python: abrir archivo, serializar, escribir, leer. `FileAccess` ≈ `open()`.

## 🛠️ Ejercicios prácticos

1. Guardar/restaurar posición y nombre.
2. Serializar la party.
3. 3 slots con metadatos.

## 📚📊🎨 Recursos a insertar

- 📊 Diagrama de qué campos se serializan y cómo se reconstruyen al cargar.

## 🏗️ Nota de arquitectura

**Nunca guardes nodos.** Guarda datos y reconstruye la escena a partir de ellos.

## ✅ Entregable

`SaveManager` con slots funcionales.

## 📝 Devlog

Apunta tu progreso en [`notas.md`](./notas.md) (una entrada por sesión).
