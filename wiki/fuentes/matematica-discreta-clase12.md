---
titulo: "Matemática Discreta — Clase 12: Estructuras algebraicas, subgrupos y morfismos"
tipo: fuente
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, estructuras-algebraicas, apunte]
aliases: ["Matemática Discreta — Clase 12: Estructuras algebraicas, subgrupos y morfismos"]
---

# Matemática Discreta — Clase 12: Estructuras algebraicas, subgrupos y morfismos

> **Origen**: `Clase 12.pdf` (6 páginas, escaneo con CamScanner), apunte impreso con resoluciones a mano. Unidad 9, TP 9 completo; es la última clase de la materia. Archivado en `raw/assets/Matemática Discreta/`.

## Contenido

- **Ley de composición interna** (operación cerrada): (ℕ,+) sí, (ℕ,−) no, (ℤ,−) sí.
- **Semigrupo → monoide → grupo**: asociativa, luego neutro, luego inversos; "abeliano" si además es conmutativa. Ver [[conceptos/estructuras-algebraicas]].
- **Clasificación de ejemplos**:
  - (ℤ,+): grupo abeliano;
  - (ℕ₀,+): monoide abeliano;
  - (ℝ,·): monoide abeliano, porque el 0 no tiene inverso;
  - (ℝ−{0},·): grupo abeliano;
  - ({a,b,c},*) dada por tabla: grupo abeliano con neutro b;
  - (P({a,b}),∩): monoide abeliano con neutro {a,b}.
- **Propiedades**: el neutro es único, (a')' = a, y si a' = b entonces b' = a.
- **Ejercicios 4 y 5 del TP 9**: (x∘y)' = y'∘x', y si todo elemento es su propio inverso, el grupo es abeliano.
- **Subgrupos**:
  - los pares con + sí son subgrupo;
  - los impares no, porque la suma no es cerrada (3 + 3 = 6);
  - los múltiplos de 3 en ℕ₀ no, porque no tienen inversos;
  - con el criterio de 3 condiciones: los múltiplos de 5 en ℤ y la recta {(x,y) / x + 2y = 0} en (ℝ²,+) sí son subgrupos.
- **Morfismos de grupos**: f(x) = 5⁻ˣ de (ℝ,+) a (ℝ>0,·) sí es morfismo; f(x) = 3x² de (ℝ,+) a (ℝ,+) no.
- **Fe de erratas del TP 9 dada en clase**: el 6c, (ℤ−{0},·), no es grupo y hay que reemplazar ℤ por ℚ; el 6e no tiene neutro.

Las resoluciones son correctas. Solo una aclaración de método: la prueba de (x∘y)' = y'∘x' en el apunte arranca escribiendo "= e" y llega a "e = e". La forma rigurosa es partir de (x∘y)∘(y'∘x') y reducirlo hasta e. Como el inverso es único, eso prueba que y'∘x' es el inverso de x∘y.

Clase anterior: [[fuentes/matematica-discreta-clase11]].
