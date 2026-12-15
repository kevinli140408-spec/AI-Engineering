---
titulo: "Listas en Python: comprensiones, matrices y referencias"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [listas, estructuras-de-datos, python]
fuentes: ["[[fuentes/taller-listas-mm]]", "[[fuentes/funciones-listas-mm]]", "[[fuentes/listas-python-mm]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]", "[[fuentes/programacion1-listas1-thompson]]", "[[fuentes/programacion1-listas2-thompson]]"]
aliases: ["Listas en Python: comprensiones, matrices y referencias"]
---

# Listas en Python: comprensiones, matrices y referencias

> Subpágina de [[conceptos/listas-python|Listas en Python]].

## Funciones de orden superior: `map` y `filter`
Ambas reciben una función y un iterable, y devuelven un objeto perezoso que se materializa envolviéndolo con `list()`:

- `map(función, lista)`: aplica la función a **cada** elemento, devolviendo el resultado de aplicarla. `raices = list(map(lambda x: x**(1/2), numeros))` equivale a un `for` que hace `raices.append(x**(1/2))` por cada elemento.
- `filter(función, lista)`: conserva solo los elementos para los que la función devuelve `True`. `impares = list(filter(lambda x: x % 2 != 0, numeros))`.

Las funciones lambda son ideales como argumento de `map`/`filter`, aunque también pueden usarse funciones definidas con `def`.

## Listas por comprensión
Sintaxis matemática (heredada de la notación de conjuntos) para construir una lista en una sola línea: `[<expr> for <elem> in <secuencia>]`, opcionalmente con un `if` final para filtrar:

```python
cuadrados = [x**2 for x in range(6)]                      # [0, 1, 4, 9, 16, 25]
cubospares = [i**3 for i in range(11) if i**3 % 2 == 0]    # solo donde la condición es verdadera
```

En muchos casos una comprensión reemplaza con menos código a un `map`/`filter` equivalente.

## Instrucción `pass`
No hace nada; se usa como marcador de posición sintáctico en un bloque que Python exige que no esté vacío (una función aún no implementada, una rama de `if` deliberadamente vacía). Su abuso (usarlo para "no hacer nada" en una rama que sí debería tener lógica, en vez de resolver el problema con la condición correcta) se considera mala práctica.

## Matrices como lista de listas
Python no tiene un tipo nativo de matriz: se simula con una **lista de listas**, indexada `matriz[fila][columna]` (ambos desde 0). Formas de crearla (todas producen una matriz de 3×4 llena de ceros):

```python
matriz = [[0,0,0,0], [0,0,0,0], [0,0,0,0]]                          # 1: estática, literal

matriz = []                                                          # 2: dinámica, con bucles anidados
for f in range(filas):
    fila = []
    for c in range(columnas):
        fila.append(0)
    matriz.append(fila)

matriz = []                                                          # 3: usando replicación (* crea una lista NUEVA en cada vuelta del for)
for f in range(filas):
    matriz.append([0] * columnas)

matriz = [[0] * columnas for i in range(filas)]                      # 4: replicación + comprensión
matriz = [[0 for c in range(columnas)] for f in range(filas)]         # 5: comprensión anidada
```

Nota: las alternativas 3-5 son seguras porque `[0] * columnas` construye una lista **nueva** en cada iteración del `for` — no confundir con el error clásico `[[0]*columnas]*filas`, que sí crea referencias repetidas a la misma fila (ver [[conceptos/mutabilidad-y-referencias]]).

Recorrido típico con doble `for` anidado (filas en el externo, columnas en el interno), autodetectando el tamaño con `len(matriz)` (filas) y `len(matriz[0])` (columnas); también puede recorrerse sin subíndices con `for fila in matriz: for elemento in fila:`, útil solo para lectura (no permite modificar in situ).

## Contraste: listas dinámicas vs. arrays estáticos
La lista de Python es **dinámica** (crece/encoge en tiempo de ejecución con `append`/`insert`/`pop`/`remove`) e indexada desde 0. En pseudocódigo algorítmico clásico ([[entidades/lenguaje-c|lenguaje C]], Pascal, etc.) la estructura equivalente es el **array**, que es de tamaño **fijo**, requiere desplazar elementos manualmente para insertar/borrar, y puede tener límites de índice arbitrarios (no necesariamente desde 0) — ver [[conceptos/arrays-vectores-matrices]].

## Comparación, identidad y mutabilidad
`==` compara listas elemento a elemento (igualdad de **valor**); `is` comprueba si dos variables apuntan al mismo objeto en memoria (igualdad de **identidad**) — dos listas pueden ser `==` sin ser `is`. Las listas son **mutables**: dos variables pueden referenciar la misma lista, y modificarla a través de una de ellas afecta a la otra (a diferencia de los tipos inmutables como `int` o `str`). Desarrollo completo, con el caso clásico del error al construir una matriz como "lista de listas", en [[conceptos/mutabilidad-y-referencias]].

## Referencias

- [[fuentes/taller-listas-mm]]
- [[fuentes/funciones-listas-mm]]
- [[fuentes/listas-python-mm]]
- [[fuentes/introduccion-a-la-programacion-con-python-3]]
- [[fuentes/programacion1-listas1-thompson]]
- [[fuentes/programacion1-listas2-thompson]]
- [[conceptos/funciones-programacion]]
- [[conceptos/algoritmos-busqueda]]
- [[conceptos/algoritmos-ordenamiento]]
- [[conceptos/arrays-vectores-matrices]]
- [[conceptos/mutabilidad-y-referencias]]
