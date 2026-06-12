# Módulo 04 — TileMaps, capas y cámara

> Construir mapas con TileMaps, capas de colisión y cámara que sigue al jugador.

**Fase:** 1 · Mundo 2D  
**Prerrequisitos:** Módulo 03  
**Estado:** ⬜ Pendiente · 🔄 En curso · ✅ Completado

---

## 🎯 Objetivos

- Pintar mapas con `TileMapLayer` y tilesets.
- Configurar capas de colisión.
- Cámara con límites, suavizado y Y-sort para profundidad.

## 🧩 El reto (empieza aquí, sin mirar la solución)

Pinta un pequeño pueblo con colisiones (casas, vallas), cámara que sigue al jugador sin salirse del mapa, y Y-sort para pasar por delante/detrás de objetos.

> Intenta resolverlo tú primero. Cuando te atasques, pide a Claude Code la **explicación y el diagrama**, no el código.

## 🧠 Conceptos clave

- `TileMapLayer` (Godot 4.4+)
- Tilesets y capas de colisión
- `Camera2D` (`limit_*`, suavizado)
- Y-sort

## 🛠️ Ejercicios prácticos

1. Pueblo con colisiones.
2. Cámara con límites del mapa.
3. Y-sort funcionando.

## 📚📊🎨 Recursos a insertar

- 📚 Docs → "Using TileMaps" + "Camera2D".

## 🏗️ Nota de arquitectura

Separa capas (suelo, objetos, colisión). Un mapa = una escena reutilizable.

## ✅ Entregable

Mapa jugable con colisiones y cámara.

> 🎮 **Después de este módulo → Mini-Proyecto 1: Explorador de Pueblo.**

## 📝 Devlog

Apunta tu progreso en [`notas.md`](./notas.md) (una entrada por sesión).
