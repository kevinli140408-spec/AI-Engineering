---
titulo: "Técnicas de conteo (combinatoria)"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, combinatoria]
fuentes: ["[[fuentes/matematica-discreta-clase6]]"]
aliases: ["Técnicas de conteo (combinatoria)", "Combinatoria", "Permutaciones", "Variaciones", "Combinaciones"]
---

# Técnicas de conteo

Cómo contar casos sin enumerarlos, según Matemática Discreta ([[fuentes/matematica-discreta-clase6]]). Usa el factorial y el número combinatorio de [[conceptos/binomio-de-newton]].

## Dos principios

| Principio | Cuándo | Operación |
|---|---|---|
| **Multiplicación** | La tarea se hace en **etapas sucesivas**: m formas para la primera y, por cada una, n para la segunda | m·n |
| **Suma** | La tarea se divide en **casos disjuntos** (no pueden darse a la vez) | m + n |

Método de las "cajitas": una raya por posición, con la cantidad de opciones en cada una. Las posiciones con restricciones se llenan primero (la primera cifra no puede ser 0, la palabra empieza con B, etc.). Si una restricción depende de un valor (números entre 3500 y 9500), se separa en casos según la primera cifra y se suman.

## Cuatro fórmulas

| Situación | ¿Importa el orden? | ¿Se usan todos? | ¿Hay repetidos? | Fórmula |
|---|---|---|---|---|
| **Permutación** | Sí | Sí | No | Pₙ = n! |
| **Permutación con repetición** | Sí | Sí | Sí | n! / (r₁!·r₂!·…) |
| **Variación** | Sí | No, se eligen r | No | Vₙ,ᵣ = n!/(n−r)! (calculadora: nPr) |
| **Combinación** | No | No, se eligen r | No | C(n,r) = n!/((n−r)!·r!) (nCr) |

- **Permutación con repetición**: se divide por las permutaciones de cada letra repetida, porque intercambiarlas no cambia la palabra. ESTADÍSTICA tiene 11 letras, con S, T, I y A repetidas dos veces cada una: 11!/(2!)⁴ = 2.494.800.
- **Variación vs. combinación**: elegir presidente, secretario y tesorero entre 7 da V₇,₃ = 210 (hay cargos, importa el orden). Elegir 3 para una asamblea da C(7,3) = 35: es dividir por las 3! formas de ordenar a los elegidos.

## Recursos típicos

- **Elementos que deben ir juntos**: tratarlos como un bloque, permutar los bloques y multiplicar por las permutaciones internas. En una fila de 3 hombres y 2 mujeres con las mujeres juntas: 4!·2! = 48.
- **Elementos fijos en posiciones**: contar las posiciones posibles del elemento fijo y multiplicar por el resto. Si E debe ocupar algún cargo: 3·6·5 = 90.
- **"Al menos" o "de cada grupo"**: separar en casos disjuntos y combinar los grupos con productos de combinaciones. Ejemplo: C(30,2)·C(16,1) + C(25,2)·C(33,1) = 16.860.

## Resumen

1. Etapas sucesivas → multiplicar.
2. Casos disjuntos → sumar.
3. Reordenar todos → permutaciones.
4. Elegir r y ordenarlos → variaciones.
5. Elegir r sin orden → combinaciones.
6. Reordenar con repetidos → permutaciones con repetición.

Repaso: [[fuentes/artefacto-matematica-discreta-clases-6-12]].
