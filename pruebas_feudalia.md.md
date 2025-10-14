# Pruebas y verificación de código

Para comprobar y asegurar que _Feudalia_ tiene las funcionalidades esperadas y que el juego no tiene bugs, nos basamos en el siguiente proceso.

A continuación se refleja de forma más extensa la metodología que hemos seguido en este aspecto del proceso de Control de Calidad. 

## Pruebas unitarias constantes

Como equipo, aseguramos que _Feudalia_ ha seguido un proceso estricto de pruebas unitarias para cada funcionalidad atómica del juego. La finalidad de estas pruebas es mantener la consistencia de las historias de usuario, documentación técnica y código. En particular, en el registro de reuniones de equipo quedan plasmadas todas las revisiones de documentación conjuntas que hemos hecho.

Revisiones técnicas formales: comprobamos que nuestra documentación y código se corresponden (dentro de los límites de este primer prototipo de _Feudalia_). De esta manera, buscamos que las historias de usuario se trasladen al código correctamente; es decir, que las historias de usuario son consistentes con la visión de proyecto global.

Para lograr todo lo estipulado, utilizamos el siguiente proceso, basado en _TheThreeRulesOfTdd_:

1) En la planificación del Sprite decidimos qué vamos a hacer y cómo vamos a probar cada método.
2) El programador escribe el código de las pruebas buscando que, con la mínima cantidad de "código de test", se pueda generar un error.
     - Antes de seguir, realiza un commit para guardar las pruebas que puedan realizarse.
3) El programador escribe el código de la funcionalidad, teniendo en cuenta que debe poder pasar las pruebas.
4) El programador ejecuta las pruebas con su nuevo código.
     - Una vez su código haya pasado las pruebas (y no antes), hará otro commit con el código que haya pasado las pruebas unitarias.
5) El programador ejecuta todas las pruebas (no sólo las asociadas a la funcionalidad concreta que acaba de implementar).
     - Una vez su código haya pasado todas las pruebas, hará otro commit y un push con el código final corregido.


## Pruebas de integración

También se han realizado múltiples comprobaciones de que las funcionalidades coexisten de manera correcta.

* **Pruebas basadas en hilos:** comprobamos que para una determinada entrada todo el camino que tengo que hacer entre clases y que se comunican bien entre ellas.

* **Pruebas basadas de regresión:** comprobamos que a medida que añadimos funcionalidades nuevas, no se rompen funcionalidades previas. 

De esta forma buscamos que el incremento sea siempre neto y positivo.

## Pruebas de validación de sistema

Comprobamos con agentes externos al proyecto que las funcionalidades programadas son las esperadas y que, como usuarios, estos agentes tienen la experiencia de juego que buscamos con _Feudalia_.

Esta verificación con terceros ha sido especialmente útil para comprobar que el juego era suficientemente intuitivo y visual.

## Pruebas de uso

## Pruebas de sistema

Comprobamos que las funciones que tiene la aplicación, vistas desde el punto de vista del usuario son las esperadas.

Pruebas de caja negra: comprobamos cómo se comporta el sistema sin atender a la implementación.

* **Pruebas alfa:** hemos realizado pruebas alfa con usuarios, guiándoles en el juego y comprobando en tiempo real que funciona todo correctamente.

* **Pruebas beta:** también hemos probado el juego con usuarios sin estar nosotros presentes. Para ello, hemos enviado _Feudalia_ a un grupo de 10 usuarios que desconocían este proyecto 

* **Prueba de recuperación:** forzamos el el fallo del Software de distintas formas y comprobamos que la recuperación de datos se realiza correctamente sin fallos críticos.

    - Probamos a salir del juego forzosamente, sin cerrar sesión.

* **Pruebas de seguridad:** comprobamos que no se transfiere información confidencial en abierto. 
    - Los datos de login y las contraseñas son privadas, únicas e intransferibles.
    - El programa no tiene acceso a datos sensibles (número de teléfono, ubicación, información financiera...).

* **Pruebas de resistencia:** ejecutamos el sistema en distintos dispositivos con distintas características técnicas para asegurar que _Feudalia_ es un juego que no requiere de demasiados recursos del ordenador en el que se ejecute. 
    - En vista de que _Feudalia_ se expanda, el número de usuarios simultáneos se limitaría cuando sea pertinente.

---
# Otras pruebas

* Pruebas de depuración y compilación: antes de cualquier proceso de push, cada programador realiza un proceso de depuración de código eliminando todos los errores que hayan podido aparecer con las pruebas antes mencionadas. Si el programador no consigue localizar el error contemplamos dos opciones:
    * Volver a una versión anterior y funcional del GitHub (hacemos un uso activo y continuo del control de versiones de GitHub).
    * Consultar en el historial de versiones de GitHub quién fue el programador responsable de la parte del código que genera el error y comunicarle que sus implementaciones no son compatibles con las nuevas introducidas. En este caso, ambos programadores buscarán soluciones alternativas para que el proyecto no tenga errores y pase las pruebas pertinentes.

* Pruebas de caja blanca: cada vez que alguien implementa una nueva función, se lo comunica al resto del equipo para que todo el equipo pueda realizar pruebas de caja blanca del programa y/o intentar optimizar y limpiar el código ya existente en la medida de lo posible.

---
# Particularidades de Godot.

Nótese que hemos utilizado como entorno Godot, un programa orientado a la creación de videojuegos que incluye métodos específicos para varias funcionalidades. Cuando utilizamos estos recursos de Godot no ejecutamos pruebas unitarias porque son métodos ya funcionales.