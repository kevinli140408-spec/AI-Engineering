---
titulo: "Joyanes Aguilar — Capítulos 1-5: computadoras, metodología y flujo de control"
tipo: fuente
creado: 2026-12-15
actualizado: 2026-12-15
tags: [programacion, algoritmia, libro-de-texto, uade]
aliases: ["Joyanes Aguilar — Capítulos 1-5: computadoras, metodología y flujo de control"]
---

# Joyanes Aguilar — Capítulos 1-5: computadoras, metodología y flujo de control

> Parte del resumen de [[fuentes/joyanes-aguilar-fundamentos-de-programacion|Fundamentos de Programación (Joyanes Aguilar)]].

## Capítulo 1 — Introducción a las computadoras y los lenguajes de programación
Cubre organización física de una computadora ([[conceptos/arquitectura-von-neumann|arquitectura Von Neumann]], UCP, memoria), representación de la información ([[conceptos/sistemas-de-numeracion|sistemas de numeración]], ASCII/Unicode, codificación de enteros/reales/imágenes/sonido), dispositivos de almacenamiento y E/S, redes/Internet/Web 2.0, software (sistema vs. aplicación, sistemas operativos) y lenguajes de programación (generaciones, compiladores vs. intérpretes, paradigmas, breve historia 1954-2000).

Páginas generadas/actualizadas: [[conceptos/lenguajes-de-programacion]] (actualizada con generaciones y proceso de compilación), [[conceptos/paradigmas-de-programacion]] (nueva), [[conceptos/organizacion-de-computadoras]] (nueva), [[conceptos/representacion-de-la-informacion]] (nueva), [[conceptos/redes-y-web]] (nueva).

## Capítulo 2 — Metodología de la programación y desarrollo de software
Cubre las fases de [[conceptos/resolucion-de-problemas|resolución de problemas]] con computadora (análisis, diseño, codificación, compilación/ejecución, verificación/depuración, mantenimiento, documentación), diseño descendente y refinamiento sucesivo, programación modular, las limitaciones de la programación estructurada (datos locales/globales) como motivación de la POO, y una introducción profunda a la Programación Orientada a Objetos (abstracción, clases/objetos, encapsulamiento, herencia, polimorfismo) con notación UML básica. También formaliza convenciones de pseudocódigo en español y la tabla de símbolos ANSI de diagramas de flujo.

Páginas generadas/actualizadas: [[conceptos/metodologia-de-la-programacion]] (nueva), [[conceptos/programacion-orientada-a-objetos]] (nueva), [[conceptos/algoritmo]] (actualizada con convención de pseudocódigo y tipos de error).

## Capítulo 3 — Estructura general de un programa
Cubre el concepto de programa (caja negra entrada-proceso-salida), tipos de instrucciones (asignación, lectura, escritura, bifurcación), elementos básicos (palabras reservadas, identificadores, constantes, variables), tipos de datos primitivos (entero, real, lógico, carácter/cadena) con sus rangos, expresiones y operadores (aritméticos, relacionales, lógicos) con tablas de precedencia comparando Pascal vs. [[entidades/lenguaje-c|C/C]]++/Java/C#, funciones internas, la operación de asignación (simple, múltiple, conversión de tipo), entrada/salida, y la estructura formal de un algoritmo en pseudocódigo (cabecera + `var`/`const` + `inicio...fin`) con convenciones de comentarios por lenguaje. Incluye ~20 ejercicios resueltos (intercambio de variables, factorial, ecuación cuadrática, mayor de tres números, etc.) de carácter pedagógico, no volcados a páginas propias.

Páginas generadas/actualizadas: [[conceptos/operadores-y-expresiones]] (nueva), [[conceptos/variable-programacion]] (actualizada con equivalencia a pseudocódigo algorítmico), [[conceptos/algoritmo]] (actualizada con estructura formal y convención de comentarios).

## Capítulo 4 — Flujo de control I: estructuras selectivas
Cubre el flujo de control y la [[conceptos/estructura-secuencial|estructura secuencial]], las estructuras selectivas simple (`si-entonces`), doble (`si-entonces-si_no`) y múltiple (`según_sea`/`switch`, con varios modelos de sintaxis), el anidamiento de estructuras `si` ("en escalera"), y la sentencia `ir_a` (`goto`) — su mecánica, su mala fama histórica (crítica de Dijkstra) y por qué se evita en la programación estructurada moderna.

Página actualizada (sin páginas nuevas, por mapear casi 1:1 con contenido ya existente): [[conceptos/estructura-condicional]].

## Capítulo 5 — Flujo de control II: estructuras repetitivas
Cubre las cuatro estructuras repetitivas formales: `mientras` (pretest), `hacer-mientras`/do-while (posttest, continúa si verdadera), `repetir-hasta_que` (posttest, continúa si falsa) y `desde`/`para` (conteo fijo, equivalente a `for`). Detalla los 4 métodos de terminación de bucles controlados por datos (preguntar antes, lista con tamaño conocido, valor centinela, agotamiento de entrada), las sentencias de salto `interrumpir`(break)/`continuar`(continue), el diseño y anidamiento de bucles, y una extensa batería de ejercicios resueltos (factorial, sumas, máximo/mínimo de una serie, tablas de multiplicar con bucles anidados, detección de centinela).

Página actualizada (sin páginas nuevas, mapea sobre contenido ya existente): [[conceptos/estructura-iterativa]] — se agregó la tabla comparativa de las 4 estructuras, los métodos de terminación y la nota de contraste sobre `break`/`continue` vs. la restricción pedagógica del curso UADE.
