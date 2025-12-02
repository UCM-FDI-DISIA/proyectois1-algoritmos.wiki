# Issue Tracker 

## Sprint 1

| **ID** | **Tipo** | **Prioridad** | **Estado** | **Fecha Registro** | **Descripción** | **Asignado a** | **Solución** | **Sprint** |
|--------|----------|---------------|------------|--------------------|-----------------|----------------|--------------|------------|
| #001 | Configuración | Media | Cerrado | 21/09/2025 | Plugin para Git necesita configurarse localmente | Equipo completo | Explicación grupal realizada para evitar problemas futuros | Sprint 1 |
| #002 | Bug | Alta | Cerrado | 24/09/2025 | Ratón y controles usuales no son predeterminados | Andrés | Implementación de botones y configuración de formas de input del usuario | Sprint 1 |
| #003 | Bug | Alta | Cerrado | 27/09/2025 | Los códigos se rompen con la ordenación de archivos | Inés | Estructura inicial adelantada, ordenación final en Sprint 2 | Sprint 1-2 |
| #004 | Bug | Media | Cerrado | 01/10/2025 | Git duplica carpetas y archivos al usar el plugin | Andrés | Cambio de estructura general del proyecto y uso moderado del plugin | Sprint 1 |

---

## Sprint 2

| **ID** | **Tipo** | **Prioridad** | **Estado** | **Fecha Registro** | **Descripción** | **Asignado a** | **Solución** | **Sprint** |
|--------|----------|---------------|------------|--------------------|-----------------|----------------|--------------|------------|
| #005 | Bug Visual | Alta | Cerrado | 04/10/2025 | El mapa tiene incontables errores visuales | Claudia | Cambio a sprites más modernos y creación de capas adicionales para apilar sprites | Sprint 2 |
| #006 | Bug Mecánico | Alta | Cerrado | 06/10/2025 | Las colisiones no existen en el TileSet | Claudia | Creación manual de colisión para cada tile usado y capa de físicas | Sprint 2 |
| #007 | Bug Mecánico | Media | Cerrado | 08/10/2025 | Las colisiones son muy toscas | Andrés | Cambio de colisión del jugador a círculo y afinación manual de fluidez | Sprint 2 |
| #008 | Funcionalidad | Alta | Cerrado | 10/10/2025 | El funcionamiento de las escaleras es complejo | Claudia | Cambio de colisiones y uso de trucos visuales. Capacitación al equipo | Sprint 2 |
| #009 | Proceso | Media | Cerrado | 12/10/2025 | El proceso de diseñar un mapa es muy tedioso y afecta al main | Claudia | Mejor estimación en futuros Sprints y creación de copias locales | Sprint 2 |
| #010 | Bug | Alta | Cerrado | 09/10/2025 | Errores de depuración no identificados y animación del árbol no funcional | Inés | Corrección de correspondencia entre nombre de clase y fichero .tscn | Sprint 2 |
| #011 | Bug | Media | Cerrado | 11/10/2025 | El ordenamiento YSort de los objetos se desconfigura al mover nodos | Inés | Añadidas pruebas unitarias para comprobar el problema | Sprint 2 |
| #012 | Funcionalidad | Alta | Cerrado | 13/10/2025 | No se consigue que el personaje interactúe con las fuentes de recursos | Julia | Encontrados tutoriales y formas alternativas. Pendiente para Sprint 3 | Sprint 2 |
| #013 | Proceso | Media | Cerrado | 07/10/2025 | Dificultades para comenzar a usar el programa | Equipo completo | Reunión para puesta en común de conocimientos de Godot | Sprint 2 |
| #014 | Proceso | Alta | Cerrado | 15/10/2025 | Dificultades para hacer merge | Equipo completo | Identificación de problemas en modificaciones simultáneas. Protocolo establecido | Sprint 2 |

---

## Sprint 3

