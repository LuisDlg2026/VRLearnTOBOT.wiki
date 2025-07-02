El prototipo actual (MVP) de VRLearnTobot es una base sólida y funcional. Sin embargo, su arquitectura ha sido diseñada pensando en la escalabilidad. A continuación, se detallan varias líneas de trabajo futuras que podrían transformar este prototipo en una herramienta educativa completa y de gran alcance.

---

### 1. Evolución del sistema de programación visual

Esta línea de trabajo se enfoca en retomar la visión inicial de un entorno de programación por bloques completo, aprovechando la base MVC ya desarrollada.

-   **Implementación de un motor de layout dinámico:** Desarrollar un sistema de layout en C# que gestione automáticamente el tamaño y la posición de los `BlockView` al conectar y anidar bloques, especialmente para los bloques de control de flujo tipo "C" (bucles, condicionales). 
-   **Expansión del catálogo de bloques:** Añadir el resto de categorías de Scratch (Sonido, Apariencia, Sensores, Operadores) y sus bloques correspondientes que vayan a ser útiles para que el robot ejecute acciones. Esto incluye la creación de sus `Block-Model`, prefabs de `BlockView` y los intérpretes `Cmdtor` necesarios.
-   **Desarrollo de bloques de procedimientos (`Mis Bloques`):** Implementar la funcionalidad para que los usuarios puedan crear sus propios bloques personalizados con parámetros, un pilar fundamental del pensamiento computacional.
-    **Reto añadido* para el desarrollo de estos bloques es conseguir aplicar los componentes propios de Unity tales como `Horizontal Layout Group` , `Vertical Layout Group`, `Layout Element`, `Content Size Filter`, etc que no entren en conflicto con el sistema de layour del repositorio de referencia UBlockly.
---

### 2. Enriquecimiento del lenguaje textual (DSL)

La parte textual del sistema híbrido también tiene un gran potencial de crecimiento.

-   **Ampliación del diccionario de comandos:** Añadir nuevos comandos al DSL para interactuar con sensores simulados (`leer_distancia`, `detectar_color`), actuadores (`abrir_pinza`) o para realizar operaciones matemáticas y lógicas.
-   **Implementación de variables y condicionales:** Introducir la capacidad de definir y usar variables (`variable x = 10`), así como estructuras condicionales (`si <condición> entonces ... fin_si`) dentro del DSL.

---

### 3. Mejora de la simulación y la interactividad

Para aumentar la inmersión y las posibilidades pedagógicas del entorno 3D.

-   **Simulación de física avanzada:** Integrar de forma más profunda el motor de físicas de Unity (`Rigidbody`) para simular efectos como el rozamiento, la inercia o el terreno irregular que afecten al movimiento del robot.
-   **Diseño de entornos interactivos:** Crear desafíos donde el robot deba interactuar con objetos dinámicos (empujar cajas, activar interruptores, seguir líneas) en lugar de simplemente evitar muros estáticos de la mesa de trabajo actual.
-   **Soporte para múltiples robots:** Ampliar la plataforma para permitir la simulación de otros kits de robótica populares (LEGO SPIKE, mBot), cada uno con sus propias capacidades y comandos.

---

### 4. Funcionalidades de calidad de ida y gamificación

Mejoras centradas en la experiencia del usuario y la retención del aprendizaje.

-   **Sistema de guardado y carga de proyectos:** Implementar un sistema de persistencia para que los usuarios puedan guardar sus programas (tanto en formato de bloques como textual) y continuar con ellos en futuras sesiones.
-   **Sistema de progresión y recompensas:** Introducir un sistema de gamificación que desbloquee desafíos, ofrezca pistas o recompense a los usuarios con insignias por resolver problemas de manera eficiente.
-   **Modo de depuración visual:** Crear herramientas en la UI que permitan ejecutar el programa paso a paso, resaltando la instrucción actual y mostrando el estado de las variables en tiempo real.
-   **Traducción y localización:** Adaptar la interfaz y los contenidos a múltiples idiomas para maximizar el alcance global de la herramienta.
-   **Otras ideas** son recibidas para hacer crecer este proyecto.