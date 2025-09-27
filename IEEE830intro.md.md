# 1. Introducción

## 1.1. Propósito del documento 

El propósito de este documento es especificar y concretar los requisitos y funciones del videojuego de estrategia y ambientación medieval Feudalia.

El presente documento de Especificación de Requisitos Software (ERS) servirá como base para el desarrollo y diseño del proyecto, así como para explicar a terceros ajenos al desarrollo en qué consistirá. Por tanto el documento va dirigido a:

- Desarrolladores y diseñadores de Feudalia.
- Gestores de proyecto.
- Terceros interesados.

## 1.2. Ámbito del sistema

**Nombre del videojuego:** Feudalia, un nombre corto e impactante que refleja su ambientación medieval y la dinámica del feudalismo.

**Lo que el sistema hará (Juego al estilo Elevator Pitch):**

Un juego de estrategia con gestión de ciudades en primera persona con visión estratégica global en un mapa global (vista superior, 2D).

Juego multijugador de estrategia en tiempo real, en el que cada jugador lidera un territorio variable dentro de un mundo persistente. Los jugadores se pueden conectar cuando quieran, jugando en línea con otros si están conectados también, o solos si no hay nadie más.

La originalidad del proyecto reside en la combinación de las siguientes opciones a las que se puede acceder en todo momento:

- Entrar a la ciudad para construir, recolectar y gestionar los recursos propios.
- Salir a un mapa global para realizar acciones estratégicas: expandirte, atacar o aliarse con otros jugadores.
- Comunicarse con otros jugadores para planear estrategias conjuntas, o llegar a acuerdos.

**Lo que el sistema no hará:**

En cambio, no se incluirán micropagos, elementos pay-to-win, ni ningún otro tipo de transacciones en el propio juego.
Beneficios y objetivos: 
Este proyecto pretende generar una experiencia de estrategia bélica inmersiva y fomentar la creación de una comunidad competitiva de jugadores en línea de Feudalia.

## 1.3. Definiciones, acrónimos y abreviaturas

- **RTS:** Real-Time-Strategy (Estrategia en tiempo real).
- **ERS:** Especificación de Requisitos Software.
- **IA:** Inteligencia Artificial.
- **NPC:** Non-Player Character (Personaje No Jugador).
- **Unidad:** Elemento controlable en el juego (soldado, arquero, caballero, etc.).
- **Recurso:** Material necesario para construcción y mantenimiento.
- **a/s:** ataques por segundo.

## 1.4. Referencias

En el desarrollo de este proyecto se utilizan y referencian otros documentos de apoyo:

- **IEEE 830** - [Especificación de Requisitos según el estándar de IEEE 830](https://www.fdi.ucm.es/profesor/gmendez/docs/is0809/ieee830.pdf) 
- **Game assets** - https://itch.io/game-assets/free/tag-pixel-art
- **Game assets** - https://opengameart.org/

## 1.5. Visión general del documento 

A continuación, el resto del documento ERS se organiza de la siguiente manera:

**Sección 2** - Descripción general: se incluye una perspectiva general del sistema. Este apartado abarca funciones del producto, características de usuarios, público objetivo, género del videojuego y mecánicas propias.

**Sección 3** - Requisitos Específicos: se detallan los requisitos funcionales (mecánicas de juego, jugabilidad en línea y opción multijugador) y no funcionales (herramientas de implementación, compatibilidad web + app e interfaz).