| **ID** | **Tipo** | **Prioridad** | **Estado** | **Fecha Registro** | **Descripción** | **Asignado a** | **Solución** | **Sprint** |
|--------|----------|---------------|------------|--------------------|-----------------|----------------|--------------|------------|
| #015 | Comunicación | Media | Cerrado | 18/10/2025 | Discrepancias sobre crecimiento automático de población | Miriam | Reunión de alineamiento y puesta en común de visiones | Sprint 3 |
| #016 | Bug | Alta | Cerrado | 20/10/2025 | El crecimiento de la población entraba en bucle infinito | Inés | Cambio de enfoque en la implementación | Sprint 3 |
| #017 | Bug Visual | Alta | Cerrado | 22/10/2025 | No se mostraba el modo construcción ni la compra de la casa | Miriam | Revisión de llamadas a funciones entre documentos | Sprint 3 |
| #018 | Bug Mecánico | Media | Cerrado | 24/10/2025 | El entorno vibraba al construir casa encima del personaje | Miriam | Implementación de indicador visual (casa roja) al colisionar | Sprint 3 |
| #019 | Bug Mecánico | Media | Cerrado | 26/10/2025 | Ciertas tiles no tienen la colisión necesaria para evitar construcción | Julia, Miriam | Pendiente por solucionar en Sprint 4 | Sprint 3 |
| #020 | Bug Mecánico | Alta | Cerrado | 19/10/2025 | El personaje no activaba la recolección de recursos al atacarlos | Julia | Rediseño completo de lógica de detección. Creación de HitBox para jugador | Sprint 3 |
| #021 | Bug Visual | Media | Cerrado | 23/10/2025 | Las animaciones de recolección se ejecutaban de forma errática o con lag | Julia | Implementación de Timer para sincronización de fases de animación | Sprint 3 |
| #022 | Bug | Alta | Cerrado | 25/10/2025 | Recursos perdieron colisiones y estados al hacer pull | Inés | Corrección manual de nombres. Protocolo de estandarización establecido | Sprint 3 |
| #023 | Bug UI | Alta | Cerrado | 21/10/2025 | El menú de soldados se mostraba desde el inicio y no respondía al botón | Andrés, Claudia & Julia | Reescritura del método de conexión en _Ready() y creación de HUD manager | Sprint 3 |
| #024 | Bug | Media | Cerrado | 28/10/2025 | El contador de soldados no aumentaba | Andrés, Claudia & Julia  | Reescritura completa del código con sistema modular que llama a ResourceManager | Sprint 3 |
| #025 | Bug Visual | Baja | Cerrado | 30/10/2025 | Errores de formato y valores en precios al hacer Hover | Carla, David & Miriam | Edición del mensaje para actualización automática según precios | Sprint 3 |

---

## Sprint 4

