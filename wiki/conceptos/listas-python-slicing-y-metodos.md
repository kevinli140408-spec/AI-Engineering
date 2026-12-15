---
titulo: "Listas en Python: acceso, slicing y métodos"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [listas, estructuras-de-datos, python]
fuentes: ["[[fuentes/taller-listas-mm]]", "[[fuentes/funciones-listas-mm]]", "[[fuentes/listas-python-mm]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]", "[[fuentes/programacion1-listas1-thompson]]", "[[fuentes/programacion1-listas2-thompson]]"]
aliases: ["Listas en Python: acceso, slicing y métodos"]
---

# Listas en Python: acceso, slicing y métodos

> Subpágina de [[conceptos/listas-python|Listas en Python]].

## Acceso y slicing

```python
lista[0]            # primer elemento
lista[-1]            # último elemento (índice negativo)
lista[1:4]           # sublista del índice 1 al 3 (4 no incluido)
lista[:2]            # primeros 2 elementos
lista[2:]            # desde el índice 2 hasta el final
lista[::2]           # con paso 2
```

`IndexError: list index out of range` ocurre al acceder a un índice fuera de rango.

### Rebanadas (slicing) en detalle
Una rebanada usa hasta tres subíndices separados por `:` (`inicio:fin:incremento`); dejar `inicio` o `fin` en blanco toma el extremo correspondiente de la lista. El tercer valor es el incremento entre elementos tomados, y puede ser **negativo** (recorre en reversa): `original[::-1]` invierte la lista sin modificar la original. Una rebanada con el mismo subíndice de inicio y fin (`lista[2:2]`) es una **rebanada nula** (vacía) — asignarle una lista la **inserta** en esa posición: `lista[2:2] = ['X', 'Y']`.

### Comparación de listas
Dos listas se comparan con `==`, `<`, `>`, etc. elemento a elemento (orden lexicográfico, igual que las [[conceptos/cadenas-de-caracteres|cadenas]]): `[2, 3] > [1, 4]` es `True` porque el primer elemento ya decide (`2 > 1`); `[2, 4, 6] > [2, 4]` es `True` porque, empatados en el prefijo común, la lista más larga es mayor.

### Copia de listas: por qué `lista2 = lista1` no alcanza
Asignar una lista a otra variable (`lista2 = lista1`) solo copia la **referencia** — ambas variables apuntan al mismo objeto en memoria (verificable con `id(objeto)`), por lo que modificar una a través de sus métodos modifica también la otra. Formas de obtener una copia independiente (shallow copy): rebanada completa (`lista1[:]`), `list(lista1)`, concatenación con una lista vacía (`lista1 + []`), o el método `lista1.copy()`. Desarrollo completo del porqué (mutabilidad y referencias compartidas) en [[conceptos/mutabilidad-y-referencias]].

### `for` con `enumerate()`
`for valor in lista:` recorre los **valores** directamente, sin necesidad de `range(len(lista))`. Cuando además se necesita el subíndice, `enumerate(lista)` devuelve pares `(subíndice, elemento)` —una **tupla**— que se desempaquetan en dos variables: `for i, valor in enumerate(lista):`.

## Métodos útiles
`append()`, `insert()`, `remove()`, `pop()`, `index()`, `count()`, `reverse()`, `copy()`, `clear()`.

### Detalle de métodos adicionales
| Método | Función |
|---|---|
| `extend(iterable)` | Agrega **varios** elementos al final (de cualquier iterable: otra lista, un `range`, etc.) — a diferencia de `append`, que agrega un solo elemento |
| `index(elem, inicio, fin)` | Además del elemento, admite acotar el rango de búsqueda (el `fin` no se incluye) |
| `count(elem)` | Cantidad de repeticiones de un elemento; devuelve `0` si no está |
| `clear()` | Vacía la lista *in situ* (sin crear una lista nueva) |
| `reverse()` | Invierte el orden *in situ* |
| `sort(reverse=True)` | Ordena *in situ*; `reverse=True` invierte el criterio (mayor a menor) |

### Empaquetado y desempaquetado
**Empaquetar**: asignar un conjunto de variables/constantes a una lista (`numeros = [n1, n2, n3]`). **Desempaquetar**: asignar los elementos de una lista a un conjunto de variables en una sola línea (`d1, d2, d3 = dias`) — la cantidad de variables debe coincidir con la cantidad de elementos.

### Concatenación y replicación
`lista1 + lista2` concatena dos listas en una nueva; `lista * n` la replica `n` veces (`[0] * 5` → `[0, 0, 0, 0, 0]`, un modismo común para inicializar una lista de tamaño fijo).

### Funciones sobre listas (no métodos)
`len(lista)`, `sum(lista)` (solo numéricas), `max(lista)`/`min(lista)` (también aceptan varios argumentos sueltos: `max(4, 1, 7, 2)`), y `list(iterable)` (convierte cualquier iterable — `range`, string, tupla, conjunto — en una lista nueva).

### El método `sort()` y la función `sorted()`
`sort()` ordena la lista *in situ*; `sorted(iterable)` es una función (no un método) que acepta **cualquier** iterable y siempre devuelve una **lista nueva** ordenada, dejando el original intacto. Ambos aceptan `reverse=True` y el parámetro `key`:

```python
nombres = ["Andrés", "Ariel", "Juan"]
nombres.sort(key=lambda x: x[-1])   # ordena por última letra
numeros.sort(key=abs)               # con una función incorporada, sin lambda
numeros.sort(key=lambda x: [x % 2, x])  # ordenar por más de un criterio: par/impar, luego valor
```

Python garantiza **estabilidad**: ante claves iguales, conserva el orden relativo original.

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
