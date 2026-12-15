---
titulo: "Joyanes Aguilar — Capítulos 10-13: ordenación, búsqueda y estructuras dinámicas"
tipo: fuente
creado: 2026-12-15
actualizado: 2026-12-15
tags: [programacion, algoritmia, estructuras-de-datos, libro-de-texto, uade]
aliases: ["Joyanes Aguilar — Capítulos 10-13: ordenación, búsqueda y estructuras dinámicas"]
---

# Joyanes Aguilar — Capítulos 10-13: ordenación, búsqueda y estructuras dinámicas

> Parte del resumen de [[fuentes/joyanes-aguilar-fundamentos-de-programacion|Fundamentos de Programación (Joyanes Aguilar)]].

## Capítulo 10 — Ordenación, búsqueda e intercalación
Cubre ordenación interna de vectores (intercambio/burbuja con sus 3 variantes, inserción directa y binaria con análisis del número de comparaciones, Shell, quicksort con partición y pivote), búsqueda (secuencial con análisis de comparaciones, binaria con análisis logarítmico, y por transformación de claves/hashing con los métodos de truncamiento/plegamiento/módulo/mitad del cuadrado y tratamiento de colisiones), e intercalación de dos vectores ordenados. Incluye 3 actividades resueltas y ejercicios propuestos.

Páginas actualizadas (mapean sobre contenido ya existente): [[conceptos/algoritmos-ordenamiento]] (se agregó Shell y quicksort), [[conceptos/algoritmos-busqueda]] (se agregó análisis de comparaciones y búsqueda por hashing). Página nueva: [[conceptos/intercalacion]] (merge de vectores ordenados).

## Capítulo 11 — Ordenación, búsqueda y fusión externa (archivos)
Generaliza al contexto de archivos (datos que no caben en memoria central) los conceptos de ordenamiento e intercalación ya vistos en el Cap. 10: archivos ordenados por clave primaria/secundarias jerárquicas, fusión de archivos secuenciales mediante el concepto de "ventana" (registro actual visible de cada archivo, ya que no hay acceso aleatorio en cinta/disco secuencial), cuatro métodos de partición de archivos (clasificación interna por bloques, por contenido de un campo, selección por sustitución aprovechando orden parcial preexistente, por secuencias alternadas) y los algoritmos de clasificación externa propiamente dichos (mezcla directa duplicando longitud de secuencia en cada pasada, mezcla natural aprovechando tramos ya ordenados, mezcla de secuencias equilibradas con 4 archivos de trabajo). Capítulo más corto que los anteriores (24 páginas); mapea como extensión directa de [[conceptos/intercalacion]] y [[conceptos/algoritmos-archivos]] al caso de archivos grandes. Incluye 6 actividades resueltas y 8 ejercicios propuestos.

Página generada: [[conceptos/ordenacion-externa]] (nueva — partición y fusión de archivos, mezcla directa/natural/equilibrada). Páginas actualizadas con enlace cruzado: [[conceptos/intercalacion]], [[conceptos/algoritmos-archivos]].

## Capítulo 12 — Estructuras dinámicas lineales (pilas, colas y listas enlazadas)
Capítulo enteramente nuevo respecto al wiki existente — el curso de Python (UADE) no había cubierto punteros, nodos ni estructuras enlazadas a este nivel. Cubre la distinción estructuras estáticas vs. dinámicas, punteros (variable cuyo valor es una dirección), listas enlazadas simples (inserción/borrado/recorrido por puntero, sin desplazamiento de elementos), su implementación alternativa con arrays paralelos (lista de vacíos) cuando el lenguaje no soporta punteros, listas circulares (último nodo apunta al primero) y listas doblemente enlazadas (punteros ANT/SIG, recorrido bidireccional). Cubre también pilas (stack, LIFO, aplicación a llamadas a subprogramas y recursividad) y colas (queue, FIFO, con la solución de array circular para aprovechar memoria) y su variante doble cola (bicola). Incluye 4 actividades resueltas (lista enlazada de ventas con array, copiar pila, borrar n-ésimo elemento de pila, verificar palíndromo con pila+cola) y 10 ejercicios propuestos (entre ellos, función de Ackermann con pilas).

Páginas generadas: [[conceptos/listas-enlazadas]] (nueva — punteros, listas simple/circular/doblemente enlazada), [[conceptos/pilas-y-colas]] (nueva — pilas LIFO, colas FIFO, bicola, equivalente con `collections.deque`). Página actualizada con enlace cruzado: [[conceptos/recursividad]] (mecanismo de pila de llamadas).

## Capítulo 13 — Estructuras de datos no lineales (árboles y grafos)
Capítulo enteramente nuevo respecto al wiki existente. Cubre árboles generales (definición recursiva, terminología: hoja, padre/hijo, nivel, altura, bosque), árboles binarios (máx. 2 hijos, conversión de árbol general a binario, representación con punteros/listas enlazadas/arrays), recorridos (pre-orden, in-orden, post-orden, todos recursivos), el árbol binario de búsqueda (ABB: generaliza la búsqueda binaria a estructura dinámica, inserción/eliminación con sus 3 casos, recorrido in-orden produce orden), y grafos (terminología: vértice/arista/camino/adyacencia, dirigidos vs. no dirigidos, ponderados, completos, conectados; representación con matriz de adyacencia o lista de adyacencia, mención de recorrido en profundidad/anchura). Incluye 5 actividades resueltas (deducir expresiones de árboles, insertar/contar nodos, contar hojas, comparar árboles) y 9 ejercicios propuestos.

Páginas generadas: [[conceptos/arboles]] (nueva — árbol general, árbol binario, recorridos, ABB), [[conceptos/grafos]] (nueva — terminología, matriz/lista de adyacencia).
