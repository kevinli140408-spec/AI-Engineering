---
titulo: "Estructuras algebraicas (semigrupo, monoide, grupo)"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, estructuras-algebraicas]
fuentes: ["[[fuentes/matematica-discreta-clase12]]"]
aliases: ["Estructuras algebraicas (semigrupo, monoide, grupo)", "Grupo", "Monoide", "Subgrupo", "Morfismo de grupos"]
---

# Estructuras algebraicas

Unidad 9 de Matemática Discreta ([[fuentes/matematica-discreta-clase12]]). Un par (A, *) formado por un conjunto no vacío y una operación binaria.

## Ley de composición interna

\* es **cerrada** en A si ∀x, y ∈ A: x * y ∈ A. Es lo primero que hay que verificar: si no es cerrada, no hay estructura que analizar. Ejemplos: la resta no es cerrada en ℕ (2 − 5 ∉ ℕ) pero sí en ℤ.

## Jerarquía

| Estructura | Requiere (acumulativo) |
|---|---|
| **Semigrupo** | Operación cerrada + **asociativa**: a*(b*c) = (a*b)*c |
| **Monoide** | + **neutro** e: e*a = a*e = a |
| **Grupo** | + **inverso** a' para cada a: a*a' = a'*a = e |

Si además es **conmutativa**, se agrega "**abeliano**".

| Ejemplo | Neutro | Inversos | Estructura |
|---|---|---|---|
| (ℤ, +) | 0 | −a | Grupo abeliano |
| (ℕ₀, +) | 0 | No | Monoide abeliano |
| (ℝ, ·) | 1 | No para 0 | Monoide abeliano |
| (ℝ−{0}, ·) | 1 | 1/a | Grupo abeliano |
| (P(C), ∩) | C | Solo C | Monoide abeliano |

Con una **tabla** de la operación: el neutro es el elemento cuya fila y columna repiten los encabezados; el inverso de a es el elemento que da e; la operación es conmutativa si la tabla es simétrica respecto de la diagonal. Las operaciones de [[conceptos/operaciones-entre-conjuntos]] y las del [[conceptos/algebra-de-boole]] son otros ejemplos de estructuras algebraicas.

## Propiedades de grupo

- El neutro es **único**, y el inverso de cada elemento también.
- (a')' = a; si a' = b, entonces b' = a.
- **(x∘y)' = y'∘x'**: (x∘y)∘(y'∘x') = x∘(y∘y')∘x' = x∘e∘x' = x∘x' = e, usando asociativa, inverso, neutro e inverso.
- Si todo elemento es su propio inverso, el grupo es abeliano: a∘b = a'∘b' = (b∘a)' = b∘a.

## Subgrupos

(H, *) es **subgrupo** de (G, *) si H ⊆ G no vacío y (H, *) es grupo. La asociatividad se hereda, así que alcanza con verificar tres condiciones:

1. **e ∈ H**, lo que además asegura que H no es vacío;
2. **∀a, b ∈ H: a*b ∈ H** (cerrada);
3. **∀a ∈ H: a' ∈ H** (inversos).

Ejemplos en (ℤ,+): los pares y los múltiplos de 5 son subgrupos; los impares no (3 + 3 = 6). Los múltiplos de 3 en ℕ₀ no, porque falta −a. En (ℝ²,+), la recta {(x,y) / x + 2y = 0} sí: contiene (0,0), la suma de dos puntos cumple la ecuación y (−x, −y) también.

## Morfismos de grupos

f: (G,*) → (H,∘) es **morfismo** si **f(a*b) = f(a)∘f(b)** ∀a, b ∈ G: "respeta" las operaciones, y los grupos tienen la misma forma.
- f(x) = 5⁻ˣ, de (ℝ,+) a (ℝ>0,·): 5⁻⁽ᵃ⁺ᵇ⁾ = 5⁻ᵃ·5⁻ᵇ. **Sí** es morfismo.
- f(x) = 3x², de (ℝ,+) a (ℝ,+): 3(a+b)² ≠ 3a² + 3b². **No** es morfismo.

Las [[conceptos/transformacion-lineal|transformaciones lineales]] de Álgebra son morfismos entre espacios vectoriales: la misma idea con más estructura.

Repaso: [[fuentes/artefacto-matematica-discreta-clases-6-12]].
