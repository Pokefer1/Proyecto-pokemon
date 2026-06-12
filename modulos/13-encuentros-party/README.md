# Módulo 13 — Encuentros, party y captura

> Encuentros aleatorios en hierba, gestión de party y mecánica de captura.

**Fase:** 4 · Sistemas Pokémon  
**Prerrequisitos:** Módulos 10–12  
**Estado:** ⬜ Pendiente · 🔄 En curso · ✅ Completado

---

## 🎯 Objetivos

- Definir tablas de encuentro por zona como Resource.
- Transicionar mundo↔combate↔mundo preservando estado.
- Implementar captura y party limitada a 6.

## 🧩 El reto (empieza aquí, sin mirar la solución)

Pisar hierba alta inicia un combate según una tabla de encuentros data-driven; al terminar, vuelves al mundo sin perder estado. Añade captura y límite de 6 en la party.

> Intenta resolverlo tú primero. Cuando te atasques, pide a Claude Code la **explicación y el diagrama**, no el código.

## 🧠 Conceptos clave

- Tablas de encuentro (Resource)
- Transición de escenas preservando estado
- Captura (fórmula)
- Gestión de party

## 🛠️ Ejercicios prácticos

1. Encuentros por probabilidad en hierba alta.
2. Transición a combate y vuelta sin perder el mundo.
3. Captura + party de máx. 6.

## 📚📊🎨 Recursos a insertar

- 📊 Diagrama de transición de escenas (mundo ↔ combate) y qué estado persiste.

## 🏗️ Nota de arquitectura

El `GameManager` orquesta la transición; las escenas no se conocen entre sí.

## ✅ Entregable

Encuentros funcionales con captura.

> 🎮 **Después de este módulo → Mini-Proyecto 4: Combate 1v1 con encuentros.**

## 📝 Devlog

Apunta tu progreso en [`notas.md`](./notas.md) (una entrada por sesión).
