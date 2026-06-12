# 🎮 Mini-Proyecto — Jugador con FSM + Managers

> Refactor del explorador: el jugador pasa a estar gobernado por una máquina de estados y por managers globales.

**Se hace tras:** Módulos 05–06  
**Combina:** FSM + Autoloads + EventBus  
**Estado:** ⬜ Pendiente · 🔄 En curso · ✅ Completado

---

## 🎯 Objetivo

Convertir el código "suelto" del mini 1 en una base con arquitectura sana, sin añadir mecánicas nuevas.

## ✅ Requisitos (checklist)

- [ ] Jugador con FSM (`Idle`, `Moving`, `Interacting`, `Frozen`).
- [ ] `GameManager`, `EventBus` y `AudioManager` como Autoloads.
- [ ] Una señal del EventBus que congele al jugador (prueba de concepto).
- [ ] Mismo gameplay que el mini 1, pero código reorganizado.

## 📏 Regla del mini-proyecto

Cero mecánicas nuevas. Esto es puro refactor arquitectónico: si el juego se ve igual pero el código está más limpio, has ganado.

## 🧪 Cómo abordarlo con Claude Code

1. Pídele que te ayude a **planificar** qué piezas de módulos anteriores reutilizas (diagrama).
2. Implementa tú; pide revisión que respete tu estructura.
3. Al cerrar, anota en [`notas.md`](./notas.md) qué te costó integrar y qué reutilizaste.

## 📝 Devlog

Ver [`notas.md`](./notas.md).
