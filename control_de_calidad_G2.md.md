# Revisión Técnica Formal — Historias de Usuario del Grupo **Veneris**
Veneris: https://github.com/UCM-FDI-DISIA/proyectois1-fiesta-cumple

**Aviso inicial:**  
Este documento es una revisión técnica de las historias de usuario del grupo **Veneris**. Se hace siguiendo los [criterios de control de calidad](https://github.com/UCM-FDI-DISIA/proyectois1-algoritmos/wiki/Est%C3%A1ndares-de-dise%C3%B1o) que tenemos en la wiki de nuestro GitHub.

---

## 1. Sobre la organización general de las historias

Ahora mismo no hay un documento único donde aparezcan todas las historias de usuario, y solo se pueden ver desde el Kanban del backlog.  
Sería más claro y cómodo tenerlas todas reunidas en un documento o en una ubicación accesible, con un formato común. Eso facilita la revisión, el seguimiento y comprobar qué está bien definido y qué no.

---

## 2. Problemas de formato y mezcla con otras tareas

### 2.1 Historias mezcladas con tareas técnicas  
En el backlog aparecen historias de usuario mezcladas con tareas técnicas u otras tareas que no siguen ningún formato de historia.  
Esto genera confusión y hace difícil identificar qué es realmente una historia de usuario. Lo ideal sería separarlas o, como mínimo, etiquetarlas bien.

### 2.2 Duplicidades y falta de información en algunas historias  
Las issues **#52** y **#5** parecen prácticamente la misma historia. Además, la issue **#5** no tiene descripción, así que no se puede saber qué se pretendía o si realmente es un duplicado.  
Habría que revisarlas, fusionarlas si es necesario y completar la información que falta.

---

## 3. Comentarios sobre cómo están redactadas

### 3.1 Falta de un usuario definido en varias historias  
Hay historias que no indican claramente qué usuario está pidiendo la funcionalidad. Este es un elemento básico del formato, y sin él la historia queda incompleta o ambigua.

### 3.2 Historias que no están escritas desde el punto de vista del usuario  
Un ejemplo claro es:

**Ejemplo:**  
“Como usuario 1, quiero chatear con otros usuarios para poder conocernos mejor: Debe haber un sistema de comunicación entre distintos clientes vía chat mediante mensajes de texto con una interfaz para el chat con una persona específica. Dicha opción debe estar bloqueada detrás de un mínimo de puntos que se consiguen al avanzar lo suficiente en los distintos juegos cooperativos.”  
Issue #18

La descripción dice:  
> Debe haber un sistema de comunicación entre distintos clientes vía chat mediante mensajes de texto con una interfaz para el chat con una persona específica. Dicha opción debe estar bloqueada detrás de un mínimo de puntos que se consiguen al avanzar lo suficiente en los distintos juegos cooperativos.

Esto está escrito desde el punto de vista del desarrollo: explica qué hay que implementar, qué sistema debe existir y cómo funciona internamente.  
Una historia de usuario debería centrarse en la necesidad del usuario y su motivo, no en detalles técnicos ni restricciones internas del sistema.

### 3.3 Issues que directamente no son historias de usuario  
También hay casos como el siguiente:

**Ejemplo:**  
“tener a cada usuario identificado con un número para que sea más fácil trabajar con los datos”  
Issue #35

Aquí no hay ni descripción ni está escrito como historia de usuario.  
No se indica quién lo pide, para qué usuario tiene sentido ni cuál es la necesidad real. Parece más una tarea técnica que una historia de usuario.

---

## 4. Resumen

En general, sería recomendable:

- Crear un documento o espacio único donde estén todas las historias de usuario con un formato común.  
- Separar claramente historias de usuario y tareas técnicas.  
- Revisar duplicados como #52 y #5, y completar la información cuando falte.  
- Asegurar que todas las historias sigan el formato adecuado: desde el punto de vista del usuario y con un usuario claramente definido.  
- Evitar descripciones técnicas o de implementación dentro de las historias.  
- Añadir siempre criterios de aceptación que describan qué espera el usuario, no cómo se programa.

Si se aplican estos cambios, las historias serán mucho más claras, coherentes y fáciles de manejar durante el desarrollo del proyecto.
