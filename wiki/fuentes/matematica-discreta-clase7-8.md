---
titulo: "Matemática Discreta — Clases 7 y 8: Relaciones, equivalencia y orden"
tipo: fuente
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, relaciones, apunte]
aliases: ["Matemática Discreta — Clases 7 y 8: Relaciones, equivalencia y orden"]
---

# Matemática Discreta — Clases 7 y 8: Relaciones, equivalencia y orden

> **Origen**: `Clase 7 y 8.pdf` (13 páginas, escaneo con CamScanner), apunte impreso con resoluciones a mano. Unidad 5. TP 5 completo. Archivado en `raw/assets/Matemática Discreta/`.

## Contenido

- **Clase 7**: producto cartesiano (#(A×B) = #A·#B; A×B ≠ B×A), relación R ⊆ A×B, conjunto gráfico, representaciones (diagrama de Venn, matriz booleana, gráfico cartesiano), dominio e imagen, relación inversa, relaciones en un conjunto (R ⊆ A²). Ver [[conceptos/relaciones-binarias]].
- **Clase 8**: propiedades reflexiva, simétrica, antisimétrica y transitiva; relaciones de equivalencia y de orden; clases de equivalencia, conjunto cociente y partición; diagrama de Hasse, elementos maximales y minimales; orden total y parcial. Ver [[conceptos/relaciones-de-equivalencia-y-orden]].

## Ejercicios resueltos

- Equivalencias: x² = y² en ℤ; x − y múltiplo de 5 en ℤ; una relación en {a,…,f} con cociente {{a,b,c},{d},{e,f}}.
- Ni equivalencia ni orden: x ≤ 2y en {3,9,12,21} (no simétrica ni antisimétrica); x + y = 1 en ℝ.
- Clausura mínima: a una relación dada por matriz booleana se le agregan los pares (1,1), (3,3), (4,2), (2,3), (1,5), (3,4) y (4,3) para que sea de equivalencia; cociente {{1,5},{2,3,4}}.
- Orden: x ≤ y en {2,3,6,10} es orden total (Hasse lineal 2–3–6–10); "x es múltiplo de y" es orden parcial, con maximales {2,3} y minimales {6,10}.
- Matriz booleana a partir de un diagrama de Hasse.

> **Errata en el apunte**:
> - En el ejercicio "definir en {a,b,c,d} una relación reflexiva, antisimétrica y **no transitiva**", la respuesta escrita, {(a,a),(b,b),(c,c),(d,d),(a,b)}, es igual a la del caso anterior y **sí es transitiva**. Una respuesta correcta es {(a,a),(b,b),(c,c),(d,d),(a,b),(b,c)}: (a,b) y (b,c) están, pero (a,c) no.
> - En la tabla de propiedades, el análisis de R₃ a mano usa los pares (2,3) y (3,2), que no figuran en el R₃ impreso, {(1,1),(2,2),(1,3),(3,1)}. Las conclusiones coinciden igual: no reflexiva, simétrica, no antisimétrica, no transitiva.
>
> El resto de las resoluciones es correcto.

Clase anterior: [[fuentes/matematica-discreta-clase6]].
