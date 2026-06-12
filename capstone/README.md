# 🏆 Proyecto Final — Vertical Slice del Fan Game

> Un *vertical slice* es una porción jugable pequeña en contenido pero que demuestra **todos** los sistemas. No es el juego entero: es la prueba de que tu arquitectura aguanta.

**Se hace tras:** todos los módulos y mini-proyectos.  
**Estado:** ⬜ Pendiente · 🔄 En curso · ✅ Completado

---

## 🎯 Alcance mínimo

- [ ] 🗺️ **1 pueblo + 1 ruta** conectados, con grid movement y colisiones.
- [ ] 💬 **2-3 NPCs** con diálogo data-driven (uno te da tu primer Pokémon).
- [ ] 🌿 **Encuentros** en la hierba de la ruta (tabla de 2-3 especies).
- [ ] ⚔️ **Combate por turnos** completo con tipos, captura y K.O.
- [ ] 🎒 **Inventario** con pociones y poké balls usables en combate.
- [ ] 💾 **Guardado/carga** en 1 slot.
- [ ] 🎵 **Música y SFX** vía `AudioManager`.

## 🧪 Criterios de "arquitectura sana"

- [ ] Añadir una especie/movimiento/objeto = crear un `.tres`, **cero código**.
- [ ] Ningún `if/elif` gigante de control de estado (todo en FSMs).
- [ ] Sistemas lejanos se comunican por EventBus, no por referencias directas.
- [ ] Datos, lógica y presentación están separados.
- [ ] El guardado serializa datos, nunca nodos.

## 📊 Entregable de documentación

Un diagrama de la **arquitectura global** del slice (capas, autoloads, flujo de una partida de principio a fin) en `docs/diagramas/`. Es la carta de presentación del repo.

## ⚖️ Recordatorio legal

Solo assets libres (CC0). Nada oficial de Pokémon en el repo público.

## 📁 Estructura interna del proyecto Godot

Ver la sección "Plantilla de estructura interna del proyecto Godot" en el `README.md` raíz.
