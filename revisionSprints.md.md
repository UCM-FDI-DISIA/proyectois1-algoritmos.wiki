# Sprint review 

A continuación, incluimos la siguiente información de la revisión de cada Sprint:

* Objetivo: facilitar la retroalimentación de información y fomentar la colaboración.
* Resultado: cómo hemos revisado el Product Backlog para definir los elementos del siguiente Sprint.
    - Posibles ajustes generales del Product Backlog (véase el Kanban del Product Backlog).
* Distinguimos qué elementos del Product Backlog se han “Terminado” y cuales no (véase en Kanban del Product Backlog).
* Distinguimos qué avances se hicieron durante el Sprint, qué problemas aparecieron y cómo fueron resueltos esos problemas
* Cada uno hace una demostración del trabajo que ha “Terminado” y responde preguntas acerca del Incremento conseguido.
* Proyectamos objetivos de cara al siguiente Sprint basándonos en el desarrollo actual.
    - La información útil que tengamos de las ideas de proyección se trasladan al Sprint Planning.
* Revisamos la cronología, capacidades potenciales y mercado para la próxima entrega prevista.

---

# 1. Sprint 1.

En este sprint no ha habido prácticamente desarrollo de producto, por lo que no hay mucha revisión que hacer. 

**Retroalimentación:** Hemos repasado el contenido de todos nuestros documentos de especificación, de cara a dejar claro todos los objetivos para iniciar el segundo Sprint. Damos por terminado el Documento de Especificación.

---

# 2. Sprint 2.

En este sprint nos hemos centrado principalmente en comenzar a desarrollar el producto. Antes de ello ha sido necesario refinar los objetivos añadiendo nuevas historias de usuario, describiendo nuestro producto mínimo viable, añadiendo nuestra interpretación de tarea terminada y refinando tanto nuestro documento de gestión de riesgos como el ReadMe del repositorio de GitHub. Una vez teníamos claro el plan de acción se ha implementado en Godot el cuadrante personal del jugador, con su mapa diseñado y animado con los recursos que más adelante se podrán recolectar. 

### 2.1 Avances y dificultades encontradas

Sobre la creación del mapa:

> Avances: 
> * Descubrimos que hay un nodo especial para los mapas con grid.
> * Conseguimos diseñar un cuadrante del mapa con distintas zonas a explorar.
>
> Problemas y soluciones:
> * El proceso de diseñar un mapa es muy tedioso y afecta al main (no podemos hacer merge). → Resuelto con una mejor estimación en futuros Sprints.
> * El funcionamiento de las escaleras es complejo. → Resuelto tras distintos intentos. Se explica a todo el equipo cómo ajustar manualmente las colisiones para que el personaje pueda subir las escaleras.

Sobre la recolección de recursos:

> Avances: 
> * Implementamos árboles, minas de piedra y minas de oro con colisiones.
> * Conseguimos integrar los elementos en la cuadrícula del mapa.
> * Diseñamos una interfaz para que el jugador vea cuántos recursos tiene.
>
> Problemas y soluciones:
> * Vemos que es común que el ordenamiento YSort de los objetos se desconfigure al mover los nodos. → Resuelto. Hemos añadido pruebas unitarias para comprobar que este problema no ocurre.
> * No conseguimos que el personaje interactúe con las fuentes de recursos. → Sin resolver. Hemos encontrado tutoriales y formas alternativas de programar esta mecánica, pero queda pendiente para el próximo Sprint solucionarlo.

Sobre Godot:

> Avances:
> * Todos conseguimos instalar el programa, importar el proyecto y ejecutarlo.
>
> Problemas y soluciones.
> * Dificultades para comenzar a usar el programa. → Resuelto. Aprovechamos esta reunión para poner en común todo lo que sabemos de Godot y cómo hemos desarrollado nuestra parte.
> * Dificultades para hacer merge. → Resuelto. Identificamos que el problema se da sólo si varias personas modifican el main a la vez. Hablamos para que esto no ocurra.
     * Errores de depuración no identificados y animación del árbol no funcional. → Resuelto. Descubrimos que la raíz de ambos problemas era que el nombre de la clase de ArbolAnimado no se correspondía con el nombre del fichero .tscn.


**Retroalimentación**

Cada uno explica los avances que ha hecho en Godot, qué ha terminado y responde preguntas.

Se responden preguntas de distintas índoles: qué es una escena, dónde están los menús, cómo se divide una imagen en fotogramas, cómo se añaden colisiones en el mapa, cómo funcionan los nodos de recursos... 



### 2.2 Cambios en el Product Backlog a raíz de esta reunión

Todo esto se ha visto reflejado en un mayor refinamiento del Product Backlog. En particular:

* Hemos ajustado las prioridades para que se ajusten al Producto Mínimo Viable. 
* Nos hemos ajustado al criterio MoSCoW para la prioridad de las tareas.
* Comenzamos a usar de manera sistemática la fecha de inicio de tareas para identificar si alguna se ha estancado.

**Conclusión:** Como equipo, revisando el proyecto, vemos que hemos tenido muchas dificultades de desarrollo que no se abordaron correctamente. Así que, de cara al siguiente Sprint buscamos elegir mejor las tareas a desempeñar, cuántas personas van a enfocarse en cada tarea, mejorar la comunicación de equipo (véase el Sprint Retrospective) y estimar bien la magnitud de las tareas. 


---
_Última actualización: 19/10/2025._
