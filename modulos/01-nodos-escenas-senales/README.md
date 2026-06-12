# Módulo 01 — Nodos, escenas y señales

> El árbol de nodos, instanciar escenas y el patrón de señales (el mayor cambio mental respecto a Python).

**Fase:** 0 · Cimientos  
**Prerrequisitos:** Módulo 00  
**Estado:** ⬜ Pendiente · 🔄 En curso · ✅ Completado

---

## 🎯 Objetivos

- Entender el árbol de nodos y las escenas reutilizables.
- Instanciar escenas por código.
- Usar señales: `signal`, `emit`, `connect`.

## 🧩 El reto (empieza aquí, sin mirar la solución)

Crea una escena "moneda" que emita una señal `recogida` al ser tocada, y un contador que la escuche y sume. La moneda NO debe saber quién la cuenta.

> Intenta resolverlo tú primero. Cuando te atasques, pide a Claude Code la **explicación y el diagrama**, no el código.

## 🧠 Conceptos clave

- `Node`, `Node2D`, `.tscn`
- `preload` + `instantiate`, `add_child`
- `signal` / `emit` / `connect`
- `get_node` / `$`, `@onready`

## 🐍→🔷 Paralelismo con Python

Una señal es como suscribir un callback a un evento, pero nativo del motor. `connect` ≈ registrar un observer.

## 🛠️ Ejercicios prácticos

1. Botón que al pulsarse emite señal y otro nodo cambia un texto.
2. Escena "moneda" con señal `recogida` + contador que escucha.
3. Instanciar 5 monedas en posiciones aleatorias por código.

## 📚📊🎨 Recursos a insertar

- 📊 Dibuja el árbol de escena de tu mini-mundo.
- 📚 Docs → "Signals" y "Instancing".

## 🏗️ Nota de arquitectura

Practica "signal up": el hijo emite, no conoce a su padre. Es la base de la reutilización.

## ✅ Entregable

Mini-escena con monedas recogibles vía señales.

## 📝 Devlog

Apunta tu progreso en [`notas.md`](./notas.md) (una entrada por sesión).
