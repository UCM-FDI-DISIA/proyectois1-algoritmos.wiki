# Criterios para el control de calidad

Como equipo de control de calidad vamos a definir unos criterios fijos y claros de cara a estandarizar las RTFs que hagamos para el resto de equipos.

---

## 1. Criterios para las Historias de Usuario

Estos criterios se aplican a la redacción, validación y mantenimiento de las Historias de Usuario (HU) dentro del marco Scrum.  
Su objetivo es asegurar que las HU sean claras, independientes, trazables y realmente representen necesidades del usuario final.

---

### **1.1. Claridad y formato**

* Cada Historia de Usuario sigue el formato estándar:  
  **“Como [tipo de usuario], quiero [funcionalidad o acción] para [beneficio o propósito].”**
* La historia expresa un **deseo o necesidad del usuario**, **no una tarea técnica ni un objetivo del desarrollador**.  
  * Incorrecto: “Optimizar el rendimiento del sistema.”  
  * Correcto: “Como usuario frecuente, quiero que la aplicación cargue en menos de 2 segundos para poder usarla sin esperas.”
* El lenguaje es claro, sin tecnicismos innecesarios ni ambigüedades.  
* Cada historia tiene un **título breve, representativo y único**.

---

### **1.2. Independencia y unicidad**

* Cada HU debe ser **independiente**, es decir, su desarrollo, validación y entrega no dependen de otras historias.  
* No se agrupan varias funcionalidades o casos en una sola HU.  
  * Incorrecto: “Como usuario, quiero registrarme y recuperar mi contraseña.”  
  * Correcto:
    * HU1: “Como usuario nuevo, quiero poder registrarme…”  
    * HU2: “Como usuario registrado, quiero poder recuperar mi contraseña…”
* No existen duplicidades entre historias del mismo backlog.

---

### **1.3. Enfoque en el usuario**

* Toda HU tiene **un usuario claramente identificado** (rol, perfil o tipo de cliente).  
* El beneficio descrito responde a una necesidad **real del usuario**, no a una optimización interna, tarea técnica o requisito del equipo de desarrollo.  
* Se evita usar “el sistema” o “la aplicación” como sujeto.  
  * Incorrecto: “El sistema debe guardar los datos.”  
  * Correcto: “Como usuario, quiero que mis datos se guarden automáticamente para no perder mi progreso.”

---

### **1.4. Criterios de aceptación**

* Cada HU incluye **criterios de aceptación claros, medibles y verificables**, redactados en lenguaje funcional.  
* Los criterios definen **qué se considera hecho (Definition of Done)** para esa historia.  
* Los criterios se pueden validar mediante pruebas o demostraciones.  
  * Ejemplo:  
    * “El usuario recibe un correo de confirmación tras registrarse.”  
    * “La contraseña debe tener al menos 8 caracteres.”
---

## 2. Criterios para la Gestión de Riesgos
# Criterios para la RTF — Gestión de Riesgos del Proyecto

Estos criterios se aplican a la documentación y procesos asociados con la identificación, análisis, planificación y control de riesgos del proyecto, desde su inicio hasta su cierre.

**Integridad del contenido**
- El plan de gestión de riesgos incluye todos los apartados requeridos: contexto, metodología, roles, herramientas, identificación, análisis, planificación de respuesta, monitoreo y control.  
- Se identifican todos los riesgos relevantes para el alcance, cronograma, costo, calidad y recursos del proyecto.  
- Cada riesgo cuenta con una descripción clara, causas, consecuencias y categoría asignada.

**Metodología y coherencia**
- Se especifica la metodología empleada para la gestión de riesgos.  
- La matriz de probabilidad e impacto está claramente definida y es coherente con la metodología adoptada.  
- Los criterios de priorización de riesgos están claramente explicados y aplicados de forma consistente.

**Trazabilidad**
- Cada riesgo identificado tiene un responsable asignado y un seguimiento documentado.  
- Existe trazabilidad entre los riesgos, las acciones de mitigación y los entregables o fases del proyecto afectados.

**Plan de respuesta**
- Se definen acciones concretas de mitigación, contingencia y monitoreo para los riesgos más críticos.  
- Los planes de respuesta son realistas, medibles y asignables.  
- Se incluye un mecanismo formal para actualizar los riesgos durante el ciclo de vida del proyecto.

**Control y comunicación**
- Se establecen frecuencias de revisión de riesgos y responsables del seguimiento.  
- Se evidencia la retroalimentación y cierre de los riesgos que ya han sido tratados.

---

## 3. Criterios para otros documentos Scrum

### 3.1. Criterios para el Sprint Planning

* Sprint Goal claramente formulado (1 o 2 frases medibles y relevantes).
     * El Sprint Goal tiene relación directa con la estrategia y el Product Backlog.
* Ítems seleccionados del Product Backlog con criterios de aceptación.
* Estimaciones.
     * Capacidad del equipo (días disponibles, ausencias, velocidad promedio).
* Plan tentativo de trabajo (cómo lograrán el Sprint Goal).
* Riesgos o impedimentos previsibles.
* Criterio de aceptación común o Definition of Done vigente.
* Se evidencian ajustes derivados de retrospectivas anteriores.

### 3.2. Criterios para el Sprint Retrospective

* Método de retrospectiva usado (por ejemplo: Start doing, keep doing, stop doing, more of, less of).
* Observaciones detectadas en:
     * Qué salió bien.
     * Qué no salió tan bien.
     * Qué se puede mejorar o mantener.
* Acciones de mejora concretas definidas (quién, qué, cuándo).
* Seguimiento a acciones del sprint anterior: estado actualizado.
* Se evidencia reflexión del equipo, no es una lista de quejas y avances.
     * Foco en procesos y colaboración.
     * ¿Cómo fue el último Sprint en cuanto a personas y relaciones?
     * ¿Cómo fue el último Sprint en cuanto a procesos y herramientas?
* Las acciones son específicas, medibles y factibles.


### 3.3. Criterios para el Sprint Review

* Análisis del Sprint completado.
     * Qué historias o ítems del Product Backlog se completaron (marcar Done según la Definition of Done).
     * Qué ítems quedaron incompletos y por qué.
     * Qué problemas aparecieron.
     * Cómo fueron resueltos esos problemas.
* Demostración o resumen de funcionalidades entregadas.
     * Retroalimentación recibida, si se ha lanzado un prototipo del proyecto (comentarios, sugerencias, rechazos, ajustes).
* Medidas o compromisos surgidos para próximos sprints.
* ¿Qué puede entregarse en el Incremento resultante del Sprint que comienza?
* ¿Cómo se conseguirá hacer el trabajo necesario para entregar el Incremento? 

 