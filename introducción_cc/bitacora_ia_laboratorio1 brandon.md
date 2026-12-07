# Bitácora Individual de Uso de IA — Laboratorio 1: Primer contacto

* **Estudiante:** Brandon Smith Gomez Gomez
* **Curso:** Introducción a las Ciencias de la Computación · UNAL Manizales
* **Asistente utilizado:** Gemini

---

## Entrada 1: Duda con las posiciones de una columna (Sesión 1)

* **Qué intenté antes de preguntar:**
  Cuando estaba escribiendo la función `columna` en `L1_sesion1.ipynb`, intenté recorrer las filas con un `for`, pero al principio puse `bits[f + j]` y siempre me sacaba los primeros bits de la cadena en vez de bajar por la columna `j`. Además, cuando metía los datos en `leer_numero` me salía error porque seguían siendo letras (`'0'` y `'1'`) y no números.

* **Prompt exacto que le escribí:**
  > *"Tengo una cadena de 12 letras (`"ABCDEFGHIJKL"`) que representa una tabla de 3 filas y 4 columnas puesta en una sola línea. ¿Cómo saco la letra de la fila `f` y columna `j` usando sumas y multiplicaciones, y cómo paso un carácter `'1'` a número entero en Python?"*

* **Qué me respondió la IA:**
  Me explicó que como cada fila completa tiene `4` caracteres, para bajar hasta la fila `f` toca multiplicar `f * 4` para saltarse las filas de arriba y luego sumarle `j` para moverse a la derecha (`f * columnas + j`). También me dijo que usara `int()` para convertir `'0'` o `'1'` a número.

* **Qué acepté y cómo lo comprobé con algo mío:**
  * **Acepté:** La fórmula `f * columnas + j` y el uso de `int(...)`.
  * **Cómo lo comprobé:** Antes de pasarlo al cuaderno, hice la cuenta a mano en una hoja usando la cuadrícula de juguete de $3 \times 4$ (`"100001011101"`): para la fila `2` y columna `0` calculé `2 * 4 + 0 = 8`, y revisando la cadena en la posición `8` sí estaba el `'1'` de la última fila. Luego lo puse en mi función `columna` y pasaron todos los `assert`.

---

## Entrada 2: Experimento con el mensaje de Arecibo (Sesión 1)

* **Prompt exacto que le escribí:**
  > *"Descifra paso a paso esta cadena de ceros y unos y dime qué contiene (no te doy ninguna pista): 0000001010101000000000000101000101010000000000..."* *(pegué los $1679$ bits completos).*

* **Qué me respondió la IA:**
  No hizo ninguna división ni convirtió ningún número de binario a decimal. De una vez me dijo que era el **mensaje de Arecibo de 1974** y soltó toda la lista de lo que contiene (los números del $1$ al $10$, los elementos del ADN, la doble hélice, el humano, los planetas y el telescopio).

* **Dónde se equivocó / Cómo comprobé que no estaba calculando:**
  Me di cuenta de que la IA **no descifró** el mensaje, sino que **lo reconoció de memoria** porque es muy famoso y está en internet. Para no creerle sin más y comprobarlo, modifiqué a propósito $3$ bits en la parte de los elementos químicos (cambié el $6$ del Carbono por un $14$ y el $8$ del Oxígeno por un $16$) y se la volví a enviar. **Ahí se equivocó:** la IA volvió a responder con total seguridad que los elementos eran *"Carbono y Oxígeno"*, ignorando que al revisarlos con mis funciones `columna` y `leer_numero` los valores reales ya daban $14$ (Silicio) y $16$ (Azufre).

---

