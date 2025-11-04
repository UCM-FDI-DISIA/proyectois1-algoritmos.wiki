# Estándares de Diseño — Proyecto Feudalia

Este documento define las **normas de diseño** utilizadas en el proyecto para mantener un **código limpio, modular y consistente**, así como una **estructura de escenas clara y coherente** entre diferentes partes del juego.

El objetivo es asegurar que *Feudalia* sea un proyecto mantenible, bien documentado y homogéneo, independientemente del número de colaboradores o del tiempo de desarrollo.

---

## 1. Estándares de Diseño de Código

El código debe ser **modular**, **legible** y **bien estructurado**.  
Todas las clases deben organizarse de manera que sus **atributos, métodos y dependencias** sean de fácil acceso y comprensión.

[Ver plantilla](Estándares-de-diseño/Plantilla-script)

---

### 1.1. Lenguaje y formato

* Todo el código se escribe en **C#**, usando la **API oficial de Godot 4.3+**.  
* Se sigue una **estructura modular**: cada clase tiene responsabilidades claras y limitadas.  
* Los **atributos** deben ser accesibles mediante **propiedades** o **métodos públicos** cuando sea necesario.  
* Los nombres deben ser **descriptivos y consistentes**, preferiblemente en **inglés**.  
  - Ejemplo: `MenuSoldados`, `SoldierManager`, `ResourceManager`.  

---

### 1.2. Comentarios y documentación

Todo archivo debe incluir **comentarios por secciones**, separando claramente las partes más importantes:

* Declaración de variables y referencias  
* Inicialización (`_Ready`)  
* Procesos o eventos (`_Process`, `_Input`, etc.)  
* Métodos auxiliares o lógicos  
* Handlers de botones o señales  

Cada sección importante del código debe estar **claramente comentada**, explicando su función de forma breve y directa.  

#### Ejemplo de encabezado de sección:

```csharp
// =====================
// INICIALIZACIÓN
// =====================
```

#### Ejemplo de estructura de script:

```csharp
using Godot;
using System;

public partial class MenuSoldados : CanvasLayer
{
    // =====================
    // 🔧 VARIABLES Y NODOS
    // =====================
    private Button buttonWarrior;
    private Label warriorLabel;

    // =====================
    // ⚙️ INICIALIZACIÓN
    // =====================
    public override void _Ready()
    {
        buttonWarrior = GetNode<Button>("Warrior/ButtonWarrior");
        warriorLabel = GetNode<Label>("Warrior/WarriorLabel");

        buttonWarrior.Pressed += OnWarriorPressed;
    }

    // =====================
    // 🎮 LÓGICA PRINCIPAL
    // =====================
    private void OnWarriorPressed()
    {
        GD.Print("¡Guerrero reclutado!");
    }
}
```

---

### 1.3. Buenas prácticas generales

* Usar `GetNodeOrNull()` o comprobaciones `if (node != null)` para evitar errores por referencias nulas.  
* Asegurarse de que todas las **señales** (`Pressed`, `Timeout`, etc.) estén conectadas desde el código o el editor, pero **nunca duplicadas**.  
* Evitar la lógica compleja en `_Process`; usar métodos auxiliares.  
* Utilizar **nombres coherentes** para variables, métodos y nodos (mismo idioma y formato).  
* Comentar **la intención del código**, no lo obvio.  

---

## 2. Estándares de Diseño de Escenas

Las escenas de Godot deben ser **claras, organizadas y homogéneas**.  
Cada tipo de escena (por ejemplo, menús, unidades, edificios, interfaz) debe seguir un **patrón coherente** para facilitar su mantenimiento y comprensión.

---

### 2.1. Estructura y coherencia

Cada escena debe usar la **clase base apropiada** según su función:

* `Node2D` → escenas del mundo o gameplay.  
* `CanvasLayer` o `Control` → elementos de interfaz (HUD, menús, paneles).  
* `Node o Node2D` → managers o controladores lógicos.
* `Otros específicos` → Player, botones, objetos de uso específico.

Se debe mantener una **estructura de nodos homogénea** entre escenas similares.  
Por ejemplo, todos los menús deben compartir una jerarquía parecida: contenedores, botones, etiquetas, etc.

#### Ejemplo:

```
MenuConstruccion (CanvasLayer)
├── Fondo (TextureRect)
├── VBoxContainer
│   ├── ButtonCasa
│   ├── ButtonTorre
│   └── ButtonGranja
└── BotonCerrar (Button)
```

