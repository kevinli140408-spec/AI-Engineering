---
titulo: "Factorial, número combinatorio y binomio de Newton"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, combinatoria]
fuentes: ["[[fuentes/matematica-discreta-clase5]]"]
aliases: ["Factorial, número combinatorio y binomio de Newton", "Número combinatorio", "Triángulo de Pascal", "Factorial"]
---

# Factorial, número combinatorio y binomio de Newton

Herramientas de conteo de la Unidad 4 de Matemática Discreta ([[fuentes/matematica-discreta-clase5]]).

## Factorial

0! = 1, 1! = 1, **n! = n·(n−1)!** para n ∈ ℕ. Es una operación unitaria. La propiedad clave es (n+1)! = (n+1)·n!, que permite simplificar cocientes. Ejemplo: 1/n! − 1/(n+1)! = [(n+1) − 1]/(n+1)! = n/(n+1)!. La definición es recursiva, igual que la función factorial que se programa en [[conceptos/recursividad]].

## Número combinatorio

**C(n, k) = n! / (k!·(n−k)!)**, con n ≥ k. Se lee "n sobre k". En la calculadora es la tecla nCr.

| Propiedad | Ejemplo |
|---|---|
| C(n,0) = C(n,n) = 1 | C(7000,0) = 1 |
| C(n,1) = n | C(6,1) = 6 |
| C(n+1,n) = n+1 | C(32,31) = 32 |
| Complementarios: C(n,k) = C(n,n−k) | C(5,3) = C(5,2) = 10 |
| Stieffel: C(n,k) + C(n,k+1) = C(n+1,k+1) | regla de formación del triángulo |

**Triángulo de Pascal**: cada número es la suma de los dos de arriba (Stieffel); C(n,k) está en la fila n, diagonal k (contando desde 0). Los combinatorios complementarios se ven en la simetría del triángulo.

## Binomio de Newton

**(a + b)ⁿ = Σₖ₌₀ⁿ C(n,k)·aⁿ⁻ᵏ·bᵏ**, para n ∈ ℕ₀.

Características:
1. Tiene **n + 1 términos**.
2. En cada término, los exponentes de a y b suman n.
3. El exponente de a baja de n a 0 y el de b sube de 0 a n.
4. Los coeficientes equidistantes de los extremos son iguales.
5. **Término general**: T₍ₖ₊₁₎ = C(n,k)·aⁿ⁻ᵏ·bᵏ.

## Tipos de ejercicio

- **Término pedido Tⱼ**: usar k = j − 1. Para T₆ de (m²/3 + 2m)⁹, k = 5: C(9,5)·(m²/3)⁴·(2m)⁵ = (448/9)m¹³.
- **Términos centrales**: si n es par hay uno (T₍ₙ/₂₊₁₎); si n es impar, dos. Para n = 11 hay 12 términos y los centrales son T₆ y T₇.
- **Coeficiente de xᵐ**: escribir el término general con el exponente de x en función de k, igualarlo a m y despejar k. En (2x² − 4/x²)⁵ el exponente es 10 − 4k = 6, entonces k = 1 y el coeficiente es C(5,1)·2⁴·(−4) = −320. **Cuidado**: si b tiene signo negativo, el signo entra en la potencia.

Repaso para el parcial: [[fuentes/artefacto-matematica-discreta-guia-parcial]].

Aplicación del factorial y del número combinatorio a problemas de conteo: [[conceptos/tecnicas-de-conteo]].
