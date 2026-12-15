---
titulo: "Generaciones de lenguajes de programación"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [lenguaje-de-programacion, paradigmas]
fuentes: ["[[fuentes/pensamiento-computacional-mm]]", "[[fuentes/guia-estudio-algoritmia-mm]]", "[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]"]
aliases: ["Generaciones de lenguajes de programación"]
---

# Generaciones de lenguajes de programación

> Subpágina de [[conceptos/lenguajes-de-programacion|Lenguajes de Programación]].

## Generaciones de lenguajes
1. **Lenguaje máquina**: código binario puro, el único que entiende el procesador directamente.
2. **Ensamblador (bajo nivel)**: mnemónicos que representan instrucciones máquina (p. ej. `MOV R5, R6`); requiere un programa **ensamblador** para traducirlo.
3. **Alto nivel**: independiente de la máquina, más cercano al lenguaje humano (FORTRAN, COBOL, Pascal, C, Java...).

### ¿Por qué no lenguaje natural?
Podría pensarse en programar directamente en un idioma como el castellano o el inglés, pero esto choca con dos problemas no resueltos en la práctica ([[fuentes/introduccion-a-la-programacion-con-python-3]]): el **análisis sintáctico** (la complejidad de las construcciones del lenguaje natural dificulta entender la estructura de una frase) y el **análisis semántico** (la ambigüedad del lenguaje natural admite varios significados posibles para una misma frase, p. ej. «Trabaja en un banco»). Los lenguajes de alto nivel son la solución intermedia: menos potentes que el lenguaje natural, pero sin la complejidad de un ensamblador.

### Por qué hay tantos lenguajes ("la torre de Babel")
Fortran (1950s, "FORmula TRANslator") fue el primer lenguaje de alto nivel, orientado a traducir fórmulas matemáticas. Le siguieron lenguajes de propósito específico (Cobol para gestión empresarial, Lisp para IA) y de propósito general (Algol 60). En los años 60, al hacerse más accesible la tecnología de compiladores, hubo una explosión: ya en 1969 existían unos 120 lenguajes de programación distintos, cada uno con su propio compilador o intérprete — una situación de fragmentación ("torre de Babel") que con los años se fue decantando hacia los lenguajes más adecuados para cada tipo de tarea.

## Referencias

- [[fuentes/pensamiento-computacional-mm]]
- [[fuentes/guia-estudio-algoritmia-mm]]
- [[fuentes/joyanes-aguilar-fundamentos-de-programacion]]
- [[fuentes/introduccion-a-la-programacion-con-python-3]]
- [[entidades/python]]
- [[entidades/java]]
- [[conceptos/algoritmo]]
- [[conceptos/paradigmas-de-programacion]]
- [[conceptos/organizacion-de-computadoras]]
