# Decisiones de arquitectura

> Documento vivo. Anota aquí cada decisión de diseño importante y su porqué. Tu "yo del futuro" lo agradecerá.

## Principios (ver también CLAUDE.md)

1. Composición sobre herencia.
2. Call down, signal up.
3. Separación datos / lógica / presentación.
4. Diseño orientado a datos (`.tres`).
5. Estados con FSM, no `if/elif`.
6. Autoloads con moderación + EventBus para desacoplar.
7. El guardado serializa datos, no nodos.

## Capas

```mermaid
flowchart TD
    subgraph Datos
      A[Resource .tres<br/>SpeciesData, MoveData, ItemData]
    end
    subgraph Logica
      B[systems/<br/>DamageCalculator, TypeChart, EncounterSystem]
    end
    subgraph Presentacion
      C[Escenas y nodos<br/>actors, ui, world, battle]
    end
    subgraph Globales
      D[Autoloads<br/>GameManager, EventBus, AudioManager, SaveManager]
    end
    A --> B
    B --> C
    D -.señales.-> C
    D -.señales.-> B
```

## Registro de decisiones (ADR ligero)

| Fecha | Decisión | Motivo |
|---|---|---|
| _ | _ | _ |
