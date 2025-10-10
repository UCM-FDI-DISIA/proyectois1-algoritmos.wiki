# Definition of Done (DoD)

## Propósito

La Definición de Terminado (DoD, por sus siglas en inglés) es un entendimiento compartido dentro del equipo Scrum según el cual se define el conjunto mínimo de criterios o requisitos que cada funcionalidad del videojuego debe cumplir para considerarse completa y lista para ser lanzada.
El DoD es una parte crucial del marco de trabajo Scrum, ya que proporciona una descripción clara de lo que se espera que el equipo entregue al final de cada Sprint. Así, asegura que todo el equipo comparta un mismo estándar de calidad, cumpla con la meta del sprint y esté alineado con los objetivos de la organización. Gracias al Dod, se garantiza la confianza en el progreso del desarrollo y que el resultado sea jugable, estable y coherente con la visión del proyecto, pues cada entrega habrá sido probada, revisada y lista para integrarse en la versión final del juego. 

### 1. Documented 

* La documentación esta completa y actualizada, incluyendo la documentación de usuario y la documentación de desarrollo. 
* Cada funcionalidad cuenta con una descripción clara del propósito, parámetros y comportamiento esperado.
* La documentación técnica está accesible para todo el equipo.
* Las dependencias entre módulos (IA, recursos, mapa, interfaz, multijugador) están registradas.
* Registro de cambios importantes en README o wiki.
* Se registran decisiones de diseño y justificaciones.
* Registro de errores y soluciones para futuras referencias. 

### 2. Coded

* Todo el código fuente esta completo y actualizado en el repositorio de control de versiones del equipo, y con mensajes de commit descriptivos. 
* No existen fragmentos temporales, código duplicado o sin uso.
* Cada función implementada cumple una responsabilidad clara y única.
* Las nuevas funciones están integradas con las existentes sin romper compatibilidad.
* Se eliminan los console.log / print / debug temporales antes del commit final. 
* Todos los módulos se han codificado tal que cooperen juntos correctamente. 
* Validación de input de usuario y controles robusta ante errores o inputs inválidos. 
* Código libre de advertencias o errores de compilación, que además cumpla con criterios de escalabilidad y mantenibilidad. 

### 3. Tested

* Se han escrito y aprobado pruebas unitarias para cada una de las funciones o características implementadas, y estas pruebas se han ejecutado satisfactoriamente.
* Se ha comprobado que no existen errores de integración, es decir, todas las nuevas funciones están integradas con las existentes sin romper compatibilidad.
* Se han realizado pruebas funcionales manuales del flujo principal del juego.
* Se verifica que las animaciones, sonidos y colisiones se ejecutan como se espera.
* Se prueba la compatibilidad en distintas resoluciones o tamaños de ventana.
* Se simulan partidas prolongadas para detectar fugas de memoria o errores acumulativos.
* El Scrum Master ha validado la experiencia jugable.
* Se realizan pruebas de estrés en modo multijugador (varios jugadores conectados).
* El sistema guarda y carga partidas sin pérdida de información o corrupción de datos.

### 4. Releasable 

* Todos los archivos necesarios para la compilación final están presentes.
* Se genera una build funcional y exportable (Windows, Apple, etc.).
* Se han eliminado recursos obsoletos o sin referencia.
* La versión está lista para demostración, entrega o testeo por usuarios externos.
* El juego cumple con los requisitos mínimos de calidad acordados.
* Los miembros del equipo han realizado una aprobación final de la entrega.
* La versión puede ser mostrada a partes interesadas (profesor o testers externos) sin modificaciones adicionales.
