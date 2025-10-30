# Software Quality Assurance Plan (SQAP)

## 1. Propósito
El propósito de este Plan de Aseguramiento de Calidad del Software (SQAP) es establecer los procedimientos, estándares y responsabilidades necesarios para garantizar que nuestro videojuego Feudalia cumpla con los requisitos funcionales, de rendimiento y de diseño establecidos. Este plan asegura la entrega de un producto estable y con altos niveles de fiabilidad, rendimiento y usabilidad dentro del plazo de desarrollo de 4 meses, manteniendo la sencillez e intuitividad necesarias para el público objetivo, y adhiriéndose a las restricciones técnicas (motor gráfico y lenguaje) y de contenido (PEGI 12).

En suma, el SQAP busca:
* Asegurar la coherencia y estabilidad del código.
* Garantizar que las interfaces gráficas sean funcionales, claras y cumplan los requisitos técnicos y estéticos acordados. 
* Reducir errores mediante revisiones sistemáticas y pruebas continuas.
* Documentar adecuadamente cada etapa del desarrollo.


## 2. Documentos de Referencia
(Falta añadir enlaces y escribir alguno de los documentos. Poner en formato de tabla con ID de documento)
* (REQ-001)  Descripción General del Proyecto (Basado en la entrada inicial): Define el propósito, género (RTS/Gestión/Rol), público, y funciones principales (Vista de ciudad, Multijugador, Combate centralizado).
* (DES-001) Documento de Diseño de Juego (GDD): Especificaciones detalladas de la jugabilidad, mecánicas de recursos y sistema de combate ataque/defensa.
* (PLN-001) Cronograma de Desarrollo: Planificación de 4 meses, con fecha de lanzamiento objetivo el 12 de diciembre de 2025.
* (STD-001) Estándares de Codificación de Código Abierto: Guías de estilo y convenciones para el lenguaje de programación y el motor gráfico seleccionados.
* (POL-001) Pautas de Contenido PEGI 12: Criterios para asegurar que el contenido se adhiere a la clasificación de edad.


## 3. Gestión

### 3.1. Organización y Responsabilidades
* Líder de QA: supervisar las pruebas, mantener registros y aprobar versiones estables.
* Programadores: seguir estándares de codificación, ejecutar pruebas unitarias y corregir errores.
* Diseñadores: validar la coherencia visual y la usabilidad.
* Gestor de proyecto: aprobar los hitos de calidad y coordinar el ciclo de revisiones.

### 3.2. Independencia de SQA
La función de SQA recae principalmente en el Scrum Master y en la revisión por pares obligatoria. La independencia se garantiza mediante:
* Revisión Cruzada: Ningún desarrollador puede aprobar su propio código para la rama principal (main).
* Informes Públicos: El sistema de GitHub Issues permite al equipo auditar de forma transparente el estado y la resolución de los problemas de calidad.

## 4. Documentación
### 4.1. Documentación de Desarrollo
* GDD (Game Design Document)
* SRS (Software Requirements Specification)
* Plan de pruebas
* Código Fuente
### 4.2. Documentación del Usuario
* README y Guía de Contribución
* Manual de Juego/Usuario
