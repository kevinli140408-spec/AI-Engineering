---
titulo: "Matemática Discreta — Clase 4: Álgebras de Boole y circuitos combinatorios"
tipo: fuente
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, algebra-de-boole, apunte]
aliases: ["Matemática Discreta — Clase 4: Álgebras de Boole y circuitos combinatorios"]
---

# Matemática Discreta — Clase 4: Álgebras de Boole y circuitos combinatorios

> **Origen**: `Clase 4.pdf` (8 páginas, escaneo con CamScanner), apunte impreso con resoluciones a mano. Unidad 3. Archivado en `raw/assets/Matemática Discreta/`.

## Contenido

- **Operaciones binarias y unitarias cerradas**: la suma es cerrada en ℕ; la resta no lo es en ℕ (5 − 10 = −5), pero sí en ℤ; la raíz cuadrada no es cerrada en ℕ (√5 ∉ ℕ).
- **Álgebra de Boole** (A, +, ·, ', 0, 1): definición axiomática con los axiomas conmutativo, distributivo, identidad e inverso; ejemplos con proposiciones y con (P(U), ∪, ∩, ', ∅, U); teoremas que se deducen de los axiomas. Ver [[conceptos/algebra-de-boole]].
- **Ejercicios resueltos**:
  - simplificar: a + abc + a'b + a'b' = 1; [(x+y)'·z']'·x'·y = x'y;
  - demostrar condicionales asumiendo la hipótesis: ab = 1 → a + b' = 1; ab = a → a + b = b; x + y = 0 → xy' = 0;
  - por absurdo: no existe x con x = x'.
- **Dualidad**: el dual de (x + y')'·(z + 1) = x'y es (x·y')' + (z·0) = x' + y.
- **Contraejemplo** en álgebra de Boole: x + z = y + z no implica x = y (x = 1, y = 0, z = 1).
- **Circuitos combinatorios** con compuertas NOT, AND, OR, NAND y NOR:
  - de expresión a circuito y de circuito a expresión;
  - circuitos equivalentes, con un ejemplo simplificado a x₁ + x₂x₃';
  - **de tabla a expresión**: suma de productos de las filas con 1, o producto de sumas de las filas con 0.
  - Ver [[conceptos/compuertas-logicas]].

> **Errata en el apunte**: la tabla del producto del álgebra binaria completada a mano tiene intercambiados 0·1 y 1·1. Lo correcto es que el producto vale 1 solo si ambos son 1 (0·0 = 0·1 = 1·0 = 0, 1·1 = 1), coherente con la nota "domina el 0". El resto de las resoluciones es correcto.

**Ejercicio 7** (completar las tablas de un álgebra de Boole de 4 elementos) quedó marcado como "sacar".
