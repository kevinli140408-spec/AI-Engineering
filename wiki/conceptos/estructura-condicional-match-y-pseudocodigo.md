---
titulo: "Estructura condicional: match-case y pseudocódigo"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [estructuras-de-control, python, match-case]
fuentes: ["[[fuentes/algoritmos-secuenciales-mm]]", "[[fuentes/control-flujo-ciclos-mm]]", "[[fuentes/guia-estudio-algoritmia-mm]]", "[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]", "[[fuentes/programacion1-introduccion-thompson]]"]
aliases: ["Estructura condicional: match-case y pseudocódigo"]
---

# Estructura condicional: match-case y pseudocódigo

> Subpágina de [[conceptos/estructura-condicional|Estructura de Control Condicional]].

## Instrucción `match`-`case` (Python 3.10+)
Desde la versión 3.10 (4 de octubre de 2021), Python incorpora `match`-`case`, similar al `switch`-`case` de C, C++, C# o Java. En algunos casos reemplaza al `if`-`elif`-`else`, aportando mayor claridad — es el equivalente directo de la **alternativa múltiple** (`según_sea`/`switch`) descrita más abajo en pseudocódigo algorítmico.

```python
match <variable>:
    case <valor1>:
        ...
    case <valor2>:
        ...
    case _:
        ...
```

El contenido de `<variable>` se compara contra cada `case` en orden, buscando una coincidencia; `case _:` es el caso por defecto (opcional), equivalente al `otros`/`default` del pseudocódigo.

- El pipe `|` funciona como `or` dentro de un `case`: `case 1 | 2 | 3:` coincide con cualquiera de esos valores.
- Agregar una cláusula `if` a un `case` funciona como `and` (un *guard*): `case 4 | 5 if deuda == 1:` solo coincide si además se cumple la condición.

```python
match nota:
    case 1 | 2 | 3:
        print("Aplazado")
    case 4 | 5 | 6 | 7 | 8 | 9 | 10 if deuda == 1:
        print("Aprobado")
    case 4 | 5 | 6 | 7 | 8 | 9 | 10 if deuda == 2:
        print("Aprobación pendiente por deuda")
    case _:
        print("Nota inválida")
```

## Variantes en pseudocódigo algorítmico (Joyanes Aguilar)
- **Alternativa simple** (`si-entonces`/`if-then`): ejecuta una acción solo si la condición es verdadera; si es falsa, no hace nada (equivale a un `if` de Python sin `else`).
- **Alternativa doble** (`si-entonces-si_no`/`if-then-else`): equivale al `if/else` de Python.
- **Alternativa múltiple** (`según_sea`/`switch`-`case`): evalúa una expresión que puede tomar *n* valores discretos y ejecuta la acción asociada a cada caso, con una rama `otros`/`default` opcional — más legible que encadenar muchos `si` cuando hay más de 2-3 alternativas. Python no tiene `switch` nativo; se simula con `elif` encadenados (o `match-case` desde Python 3.10).
- **Estructuras anidadas (en escalera)**: un `si` dentro de otro `si`, tantas veces como sea necesario — equivalente a los `elif` encadenados de Python, pero requiere indentación explícita y cierre (`fin_si`) por cada nivel.
- **La sentencia `ir_a` (`goto`)**: bifurcación incondicional a una etiqueta. Históricamente controvertida (criticada por [[conceptos/algoritmo-de-dijkstra|Dijkstra]]); los lenguajes estructurados modernos la evitan casi por completo — Python ni siquiera la implementa.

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
