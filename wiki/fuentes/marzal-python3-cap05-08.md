---
titulo: "Marzal et al. — Capítulos 5-8: secuencias, funciones, clases y ficheros"
tipo: fuente
creado: 2026-12-15
actualizado: 2026-12-15
tags: [python, programacion, libro-de-texto, uji]
aliases: ["Marzal et al. — Capítulos 5-8: secuencias, funciones, clases y ficheros"]
---

# Marzal et al. — Capítulos 5-8: secuencias, funciones, clases y ficheros

> Parte del resumen de [[fuentes/introduccion-a-la-programacion-con-python-3|Introducción a la Programación con Python 3 (Marzal, Gracia, García)]].

## Capítulo 5 — Tipos estructurados: secuencias
Cubre en profundidad las cadenas (secuencias de escape, indexación, recorrido, el operador de corte/slicing, conversión cadena↔lista con `split`/`join`), y las listas: comparación (`==`) vs. identidad (`is`), mutabilidad/inmutabilidad y su representación en memoria (referencias compartidas), lectura de listas por teclado, ordenación con el método de la burbuja (didáctico, sin usar `sort()`/`sorted()`), y matrices como "listas de listas" — incluida la trampa clásica de aliasing al construirlas con el operador `*`. Cierra con "El juego de la vida" como ejemplo aplicado extenso (no volcado a página propia).

Páginas actualizadas: [[conceptos/cadenas-de-caracteres]], [[conceptos/listas-python]], [[conceptos/arrays-vectores-matrices]], [[conceptos/algoritmos-ordenamiento]]. Página nueva: [[conceptos/mutabilidad-y-referencias]].

## Capítulo 6 — Funciones
Cubre la definición y uso de funciones (con uno, varios o ningún parámetro), procedimientos (funciones sin retorno), funciones que devuelven varios valores mediante una lista, ámbito de variables locales/globales (incluida la palabra clave `global` y el error `UnboundLocalError`), el mecanismo interno de la pila de llamadas y paso de parámetros, un ejemplo extenso (juego de memoria), varios ejemplos numéricos (integración numérica, bisección, combinatoria), recursividad (factorial, número de bits, Fibonacci, algoritmo de Euclides formulado recursivamente, [[conceptos/torres-de-hanoi|Torres de Hanoi]], recursión indirecta, fractales de Von Koch con `turtle`), diseño de módulos propios, y documentación del código mediante comentarios de cabecera.

Páginas actualizadas: [[conceptos/funciones-programacion]], [[conceptos/recursividad]].

## Capítulo 7 — Tipos estructurados: clases y diccionarios
Cubre la motivación y sintaxis concreta de clases en Python (`class`, `__init__`, `self`, métodos, métodos especiales como `__str__`), el problema de referencias/aliasing aplicado a objetos propios (análogo al ya visto con listas), clases de uso común desarrolladas como ejercicio (`Fecha`, `Cola`/`Pila`, cola de prioridad, `Conjunto` — todas implementadas desde cero, aunque Python ya ofrece equivalentes nativos como `set` o `heapq`), un ejemplo completo de gestión de un videoclub, y diccionarios (creación, consulta, recorrido, borrado, patrón de valores acumulativos) con una aplicación de listín telefónico.

Páginas actualizadas: [[conceptos/programacion-orientada-a-objetos]], [[conceptos/mutabilidad-y-referencias]], [[conceptos/pilas-y-colas]], [[conceptos/listas-python]], [[conceptos/estructuras-registros]]. Páginas nuevas: [[conceptos/conjuntos-python]], [[conceptos/diccionarios-python]].

## Capítulo 8 — Ficheros
Cubre generalidades sobre sistemas de ficheros (rutas, montaje de unidades — procedimental, poco conceptual), el protocolo abrir→leer/escribir→cerrar en Python (`open`, modos `'r'`/`'w'`/`'a'`, `readline`/`read`/`readlines`, `write`, `close`), la razón técnica para cerrar siempre un fichero (buffers de E/S), el módulo `pickle` para serializar estructuras de datos completas, y una introducción ligera a ficheros con formato (HTML, CGI, LaTeX) como ejemplo de por qué los ficheros de texto son una abstracción potente — tratado como contexto cultural, sin contenido Python específico nuevo.

Páginas actualizadas: [[conceptos/archivos-ficheros]].
