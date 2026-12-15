---
titulo: "Depuración y Pruebas (Testing)"
tipo: concepto
creado: 2026-07-01
actualizado: 2026-12-15
tags: [depuracion, pruebas]
fuentes: ["[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]"]
aliases: ["Depuración y Pruebas (Testing)", "Testing"]
---

# Depuración y Pruebas (Testing)

**Pruebas** (testing) y **depuración** (debugging) suelen confundirse pero son distintas: las pruebas determinan *si* un programa funciona correctamente; la depuración es la actividad posterior de *encontrar y eliminar* los errores que las pruebas revelaron. Como resume Dijkstra: las pruebas muestran la presencia de errores, nunca pueden demostrar su ausencia (la prueba exhaustiva de todos los casos posibles es, en la práctica, imposible).

## Tipos de error
Clasificación básica ya vista en [[conceptos/algoritmo]] (compilación/sintaxis, ejecución, lógicos); aquí se profundiza:
- **Errores de sintaxis (compilación)**: puntuación incorrecta, palabras mal escritas, palabras reservadas ausentes — el compilador los detecta y el programa no se traduce.
- **Errores en tiempo de ejecución**: la sentencia es válida pero pide algo imposible (división por cero, índice de array fuera de rango) — solo se detectan al ejecutar.
- **Errores lógicos**: el programa corre y produce una respuesta, pero es incorrecta (p. ej. un bucle `desde 0 hasta 10` que en realidad recorre 11 valores, o `+` escrito donde iba `*`) — los más difíciles de detectar porque no hay ningún mensaje de error.

## Técnicas de depuración
- **Puntos de ruptura (breakpoints)**: detienen la ejecución en un punto concreto para inspeccionar el estado.
- **Inspecciones/observaciones (watches)**: examinan el valor de una variable específica durante la ejecución.
- **Sentencias `escribir` temporales**: informan sobre valores y la posición del programa donde ocurren.
- Ubicaciones estratégicas: al entrar/salir de estructuras `si-entonces-sino`, al principio/final de bucles, y al principio/final de subprogramas (donde se examinan los parámetros).
- La clave es usar **invariantes** (condiciones que deben ser verdaderas en un punto dado) para localizar, por aproximaciones sucesivas, la primera posición donde la condición esperada deja de cumplirse.
- En equipos de programación, un miembro suele actuar de **bibliotecario**: controla qué versión de cada procedimiento está vigente en la librería compartida.

## El depurador
Un Entorno Integrado de Desarrollo (EID) incluye un depurador que permite ejecutar el programa sentencia a sentencia, insertar breakpoints, y observar/trazar variables — herramienta central para aplicar en la práctica las técnicas anteriores.

## Traza de ejecución
Técnica manual (sin depurador) para entender o depurar un programa: seguir el curso del programa línea a línea para una configuración concreta de datos de entrada, anotando qué sentencias se ejecutan y qué valor toma cada variable en cada paso ([[fuentes/introduccion-a-la-programacion-con-python-3]]). Es especialmente útil con estructuras condicionales, donde conviene trazar al menos un caso por cada rama posible para verificar que el programa hace lo esperado en todas ellas.

## Manejo de excepciones en Python (`try`/`except`)
Alternativa a comprobar errores por anticipado con `if` (lo que puede llenar el programa de comprobaciones): "intenta ejecutar este bloque y, si se produce un error, ejecuta este otro" — control **correctivo** en vez de preventivo. Desarrollo completo de la sintaxis (`except` múltiples, `else`, `finally`, `raise`, `assert`) en [[conceptos/manejo-de-excepciones]].

## Subpáginas
- [[conceptos/tecnicas-de-prueba]] — Selección de datos de prueba, técnicas de prueba (caja negra/blanca) y verificación formal

## Referencias
- [[fuentes/joyanes-aguilar-fundamentos-de-programacion]]
- [[fuentes/introduccion-a-la-programacion-con-python-3]]
- [[conceptos/algoritmo]]
- [[conceptos/principios-diseno-software]]
- [[conceptos/estilo-y-documentacion]]
- [[conceptos/ciclo-de-vida-del-software]]
- [[conceptos/verificacion-formal]]
- [[conceptos/manejo-de-excepciones]]
