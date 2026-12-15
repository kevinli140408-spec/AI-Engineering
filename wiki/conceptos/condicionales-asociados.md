---
titulo: "Condicionales asociados (recíproco, contrario y contrarrecíproco)"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [logica, matematica-discreta, tablas-de-verdad]
fuentes: ["[[fuentes/matematica-discreta-clase1]]"]
aliases: ["Condicionales asociados (recíproco, contrario y contrarrecíproco)", "Contrarrecíproco", "Recíproco"]
---

# Condicionales asociados

Dado un condicional p → q, al que se llama **directo**, se definen tres condicionales asociados ([[fuentes/matematica-discreta-clase1]]):

| Nombre | Forma |
|---|---|
| Directo | p → q |
| Recíproco | q → p |
| Contrario | ¬p → ¬q |
| Contrarrecíproco | ¬q → ¬p |

## Relaciones entre ellos

Haciendo las [[conceptos/tabla-de-verdad|tablas de verdad]] de los cuatro:

| p | q | p → q | q → p | ¬p → ¬q | ¬q → ¬p |
|---|---|---|---|---|---|
| V | V | V | V | V | V |
| V | F | F | V | V | F |
| F | V | V | F | F | V |
| F | F | V | V | V | V |

- **Directo ⇔ contrarrecíproco**: p → q y ¬q → ¬p tienen la misma tabla. Por eso probar ¬q → ¬p prueba p → q (demostración por contrarrecíproco).
- **Recíproco ⇔ contrario**: q → p y ¬p → ¬q también son equivalentes entre sí.
- El directo **no** equivale a su recíproco: que "si llueve, el piso se moja" sea verdadero no dice nada de "si el piso se moja, llovió". Confundirlos es el error formal conocido como "afirmar el consecuente".

Las dos equivalencias son [[conceptos/relaciones-logicas|equivalencias lógicas]]: el bicondicional entre cada par es una tautología.

## No confundir con el "condicional asociado" a un razonamiento

En [[conceptos/validez]] (curso de Pensamiento Crítico), "condicional asociado" es otra cosa: el condicional [P₁ ∧ P₂ ∧ … ∧ Pₙ] → C que se arma con las premisas y la conclusión de un [[conceptos/razonamiento]] para comprobar si es válido. El nombre coincide, pero no tiene relación con el recíproco, el contrario y el contrarrecíproco.

Ver también: [[conceptos/logica-proposicional]].
