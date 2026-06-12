# Módulo 05 — Máquinas de Estados Finitos (FSM) ⭐

> El patrón State con nodos, para que el jugador no sea un `if/elif` gigante.

**Fase:** 2 · Arquitectura  
**Prerrequisitos:** Módulos 03–04  
**Estado:** ⬜ Pendiente · 🔄 En curso · ✅ Completado

---

## 🎯 Objetivos

- Implementar una `StateMachine` donde cada estado es un nodo hijo.
- Definir `enter()/exit()/update()` y transiciones.
- Procesar input solo en los estados pertinentes.

## 🧩 El reto (empieza aquí, sin mirar la solución)

Refactoriza al jugador a estados (`Idle`, `Moving`, `Interacting`, `Frozen`) usando una FSM de nodos. El input solo se procesa donde corresponde.

> Intenta resolverlo tú primero. Cuando te atasques, pide a Claude Code la **explicación y el diagrama**, no el código.

## 🧠 Conceptos clave

- Patrón State
- FSM basada en nodos
- Transiciones, `enter/exit/update`

## 🐍→🔷 Paralelismo con Python

Es el patrón State clásico de POO; lo nuevo es implementarlo con nodos hijos.

## 🛠️ Ejercicios prácticos

1. Estados `Idle` / `Moving` / `Interacting`.
2. Estado `Frozen` (sin control, p. ej. durante diálogos).
3. Input procesado solo en el estado correcto.

## 📚📊🎨 Recursos a insertar

- 📊 **Obligatorio**: diagrama de estados del jugador en Mermaid, pégalo aquí abajo.

## 🏗️ Nota de arquitectura

Esta FSM es reutilizable: la usarás en NPCs y en el combate por turnos. Hazla genérica.

## ✅ Entregable

Jugador gobernado por FSM de nodos + diagrama de estados.

## 📝 Devlog

Apunta tu progreso en [`notas.md`](./notas.md) (una entrada por sesión).
