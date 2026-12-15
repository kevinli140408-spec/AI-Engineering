---
titulo: "Álgebra de Boole (estructura axiomática)"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, algebra-de-boole]
fuentes: ["[[fuentes/matematica-discreta-clase4]]"]
aliases: ["Álgebra de Boole (estructura axiomática)", "Principio de dualidad"]
---

# Álgebra de Boole (estructura axiomática)

Visión abstracta del álgebra de Boole como **estructura matemática**, según Matemática Discreta ([[fuentes/matematica-discreta-clase4]]). Su uso en hardware está en [[conceptos/compuertas-logicas]].

## Definición

Un conjunto no vacío A con:
- dos elementos distinguidos, **0** y **1**;
- dos operaciones **binarias y cerradas**, la suma lógica (+) y el producto lógico (·);
- una operación **unitaria y cerrada**, el complemento (').

(A, +, ·, ', 0, 1) es un álgebra de Boole si cumple cuatro axiomas:

| Axioma | Suma | Producto |
|---|---|---|
| Conmutatividad | a + b = b + a | a·b = b·a |
| Distributividad | a + (b·c) = (a+b)·(a+c) | a·(b+c) = a·b + a·c |
| Identidad | a + 0 = a | a·1 = a |
| Inverso | a + a' = 1 | a·a' = 0 |

Una operación es **cerrada** si el resultado queda dentro del conjunto: la resta no es cerrada en ℕ, pero sí en ℤ.

## Ejemplos de álgebras de Boole

| Estructura | + | · | ' | 0 | 1 |
|---|---|---|---|---|---|
| [[conceptos/logica-proposicional\|Proposiciones]] | ∨ | ∧ | ¬ | contradicción | tautología |
| [[conceptos/operaciones-entre-conjuntos\|Conjuntos]] P(U) | ∪ | ∩ | ' | ∅ | U |
| Binaria {0, 1} | OR | AND | NOT | 0 | 1 |

Por eso las leyes lógicas, las de conjuntos y las de circuitos son "las mismas": son teoremas de esta estructura común. El álgebra binaria es la base de los [[conceptos/circuitos-logicos]] y de las compuertas.

## Teoremas

Se deducen de los axiomas: doble complemento (a')' = a, De Morgan, asociativas, idempotencia (a + a = a), dominación (a + 1 = 1, a·0 = 0), absorción (a + ab = a) y complementos (0' = 1, 1' = 0).

## Principio de dualidad

El **dual** de un enunciado se obtiene intercambiando + con · y 0 con 1. **Si un enunciado vale en toda álgebra de Boole, su dual también vale.** Ejemplo: de (x + y')'·(z + 1) = x'y se obtiene (x·y')' + (z·0) = x' + y. Por eso cada axioma y teorema viene en pares.

## Técnicas de demostración

- **Simplificar** encadenando axiomas y teoremas: a + abc + a'b + a'b' = a + a'(b + b') = a + a' = 1.
- **Condicional**: suponer la hipótesis y usarla para reemplazar. Para ab = 1 → a + b' = 1: a + b' = (a + b')·1 = (a + b')·ab = [(a + b')a]·b = ab = 1, usando absorción.
- **Absurdo**: si x = x', entonces x·x' = x·x = x = 0 y x + x' = x + x = x = 1, lo cual es imposible.
- **Contraejemplo**: para refutar, basta una asignación en el álgebra binaria que haga V el antecedente y F el consecuente. x + z = y + z ↛ x = y (con x = 1, y = 0, z = 1).

Es un caso de [[conceptos/estructuras-algebraicas|estructura algebraica]]: (A, +) y (A, ·) son monoides abelianos con neutros 0 y 1 (por los axiomas de identidad), aunque no son grupos.
