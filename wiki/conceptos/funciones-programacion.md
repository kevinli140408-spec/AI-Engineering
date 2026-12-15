---
titulo: "Funciones (Programación Modular)"
tipo: concepto
creado: 2026-06-30
actualizado: 2026-12-15
tags: [funciones, programacion-modular, python, modulos, lambda]
fuentes: ["[[fuentes/funciones-existentes-mm]]", "[[fuentes/funciones-listas-mm]]", "[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]", "[[fuentes/programacion1-funciones-thompson]]"]
aliases: ["Funciones (Programación Modular)"]
---

# Funciones (Programación Modular)

La **programación modular** divide un problema complejo en subproblemas más pequeños ("divide y vencerás"), cada uno resuelto mediante una **función**.

## Esquema de una función
```
ENTRADA (parámetros) → PROCESO → SALIDA (return)
```

## Ventajas
- Facilita diseño y pruebas de partes pequeñas.
- Permite reutilización (usar la función varias veces).
- Permite trabajo en equipo (varios desarrolladores en paralelo).
- Permite ignorar *cómo* se resuelve una tarea, sabiendo solo *qué* hace.

## Sintaxis en Python
```python
def calcularPromedio(a, b):
    prom = (a + b) / 2
    return prom

# Programa principal
resultado = calcularPromedio(x, y)   # llamada con parámetros reales
```

Los **parámetros reales** (en la llamada) deben coincidir en **cantidad y orden** con los **parámetros formales** (en la definición). Las funciones pueden usar **variables locales**.

## Clasificación por entrada/salida

| Entrada | Ejemplo |
|---------|---------|
| Sin parámetros | `leerNumero()` |
| Un parámetro | `duplicar(n)` |
| Varios parámetros | `calcularPromedio(a, b)` |

| Salida | Ejemplo |
|--------|---------|
| Devuelve un valor | `calcularPromedio(a, b)` |
| Devuelve V/F | `esPrimo(n)` |
| Devuelve varios valores | `convertirHoraMinSeg(seg)` |
| No devuelve (retorna `None`) | `mostrarMensaje(msj)` |

## Buenas prácticas de diseño (estilo)
- El nombre de una función debe ser significativo, idealmente un verbo en infinitivo que describa su tarea (evitar nombres genéricos como `funcion`).
- Cada función debe resolver **un subproblema completo**, no una tarea elemental (p. ej. leer un número); evitar funciones que solo lean o impriman si su responsabilidad principal es otra.
- No debería salirse de una función (`return`) desde el interior de un ciclo, salvo caso excepcional justificado.

## Recursividad
Una función puede llamarse a sí misma — ver página dedicada [[conceptos/recursividad]].

## Subpáginas
- [[conceptos/funciones-parametros-y-ambito]] — Parámetros por omisión y por nombre, retorno múltiple, ámbito local/global, paso por valor/referencia, sobrecarga
- [[conceptos/funciones-biblioteca-y-lambda]] — Funciones de módulos (random, math, time), docstrings, lambda, funciones que modifican listas, funciones vs. procedimientos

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
