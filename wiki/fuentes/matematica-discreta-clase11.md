---
titulo: "Matemática Discreta — Clase 11: Sucesiones y ecuaciones en recurrencia"
tipo: fuente
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, recurrencias, apunte]
aliases: ["Matemática Discreta — Clase 11: Sucesiones y ecuaciones en recurrencia"]
---

# Matemática Discreta — Clase 11: Sucesiones y ecuaciones en recurrencia

> **Origen**: `Clase 11.pdf` (7 páginas, escaneo con CamScanner), apunte impreso con resoluciones a mano. Unidad 8, TP 8 completo. Archivado en `raw/assets/Matemática Discreta/`.

## Contenido

- **Sucesión**: función a: ℕ → ℝ; aₙ es el término general. Ejemplos de término general: 3n(−1)ⁿ⁺¹, n², 1/2ⁿ, 3ⁿ − 4, (−1)ⁿ/(2n+1).
- **Sucesión dada por recurrencia**: condiciones iniciales más una ecuación en recurrencia, de primer o de segundo orden. Ejemplos: aₙ = 3aₙ₋₁ y Fibonacci.
- **Conjeturar y demostrar por inducción** el término general:
  - a₁ = 4, aₙ = 3aₙ₋₁ ⇒ aₙ = 4·3ⁿ⁻¹;
  - a₁ = −7, aₙ = aₙ₋₁ + 4 ⇒ aₙ = −7 + 4(n−1);
  - a₁ = 0, aₙ = (2n+1) + aₙ₋₁ ⇒ aₙ = (n+1)² − 4.
- **Lineales homogéneas de segundo orden**, A·aₙ + B·aₙ₋₁ + C·aₙ₋₂ = 0: ecuación característica Ar² + Br + C = 0. Cuatro ejercicios resueltos:

| Ejercicio | Raíces | Resultado |
|---|---|---|
| a₁=2, a₂=3, aₙ = 7aₙ₋₁ − 12aₙ₋₂ | 4, 3 | aₙ = −¾·4ⁿ + 5⁄3·3ⁿ |
| a₀=3, a₁=5, aₙ₊₂ = 6aₙ₊₁ + 7aₙ | 7, −1 | aₙ = 7ⁿ + 2(−1)ⁿ |
| a₀=4, a₁=10, aₙ = 10aₙ₋₁ − 25aₙ₋₂ | 5 doble | aₙ = 4·5ⁿ − 2n·5ⁿ |
| a₀=1, a₁=9, aₙ = 6aₙ₋₁ − 9aₙ₋₂ | 3 doble | aₙ = 3ⁿ + 2n·3ⁿ |

El primer ejercicio pide también a₉₀₀, que el apunte no calcula: a₉₀₀ = −3·4⁸⁹⁹ + 5·3⁸⁹⁹.

> **Errata en el apunte**: en el ejercicio 4 los signos están sobrescritos (se empezó con r = −3 y se corrigió a +3) y la línea final queda con (−3)ⁿ y un coeficiente −4. Lo correcto es r = 3 doble, K = 1, H = 2, es decir **aₙ = (1 + 2n)·3ⁿ**. Verificación: a₂ = 6·9 − 9·1 = 45 = (1 + 4)·9. Los demás resultados se verificaron y son correctos.

Ver [[conceptos/ecuaciones-en-recurrencia]]. Clase anterior: [[fuentes/matematica-discreta-clase10]].
