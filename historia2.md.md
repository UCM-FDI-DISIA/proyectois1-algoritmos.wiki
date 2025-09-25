# 2. Asignación de trabajadores a tareas
## Como jugador, quiero escoger a aldeanos con el fin de que recojan recursos de manera eficaz, para así mantener la expansión de mi imperio.
**Criterios de aceptación:**
* El jugador puede elegir un edificio funcional, y asignar a aldeanos las tareas.
* Si hay al menos un trabajador asignado, el edificio genera recursos de forma regular.
* Al asignar empleados a los edificios de recolección, se tiene en cuenta el gasto poblacional. Si el jugador no cuenta con una población suficiente, la producción de recursos no se podrá llevar a cabo en los edificios o será más lenta.
* El jugador debe poder observar en la interfaz cuántos NPCs están asignados a cada edificio y cuántos trabajadores están libres para otros edificios, de modo que tenga visibilidad de la población consumida por cada edificio.
* Si el número de empleados no es suficiente, la producción de recursos se interrumpirá o disminuirá según cuántos trabajadores haya disponibles.
* La población libre será el resultado de restar de la población total el número de trabajadores asignados a los edificios destinados a la recolección. Esto le dará al jugador un conocimiento del número de trabajadores que tiene disponibles para ser asignados a otras tareas o instalaciones.
* El sistema asigna, según la cantidad de población que se necesite, a los trabajadores disponibles a un nuevo edificio de recolección cuando el jugador lo construye.
* Los empleados destinados a un edificio de recolección se liberan y pasan a formar parte nuevamente de la población disponible si el jugador suprime dicho edificio, lo que permite aumentar la posibilidad de asignar otros trabajadores a nuevas tareas.

***

**Notas:**
* La interfaz tiene que ser intuitiva y posibilitar una administración sencilla de los empleados.
* Para que el jugador sepa qué tipo de recursos se están recolectando en cada edificio (por ejemplo, piedra, madera o oro), es necesario que estos estén claramente identificados.
* Los empleados asignados deben mostrarse en el mapa de la ciudad, cerca de la construcción que les corresponde.
* El jugador debe tener la capacidad de observar el volumen de recursos que los empleados de cada construcción han recogido.
* Los edificios destinados a la recolección deben estar vinculados de manera estrecha con el crecimiento del imperio y la preparación para la guerra. Por eso, los recursos obtenidos serán usados en las batallas y en la construcción.