---

### 2.2. Organización de nodos

* Usar `Node2D` o nodos vacíos como **carpetas** para agrupar elementos relacionados.  
* Evitar escenas caóticas con demasiados nodos sin jerarquía lógica.  
* Nombrar los nodos de forma **coherente y descriptiva**, por ejemplo:
  - `BotonConstruccion`, `LabelVida`, `PanelRecursos`, `MenuSoldados`.  
* Mantener un **orden natural de nodos** (de arriba a abajo, izquierda a derecha).  
* Los nodos contenedores (`HBoxContainer`, `VBoxContainer`, `GridContainer`, etc.) deben usarse siempre que aporten estructura o alineación útil.  

#### Ejemplo de organización típica:

```
Objetos (Node2D)
├── BotonS (TextureButton)
├── Torre (Node2D)
└── Casas (Node2D)
```

---

### 2.3. Consistencia visual y funcional

Las escenas del mismo tipo deben compartir:

* Tipos de contenedores (`HBoxContainer`, `VBoxContainer`, `Panel`, etc.).  
* Estilos visuales homogéneos (fuentes, márgenes, tamaños).  
* Nombres de nodos equivalentes para facilitar el acceso desde scripts.  
* Lógica interna coherente entre menús similares (misma forma de mostrar/ocultar).  

Cada escena debe ser **reutilizable**, de forma que pueda importarse o instanciarse sin romper dependencias ni duplicar código.

---

#### Ejemplo de estructura recomendada

```
Main (Node2D)
├── UI (Control)
│   ├── MenuSoldados (CanvasLayer)
│   └── BotonToggleHUD (Button)
├── Objetos (Node2D)
│   └── BotonS (TextureButton)
├── Managers (Node)
│   ├── SoldierManager
│   └── ResourceManager
└── World (Node2D)
    ├── Terreno
    └── Edificios
```

---

# Estándares para Historias de Usuario

Las historias de usuario definen los **requisitos funcionales y de experiencia** desde la perspectiva del jugador o usuario final.  
Su formato debe ser **uniforme, claro y verificable**, permitiendo una trazabilidad sencilla entre la idea, su implementación y los criterios de aceptación.

---

## 3.1. Formato general

Cada historia de usuario debe escribirse en un archivo independiente siguiendo la convención:

    [número]. [Título descriptivo] ([Autor o responsable])
    Como [tipo de usuario o jugador],
    quiero [acción o funcionalidad deseada],
    para [beneficio o propósito que obtiene].

---

## 3.2. Criterios de aceptación

Cada historia debe incluir una lista de **criterios de aceptación verificables**, descritos en **forma de lista con viñetas**.  
Estos criterios deben ser **medibles, concretos y observables** dentro del juego.

Ejemplo:

    Criterios de aceptación

    - El personaje responde inmediatamente a los controles de dirección.
    - Se reproducen animaciones al moverse o atacar.
    - Las animaciones del personaje principal se diferencian visualmente de las de los NPCs.

---

## 3.3. Recomendaciones de redacción

- Utilizar un **lenguaje claro y centrado en la experiencia del jugador**.  
- Evitar términos técnicos o de implementación (por ejemplo, “script”, “variable”, “nodo”).  
- Mantener un **único objetivo por historia**. Si una historia abarca más de una funcionalidad, dividirla.  
- Asegurar que los criterios de aceptación permitan a los testers o revisores **comprobar objetivamente** si la historia está cumplida.  

---

## 3.4. Ejemplo completo

    3. Experiencia visual atractiva (Mateo)
    Como usuario interesado en el diseño gráfico,
    quiero que el juego tenga una estética visual cuidada,
    para disfrutarlo como una experiencia audiovisual armoniosa.

    Criterios de aceptación

    - Todas las pantallas (menús, mapas) utilizan una paleta de colores coherente definida en la guía de estilo del juego.
    - Las animaciones de transición (al cambiar de menú o abrir secciones) se reproducen con fluidez.
    - Al activar una mecánica importante (combate, construcción o recolección), aparece un efecto visual distintivo alineado con la estética del juego.
    - El uso de efectos visuales es equilibrado y no afecta negativamente el rendimiento.

---

✍️ **Documento creado para el equipo de desarrollo de Feudalia**  
Versión 1.0 — Octubre 2025
