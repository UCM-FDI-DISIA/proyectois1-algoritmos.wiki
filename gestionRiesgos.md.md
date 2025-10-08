# Reducción, Supervisión y Gestión de Riesgos

A continuación, se detallan los principales riesgos identificados en el proyecto, junto con las estrategias de reducción, supervisión y gestión propuestas según el Plan RSGR, marco que seguimos para asegurar el control y mitigación de riesgos durante todo el desarrollo.
El objetivo es prevenir que los riesgos se materialicen, supervisar su evolución a lo largo de los sprints y aplicar planes de contingencia en caso de que se hagan reales.

## 1. Cambios constantes en requisitos

**Probabilidad:** Frecuente

**Severidad:** Crítica

**Nivel de riesgo:** Intolerable

**Descripción:** En el desarrollo del juego, pueden surgir modificaciones frecuentes en las mecánicas, la estética o las funcionalidades a medida que avanza el diseño. Estos cambios impactan directamente en la planificación de los sprints pudiendo así generar retrabajo, retrasos en las entregas y pérdida de coherencia en el diseño general del sistema si no se gestionan adecuadamente.

### 1.1 Reducción

* Mantener un Product Backlog dinámico, priorizado por importancia y complejidad.
* Definir criterios de aceptación claros antes del desarrollo de cada historia de usuario.
* Realizar reuniones semanales de refinamiento para validar cambios y evitar interrupciones en los sprints.
* Aprobación de cambios consensuada, y siempre con una previa evaluación del impacto en alcance y cronograma.

### 1.2 Supervisión

* Revisión del Backlog en cada Sprint Review y control de la frecuencia de modificaciones.
* Registro de solicitudes de cambio.
* Evaluación del cumplimiento de los criterios de aceptación en cada historia afectada por cambios.

### 1.3 Gestión

* Si el riesgo se materializa, se aplicará una revisión de alcance y sprint replanning.
* Se llevará a cabo un ajuste del calendario o reducción de drafts secundarios para mantener los hitos críticos del proyecto dentro de fechas. 


***

## 2. Falta de habilidades técnicas

**Probabilidad:** Frecuente

**Severidad:** Crítica

**Nivel de riesgo:** Intolerable

**Descripción:** Si el equipo no cuenta con las habilidades técnicas necesarias o la experiencia suficiente en motores de juego y arte digital, pueden aparecer errores, baja calidad visual o demoras en la implementación de funcionalidades clave. 

### 2.1 Reducción

* Hacer sesiones de code review para transferencia de conocimiento entre miembros del equipo. 
* Distribuir tareas según fortalezas individuales y fomentar aprendizaje cruzado.
* Dividir tareas complejas en módulos simples y asignarlas a miembros con habilidades afines.
* Usar librerías, frameworks y recursos preexistentes para reducir la complejidad técnica sin sacrificar calidad.

### 2.2 Supervisión

* Evaluar semanalmente la autonomía técnica del equipo y la calidad de los avances.
* Revisar las tendencias de velocidad de trabajo para detectar bloqueos técnicos.
* Monitorear los problemas técnicos en un tablero junto con su tiempo de resolución.

### 2.3 Gestión

* Si se materializa la falta de capacidades, se priorizará la simplificación de funcionalidades o la reutilización de código existente.
* Redistribución temporal de tareas y posible incorporación de apoyo externo (expertos puntuales como lo serían compañeros de carrera de cursos superiores).

***

## 6. Complejidad técnica del modo multijugador persistente 

**Probabilidad:** Frecuente

**Severidad:** Crítica

**Nivel de riesgo:** Intolerable

**Descripción:** El desarrollo de un modo multijugador con persistencia de partidas implica desafíos técnicos significativos: sincronización entre la vista local y la estratégica, actualización en tiempo real de los datos de los jugadores, gestión de eventos simultáneos y consistencia del estado del juego. 

## 6.1 Reducción

* Limitar inicialmente el número de jugadores simultáneos para controlar complejidad y errores.
* Dividir la funcionalidad en módulos independientes: sincronización, persistencia, interfaz y comunicación.
* Usar tests automatizados y simulaciones de partidas para detectar problemas de sincronización.
* Crear un prototipo funcional mínimo (MVP) del sistema multijugador antes de añadir guardado de partida, ranking y chat.

## 6.2 Supervisión

* Realizar testing incremental y automatizado para detectar desincronización o pérdida de datos.
* Supervisar el grado de alineación entre el diseño técnico y el plan de desarrollo, asegurando que los módulos evolucionan coordinadamente.
* Verificar el correcto registro y recuperación de datos persistentes tras cada iteración. 

## 6.3 Gestión

* Activar planes de contingencia que deshabiliten temporalmente funciones avanzadas del modo multijugador si provocan errores críticos.
* Revertir temporalmente a un modo multijugador no persistente y desactivar la sincronización en tiempo real y optar por actualizaciones por turnos.


***

## 7. Carga de trabajo en IA, simulación y gestión de recursos

**Probabilidad:** Frecuente

**Severidad:** Crítica

**Nivel de riesgo:** Intolerable

**Descripción:** El proyecto incluye la implementación de inteligencia artificial para simulación poblacional, así como la gestión dinámica de la aparición de recursos. Parte de esta lógica podría depender de generación de código asistida por IA, lo que aumenta el riesgo de errores, inconsistencias o comportamientos inesperados, afectando la jugabilidad del juego. 

## 7.1 Reducción

* Priorizar la implementación de una IA y simulación simplificada en la primera versión del juego, aumentando la complejidad gradualmente.
* Revisar y validar el código generado por IA, adaptándolo al estilo y estructura del proyecto.
* Usar pruebas unitarias y de integración para validar comportamientos de la IA antes de integrarlos en el juego completo.
* Limitar la generación de contenido automatizada por IA a tareas repetitivas o auxiliares, dejando la lógica crítica al equipo humano.

## 7.2 Supervisión

* Detectar cualquier comportamiento inesperado o inconsistencia en el juego y documentarlo para corrección inmediata.
* Supervisar la eficacia de las pruebas unitarias y de integración, ajustando los casos de prueba según los hallazgos.
* Coordinar revisiones de código con más de un miembro del equipo para verificar la coherencia de cualquier generación de recursos.

## 7.3 Gestión

* Si surgen inconsistencias significativas, aplicar planes de contingencia modular, desactivando temporalmente módulos de IA o simulación que presenten errores críticos para mantener el juego jugable. 
* Mantener versiones de respaldo de las simulaciones y configuraciones de IA para poder restaurar el estado estable del juego rápidamente. 