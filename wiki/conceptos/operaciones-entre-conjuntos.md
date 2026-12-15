---
titulo: "Operaciones entre conjuntos y leyes de conjuntos"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, conjuntos]
fuentes: ["[[fuentes/matematica-discreta-clase3]]"]
aliases: ["Operaciones entre conjuntos y leyes de conjuntos", "Leyes de conjuntos", "Diferencia simétrica"]
---

# Operaciones entre conjuntos

Cada operación de [[conceptos/conjuntos]] se define por comprensión con un conectivo de la [[conceptos/logica-proposicional]] ([[fuentes/matematica-discreta-clase3]]):

| Operación | Definición | Conectivo |
|---|---|---|
| Complemento A' | {x ∈ U / x ∉ A} | ¬ |
| Intersección A ∩ B | {x ∈ U / x ∈ A ∧ x ∈ B} | ∧ |
| Unión A ∪ B | {x ∈ U / x ∈ A ∨ x ∈ B} | ∨ |
| Diferencia A − B | {x ∈ U / x ∈ A ∧ x ∉ B} = A ∩ B' | ∧ ¬ |
| Diferencia simétrica A Δ B | {x ∈ U / x ∈ A ⊻ x ∈ B} | ⊻ |

- ∩ y ∪ son conmutativas; la diferencia no (A − B ≠ B − A).
- A Δ B = (A ∪ B) − (A ∩ B) = (A − B) ∪ (B − A).
- Con intervalos de ℝ se resuelven sobre la recta numérica. Con A = (3,7] y B = [0,6):
  - A ∩ B = (3,6) y A ∪ B = [0,7];
  - A − B = [6,7] y B − A = [0,3];
  - A Δ B = [0,3] ∪ [6,7].

## Leyes de la teoría de conjuntos

| Ley | Forma |
|---|---|
| Doble complemento | (A')' = A |
| De Morgan | (A ∪ B)' = A' ∩ B'; (A ∩ B)' = A' ∪ B' |
| Conmutativas, asociativas | igual que en lógica |
| Distributivas | A ∪ (B ∩ C) = (A ∪ B) ∩ (A ∪ C); A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C) |
| Idempotentes | A ∪ A = A; A ∩ A = A |
| Neutro | A ∩ U = A; A ∪ ∅ = A |
| Inverso | A ∪ A' = U; A ∩ A' = ∅ |
| Dominación | A ∪ U = U; A ∩ ∅ = ∅ |
| Absorción | A ∪ (A ∩ B) = A; A ∩ (A ∪ B) = A |
| Diferencia | A − B = A ∩ B' |
| Diferencia simétrica | A Δ B = (A − B) ∪ (B − A) = (A ∪ B) − (A ∩ B) |

Son las mismas leyes lógicas, traducidas a conjuntos: U hace el papel de V, ∅ el de F, ∪ el de ∨, ∩ el de ∧ y ' el de ¬. Las tres estructuras (lógica, conjuntos, [[conceptos/compuertas-logicas|álgebra de Boole]]) comparten estas leyes.

## Cómo demostrar

1. **Por definición**: escribir el conjunto por comprensión y aplicar leyes lógicas. Ejemplo: A ∪ A = {x / x ∈ A ∨ x ∈ A} = {x / x ∈ A} = A.
2. **Con cuantificadores**: A ⊆ B ⇔ B' ⊆ A' se prueba con el contrarrecíproco ([[conceptos/condicionales-asociados]]).
3. **Encadenando leyes**, justificando cada paso. Ejemplo de clase: B' ∪ (A Δ B) = (A ∩ B)', usando diferencia simétrica, diferencia, De Morgan, distributiva, inverso, dominación y neutro.
