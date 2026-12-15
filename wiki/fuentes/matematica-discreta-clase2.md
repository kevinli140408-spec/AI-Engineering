---
titulo: "Matemática Discreta — Clase 2: Implicación, validez y lógica de predicados"
tipo: fuente
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, logica, apunte]
aliases: ["Matemática Discreta — Clase 2: Implicación, validez y lógica de predicados"]
---

# Matemática Discreta — Clase 2: Implicación, validez y lógica de predicados

> **Origen**: `Clase 2.pdf` (9 páginas, escaneo con CamScanner), apunte impreso de la cátedra con resoluciones a mano. Unidad 1. Archivado en `raw/assets/Matemática Discreta/`.

Cierra la [[conceptos/logica-proposicional|lógica proposicional]] (implicación lógica y razonamientos) y abre la lógica de predicados. Las resoluciones a mano son correctas.

## Contenido

- **Equivalencia vs. implicación lógica**: A ⇔ B es un bicondicional tautológico; A ⇒ B es un condicional tautológico. p → q puede ser V o F, mientras que p ⇒ q afirma que siempre es V. Toda equivalencia es una tautología, pero no toda tautología es una equivalencia, y p ⇒ q no implica p ⇔ q. Ejemplo: [p ∧ (p → q)] ⇒ q (modus ponens). Ver [[conceptos/relaciones-logicas]].
- **Razonamiento deductivo**: premisas p₁…pₙ, conclusión ∴ q. Es **válido** si no es posible obtener una conclusión falsa a partir de premisas verdaderas. Ver [[conceptos/razonamiento]].
- **Tres métodos de validez**: condicional asociado, contraejemplo y método demostrativo. Ejemplos de clase:
  - Válido: p ∨ q, ¬p ∴ q (silogismo disyuntivo).
  - No válido: p → q, q ∴ ¬p.
  - Contraejemplo (p = V, q = F, r = F) para p → ¬q, r → ¬q ∴ p → r.
  - Ver [[conceptos/validez]].
- **Reglas de inferencia**: formatos estandarizados de razonamientos válidos. Se prueba que lo son con la tabla de su condicional asociado (p. ej. modus tollens). Hay demostraciones paso a paso que combinan MP, MT, silogismo hipotético, simplificación, conjunción, contrarrecíproco, De Morgan y doble negación. Ver [[conceptos/metodo-demostrativo]].
- **Lógica de predicados**: el esquema proposicional (predicado) p(x) se vuelve proposición al sustituir x o al cuantificarlo; el valor que lo hace V se llama **raíz**. Cuantificador universal ∀ y existencial ∃ sobre un conjunto de referencia U, con sus condiciones de verdad. Negación: ¬∀x p(x) ⇔ ∃x ¬p(x) y ¬∃x p(x) ⇔ ∀x ¬p(x). Ver [[conceptos/logica-de-predicados]].

**Tarea**: terminar el TP 1, actividad de seguimiento N.º 1, imprimir la hoja de [[conceptos/operaciones-entre-conjuntos|leyes de conjuntos]].

Clase anterior: [[fuentes/matematica-discreta-clase1]].
