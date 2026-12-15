---
titulo: "Matemática Discreta — Clase 3: Conjuntos"
tipo: fuente
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, conjuntos, apunte]
aliases: ["Matemática Discreta — Clase 3: Conjuntos"]
---

# Matemática Discreta — Clase 3: Conjuntos

> **Origen**: `Clase 3.pdf` (8 páginas, escaneo con CamScanner), apunte impreso con resoluciones a mano. Archivado en `raw/assets/Matemática Discreta/`.

Conjuntos, pertenencia e inclusión, conjunto de partes, operaciones entre conjuntos y leyes de la teoría de conjuntos.

## Contenido

- **Conjunto**: colección bien definida de elementos. Se define por comprensión, {x ∈ U / p(x)}, o por extensión (solo si es finito). Se representa con diagramas de Venn. Ver [[conceptos/conjuntos]].
- **Pertenencia (∈) vs. inclusión (⊂)**: ejercicios con conjuntos que tienen conjuntos como elementos. Ejemplo: si A = {3; 5; {4}; {3;4}}, entonces {4} ∈ A pero 4 ∉ A.
- **Inclusión** definida con cuantificadores: A ⊂ B ⇔ ∀x (x ∈ A → x ∈ B). Su negación se obtiene con las leyes lógicas de la [[fuentes/matematica-discreta-clase2|clase 2]].
- **Conjunto de partes** P(A): si |A| = n, P(A) tiene 2ⁿ elementos; P(∅) = {∅}.
- **Operaciones**: complemento, intersección, unión, diferencia y diferencia simétrica, con ejemplos en Venn y en la recta numérica (intervalos, ver [[conceptos/numeros-reales]]). Ver [[conceptos/operaciones-entre-conjuntos]].
- **Leyes de conjuntos** (12) y demostraciones:
  - por definición: A ∩ U = A, A ∪ A = A;
  - por contrarrecíproco: A ⊆ B ⇔ B' ⊆ A';
  - encadenando leyes: B' ∪ (A Δ B) = (A ∩ B)'.

> **Errata en el apunte**: una nota a mano escribe A Δ B = (A ∪ B) − (B ∪ A), que daría siempre ∅. La fórmula correcta, la impresa en la ley 12, es (A ∪ B) − (A ∩ B). El resto de las resoluciones es correcto.

**Tarea**: ejercicios 3h, 4b y 5a del TP. Fe de erratas del ejercicio 3: el universal es {−10, …, 10}, no ℝ.
