---
titulo: "Marzal et al. — Capítulos 1-4: introducción, expresiones, programas y control"
tipo: fuente
creado: 2026-12-15
actualizado: 2026-12-15
tags: [python, programacion, libro-de-texto, uji]
aliases: ["Marzal et al. — Capítulos 1-4: introducción, expresiones, programas y control"]
---

# Marzal et al. — Capítulos 1-4: introducción, expresiones, programas y control

> Parte del resumen de [[fuentes/introduccion-a-la-programacion-con-python-3|Introducción a la Programación con Python 3 (Marzal, Gracia, García)]].

## Capítulo 1 — Introducción
Cubre los fundamentos del computador (memoria, Unidad de Control, Unidad Aritmético-Lógica, CPU), la representación binaria de la información (bits, bytes, tabla ASCII, y las tres codificaciones de enteros con signo: signo-magnitud, complemento a uno y [[conceptos/representacion-numeros-enteros|complemento a dos]]), la evolución de los lenguajes de programación (código de máquina → lenguaje ensamblador → lenguajes de alto nivel), la distinción entre compiladores e intérpretes (con la analogía de traductor de libros vs. intérprete simultáneo de conferencias), por qué el libro elige Python frente a Java, y el concepto formal de algoritmo (independiente del lenguaje, con la analogía de la receta de cocina para ilustrar sus 5 propiedades: entrada, salida, precisión, finitud y efectividad) junto a su origen histórico (Al-Khwarizmi, Euclides). Se solapa en gran parte con el Cap. 1 de [[fuentes/joyanes-aguilar-fundamentos-de-programacion]], por lo que la mayoría del contenido actualiza páginas existentes.

Páginas actualizadas: [[conceptos/representacion-de-la-informacion]], [[conceptos/lenguajes-de-programacion]], [[conceptos/algoritmo]], [[entidades/python]], [[entidades/guido-van-rossum]]. Página nueva: [[entidades/java]].

## Capítulo 2 — Una calculadora avanzada
Cubre el entorno interactivo de Python (REPL), los operadores aritméticos con su tabla completa de precedencia y asociatividad (11 niveles, con la particularidad de que `**` asocia por la derecha), árboles sintácticos para visualizar el orden de evaluación, la rareza de los comparadores encadenados en Python (`2 < 3 < 4` como conjunción implícita, a diferencia de C/Pascal), los tipos `int`/`float` (con el detalle de la codificación IEEE 754 de doble precisión y sus limitaciones de precisión) y `bool`, literales en base 2/8/16, variables y asignaciones (con el énfasis en que "una asignación no es una ecuación"), reglas de identificadores y palabras reservadas, el tipo cadena básico, funciones predefinidas (`abs`, `int`, `float`, `str`, `bin`/`oct`/`hex`, `round`, `ord`/`chr`), el sistema de módulos e importación (`math`, `sys`), y el método `format` de las cadenas.

Páginas actualizadas: [[conceptos/operadores-y-expresiones]], [[conceptos/variable-programacion]], [[conceptos/cadenas-de-caracteres]], [[conceptos/funciones-programacion]], [[conceptos/representacion-de-la-informacion]].

## Capítulo 3 — Programas
Cubre la distinción entre sesión interactiva y programa (script) en fichero `.py`, configuración de un IDE (Eclipse/Pydev, tratado como procedimiento técnico, no como contenido conceptual), lectura de datos por teclado (`input`), la función `print` (incluido el parámetro `end`), convenciones de legibilidad (nombres descriptivos, separación en zonas de un programa) ilustradas con un ejemplo de contraste, comentarios con `#`, y una introducción a gráficos con el módulo `turtle` (gráficos de tortuga), incluyendo su origen histórico en el lenguaje educativo Logo.

Páginas actualizadas: [[conceptos/estilo-y-documentacion]]. Página nueva: [[conceptos/graficos-de-tortuga]].

## Capítulo 4 — Estructuras de control
Cubre la sentencia `if`/`elif`/`else` con trazas de ejecución detalladas, condicionales anidados, evaluación con cortocircuito de `and`/`or`, las leyes de De Morgan aplicadas a negaciones de condiciones compuestas, las sentencias `while` y `for...in` (con la función `range` y el llamado "error Obi-Wan"/off-by-one), `break` y bucles anidados, y el [[conceptos/manejo-de-excepciones|manejo de excepciones]] con `try`/`except` (incluida la distinción por tipo de excepción, p. ej. `ZeroDivisionError` vs. `ValueError`). Cierra con dos ejemplos gráficos extensos (un graficador de funciones y una simulación gravitacional con `turtle`), tratados como ejercicios aplicados sin contenido conceptual nuevo más allá de lo ya cubierto.

Páginas actualizadas: [[conceptos/estructura-condicional]], [[conceptos/estructura-iterativa]], [[conceptos/depuracion-y-pruebas]], [[conceptos/metodologia-de-la-programacion]].
