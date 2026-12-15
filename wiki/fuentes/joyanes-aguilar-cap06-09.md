---
titulo: "Joyanes Aguilar — Capítulos 6-9: subprogramas, arrays, cadenas y archivos"
tipo: fuente
creado: 2026-12-15
actualizado: 2026-12-15
tags: [programacion, algoritmia, libro-de-texto, uade]
aliases: ["Joyanes Aguilar — Capítulos 6-9: subprogramas, arrays, cadenas y archivos"]
---

# Joyanes Aguilar — Capítulos 6-9: subprogramas, arrays, cadenas y archivos

> Parte del resumen de [[fuentes/joyanes-aguilar-fundamentos-de-programacion|Fundamentos de Programación (Joyanes Aguilar)]].

## Capítulo 6 — Subprogramas (subalgoritmos): funciones
Cubre la distinción formal entre **función** (devuelve un único valor con `devolver`) y **procedimiento** (`llamar_a`, devuelve 0, 1 o varios resultados vía parámetros); ámbito de variables locales/globales y efectos laterales; los métodos de paso de parámetros (por valor, por referencia, por nombre, por resultado) con ejemplos comparativos detallados; funciones/procedimientos como parámetros de otros subprogramas; recursividad (factorial y Fibonacci recursivos, condición de terminación, trade-off recursión vs. iteración); sintaxis de funciones en [[entidades/lenguaje-c|C/C]]++/Java/C# (prototipos, paso por valor vs. por referencia en Java, sobrecarga de funciones en C++/Java).

Páginas actualizadas/generadas: [[conceptos/funciones-programacion]] (actualizada con función vs. procedimiento, ámbito, paso de parámetros, sobrecarga), [[conceptos/recursividad]] (nueva — se ampliará en el Cap. 14, dedicado enteramente a este tema).

## Capítulo 7 — Estructuras de datos I (arrays y estructuras)
Cubre la clasificación de tipos de datos (simples vs. estructurados, estáticos vs. dinámicos), arrays unidimensionales (vectores: notación, límites, rango, operaciones de asignación/lectura/escritura/recorrido/inserción/borrado con desplazamiento manual de elementos), arrays bidimensionales (matrices, notación `M[fila,columna]`) y multidimensionales, almacenamiento de arrays en memoria (fórmula de dirección, orden por filas vs. por columnas — C/Pascal/COBOL vs. FORTRAN), estructuras/registros (tipo heterogéneo, anidamiento de estructuras), arrays de estructuras (tablas de registros), uniones (campos que comparten memoria) y enumeraciones (`enum`). Incluye 12 actividades de programación resueltas (tablas, matrices, búsqueda con bandera, cuadrado mágico, multiplicación de matrices, etc.) y 28 ejercicios propuestos.

Páginas generadas: [[conceptos/arrays-vectores-matrices]] (nueva — vectores, matrices, almacenamiento en memoria), [[conceptos/estructuras-registros]] (nueva — estructuras/registros, uniones, enumeraciones). Página actualizada: [[conceptos/listas-python]] (se agregó sección de contraste con arrays estáticos).

## Capítulo 8 — Las cadenas de caracteres
Cubre el juego de caracteres (ASCII básico/ampliado, EBCDIC, Unicode, secuencias de escape), el concepto de cadena/subcadena, datos tipo carácter (constantes, variables estáticas/semiestáticas/dinámicas, representación en memoria: longitud fija, longitud variable con máximo, longitud indefinida), las operaciones formales con cadenas (`longitud`, comparación basada en código ASCII, concatenación `&`, `subcadena`, búsqueda `indice`/`posicion`) y otras funciones (`insertar`, `borrar`, `cambiar`, conversión `valor`/`cad`, `código`/`car`), con sus algoritmos de implementación manual cuando el lenguaje no las provee nativamente. Incluye 9 actividades resueltas (eliminar blancos, contar vocales/letras, cambio de base) y 11 ejercicios propuestos.

Página actualizada (sin páginas nuevas, mapea sobre contenido ya existente): [[conceptos/cadenas-de-caracteres]] — se agregó tabla comparativa pseudocódigo↔Python de las operaciones de cadena y una nota sobre representación interna.

## Capítulo 9 — Archivos (ficheros)
Cubre la jerarquía de datos (bit→carácter→campo→registro→archivo→base de datos), terminología (clave, registro físico/lógico, factor de bloqueo, soportes secuenciales/direccionables), las tres organizaciones de archivos (secuencial, directa/aleatoria con función hash y tratamiento de colisiones, secuencial indexada con área de índice/datos/desbordamiento), operaciones de gestión (`crear`/`abrir`/`cerrar`/`leer`/`escribir`/`borrar`, altas/bajas/modificaciones lógicas y físicas), streams en C++/Java, y archivos de texto vs. binarios. Capítulo enteramente nuevo respecto al wiki existente — el curso de Python (UADE) no había cubierto E/S de archivos hasta este punto. Incluye 6 actividades resueltas y 8 ejercicios propuestos, todos variaciones del mismo patrón algorítmico (abrir→mientras no fda→leer/escribir→cerrar).

Páginas generadas: [[conceptos/archivos-ficheros]] (nueva — jerarquía de datos, organización de archivos, operaciones, streams vs. Python `open()`), [[conceptos/algoritmos-archivos]] (nueva — algoritmos de creación/consulta/actualización, transformación de clave/hash, colisiones, indexación).
