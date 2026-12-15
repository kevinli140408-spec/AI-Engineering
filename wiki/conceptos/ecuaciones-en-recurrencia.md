---
titulo: "Sucesiones y ecuaciones en recurrencia"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, recurrencias]
fuentes: ["[[fuentes/matematica-discreta-clase11]]"]
aliases: ["Sucesiones y ecuaciones en recurrencia", "Ecuación característica", "Sucesión por recurrencia", "Relación de recurrencia"]
---

# Sucesiones y ecuaciones en recurrencia

Unidad 8 de Matemática Discreta ([[fuentes/matematica-discreta-clase11]]).

## Sucesiones

Una **sucesión** es una función a: ℕ → ℝ (el dominio son solo los naturales). Se escribe aₙ = a(n), y aₙ es el **término general**. Hay dos formas de darla:
- **Por fórmula**: aₙ = 3ⁿ − 4 da −1, 5, 23, …
- **Por recurrencia**: **condiciones iniciales** más una **ecuación en recurrencia** que expresa aₙ en función de términos anteriores. Es de **primer orden** si solo usa aₙ₋₁ (aₙ = 3aₙ₋₁, a₁ = 4) y de **segundo orden** si usa aₙ₋₁ y aₙ₋₂ (Fibonacci: aₙ = aₙ₋₁ + aₙ₋₂, a₁ = 0, a₂ = 1).

Es la misma idea que una función [[conceptos/recursividad|recursiva]] en programación: casos base más llamada a valores anteriores.

## Método 1: conjeturar y demostrar

1. Calcular los primeros términos dejando las operaciones indicadas, para que aparezca el patrón: a₁ = 4, a₂ = 3·4, a₃ = 3²·4.
2. **Conjeturar** el término general: aₙ = 3ⁿ⁻¹·4.
3. **Demostrar** por [[conceptos/induccion-matematica]]: la base comprueba que la fórmula da la condición inicial, y en el paso inductivo se usa la ecuación en recurrencia y luego la HI: aₕ₊₁ = 3·aₕ = 3·3ʰ⁻¹·4 = 3ʰ·4.

## Método 2: lineales homogéneas de segundo orden

**A·aₙ + B·aₙ₋₁ + C·aₙ₋₂ = 0**, con A, B, C ∈ ℝ, A ≠ 0 y C ≠ 0 (homogénea: sin término independiente).

**Idea**: se prueba aₙ = rⁿ. Al reemplazar queda rⁿ⁻²(Ar² + Br + C) = 0. Como r = 0 da la solución trivial, interesa **Ar² + Br + C = 0**, la **ecuación característica**. En el curso solo hay raíces reales.

**Procedimiento**:
1. Pasar todo a un miembro, igualado a 0, e identificar A, B y C. Cuidado con los signos: aₙ = 7aₙ₋₁ − 12aₙ₋₂ da r² − 7r + 12 = 0.
2. Resolver la cuadrática:

| Raíces | Forma de la solución general |
|---|---|
| Distintas r₁ ≠ r₂ | aₙ = K·r₁ⁿ + H·r₂ⁿ |
| Doble r | aₙ = K·rⁿ + H·n·rⁿ |

3. Calcular K y H con las condiciones iniciales (un sistema 2×2). Hay que fijarse si empiezan en a₀ o en a₁: con a₀, la ecuación queda simplemente K + H = a₀.
4. Opcional: verificar con un término calculado a mano.

**Ejemplos**:
- r² − 7r + 12 = 0 da 4 y 3; con a₁ = 2 y a₂ = 3, aₙ = −¾·4ⁿ + 5⁄3·3ⁿ.
- r² − 10r + 25 = 0 da 5 doble; con a₀ = 4 y a₁ = 10, aₙ = (4 − 2n)·5ⁿ.

En la raíz doble, el factor n en el segundo término hace falta para que las dos soluciones sean **independientes**: K·rⁿ + H·rⁿ sería una sola constante y no alcanzaría para cumplir dos condiciones iniciales.

## Más allá del curso

Fibonacci tiene ecuación característica r² − r − 1 = 0, con raíces (1 ± √5)/2. Su término general es la fórmula de Binet, que el apunte esboza al margen. El caso no lineal es mucho más difícil. La misma idea reaparece con las ecuaciones diferenciales (Análisis III).

Repaso: [[fuentes/artefacto-matematica-discreta-clases-6-12]].
