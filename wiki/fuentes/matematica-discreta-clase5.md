---
titulo: "Matemática Discreta — Clase 5: Factorial, número combinatorio y binomio de Newton"
tipo: fuente
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, combinatoria, apunte]
aliases: ["Matemática Discreta — Clase 5: Factorial, número combinatorio y binomio de Newton"]
---

# Matemática Discreta — Clase 5: Factorial, número combinatorio y binomio de Newton

> **Origen**: `Clase 5.pdf` (4 páginas, escaneo con CamScanner), apunte impreso con resoluciones a mano. Unidad 4. Archivado en `raw/assets/Matemática Discreta/`.

## Contenido

- **Factorial**: 0! = 1! = 1 y n! = n·(n−1)!. Ejemplos: 5! = 120 y 7! = 5040. La propiedad (n+1)! = (n+1)·n! sirve para verificar n/(n+1)! = 1/n! − 1/(n+1)! (ejercicio tipo TP 4).
- **Número combinatorio** C(n, k) = n!/(k!(n−k)!), con n ≥ k. Ejemplos: C(7,2) = 21, C(5,3) = 10, C(1235,1231) ≈ 9,6459 × 10¹⁰. En la calculadora es la tecla nCr.
  - Propiedades: C(n,0) = C(n,n) = 1, C(n,1) = n, C(n+1,n) = n+1.
  - Complementarios: C(n,k) = C(n,n−k).
  - Fórmula de Stieffel: C(n,k) + C(n,k+1) = C(n+1,k+1).
- **Triángulo de Pascal**: C(n,k) está en la fila n, diagonal k.
- **Binomio de Newton**: desarrollo de (a+b)ⁿ, término general T₍ₖ₊₁₎ y características.
- **Ejercicios resueltos (correctos)**:
  - T₆ de (m²/3 + 2m)⁹ = (448/9)·m¹³;
  - términos centrales de (xy² − 3/x)¹¹: T₆ = −112.266·x·y¹² y T₇ = 336.798·x⁻¹·y¹⁰;
  - coeficiente de x⁶ en (2x² − 4/x²)⁵: −320.

Ver [[conceptos/binomio-de-newton]]. Video recomendado: Eduardo Sáenz de Cabezón, divulgación sobre el triángulo de Pascal.
