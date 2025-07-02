Este documento describe la sintaxis y el uso de todos los comandos disponibles para programar el robot. Los comandos no distinguen entre mayúsculas y minúsculas.

---
### Comando: `mover`
Mueve el robot hacia adelante un número determinado de pasos.

*   **Sintaxis:** `mover <número> pasos`
*   **Argumentos:**
    *   `<número>`: Un número entero o decimal que representa la cantidad de pasos.
*   **Ejemplo:**
    ```
    mover 10 pasos
    ```
---
### Comando: `girar`
Rota el robot 90 grados sobre su propio eje.

*   **Sintaxis:** `girar <dirección>`
*   **Argumentos:**
    *   `<dirección>`: Puede ser `izquierda` o `derecha`.
*   **Ejemplo:**
    ```
    girar izquierda
    ```
---
### Estructura de Control: `repetir`
Ejecuta un bloque de comandos un número específico de veces o de forma indefinida.

*   **Sintaxis (bucle finito):** 
    ```
    repetir <N> veces
        ... comandos ...
    fin_repetir
    ```
*   **Sintaxis (bucle infinito):** 
    ```
    repetir por_siempre
        ... comandos ...
    fin_repetir
    ```
*   **Ejemplo (dibujar un cuadrado):**
    ```
    repetir 4 veces
        mover 10 pasos
        girar derecha
    fin_repetir
    ```