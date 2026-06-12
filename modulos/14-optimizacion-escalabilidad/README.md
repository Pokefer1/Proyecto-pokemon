# Módulo 14 — Optimización, organización y escalabilidad

> Preparar el código para crecer sin colapsar, antes del capstone.

**Fase:** 5 · Integración  
**Prerrequisitos:** Módulos 10–13  
**Estado:** ⬜ Pendiente · 🔄 En curso · ✅ Completado

---

## 🎯 Objetivos

- Auditar separación de capas y `if`s que deberían ser datos.
- Documentar decisiones en `docs/arquitectura.md`.
- Introducir testing básico de lógica pura.

## 🧩 El reto (empieza aquí, sin mirar la solución)

Audita el proyecto: ¿hay lógica en la presentación? ¿`if/elif` que deberían ser FSM o datos? Corrige y documenta. Escribe 2-3 tests de la fórmula de daño.

> Intenta resolverlo tú primero. Cuando te atasques, pide a Claude Code la **explicación y el diagrama**, no el código.

## 🧠 Conceptos clave

- Naming conventions, `class_name`
- Pooling de objetos
- Profiling con el debugger
- Testing (GUT opcional)
- Dependencias entre Autoloads

## 🐍→🔷 Paralelismo con Python

Testear `systems/` (lógica pura) es como testear funciones puras en Python: entradas → salidas, sin motor.

## 🛠️ Ejercicios prácticos

1. Auditoría de capas.
2. Documentar arquitectura.
3. 2-3 tests de la fórmula de daño.

## 📚📊🎨 Recursos a insertar

- 📊 Árbol completo de Autoloads y sus dependencias.

## 🏗️ Nota de arquitectura

Si añadir contenido obliga a tocar código, refactoriza hacia datos antes del capstone.

## ✅ Entregable

Proyecto auditado, documentado y listo para el capstone.

> 🏆 **Después de este módulo → Proyecto Final: Vertical Slice.** (ver `capstone/README.md`)

## 📝 Devlog

Apunta tu progreso en [`notas.md`](./notas.md) (una entrada por sesión).
