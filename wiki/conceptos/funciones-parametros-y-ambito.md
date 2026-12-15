---
titulo: "Funciones: parámetros, retorno y ámbito"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [funciones, programacion-modular, python, modulos, lambda]
fuentes: ["[[fuentes/funciones-existentes-mm]]", "[[fuentes/funciones-listas-mm]]", "[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]", "[[fuentes/programacion1-funciones-thompson]]"]
aliases: ["Funciones: parámetros, retorno y ámbito"]
---

# Funciones: parámetros, retorno y ámbito

> Subpágina de [[conceptos/funciones-programacion|Funciones (Programación Modular)]].

## Retorno de múltiples valores
A diferencia de otros lenguajes (que solo permiten devolver un valor por parámetros de salida), Python permite que un `return` entregue **varios valores separados por coma**; al llamarla, se desempaquetan directamente en varias variables:

```python
def leerFecha():
    dia = int(input("Dia? "))
    mes = int(input("Mes? "))
    anio = int(input("Año? "))
    return dia, mes, anio

d, m, a = leerFecha()
```

## Parámetros por omisión (valores por defecto)
Un parámetro puede tener un valor por defecto en el encabezado; si la llamada lo omite, se usa ese valor:

```python
def calcularRaiz(radicando, indice=2):
    return radicando ** (1 / indice)

calcularRaiz(16)        # índice=2 (raíz cuadrada)
calcularRaiz(27, 3)     # raíz cúbica
```

## Parámetros por nombre (keyword arguments)
Los parámetros también pueden pasarse indicando su nombre en la llamada, en vez de depender solo del orden posicional; deben ir **después** de los parámetros posicionales:

```python
calcularRaiz(indice=5, radicando=32)
calcularRaiz(27, indice=3)
```

## Ámbito: variables locales y globales
- **Variable local**: declarada dentro de un subprograma; solo existe y es accesible mientras este se ejecuta.
- **Variable global**: declarada en el programa principal; accesible desde todos los subprogramas.
- **Efectos laterales**: cuando un subprograma modifica algo fuera de su ámbito (típicamente una variable global) sin pasar por su lista de parámetros. Se consideran mala práctica — dificultan la independencia y depuración de los módulos. Regla general: toda comunicación entre un subprograma y el resto del programa debería pasar por parámetros, no por variables globales.

### La palabra clave `global` en Python
Python decide si una variable usada dentro de una función es local o global con una regla simple: si en algún punto del cuerpo de la función se le **asigna** un valor, Python la trata como local — aunque exista una variable global con el mismo nombre ([[fuentes/introduccion-a-la-programacion-con-python-3]]). Esto provoca `UnboundLocalError` si se intenta leer esa variable antes de asignarle un valor dentro de la función, incluso si "obviamente" ya tiene un valor global. Para forzar que una función **modifique** (no solo lea) una variable global, hay que declararlo explícitamente al principio de la función: `global nombre_variable`. Sin esta declaración, Python simplemente crea una variable local nueva con el mismo nombre, que desaparece al terminar la función, dejando la global original intacta.

## Paso de parámetros: valor vs. referencia
- **Por valor**: el parámetro formal recibe una *copia* del valor del parámetro actual; los cambios dentro del subprograma no afectan a la variable original. Es el comportamiento de los tipos simples (int, float, bool) en Python.
- **Por referencia** (parámetro variable): se pasa la dirección de memoria del parámetro actual; los cambios dentro del subprograma sí modifican la variable original al volver. Corresponde al comportamiento de los objetos mutables en Python (p. ej. una [[conceptos/listas-python|lista]] modificada "in place" dentro de una función — ver sección anterior).

## Sobrecarga de funciones (C++/Java)
Definir varias funciones con el **mismo nombre** pero distinta lista de parámetros (cantidad o tipo); el compilador elige cuál ejecutar según los argumentos de la llamada. C y Pascal no la soportan; C++ y Java sí. Python tampoco la soporta de forma nativa (se simula con parámetros opcionales o `*args`).

## Referencias

- [[fuentes/funciones-existentes-mm]]
- [[fuentes/funciones-listas-mm]]
- [[fuentes/joyanes-aguilar-fundamentos-de-programacion]]
- [[fuentes/introduccion-a-la-programacion-con-python-3]]
- [[fuentes/programacion1-funciones-thompson]]
- [[conceptos/listas-python]]
- [[conceptos/algoritmo]]
- [[conceptos/recursividad]]
- [[conceptos/mutabilidad-y-referencias]]
