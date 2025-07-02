Esta guía proporciona los pasos técnicos necesarios para clonar el repositorio, configurar el entorno de desarrollo y compilar el proyecto VRLearnTobot, tanto para su ejecución en el editor de Unity como para generar un archivo `.apk` para dispositivos Android.

---

### 1. Prerrequisitos de software

Antes de empezar, asegúrate de tener instalado el siguiente software en tu máquina de desarrollo:

-   **Unity Hub:** El lanzador oficial para gestionar las versiones del editor de Unity.
-   **Unity Editor (Versión 6000.0.2f1 o superior):** Es crucial utilizar esta versión o una compatible para asegurar que el proyecto se abra y compile sin problemas de compatibilidad de API.
-   **Módulo "Android Build Support":** Durante la instalación del Editor de Unity a través de Unity Hub, asegúrate de marcar la casilla correspondiente a "Android Build Support", que incluye el SDK, NDK y OpenJDK necesarios.
-   **Git:** El sistema de control de versiones necesario para clonar el repositorio. Puedes descargarlo desde [git-scm.com](https://git-scm.com/).
-   **(Opcional) IDE de C#:** Se recomienda **Visual Studio** con las herramientas de desarrollo de Unity para una mejor experiencia de edición de código.

---

### 2. Obtención y apertura del proyecto

1.  **Clonar el repositorio:**
    Abre una terminal o consola de Git y clona el proyecto desde GitHub con el siguiente comando:
    ```bash
    git clone https://github.com/LuisIgnaciodeLunaGomez/VRLearnTOBOT.git
    ```

2.  **Abrir el proyecto en Unity Hub:**
    -   Inicia Unity Hub.
    -   Haz clic en el botón "Open" o "Abrir".
    -   Navega hasta la carpeta donde clonaste el repositorio (`VRLearnTOBOT`) y selecciónala.
    -   Unity Hub importará el proyecto. Este proceso puede tardar unos minutos la primera vez mientras se generan las librerías locales.

---

### 3. Ejecución en el editor de Unity

Una vez que el proyecto esté abierto en el editor de Unity, puedes ejecutarlo directamente para realizar pruebas y depuración:

1.  En la ventana "Project", navega hasta la carpeta `Assets/Scenes/`.
2.  Haz doble clic en la escena `MenuScene.unity` para abrirla. Esta es la escena de inicio de la aplicación.
3.  Pulsa el botón **Play** (▶) en la barra de herramientas superior de Unity.
4.  La aplicación se ejecutará dentro de la ventana "Game" del editor. Desde aquí, podrás interactuar con los menús y la interfaz de programación como un usuario final.

---

### 4. Compilación para Android (APK)

Para generar un archivo `.apk` que pueda instalarse en un dispositivo Android:

1.  **Conectar el dispositivo (Opcional pero recomendado):**
    -   En tu dispositivo Android, activa las "Opciones de desarrollador" y habilita la "Depuración por USB".
    -   Conecta el dispositivo a tu ordenador mediante un cable USB.
    -   Acepta el aviso de depuración que aparecerá en la pantalla del dispositivo.

2.  **Configurar los "Build Settings" en Unity:**
    -   Ve al menú `File > Build Settings...`.
    -   En la lista "Platforms", selecciona **Android**. Si aún no es la plataforma activa, haz clic en el botón **"Switch Platform"**. Este proceso puede tardar unos minutos.
    -   En "Run Device", deberías ver tu dispositivo conectado si has seguido el paso 1.
    

3.  **Compilar y ejecutar:**
    -   Para compilar el `.apk`, instalarlo y ejecutarlo automáticamente en el dispositivo conectado, pulsa **"Build And Run"**. Unity te pedirá una ubicación para guardar el archivo `.apk`.
    -   Para generar únicamente el archivo `.apk` (y transferirlo manualmente más tarde), pulsa **"Build"**.

Una vez completado el proceso, la aplicación estará instalada y lista para usarse en tu dispositivo Android.