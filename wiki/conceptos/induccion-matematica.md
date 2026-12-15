---
titulo: "Inducción matemática"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, demostraciones]
fuentes: ["[[fuentes/matematica-discreta-clase9]]"]
aliases: ["Inducción matemática", "Inducción completa", "Principio de inducción"]
---

# Inducción matemática

Método para demostrar que una propiedad P(n) vale **para todo natural n ≥ n₀**, sin probar infinitos casos ([[fuentes/matematica-discreta-clase9]]).

> No confundir con la [[conceptos/argumentacion-inductiva]] de Pensamiento Crítico. Esa generaliza a partir de casos observados y su conclusión es solo probable; la inducción matemática es un método **deductivo** y su conclusión es segura.

## Esquema

1. **Caso base**: verificar P(n₀), normalmente P(1). Si el enunciado dice "n ≥ 2", la base es P(2).
2. **Paso inductivo**: suponer que P(h) es verdadera (**hipótesis inductiva, HI**) y demostrar P(h+1) (**tesis inductiva, TI**).
3. **Conclusión**: P(n) vale ∀n ≥ n₀.

Lógicamente, el paso 2 prueba el condicional P(h) → P(h+1) ([[conceptos/logica-proposicional]]). Junto con la base, se forma una cadena de [[conceptos/metodo-demostrativo|modus ponens]]: P(1), luego P(2), luego P(3), y así sucesivamente, como fichas de dominó.

## Tres tipos de ejercicio

| Tipo | Estrategia en el paso inductivo | Ejemplo |
|---|---|---|
| **Sumatorias** | Separar el último término: Σᵢ₌₁ʰ⁺¹ = Σᵢ₌₁ʰ + término(h+1). Reemplazar la primera parte por la HI y operar hasta llegar a la TI | Σ i = n(n+1)/2; Σ i·i! = (n+1)! − 1 |
| **Divisibilidad** ("= k·q") | Reescribir la expresión de h+1 para que aparezca la de h (sumar y restar, o descomponer una base: 7 = 6 + 1). Reemplazar por k·q y sacar factor común k | 7ⁿ − 1 = 6q; 5ⁿ − 2ⁿ = 3q |
| **Desigualdades** | Partir del lado izquierdo de la TI, aplicar la HI con ">" y encadenar desigualdades hasta llegar al lado derecho | 4ⁿ > n + 5 (n ≥ 2) |

## Errores frecuentes

- No verificar el caso base, o verificarlo en un n₀ distinto del que pide el enunciado.
- Usar la TI como dato. Se parte de un lado de la TI y se llega al otro.
- En divisibilidad, el cociente de h+1 es otro número: si 7ʰ − 1 = 6q, hay que llegar a 7ʰ⁺¹ − 1 = 6t, con t = 7q + 1.
- En desigualdades, despejar "h > algo" no prueba nada. Hay que **encadenar** a partir de la HI.

## Relación con otros temas

- **Recursividad**: definir algo para n a partir de n−1 (como el factorial, n! = n·(n−1)!) es la misma idea que la inducción, con un caso base y un paso. Ver [[conceptos/recursividad]] y [[conceptos/binomio-de-newton]].
- **Recurrencias**: la inducción es la herramienta para demostrar el término general conjeturado de una sucesión dada por recurrencia ([[conceptos/ecuaciones-en-recurrencia]]).
- Repaso: [[fuentes/artefacto-matematica-discreta-clases-6-12]].
