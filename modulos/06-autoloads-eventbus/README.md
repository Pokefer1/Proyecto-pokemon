# Módulo 06 — Autoloads (Singletons) y EventBus

> Estado global y comunicación desacoplada entre sistemas.

**Fase:** 2 · Arquitectura  
**Prerrequisitos:** Módulo 05  
**Estado:** ⬜ Pendiente · 🔄 En curso · ✅ Completado

---

## 🎯 Objetivos

- Crear Autoloads: `GameManager`, `EventBus`, `AudioManager`.
- Usar el `EventBus` para conectar sistemas lejanos sin acoplarlos.
- Saber cuándo NO usar un singleton.

## 🧩 El reto (empieza aquí, sin mirar la solución)

Crea un `EventBus` con señales `dialogo_iniciado`/`dialogo_terminado`. Haz que el jugador pase a estado `Frozen` al escuchar `dialogo_iniciado`, sin que el diálogo conozca al jugador.

> Intenta resolverlo tú primero. Cuando te atasques, pide a Claude Code la **explicación y el diagrama**, no el código.

## 🧠 Conceptos clave

- Autoload
- `GameManager` (estado de partida)
- `EventBus` (señales globales)
- `AudioManager`

## 🐍→🔷 Paralelismo con Python

Un Autoload ≈ un módulo singleton importable desde cualquier sitio.

## 🛠️ Ejercicios prácticos

1. `GameManager` con nombre y posición del jugador.
2. `EventBus` + jugador que se congela al iniciar diálogo.
3. `AudioManager` para SFX desde cualquier parte.

## 📚📊🎨 Recursos a insertar

- 📊 Diagrama del flujo de señales del EventBus (quién emite, quién escucha).

## 🏗️ Nota de arquitectura

El EventBus desacopla, pero no abuses: demasiadas señales globales también son deuda técnica.

## ✅ Entregable

Trío `GameManager` + `EventBus` + `AudioManager`.

> 🎮 **Después de este módulo → Mini-Proyecto 2: Jugador con FSM + Managers.**

## 📝 Devlog

Apunta tu progreso en [`notas.md`](./notas.md) (una entrada por sesión).
