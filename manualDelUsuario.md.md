# Manual del Usuario - Feudalia

## Información del documento
| **Campo**              | **Contenido**                                                   |
|------------------------|-----------------------------------------------------------------|
| Versión del Producto   | v6.0 / Sprint 6 (Release)                                       |
| Fecha de Publicación   | 12 de diciembre de 2025                                         |
| Elaborado por          | Equipo de Algoritmo                                             |
Miembros | Andrés García-Redondo Gallego<br>Miriam Elena Cheikho Ferariu<br>Julia Ceregido Andrade<br>Inés Pérez Herrera<br>Claudia Villodre Pérez<br>David Morales Bravo<br>Carla Tomás Aguilar
| Audiencia              | Jugadores, estudiantes, profesorado de Ingeniería del Software y desarrolladores           |
| Contacto y Soporte     | Pendiente de asignar                                            |
| Aviso Legal            | Todos los derechos reservados. Este documento forma parte del proyecto académico del Equipo de Algoritmo. |

## Índice de contenidos

- [1. Introducción](#1-introducción)
- [2. Objetivos y Alcance](#2-objetivos-y-alcance)
- [3. Novedades de la Versión](#3-novedades-de-la-versión)
- [4. Convenciones del Manual](#4-convenciones-del-manual)
- [5. Requisitos y Configuración](#5-requisitos-y-configuración)
- [6. Guía Rápida de Inicio](#6-guía-rápida-de-inicio)
- [7. Mecánicas de Juego](#7-mecánicas-de-juego)
- [8. Sistema de Combate](#8-sistema-de-combate)
- [9. Interfaz de Usuario](#9-interfaz-de-usuario)
- [10. Preguntas Frecuentes (FAQ)](#10-preguntas-frecuentes-faq)
- [11. Glosario](#11-glosario)
- [12. Apéndice](#12-apéndice)


## 1. Introducción
Feudalia es un juego de estrategia en tiempo real que desafía al jugador a ejercer control sobre un territorio mediante la construcción de infraestructuras, la gestión eficiente de recursos y la planificación de estrategias militares. Como jugador, deberá expandir su territorio, desarrollar su economía mediante sistemas de producción automatizados y, finalmente, alcanzar la victoria frente a sus oponentes mediante combates estratégicos.

Este manual proporciona instrucciones detalladas para dominar las mecánicas del juego, estrategias recomendadas para jugadores principiantes y una referencia técnica completa para aquellos interesados en profundizar en el diseño del sistema. 

---

## 2. Objetivos y Alcance

### 2.1 Propósito del Manual

Este documento oficial tiene como objetivo servir a jugadores, proporcionando:

- Comprensión integral de las mecánicas principales de Feudalia
- Instrucciones de configuración e inicio de partida
- Descripción detallada de la interfaz y sistema de recursos
- Estrategias recomendadas de construcción y combate
- Resolución de dudas y errores comunes

### 2.2 Cobertura del Manual

El presente manual **incluye**:

- Controles básicos y avanzados
- Gestión de recursos y estructuras
- Descripción de funcionalidades principales
- Sistema de combate y fases de la partida
- Interfaz de usuario (UI)
- Guía de resolución de problemas

El presente manual **no incluye**:

- Código fuente del juego
- Arquitectura interna del sistema
- Herramientas de desarrollo
- Especificaciones técnicas de programación

---

## 3. Novedades de la Versión

### 3.1 Sprint 6 – v6.0

Pendiente de completar.

---

## 4. Convenciones del Manual

### 4.1 Notación de Controles

| Control | Descripción |
|---------|-------------|
| <kbd>Barra Espaciadora</kbd> | Abrir menú de soldados |
| <kbd>Clic Derecho</kbd> | Recolectar recursos y accionar botones |
| <kbd>↑ ↓ ← →</kbd> | Movimiento del personaje principal |

### 4.2 Notación de Elementos de Interfaz

- Los botones se indican en **negrita** entre comillas: **"Declarar Batalla"**, **"Construir Casa"**
- Las secciones del menú se indican en **negrita** entre comillas: **"Menú de Recursos"**, **"Menú de Soldados"**

### 4.3 Sistema de Iconografía de Recursos

| Icono | Recurso | Descripción |
|-------|---------|-------------|
| 🌳 | Madera | Recurso de construcción básico |
| 🪨 | Piedra | Recurso de construcción básico |
| 💰 | Oro | Recurso económico avanzado |
| 👨‍🌾 | Aldeanos (Población) | Capacidad de trabajadores disponibles |

---

## 5. Requisitos y Configuración

### 5.1 Requisitos del Sistema

#### Hardware

- Ordenador de escritorio o portátil
- Procesador estándar (sin requisitos especiales)
- Memoria RAM mínima: 4 GB
- No requiere tarjeta gráfica dedicada

#### Software

- Navegador web moderno (Chrome, Firefox, Safari, Edge)
- Conexión a Internet estable

### 5.2 Instrucciones de Acceso

1. Abrir un navegador web moderno
2. Navegar al proyecto en itch.io
3. Hacer clic en **"Jugar"**
4. Esperar a que la aplicación se cargue completamente
5. Comenzar a jugar (no se requiere registro)

---

## 6. Guía Rápida de Inicio

### 6.1 Primeros 30 Segundos: Plan de Acción

1. **Recolectar recursos iniciales**: Madera, piedra y oro
2. **Construir primera vivienda**: Aumentar capacidad poblacional
3. **Desplegar población automática**: Optimizar recolección
4. **Preparar estrategia**: Antes de que se active el sistema de combate

### 6.2 Interfaz Inicial

| Elemento | Ubicación | Función |
|----------|-----------|---------|
| **Barra de Recursos** | Esquina superior izquierda | Muestra madera, piedra, oro y población |
| **Panel de Construcción** | Esquina inferior izquierda | Accede a menú de distintas estructuras |
| **Menú de Soldados** | Activable con <kbd>Barra Espaciadora</kbd> o pulsando el botón encima del castillo de la capital | Gestiona unidades militares |
| **Indicadores de Zona** | Bordes del mapa | Los muros de roca marcan los límites del territorio del jugador |

---

## 7. Mecánicas de Juego

### 7.1 Recolección y Movimiento

#### Movimiento del Personaje

- Utilizar las **teclas de dirección** (<kbd>↑ ↓ ← →</kbd>) del teclado del ordenador para desplazarse
- El personaje se mueve continuamente mientras se mantenga pulsada una tecla
- El movimiento es libre dentro de los límites del mapa

#### Recolección de Recursos

- Posicionarse adyacente a un recurso
- Realizar <kbd>Clic Derecho</kbd> para recolectar
- Cada depósito de recursos puede recolectarse **tres veces** antes de agotarse
- Los recursos se regeneran automáticamente después de **30 segundos**
- Los depósitos se encuentran distribuidos en zonas accesibles e inaccesibles (requieren puentes)

### 7.2 Construcción de Casas y Puentes

#### Interfaz de Construcción

1. Acceder al panel de construcción mediante el icono de carrito
2. Visualizar precios y requisitos al pasar el cursor sobre cada estructura
3. Desplazar el cursor al mapa para seleccionar dónde construir la casa
3. Hacer clic para confirmar la construcción

#### Tipos de Estructuras

**Casas Estándar**
- Aumentan la capacidad poblacional máxima
- Permiten generar nuevos aldeanos que podrán ser convertidos en soldados o recolectores

**Puentes**
- Permiten acceder a nuevas zonas del mapa
- Conectan áreas separadas de recursos
- Críticos para expansión territorial y optimización de rutas

**Casas Especiales**
- Proporcionan recolección automática de recursos
- Pueden desplegar hasta 5 NPCs trabajadores por estructura
- Especializadas en tipos específicos de recursos (Piedra, Madera y Oro según orden de aparición de izquierda a derecha en el menú de construcción

### 7.3 Gestión de Población y Casas Especiales

#### Gestión de Población

- La **población** se representa mediante el icono de espantapájaros
- Determina la cantidad máxima de aldeanos que puede tener el jugador
- Las casas estándar aumentan el límite de población
- Cada casa aumenta el número de aldeanos de forma lineal

#### Casas de Recolección Automática

- Despliegan automáticamente hasta **5 trabajadores (NPCs)** por estructura
- Los trabajadores recopilan recursos de forma continua según su asignación
- El jugador puede complementar la recolección manual
- Requiere construcción de casas previas para su activación

---

## 8. Sistema de Combate

### 8.1 Fases de Juego

#### Fase Inicial (Duración: 0–30 segundos)

- **No es posible declarar batalla** durante este período
- Se recomienda utilizar este tiempo para:
  - Construir infraestructura base
  - Optimizar recolección de recursos
  - Preparar estrategia militar
  - Acumular recursos para compra de unidades

#### Fase de Batalla (Activación: Pasados 30 segundos)

- La batalla puede ser iniciada por cualquier jugador
- Se pueden recibir declaraciones de batalla de oponentes
- Se desbloquean todas las mecánicas de combate
- El sistema de victoria se activa al final del tiempo de partida

### 8.2 Cómo Declarar Batalla

1. Desplazarse con el personaje principal hasta la **muralla del borde del mapa**
2. Entrar en el cuadrante especial de activación
3. Confirmar haciendo clic en el botón **"Declarar Batalla"** ilustrado por dos espadas cruzadas (el botón estará deshabilitado durante los 30 primeros segundos de la partida)
4. La batalla se inicia automáticamente con todas las unidades militares compradas hasta ese momento
5. Se aplican las mecánicas de combate del sistema

### 8.3 Soldados y Estrategia Militar

#### Menú de Soldados

- Se abre presionando <kbd>Barra Espaciadora</kbd>
- Permite adquirir unidades militares
- Muestra disponibilidad de recursos necesarios (si el botón está en rojo, no tienes suficientes recursos para adquirir ese tipo de soldado)
- Oculto por defecto; debe desplegarse manualmente

#### Tipos de Unidades

- Existen múltiples tipos de soldados
- Cada unidad posee características únicas de ataque y defensa que otorgarán al jugador mayor puntaje en la batalla
- La estrategia militar varía según la composición de fuerzas

#### Batalla Final Obligatoria

- Cuando el tiempo global de partida llega a su fin, se desencadena una **batalla definitiva automática**
- Esta batalla **determina al ganador** de forma concluyente
- Es obligatoria para todos los jugadores participantes
- La victoria se asigna al jugador que acumule más poder militar

---

## 9. Interfaz de Usuario

### 9.1 Elementos Principales de la UI

| Elemento | Ubicación | Estado | Función |
|----------|-----------|--------|---------|
| **Barra de Recursos** | Superior | Siempre visible | Muestra madera, piedra, oro, población |
| **Panel de Construcción** | Inferior | Desplegable | Acceso a estructuras |
| **Menú de Soldados** | Lateral | Oculto/Desplegable | Compra de unidades militares |
| **Indicadores de Zona** | Bordes del mapa | Siempre visible | Muestra límites y áreas de combate |

### 9.2 Recomendaciones de Experiencia de Usuario

- **Consultar descripciones**: Mantener el cursor sobre iconos para visualizar precios y especificaciones
- **Utilizar atajos**: Emplear las teclas rápidas (<kbd>Barra Espaciadora</kbd>, etc.) para agilizar la partida
- **Monitorear recursos**: Revisar frecuentemente la disponibilidad de recursos en tiempo real
- **Planificación estratégica**: Anticipar necesidades futuras antes de ejecutar acciones

---

## 10. Preguntas Frecuentes (FAQ)

### ❓ No puedo declarar batalla

**Soluciones:**

- ✔ Verificar que **no estés en los primeros 30 segundos** de la partida
- ✔ Confirmar que el personaje principal se encuentra en el **cuadrante especial de la muralla**
- ✔ Comprobar que el botón **"Declarar Batalla"** aparezca en pantalla

### ❓ No puedo recolectar un recurso

**Soluciones:**

- ✔ El recurso se ha agotado tras tres recolecciones
- ✔ Esperar **30 segundos** para que se regenere automáticamente
- ✔ Buscar depósitos alternativos en otras zonas del mapa

### ❓ No puedo construir una casa o puente

**Soluciones:**

- ✔ Verificar que poseas **suficientes recursos** (madera, piedra)
- ✔ Confirmar que la **zona permite construcción**
- ✔ Comprobar que no exista una estructura previa en el mismo lugar

### ❓ Mis aldeanos automáticos no trabajan

**Soluciones:**

- ✔ Verificar que la casa automática tenga un **NPC disponible asignado**
- ✔ Revisar que existan **recursos cercanos** al tipo asignado
- ✔ Comprobar que la estructura esté completamente construida

### ❓ ¿Cómo maximizo mis ganancias de recursos?

**Recomendaciones:**

- Construir múltiples casas especiales de recolección automática
- Desplegar trabajadores en depósitos de alto rendimiento
- Combinar recolección automática con recolección manual
- Establecer puentes estratégicamente para acceder a nuevas zonas

### ❓ ¿Cuál es la mejor estrategia militar?

**Recomendaciones:**

- Acumular suficientes recursos durante la fase inicial
- Comprar unidades militares diversificadas
- Atacar en el momento óptimo (evitar ataques predecibles)
- Adaptar la estrategia según los movimientos del oponente

---

## 11. Glosario

| Término | Definición |
|---------|-----------|
| **PvE** | Mecánica de juego Jugador contra Entorno |
| **PvP** | Mecánica de juego Jugador contra Jugador |
| **NPC** | Personaje no controlado directamente por el jugador; trabajador automático |
| **Muralla** | Límite del mapa que activa el sistema de batalla |
| **Fase Inicial** | Período de protección sin posibilidad de combate (30 segundos) |
| **Sprint** | Iteración de desarrollo de software con duración definida |
| **UI** | Interfaz de Usuario; elementos visuales de interacción |
| **Cuadrante** | Sector del mapa que posee propiedades específicas |
| **Aldeano** | Unidad de población |
| **Depósito de Recursos** | Zona del mapa que contiene recursos recolectables |

---

## 12. Apéndice

### 12.1 Contenido Pendiente de Inclusión

- [ ] Capturas de pantalla del juego con anotaciones
- [ ] Diagramas del flujo de batalla y fases de juego
- [ ] Descripción detallada de cada tipo de soldado
- [ ] Árbol de progresión de construcción recomendado
- [ ] Notas técnicas del Sprint 6
- [ ] Ejemplos de estrategias ganadoras
- [ ] Métricas de rendimiento del sistema

### 12.2 Historial de Versiones

| Versión | Fecha | Cambios |
|---------|-------|---------|
| v1.0 | 3/10/2025 | Sprint 1 |
| v2.0 | 17/10/2025 | Sprint 2 |
| v3.0 | 31/10/2025 | Sprint 3 |
| v4.0 | 14/11/2025 | Sprint 4 |
| v5.0 | 28/11/2025 | Sprint 5 |
| v6.0 | 12/12/2025 | Release Sprint 6 |

### 12.3 Contacto y Soporte

Para reportar errores, sugerencias o consultas técnicas:

**Correo electrónico:** *Pendiente de asignar*

**Repositorio del proyecto:** *Pendiente de asignar*

 