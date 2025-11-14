# Revisión Técnica Formal — Historias de Usuario del Grupo **Veneris**
Veneris: https://github.com/UCM-FDI-DISIA/proyectois1-fiesta-cumple

**Aviso inicial:**  
Este documento constituye una revisión técnica formal centrada en las historias de usuario desarrolladas por el grupo **Veneris** para su aplicación. La revisión se realiza siguiendo los criterios de control de calidad establecidos en la wiki de nuestro repositorio de GitHub, donde este documento en formato RTF será subido para su registro.

---

## 1. Consideraciones Generales sobre la Organización de las Historias de Usuario

Lo primero que debe señalarse es que las historias de usuario no se encuentran recogidas en un documento conjunto ni en un formato unificado accesible fuera del tablero Kanban del backlog.  
Para una correcta gestión, coherencia y trazabilidad, se recomienda disponer de un documento independiente o una ubicación clara donde puedan consultarse todas las historias de usuario con un formato homogéneo.

La ausencia de dicho documento conjunto dificulta tanto la revisión como la validación de su progreso y cumplimiento.

---

## 2. Problemas Detectados en la Estructura y Clasificación de las Historias

### 2.1 Mezcla entre Historias de Usuario y Tareas Técnicas  
En el backlog se observa una mezcla entre historias de usuario y tareas de carácter técnico o de implementación.  
En algunos casos, no se ha utilizado el formato correspondiente a una historia de usuario, lo cual genera confusión y rompe la coherencia del backlog.

---

## 3. Observaciones sobre la Redacción de las Historias Existentes

### 3.1 Ausencia de un Usuario Asociado  
No todas las historias de usuario especifican claramente qué tipo de usuario es el protagonista de la historia, lo cual incumple un requisito básico de este formato.  
En las historias que sí están bien redactadas y siguen un formato adecuado, el resto de los elementos (descripción, aceptación, coherencia interna) se cumplen correctamente.

### 3.2 Historias Mal Redactadas: Descripción desde el Punto de Vista del Desarrollo  
Un ejemplo de historia problemática es la siguiente:

**Ejemplo:**  
“Como usuario, quiero invitar a la gente para jugar juntos.”  
Issue #21

Descripción incluida:  
> Implementar un método que permita a los usuarios invitar a otros jugadores a participar en partidas conjuntas. La invitación se podría realizar desde el perfil del usuario.

Este tipo de descripción no está redactada desde la perspectiva del usuario, sino que explica directamente qué debe implementar el equipo de desarrollo. Esto no se ajusta al formato adecuado de una historia de usuario, que debe describir únicamente la necesidad del usuario y su motivación, nunca la solución técnica.

---

## 4. Ejemplo de Historia de Usuario Correctamente Redactada

A continuación se muestra una historia bien construida por parte del grupo:

**Ejemplo correcto:**  
“Como usuario nuevo, quiero crear un perfil para controlar todos mis datos tales como foto, nombre, hábitos o intereses.”  
Issue #3

Descripción incluida:  
> Cada usuario podrá crear su perfil público en el que podrá describir su personalidad, hábitos, gustos e intereses románticos, además de incluir una foto suya.

Esta historia cumple correctamente con:  
- Punto de vista del usuario.  
- Motivación clara.  
- Descripción coherente y centrada en necesidades, no en implementación.  
- Criterios de aceptación completos y relevantes.

---

## 5. Conclusión

En resumen, las principales mejoras necesarias son:

- Reunir todas las historias de usuario en un único documento o espacio accesible, manteniendo uniformidad de formato.  
- Evitar mezclar historias de usuario con tareas técnicas o de implementación.  
- Asegurar que cada historia esté redactada desde el punto de vista del usuario.  
- Asignar un tipo de usuario específico en todas las historias.  
- Mantener criterios de aceptación claros y orientados al comportamiento esperado, no a la implementación.

Una mayor cohesión y un formato uniforme facilitarán el control de calidad, la planificación y el trabajo conjunto dentro del proyecto.