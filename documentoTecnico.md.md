# Propósito
En ingeniería de software, un documento técnico (Technical Design Document - TDD) es necesario reducir ambigüedades y facilitar la implementación y mantenimiento del sistema. En el contexto del desarrollo de un juego como Feudalia, realizado bajo una metodología SCRUM, el documento debe integrar aspectos técnicos detallados pero adaptables a iteraciones ágiles.


# Requisitos Técnicos
En este apartado se pretende traducir requisitos funcionales en componentes técnicos, para especificar cómo se implementarán los requisitos, qué capacidades debe tener el sistema, evitar ambigüedades y facilitar la estimación en la planificación de los sprints.

## Requisitos No Funcionales Técnicos

- **Rendimiento:** 60 FPS con 4 jugadores activos.
- **Conectividad:** Cliente-servidor usando herramientas facilitadas por godot.
- **Modularidad:** Actualización lógica centralizada en controladores (`GameManager`, `ResourceManager`) en lugar de bucles independientes por nodo, y calidad de código, según los [Estándares de diseño](https://github.com/UCM-FDI-DISIA/proyectois1-algoritmos/wiki/Est%C3%A1ndares-de-dise%C3%B1o).  


## Restricciones Técnicas

- **Motor:** Godot 4.5.
- **Lenguaje:** GDScript.
- **Red:** Hasta 4 jugadores. 

## Supuestos Técnicos

- Cada jugador usa su propia instancia.
- No hay cambio de escena durante la partida.
- Carga dinámica de cuadrantes visibles.

## Dependencias Identificadas

- Godot 4.5.1
- GDQuest Utils Library (FSM, pathfinding)
- ENet (servidor dedicado)

# Arquitectura del Sistema

Este apartado describe la estructura de alto nivel del sistema que compone Feudalia.  
Define los principales **componentes, escenas, scripts y su interacción**, buscando garantizar modularidad, mantenibilidad y escalabilidad.

## Visión General de la Arquitectura

Feudalia sigue una **arquitectura modular basada en escenas (Scenes-Modules)**, donde cada componente del juego es una escena autocontenida con scripts y jerarquías especializadas.

**Patrón usado:** _Modelo-Vista-Controlador adaptado a Godot_

- **Vista:** Nodos de tipo `Control`, `Sprite2D`, `TileMap`.
- **Modelo:** Scripts que contienen datos (`*.gd` como `Resource.gd`, `Troop.gd`).
- **Controlador:** `ResourceManager.gd`, orquestan las interacciones.