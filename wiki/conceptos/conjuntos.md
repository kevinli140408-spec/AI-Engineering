---
titulo: "Conjuntos (teoría de conjuntos)"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, conjuntos]
fuentes: ["[[fuentes/matematica-discreta-clase3]]"]
aliases: ["Conjuntos (teoría de conjuntos)", "Teoría de conjuntos", "Conjunto de partes"]
---

# Conjuntos

Un **conjunto** es una colección **bien definida** de objetos llamados elementos ([[fuentes/matematica-discreta-clase3]]). Para la versión en programación ver [[conceptos/conjuntos-python]].

## Definición y representación

| Forma | Escritura | Cuándo |
|---|---|---|
| Comprensión | A = {x ∈ U / p(x)} | Siempre: se da la propiedad p(x) (un [[conceptos/logica-de-predicados\|predicado]]) |
| Extensión | A = {1, 2, 3, 4} | Solo si el conjunto es finito |

Si v(p(a)) = V, entonces a ∈ A; si es F, a ∉ A. Gráficamente se usa el **diagrama de Venn** dentro del rectángulo del universal U. El **conjunto vacío** (∅ o { }) no tiene elementos.

## Pertenencia e inclusión

- **Pertenencia (∈)** relaciona un elemento con un conjunto; **inclusión (⊂)**, un conjunto con otro. Con A = {3; 5; {4}; {3;4}}: {4} ∈ A, pero 4 ∉ A y {5} ∉ A.
- **A ⊂ B ⇔ ∀x (x ∈ A → x ∈ B)**: A es subconjunto de B.
- Negación: A ⊄ B ⇔ ∃x (x ∈ A ∧ x ∉ B). Se obtiene con la equivalencia del condicional y De Morgan.
- Propiedades: ∅ ⊂ A; A ⊂ A; (A ⊂ B ∧ B ⊂ A) ⇔ A = B (doble inclusión).
- Otros símbolos: A ⊆ B (incluido o igual), A ⊊ B (incluido pero distinto), A ⊃ B (A incluye a B).

## Conjunto de partes

**P(A) = {X / X ⊆ A}**: el conjunto de todos los subconjuntos de A, incluidos ∅ y el propio A.

- Ejemplo: P({1;3}) = {∅, {1}, {3}, {1;3}}.
- **Si A tiene n elementos, P(A) tiene 2ⁿ elementos**. P(∅) = {∅} tiene 2⁰ = 1 elemento.
- Los elementos de P(A) son conjuntos. Con B = {f,g,h}: {g,h} ⊆ B, {g,h} ∈ P(B) y {{g,h}} ⊆ P(B), pero {g,h} ⊄ P(B).

Operaciones y leyes: [[conceptos/operaciones-entre-conjuntos]].