| **ID** | **Tipo** | **Prioridad** | **Estado** | **Fecha Registro** | **Descripción** | **Asignado a** | **Solución** | **Sprint** |
|--------|----------|---------------|------------|--------------------|-----------------|----------------|--------------|------------|
| #026 | Proceso | Alta | Cerrado | 01/11/2025 | Dificultades para hacer pull tras un push erróneo | Carla & David | Push forzado desde terminal y descarga completa del proyecto (fetch all, reset) | Sprint 4 |
| #027 | Deuda Técnica | Media | En Progreso | 03/11/2025 | Dificultades con la modularización de ciertas funciones | Equipo completo | Definición de estándar de código modular. Abordado en RTF | Sprint 4 |
| #028 | Bug | Baja | Cerrado | 05/11/2025 | Errores y warnings de depuración no identificados | Inés & David | Ajuste de referencias y eliminación de código no utilizado | Sprint 4 |
| #029 | Funcionalidad | Alta | Cerrado | 02/11/2025 | Ampliación del mapa a cuatro cuadrantes más compleja de lo esperado | Claudia | Creación manual de los 3 cuadrantes adicionales. Mayor tiempo del estimado | Sprint 4 |
| #030 | Bug UI | Media | Cerrado | 06/11/2025 | El menú de recursos no permite ajustar tamaño de imágenes | Miriam | Separación del menú en contenedores y reposicionamiento de imágenes | Sprint 4 |
| #031 | Deuda Técnica | Media | Cerrado | 08/11/2025 | Código escrito en más lenguajes de lo esperado | Equipo completo | Limpieza de archivos .gd eliminables planificada para Sprint 5 | Sprint 4 |
| #032 | Proceso | Alta | Cerrado | 04/11/2025 | Alto coste de transcripción de C# a GDScript para plugin | Claudia & Andrés | Transcripción completada con alto coste temporal (2 desarrolladores) | Sprint 4 |
| #033 | Bug Exportación | Alta | Cerrado | 07/11/2025 | No se puede exportar el código desde C# | Todo el equipo | Cambio de versión del motor, plantillas de exportación y formatos | Sprint 4 |
| #034 | Bug Exportación | Alta | Cerrado | 10/11/2025 | Errores de formato en la versión web. No se podía jugar online | Andrés & Inés | Estudio de importación HTML. Uso de herramienta nativa de conversión | Sprint 4 |
| #035 | Bug | Alta | Cerrado | 11/11/2025 | Errores en funcionalidades tras transcripción de código | Equipo completo | Verificación post-traducción y refactorización de funcionalidades rotas | Sprint 4 |
| #036 | Bug Rendimiento | Media | En Progreso | 13/11/2025 | Pequeños lags en sincronización de acciones complejas con dos jugadores | Equipo completo | Pendiente refinamiento del protocolo de comunicación para Sprint 5 | Sprint 4 |

---

## Sprint 5

| **ID** | **Tipo** | **Prioridad** | **Estado** | **Fecha Registro** | **Descripción** | **Asignado a** | **Solución** | **Sprint** |
|--------|----------|---------------|------------|--------------------|-----------------|----------------|--------------|------------|
| #037 | Bug | Media | Cerrado | 15/11/2025 | Dos implementaciones diferentes de timers de batalla generaron redundancia | Inés & Julia | Reutilización de implementación global para gestionar estados del juego | Sprint 5 |
| #038 | Bug UI | Alta | Cerrado | 17/11/2025 | El botón de batalla no se hacía visible al entrar en el área | Julia & Miriam | Normalización de herencia de nodos y reconfiguración de señal Area2D | Sprint 5 |
| #039 | Bug Mecánico | Media | Cerrado | 19/11/2025 | El personaje podía atravesar el botón de batalla | Miriam & Julia | Añadida colisión al botón sin bloquear área de detección | Sprint 5 |
| #040 | Bug | Alta | Cerrado | 20/11/2025 | Campo de batalla recibía número aleatorio de soldados en lugar del real | Julia | Implementación de función de serialización desde SoldierManager | Sprint 5 |
| #041 | Bug Multijugador | Alta | Cerrado | 22/11/2025 | El número de tropas del enemigo era aleatorio en lugar de reflejar al otro jugador | Inés & Miriam | Implementación de funciones GDSync correctas para sincronización | Sprint 5 |
| #042 | Proceso | Media | Abierto | 25/11/2025 | Errores en organización y distribución de secciones en RTF | Equipo completo | Pendiente recepción de RTFs. Reajuste de protocolo necesario | Sprint 5 |
| #043 | Bug IA | Media | Abierto | 16/11/2025 | Los recolectores se chocan con las paredes | Julia & Miriam | Ajuste del NavigationMap para considerar zonas no transitables | Sprint 5 |
| #044 | Bug Mecánico | Alta | Cerrado | 21/11/2025 | Edificios especializados y NPCs no interactuaban correctamente con personaje | Julia & Miriam | Movimiento de instancia de casas a misma escena que el jugador | Sprint 5 |
| #045 | Bug IA | Alta | Cerrado | 24/11/2025 | Dificultades en aparición de NPCs y movimiento hacia recursos | Julia & Miriam | Lógica de detección de terreno válido y método de instanciación fuera del tilemap | Sprint 5 |
| #046 | Proceso | Alta | Cerrado | 29/11/2025 | Varios desarrolladores se solaparon en gestión PVE-PVP con distintas visiones | Equipo completo | Comunicación y restauración de versión funcional del juego | Sprint 6 |
| #047 | Bug Multijugador | Alta | Cerrado | 01/12/2025 | Dificultades para gestionar el ejército enemigo en modo PVE | Miriam | Corrección de accesos a null en lobby de un solo jugador | Sprint 6 |
| #048 | Bug Multijugador | Alta | Cerrado | 03/12/2025 | Un tercer jugador podía unirse al lobby cuando alguien abandonaba | Inés | Implementación de abandono de lobby al cambiar a PVE | Sprint 6 |
| #049 | Bug Multijugador | Media | Cerrado | 05/12/2025 | Problemas de conexión impedían inicio de partida PVP | Inés & David | Implementación de temporizador de 30s para cambio automático a PVE | Sprint 6 |
| #050 | Bug Exportación | Alta | Cerrado | 02/12/2025 | No se podía ver la consola del juego en itch.io | Andrés & Inés | Uso de Herramientas para desarrolladores de Chrome | Sprint 6 |
| #051 | Bug Exportación | Alta | Cerrado | 04/12/2025 | GDSync no se iniciaba en itch.io | Inés | Cambio de configuración de exportación en Godot para incluir GDExtensions | Sprint 6 |
| #052 | Bug Exportación | Alta | Cerrado | 06/12/2025 | GDSync se iniciaba pero no se conectaba | Inés & David | Uso de IP de "servidor externo de prueba" de la documentación de GDSync | Sprint 6 |
| #053 | Bug Exportación | Crítica | En Progreso | 08/12/2025 | Itch.io no puede acceder a la IP por problema de contenido mixto (https/ws) | Inés | Coincide con issue #90 de GitHub de GDSync. Esperando solución de desarrolladores | Sprint 6 |

