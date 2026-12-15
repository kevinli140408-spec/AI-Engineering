---
titulo: "Relaciones de equivalencia y de orden"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, relaciones]
fuentes: ["[[fuentes/matematica-discreta-clase7-8]]"]
aliases: ["Relaciones de equivalencia y de orden", "Relación de equivalencia", "Relación de orden", "Diagrama de Hasse", "Conjunto cociente"]
---

# Relaciones de equivalencia y de orden

Las dos combinaciones de propiedades de [[conceptos/relaciones-binarias]] más importantes ([[fuentes/matematica-discreta-clase7-8]]):

| Tipo | Reflexiva | Simétrica | Antisimétrica | Transitiva |
|---|---|---|---|---|
| **Equivalencia** | ✓ | ✓ | — | ✓ |
| **Orden** | ✓ | — | ✓ | ✓ |

## Equivalencia: clases, cociente y partición

- **Clase de equivalencia** de x: [x] = {y ∈ A / (x,y) ∈ R}. Propiedades: [x] ⊆ A, [x] ≠ ∅ y, si xRy, entonces [x] = [y].
- **Conjunto cociente**: A/R = {[x] / x ∈ A}, el conjunto de las clases distintas.
- **Partición** de A: una familia de subconjuntos (bloques) no vacíos, disjuntos dos a dos, cuya unión es A.
- **Teorema**: toda relación de equivalencia en A genera una partición (su cociente), y toda partición induce una relación de equivalencia (xRy si x e y están en el mismo bloque).
- Ejemplos:
  - x − y múltiplo de 5 en ℤ parte ℤ en 5 clases, según el resto de dividir por 5;
  - x² = y² en ℤ agrupa {x, −x}.
- **Completar a equivalencia** con la menor cantidad de pares: agregar los bucles que falten (reflexiva), luego las vueltas (simétrica) y luego los atajos (transitiva). Repetir hasta que no falte nada.

## Orden

- Ejemplos: ≤ en un conjunto de números, "x es múltiplo de y", ⊆ entre conjuntos.
- **Diagrama de Hasse**: simplifica el diagrama de Venn de un orden. Se omiten los bucles (por reflexividad) y las flechas que se deducen por transitividad, y se dibuja de abajo (minimales) hacia arriba (maximales).
- **Minimal** m: ningún x ≠ m cumple (x, m) ∈ R. **Maximal** M: ningún y ≠ M cumple (M, y) ∈ R. Puede haber varios de cada uno.
- **Orden total**: todo par de elementos está relacionado, (x,y) ∈ R ∨ (y,x) ∈ R, y el Hasse es una cadena. ≤ en {2,3,6,10} es total.
- **Orden parcial**: hay pares sin relacionar. "Múltiplo de" en {2,3,6,10} es parcial: 2 y 3 no se relacionan, ni 6 y 10. Maximales {2,3}, minimales {6,10}.

**Ojo con la dirección**: en "x es múltiplo de y", (6,2) ∈ R pone al 6 *debajo* del 2 en el Hasse. Los maximales y minimales se leen de la definición, no de la intuición sobre los números.

Repaso: [[fuentes/artefacto-matematica-discreta-clases-6-12]].
