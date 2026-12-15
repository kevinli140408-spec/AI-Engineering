---
titulo: "Recursividad: ejemplos y problemas clásicos"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [recursividad, funciones, algoritmia]
fuentes: ["[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]", "[[fuentes/programacion1-recursividad-thompson]]"]
aliases: ["Recursividad: ejemplos y problemas clásicos"]
---

# Recursividad: ejemplos y problemas clásicos

> Subpágina de [[conceptos/recursividad|Recursividad]].

## Ejemplo: factorial
```
N! = { 1                  si N = 0
     { N * (N – 1)!       si N > 0

entero función factorial(E entero: n)
inicio
  si n = 0 entonces
    devolver (1)
  si_no
    devolver (n * factorial(n - 1))
  fin_si
fin_función
```
Cada llamada se "apila" hasta llegar al caso base (`n = 0`), y luego los resultados se "desapilan" multiplicando en cadena: `factorial(3) = 3 * factorial(2) = 3 * (2 * factorial(1)) = ...`

## Ejemplo: serie de Fibonacci
```
fib(1) = 1
fib(2) = 1
fib(n) = fib(n-1) + fib(n-2)   para n > 2

entero función fibonacci(E entero: n)
inicio
  si (n = 1) o (n = 2) entonces
    devolver (1)
  si_no
    devolver (fibonacci(n-2) + fibonacci(n-1))
  fin_si
fin_función
```
Esta definición es simple de escribir pero **ineficiente**: cada llamada genera otras dos, por lo que el número de llamadas crece exponencialmente (se recalculan los mismos subproblemas muchas veces).

## Recursividad sobre listas
Cualquier recorrido iterativo de una [[conceptos/listas-python|lista]] puede reescribirse recursivamente, típicamente de dos formas: con un parámetro adicional que actúa de índice, o consumiendo la lista con slicing en cada llamada.

```python
# Versión 1: índice explícito con valor por omisión
def imprimirlista(lista, inicio=0):
    if inicio < len(lista):
        print(lista[inicio], end=" ")
        imprimirlista(lista, inicio + 1)

# Versión 2: un solo parámetro, consumiendo la lista con slicing
def imprimirlista(lista):
    if len(lista) > 0:
        print(lista[0], end=" ")
        imprimirlista(lista[1:])
```

El mismo patrón aplica para agregación (buscar el máximo): cada llamada resuelve "el máximo del resto de la lista" y lo compara con su propio elemento:

```python
def buscarmayor(lista):
    if len(lista) > 1:
        actual = lista[0]
        mayor = buscarmayor(lista[1:])
        return actual if actual > mayor else mayor
    else:
        return lista[0]
```

La versión con slicing es más legible pero crea una copia parcial de la lista en cada llamada (costo adicional de memoria); la versión con índice es más eficiente para listas grandes.

## Problemas clásicos resueltos con recursividad
Además de factorial y Fibonacci, el libro desarrolla varios casos de referencia: el problema de las [[conceptos/torres-de-hanoi|Torres de Hanoi]] (el ejemplo arquetípico de "divide y vencerás"), la búsqueda binaria recursiva (ver [[conceptos/algoritmos-busqueda]]), y las versiones recursivas de quicksort y mergesort (ver [[conceptos/algoritmos-ordenamiento]]).

### El algoritmo de Euclides (MCD), formulado recursivamente
```python
def mcd(a, b):
    if b == 0:
        return a
    else:
        return mcd(b, a % b)
```
Es el mismo algoritmo descrito en [[conceptos/algoritmo]] (origen histórico, Euclides, siglo III a.C.), pero expresado directamente como recursión: el caso base es `b == 0` (entonces `a` es el MCD), y el caso recursivo reduce el problema aplicando la misma operación al resto de la división entera — un ejemplo limpio de cómo un algoritmo formulado originalmente de forma iterativa admite una expresión recursiva casi idéntica a su definición matemática ([[fuentes/introduccion-a-la-programacion-con-python-3]]).

### Fractales: el copo de nieve de Von Koch
Ejemplo que combina recursividad con [[conceptos/graficos-de-tortuga|gráficos de tortuga]]: una figura fractal donde cada segmento se sustituye recursivamente por una versión más pequeña de un patrón (un "pico" triangular), hasta una profundidad de recursión dada. Ilustra que la recursividad no se limita a cálculos numéricos: también estructura de forma natural procesos gráficos autosimilares.

## Referencias

- [[fuentes/joyanes-aguilar-fundamentos-de-programacion]]
- [[fuentes/introduccion-a-la-programacion-con-python-3]]
- [[fuentes/programacion1-recursividad-thompson]]
- [[conceptos/funciones-programacion]]
- [[conceptos/listas-python]]
- [[conceptos/estructura-iterativa]]
- [[conceptos/algoritmo]]
- [[conceptos/pilas-y-colas]]
- [[conceptos/torres-de-hanoi]]
- [[conceptos/algoritmos-busqueda]]
- [[conceptos/algoritmos-ordenamiento]]
- [[conceptos/graficos-de-tortuga]]
