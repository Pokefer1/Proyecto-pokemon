# Módulo 09 — Sistema de diálogos

> Cajas de texto tipo Pokémon con efecto máquina de escribir e interacción con NPCs.

**Fase:** 3 · Datos y UI  
**Prerrequisitos:** Módulos 07–08  
**Estado:** ⬜ Pendiente · 🔄 En curso · ✅ Completado

---

## 🎯 Objetivos

- Mostrar texto letra a letra con `RichTextLabel` + `Tween`/`Timer`.
- Modelar los diálogos como `Resource`.
- Integrar la interacción con la FSM y el EventBus.

## 🧩 El reto (empieza aquí, sin mirar la solución)

Un NPC con el que interactúas al estar enfrente (usa el "encarar" del módulo 03) y pulsar A; muestra un diálogo data-driven con efecto máquina de escribir.

> Intenta resolverlo tú primero. Cuando te atasques, pide a Claude Code la **explicación y el diagrama**, no el código.

## 🧠 Conceptos clave

- `RichTextLabel`, typewriter
- `DialogueData` (Resource)
- `Area2D` de interacción
- Integración con EventBus (`dialogo_iniciado`)

## 🛠️ Ejercicios prácticos

1. Caja de diálogo letra a letra, avanza con A.
2. NPC interactuable estando enfrente.
3. Diálogos como `.tres`, no hardcodeados.

## 📚📊🎨 Recursos a insertar

- 📊 Flujo: jugador encara NPC → detecta → emite señal → FSM a `Interacting` → diálogo → `Idle`.

## 🏗️ Nota de arquitectura

Aquí ves encajar todo: FSM (estado `Interacting`), EventBus (congelar al jugador) y Resources (texto del diálogo).

## ✅ Entregable

NPC con diálogo data-driven y typewriter.

> 🎮 **Después de este módulo → Mini-Proyecto 3: NPC, Diálogo y Menú.**

## 📝 Devlog

Apunta tu progreso en [`notas.md`](./notas.md) (una entrada por sesión).
