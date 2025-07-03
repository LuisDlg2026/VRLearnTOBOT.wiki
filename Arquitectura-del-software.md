La arquitectura de VRLearnTobot ha sido diseñada de manera evolutiva, partiendo de una investigación de sistemas existentes y culminando en una solución híbrida robusta.

### Fase 1: Arquitectura de referencia (Basada en UBlockly + MVC)
El desarrollo inicial se basó en el estudio y refactorización de la librería **UBlockly**. La principal aportación de esta fase fue la implementación de un estricto patrón **Modelo-Vista-Controlador (MVC)**, que no estaba explícito en la librería original.

*   **Modelo:** Clases como `Block`, `Connection` y `Workspace` definen la lógica y el estado de los bloques de forma independiente de la UI.
*   **Vista:** Componentes de Unity (`BlockView`, `InputView`) que renderizan el modelo.
*   **Controlador:** Un conjunto de clases (`AppController`, `DragAndDropController`, etc.) que gestionan la interacción del usuario y la comunicación entre Modelo y Vista.
* En esta primera fase se intento diseñar desde cero un sistema que emulara el entorno de desarrolo pero tras un período intenso de desarrollo se tomo la decisión junto al tutor de llevar a  cabo un enfoque híbrido y adaptar la arquitectura de UBlockly para la simulación de los bloques. El desarrollo de una adaptación a scratch necesita de un tiempo de desarrollo mayor que el de un TFG. 
* En la documentación obrante se ha mantenido esta primera fase por si en un futuro se vuelve a retomar dicho diseño.

### Fase 2: Pivote y arquitectura híbrida final
Ante la complejidad descrita anteriormente de un motor de layout visual completo, el proyecto pivotó hacia un MVP híbrido. La arquitectura se simplificó y se centró en los siguientes componentes:

*   **`ChallengeLoader` y `ChallengeData` (Modelo/Gestor de datos):** Gestionan los desafíos usando Scriptable Objects.
*   **`IDE_UIManager` (Vista/Controlador):** Gestiona la interfaz del editor textual.
*   **`CommandParser` (Lógica/Intérprete):** Analiza el DSL y lo convierte en una lista de instrucciones (`List<Instruction>`). Este es el núcleo del "compilador".
*   **`GameManager` (Controlador central):** Orquesta el flujo desde la UI hasta la ejecución.
*   **`RobotController` (Modelo/Ejecutor):** Representa al robot en la simulación y ejecuta las instrucciones.
*  ** `BlockController` (Controlador): ** Se encarga de la creación de los bloques y su comportamiento dentro del área de trabajo conectando los modelos con las vistas.
* **`ToolBoxcontroller`(Controlador): ** Se encarga de llevar a cabo la disposición de las categorías en el panel específico.
* **`WorkSpaceController`(Controlador): ** Se encarga de gestionar toda la información relativa al espacio de trabajo.