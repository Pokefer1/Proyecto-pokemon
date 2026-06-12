# Módulo 11 — Inventario y sistema de objetos

> Mochila de objetos con cantidades, categorías y efectos data-driven.

**Fase:** 4 · Sistemas Pokémon  
**Prerrequisitos:** Módulo 10  
**Estado:** ⬜ Pendiente · 🔄 En curso · ✅ Completado

---

## 🎯 Objetivos

- Modelar `ItemData` como Resource.
- Gestionar el inventario como estructura de datos con señales.
- Conectar el inventario con la UI.

## 🧩 El reto (empieza aquí, sin mirar la solución)

Crea un inventario que añada/quite objetos y emita `inventario_cambiado`, con una UI de mochila por categorías que se actualice vía señal. Cada objeto define su efecto (sin un `match` gigante de nombres).

> Intenta resolverlo tú primero. Cuando te atasques, pide a Claude Code la **explicación y el diagrama**, no el código.

## 🧠 Conceptos clave

- `ItemData` (Resource)
- Inventario como estructura de datos
- Señal `inventario_cambiado`
- Patrón de "efecto" por objeto

## 🛠️ Ejercicios prácticos

1. `ItemData` (nombre, descripción, categoría, efecto).
2. Inventario con add/remove + señal.
3. UI de mochila por categorías.

## 📚📊🎨 Recursos a insertar

- 📊 Diagrama del patrón de efecto (objeto define qué hace, sistema lo ejecuta).

## 🏗️ Nota de arquitectura

Evita el `match nombre_objeto`. Cada `ItemData` define su efecto; el sistema solo lo invoca.

## ✅ Entregable

Inventario data-driven con UI.

## 📝 Devlog

Apunta tu progreso en [`notas.md`](./notas.md) (una entrada por sesión).
