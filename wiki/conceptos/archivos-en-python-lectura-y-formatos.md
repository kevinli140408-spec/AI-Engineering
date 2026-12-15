---
titulo: "Archivos en Python: lectura, formatos y buenas prácticas"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [archivos, algoritmia]
fuentes: ["[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]", "[[fuentes/programacion1-archivos-thompson]]"]
aliases: ["Archivos en Python: lectura, formatos y buenas prácticas"]
---

# Archivos en Python: lectura, formatos y buenas prácticas

> Subpágina de [[conceptos/archivos-ficheros|Archivos (Ficheros)]].

#### Delimitador de línea y conversión de datos
Python graba `"\n"` como delimitador entre registros, pero el carácter físico depende del sistema operativo (Windows: CR+LF; Linux/Android: solo LF; macOS: solo CR) — a esta traducción automática se la llama **conversión de datos**, exclusiva de archivos de texto (no ocurre en binarios).

#### Formato CSV sin módulos
Un archivo CSV (*comma-separated values*) es simplemente un archivo de texto donde cada línea tiene sus campos separados por un delimitador (coma, punto y coma, etc.); no hace falta `import csv` para leerlo o escribirlo a mano con `split()`/concatenación — el módulo estándar solo aporta comodidad extra (manejo de comillas, tipos de dato, etc.).

#### Indicador de posición y `seek(0)`
El **indicador de posición** (o puntero de lectura/escritura) marca cuál es el próximo registro a leer o grabar, y avanza automáticamente con cada operación. Al terminar de leer un archivo, el indicador queda al final — volver a leerlo requiere `arch.seek(0)` (retrocede al comienzo) en vez de cerrar y reabrir el archivo (más costoso en recursos; solo se justifica si además cambia el modo de apertura).

#### `for` sobre un archivo vs. métodos de lectura — no combinar
Un objeto archivo es iterable: `for linea in arch:` recorre línea por línea igual que `readline()` en un bucle, sin necesitar el método explícito. **No deben mezclarse** ambos enfoques en el mismo recorrido (alternar `for linea in arch:` con una llamada suelta a `arch.readline()`): cada uno avanza el indicador de posición de forma independiente, y combinarlos salta o pierde registros.

#### Regla estricta contra cargar el archivo completo en memoria
Más allá de la recomendación general de evitar `read()`/`readlines()` con archivos grandes, esta cátedra la trata como una **prohibición absoluta**, equiparándola a un ciclo infinito por mala práctica — un archivo puede tener millones de registros. Esto también descarta patrones aparentemente inofensivos como acumular todas las líneas en una lista dentro de un `for`, o concatenarlas todas en una única cadena con un `while`.

#### Codificación UTF-8 explícita
Si aparece `UnicodeDecodeError` al leer, o los caracteres regionales (`ñ`, tildes) se leen dañados, el archivo fue grabado en [[conceptos/representacion-de-la-informacion|UTF-8]] y debe abrirse indicándolo: `open("datos.txt", "rt", encoding="UTF8")`.

#### Buenas prácticas adicionales
El nombre del archivo es una decisión del programador, no debe pedirse por teclado al usuario; el archivo se abre una sola vez, se procesa por completo y se cierra (nunca abrir/cerrar por cada registro); toda lectura o escritura debe operar sobre el **registro completo** (una línea), nunca campo por campo, por razones de eficiencia.

## Referencias
- [[fuentes/joyanes-aguilar-fundamentos-de-programacion]]
- [[fuentes/introduccion-a-la-programacion-con-python-3]]
- [[fuentes/programacion1-archivos-thompson]]
- [[conceptos/estructuras-registros]]
- [[conceptos/arrays-vectores-matrices]]
- [[conceptos/algoritmos-archivos]]
- [[conceptos/diccionarios-python]]
- [[conceptos/manejo-de-excepciones]]
- [[conceptos/json]]
