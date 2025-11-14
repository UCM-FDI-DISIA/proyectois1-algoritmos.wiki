# Revisión Técnica Formal — Historias de Usuario del Grupo **Veneris**
Veneris: https://github.com/UCM-FDI-DISIA/proyectois1-fiesta-cumple

**Aviso inicial:**  
Este documento es una revisión técnica de las historias de usuario del grupo **Veneris**. Se hace siguiendo los [criterios de control de calidad](https://github.com/UCM-FDI-DISIA/proyectois1-algoritmos/wiki/Est%C3%A1ndares-de-dise%C3%B1o) que tenemos en la wiki de nuestro GitHub.

---

## 1. Sobre la organización general de las historias

Ahora mismo no hay un documento único donde aparezcan todas las historias de usuario, y solo se pueden ver desde el Kanban del backlog.  
Sería mucho más cómodo y claro tenerlas reunidas en un documento o en algún sitio accesible, todas juntas y con el mismo formato. Eso facilita revisarlas, ver su estado y comprobar que cumplen lo que deben.

---

## 2. Problemas de formato y mezcla con otras tareas

### 2.1 Historias mezcladas con tareas técnicas  
En el backlog hay historias de usuario mezcladas con tareas técnicas y otras cosas que no siguen ningún formato de historia.  
Esto hace difícil distinguir qué es realmente una historia de usuario y qué no. Sería importante mantenerlas separadas o, al menos, etiquetadas correctamente.

### 2.2 Duplicidades y falta de información en algunas historias  
Las issues **#52** y **#5** parecen prácticamente la misma historia. Además, la issue **#5** no tiene descripción, lo que complica saber qué se pretendía exactamente o si realmente es un duplicado.  
Sería conveniente revisarlas, decidir si deben fusionarse o eliminar duplicados y completar la información que falta.

---

## 3. Comentarios sobre cómo están redactadas

### 3.1 Falta de un usuario definido en varias historias  
No todas las historias dicen claramente qué tipo de usuario está pidiendo la funcionalidad, y eso es necesario para este tipo de formato.  

### 3.2 Historias que no están escritas desde el punto de vista del usuario  
Un ejemplo claro es este:

**Ejemplo:**  
“Como usuario, quiero invitar a la gente para jugar juntos.”  
Issue #21

La descripción que acompaña la historia dice:  
> Implementar un método que permita a los usuarios invitar a otros jugadores…

Aquí ya se está hablando en términos de implementación, no de la necesidad del usuario.  
Una historia de usuario nunca debería describir “qué hay que programar”, sino “qué necesita el usuario y por qué”.

---

## 4. Un ejemplo de historia bien hecha

Este sí está correctamente escrito:

**Ejemplo:**  
“Como usuario nuevo, quiero crear un perfil para controlar todos mis datos tales como foto, nombre, hábitos o intereses.”  
Issue #3

La descripción está bien enfocada porque explica la necesidad del usuario y no explica cómo se va a implementar.  
Además, tiene criterios de aceptación completos y coherentes.

---

## 5. Resumen

En general, lo que habría que mejorar es:

- Crear un documento o espacio donde estén todas las historias de usuario juntas y con el mismo formato.  
- Evitar mezclar historias de usuario con tareas técnicas.  
- Escribir siempre desde el punto de vista del usuario.  
- Asegurar que cada historia indique claramente qué usuario la solicita.  
- Mantener criterios de aceptación bien definidos y centrados en lo que el usuario espera.

Con estos ajustes, las historias quedarían más claras, más coherentes y mucho más fáciles de revisar y seguir durante el desarrollo.