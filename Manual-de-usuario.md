Esta guía te ayudará a empezar a usar VRLearnTobot.

### 1. Seleccionar la ruta de aprendizaje
En el menú principal podrás elegir la ruta de aprendizaje que quieres tomar de entre las siguientes:
- Comandos textuales.
- Bloques de colores.

### 2. Seleccionar un Desafío
Una vez has elegido tu ruta, te encontrarás con un menú principal. Aquí podrás ver una lista de los desafíos disponibles. Cada tarjeta te mostrará el título y una breve descripción. 

En el caso de la programación por bloques podrás ver además un video de muestra de lo que debes de hacer.

*Haz clic en el desafío que quieras intentar para pasar a la pantalla de programación.*

### 3. Escribir tu programa 

Para programar con bloques de colores, una vez en el entorno de programación, verás:
* **Panel izquierdo** con la categoría de bloques que se pueden utilizar.
* **Panel intermedio** donde se mostrarán los bloques de cada categoría (actualmente esta limitado a 3 categorías y pocos bloques)
* ** Panel derecho** donde se arrastran y sueltan los bloques. El funcionamiento es similar a scratch. Los bloques se pueden unir, separar, juntar, etc.
* **Bandera verde** permite ejecutar el programa y te mostrará la pantalla de simulación donde verás el movimiento del robot y el tiempo que tarda en realizar las acciones.

Para programar por comandos de texto:
*   **Panel de instrucciones:** A la izquierda, con los objetivos de tu desafío.
*   **Panel de programación:** En el centro, donde construirás tu programa.
*   **Panel de simulación:** A la derecha, donde verás al robot.


1.  **Escribe un comando** en el campo de texto de la parte inferior (p. ej., `mover 5 pasos`).
2.  **Pulsa el botón `+`** (o "Añadir") para añadir el comando a tu programa. Verás cómo aparece un bloque de texto en la lista secuencial.
3.  **Repite** este proceso para todos los comandos que necesites. Si quieres crear un bucle, escribe `repetir 4 veces`, añade los comandos que irán dentro, y no olvides cerrarlo con `fin_repetir`.
4.  **Errores de compilación** son detectados si escribes mal un comando, pulsando en borrar te permite reiniciar el proceso de escritura de comandos de texto nuevamente.

### 4. Ejecutar y Probar
Cuando creas que tu programa está listo:
1.  **Pulsa el botón de la Bandera verde** o el botón **Ejecutar** para iniciar la ejecución.
2.  Observa al robot en la ventana de simulación.
3.  Dispondrás de un cronometro para ver el tiempo que tarda en ejecutar la aplicación
3.  El sistema en principio esta preparado para detectar colisiones ante las cuales el robot se para.
4.  Usa el **botón "Borrar"** para borrar todo el programa y empezar de nuevo.


### 5. Cámaras
En la aplicación podrás utilizar distintas cámaras para ver el funcionamiento del robot.

* **Top Cam** o cámara superior que permite ver la ejecución del robot desde arriba
* **Lateral Cam** que permite ver el movimiento del robot desde un lado de la mesa de trabajo.
* **Follow Cam** que nos permite ver el movimiento desde detrás del robot.


#### 6. Referencia rápida de comandos (DSL)

| Comando              | Sintaxis                       | Descripción                                  |
| -------------------- | ------------------------------ | -------------------------------------------- |
| **Mover**            | `mover <N> pasos`              | Mueve el robot hacia adelante `N` pasos.     |
| **Girar**            | `girar <izquierda / derecha>`  | Rota el robot 90 grados.                     |
| **Bucle Finito**     | `repetir <N> veces`            | Repite los comandos anidados `N` veces.      |
| **Bucle Infinito**   | `repetir por_siempre`          | Repite los comandos anidados indefinidamente.  |
| **Fin de Bucle**     | `fin_repetir`                  | Marca el final de un bloque `repetir`.         |
| **Mover por Tiempo** | `mover_durante <N> segundos`   | Mueve el robot durante `N` segundos.         |