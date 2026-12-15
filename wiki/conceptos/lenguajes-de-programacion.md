---
titulo: "Lenguajes de Programación"
tipo: concepto
creado: 2026-06-30
actualizado: 2026-12-15
tags: [lenguaje-de-programacion, paradigmas]
fuentes: ["[[fuentes/pensamiento-computacional-mm]]", "[[fuentes/guia-estudio-algoritmia-mm]]", "[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]"]
aliases: ["Lenguajes de Programación"]
---

# Lenguajes de Programación

Conjunto de palabras, símbolos y reglas sintácticas mediante los cuales se indica a la computadora los pasos a seguir para resolver un problema (el [[conceptos/algoritmo]]).

## Niveles

| Nivel | Descripción | Ejemplo |
|-------|-------------|---------|
| **Máquina** | Código binario (0 y 1); el único que entiende directamente el procesador | `10110000 01100001` |
| **Bajo nivel** | Representación simbólica del lenguaje máquina (mnemónicos) | Ensamblador (MOV, ADD, JMP) |
| **Medio nivel** | Cercano al hardware (punteros, memoria) y al humano | C |
| **Alto nivel** | Cercano al humano, estructurado, portable | [[entidades/python|Python]] |

## Programa fuente → ejecutable

- **Código fuente**: instrucciones escritas por el programador; no es directamente ejecutable.
- **Lenguajes compilados** (C, Pascal): el código fuente se traduce a **código objeto** y luego a **programa ejecutable** mediante un compilador, antes de la ejecución.
- **Lenguajes interpretados** (Python): no generan archivos intermedios; el intérprete traduce cada instrucción durante la ejecución.
- **Java**: caso híbrido — compila a *bytecode* portable, que la JVM interpreta/ejecuta en tiempo real ("escribe una vez, ejecuta en cualquier lugar").

| Característica | Intérprete | Compilador | Ensamblador |
|---|---|---|---|
| ¿Cuándo traduce? | Durante la ejecución | Antes de ejecutar | Antes de ejecutar |
| Resultado | No genera ejecutable | Genera ejecutable | Genera objeto/ejecutable |
| Velocidad | Más lenta | Más rápida | Muy rápida |
| Ejemplo | Python, JavaScript | C, Pascal | Assembly |

## Proceso de compilación
`programa fuente → compilador → programa objeto → enlazador (linker) → programa ejecutable`

El programa ejecutable resultante ya no necesita el compilador para correr; solo se vuelve a compilar si cambia el código fuente. Un **intérprete**, en cambio, no genera programa objeto: traduce y ejecuta instrucción por instrucción en cada corrida (por eso es más lento, pero no requiere paso de compilación previo).

**Analogía con traductores de idiomas** ([[fuentes/introduccion-a-la-programacion-con-python-3]]): un compilador es como un traductor que recibe un libro completo en un idioma y produce un nuevo libro traducido; la traducción se hace una sola vez y el libro resultante se puede leer (ejecutar) cuantas veces se quiera. Un intérprete es como un intérprete simultáneo de una conferencia: traduce sobre la marcha, frase a frase, y debe repetir el proceso completo cada vez que se "ejecuta" la conferencia. Por esto los programas interpretados suelen ser entre 2 y 100 veces más lentos que su equivalente compilado — pero a cambio ofrecen mayor flexibilidad (por ejemplo, evaluar código dinámicamente). En la práctica, la mayoría de los lenguajes "interpretados" (Python, Java) en realidad se traducen primero a un lenguaje intermedio (bytecode) que es el que se interpreta.

## Paradigmas de programación

| Paradigma | Características | Lenguajes |
|-----------|-----------------|-----------|
| Procedimental (imperativo) | Secuencia de instrucciones y procedimientos | C, Pascal, COBOL, FORTRAN |
| Declarativo | Indica qué resultado se desea, no los pasos | Prolog |
| Orientado a objetos | Clases y objetos, encapsulamiento | Java, C++, C# |
| Funcional | Funciones matemáticas puras, sin estado mutable | Lisp, Haskell |

Python es **multiparadigma**: soporta imperativo, orientado a objetos y funcional. Detalle ampliado (definiciones, origen en TAD, línea histórica 1954-2000) en [[conceptos/paradigmas-de-programacion]].

## Subpáginas
- [[conceptos/generaciones-de-lenguajes]] — De la 1.ª a la 5.ª generación: máquina, ensamblador, alto nivel, 4GL y lenguajes declarativos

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
