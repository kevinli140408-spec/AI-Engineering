---
titulo: "Estructura de Control Condicional"
tipo: concepto
creado: 2026-06-30
actualizado: 2026-12-15
tags: [estructuras-de-control, python, match-case]
fuentes: ["[[fuentes/algoritmos-secuenciales-mm]]", "[[fuentes/control-flujo-ciclos-mm]]", "[[fuentes/guia-estudio-algoritmia-mm]]", "[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]", "[[fuentes/programacion1-introduccion-thompson]]"]
aliases: ["Estructura de Control Condicional"]
---

# Estructura de Control Condicional

Verifica una **condición lógica** antes de decidir qué secuencia de acciones ejecutar: "Si la condición se cumple, ejecuta el bloque verdadero; sino, ejecuta el bloque falso."

## Condición lógica
Expresión que al evaluarse da **verdadero o falso**, construida con operadores relacionales que comparan dos datos.

| Operador | Descripción |
|----------|-------------|
| `<` `<=` `>` `>=` | Menor, menor-igual, mayor, mayor-igual |
| `==` | Igual |
| `!=` | Distinto |

## Sintaxis en Python

```python
if numA > 4:
    print("mayor a 4")
elif numA < 4:
    print("menor a 4")
else:
    print("es igual a 4")
```

El bloque `else` **no es obligatorio**. La indentación delimita los bloques (no hay llaves ni palabras `begin/end`).

## Operadores lógicos (condiciones compuestas)

| Operador | Regla | Resultado V solo cuando... |
|----------|-------|------------------------------|
| `and` | Ambas condiciones deben ser V | Todas las condiciones unidas son V |
| `or` | Al menos una condición debe ser V | Al menos una condición es V |

### Tabla de verdad `and`
| A | B | A and B |
|---|---|---------|
| V | V | V |
| V | F | F |
| F | V | F |
| F | F | F |

### Tabla de verdad `or`
| A | B | A or B |
|---|---|--------|
| V | V | V |
| V | F | V |
| F | V | V |
| F | F | F |

## Comparación triple
Python permite encadenar comparaciones: `1 <= nota <= 10` equivale a `nota >= 1 and nota <= 10`.

## Operador condicional (ternario)
Permite elegir entre dos valores en una sola expresión, sin escribir un bloque `if/else` completo:

```python
<var> = <valor1> if <condición> else <valor2>
a = b if b >= 0 else -b   # valor absoluto de b
```

## Evaluación con cortocircuito (short-circuit)
Python evalúa expresiones lógicas solo hasta donde hace falta para conocer el resultado ([[fuentes/introduccion-a-la-programacion-con-python-3]]): en `a or b`, si `a` es `True`, `b` ni siquiera se evalúa (el resultado ya es `True`); en `a and b`, si `a` es `False`, `b` no se evalúa. Esto permite un patrón muy común para evitar errores: `if a != 0 and 1/a > 1:` nunca provoca división por cero, porque si `a == 0` la primera condición ya es falsa y Python no llega a evaluar `1/a`.

### Negaciones y leyes de De Morgan
Las negaciones combinadas con `and`/`or` son una fuente frecuente de errores para quienes empiezan a programar. La negación de `a and b` **no** es `not a and not b`, sino `not a or not b` (y viceversa) — ver la formalización completa en [[conceptos/metodo-demostrativo]] (leyes de De Morgan, abreviadas `DM`).

## Subpáginas
- [[conceptos/estructura-condicional-match-y-pseudocodigo]] — match-case (Python 3.10) y condicionales en pseudocódigo UPSAM

## Referencias

- [[fuentes/algoritmos-secuenciales-mm]]
- [[fuentes/control-flujo-ciclos-mm]]
- [[fuentes/guia-estudio-algoritmia-mm]]
- [[fuentes/joyanes-aguilar-fundamentos-de-programacion]]
- [[fuentes/introduccion-a-la-programacion-con-python-3]]
- [[fuentes/programacion1-introduccion-thompson]]
- [[conceptos/estructura-secuencial]]
- [[conceptos/estructura-iterativa]]
- [[conceptos/algoritmo-de-dijkstra]]
- [[conceptos/metodo-demostrativo]]