---

## Resumen de Issues por Sprint

| **Sprint** | **Fechas** | **Total** | **Cerrados** | **En Progreso** | **Abiertos** |
|------------|------------|-----------|--------------|-----------------|--------------|
| Sprint 1   | 19 Sep - 03 Oct | 4 | 4 | 0 | 0 |
| Sprint 2   | 03 Oct - 17 Oct | 10 | 10 | 0 | 0 |
| Sprint 3   | 17 Oct - 31 Oct | 11 | 11 | 0 | 0 |
| Sprint 4   | 31 Oct - 14 Nov | 11 | 9 | 2 | 0 |
| Sprint 5   | 14 Nov - 28 Nov | 17 | 14 | 2 | 1 |
| Sprint 6   | 29 Nov - 12 Dic | 0 | 0 | 0 | 0 |
| **TOTAL**  | | **53** | **48** | **4** | **1** |

---

## Leyenda de Estados

- **Abierto**: Issue identificado pero sin solución
- **En Progreso**: Se está trabajando activamente en la solución
- **Cerrado**: Issue resuelto y verificado

## Leyenda de Prioridades

- **Crítica**: Bloquea el desarrollo o la funcionalidad principal
- **Alta**: Afecta significativamente a la experiencia o desarrollo
- **Media**: Afecta parcialmente a funcionalidades secundarias
- **Baja**: Mejoras menores o problemas estéticos

## Leyenda de Tipos

- **Bug**: Error en el código o funcionalidad
- **Bug Visual**: Error en la representación gráfica
- **Bug Mecánico**: Error en la lógica del juego
- **Bug UI**: Error en la interfaz de usuario
- **Bug Multijugador**: Error en funcionalidades de red
- **Bug Exportación**: Error al exportar el proyecto
- **Bug Rendimiento**: Problemas de optimización
- **Bug IA**: Error en sistemas de inteligencia artificial
- **Funcionalidad**: Nueva característica o mejora
- **Proceso**: Relacionado con flujos de trabajo del equipo
- **Configuración**: Relacionado con setup del proyecto
- **Comunicación**: Relacionado con coordinación del equipo
- **Deuda Técnica**: Mejoras necesarias en la arquitectura del código