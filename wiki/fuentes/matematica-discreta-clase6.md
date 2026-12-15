---
titulo: "Matemática Discreta — Clase 6: Técnicas de conteo"
tipo: fuente
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, combinatoria, apunte]
aliases: ["Matemática Discreta — Clase 6: Técnicas de conteo"]
---

# Matemática Discreta — Clase 6: Técnicas de conteo

> **Origen**: `Clase 6.pdf` (6 páginas, escaneo con CamScanner), apunte impreso con resoluciones a mano. La primera hoja está rotulada "Clase 5" por error. Unidad 4. Archivado en `raw/assets/Matemática Discreta/`.

## Contenido

- **Principio de la multiplicación** (etapas sucesivas, "cajitas"). Ejemplos:
  - clave de 3 letras distintas + 3 dígitos distintos, sin 0 al principio: 27·26·25·9·9·8 = 11.372.400;
  - palabras de 4 letras distintas con ABCDE: 120 / 24 / 6.
- **Principio de la suma** (casos disjuntos). Ejemplos:
  - cadenas de 8 bits que empiezan con 110 o 101: 32 + 32 = 64;
  - dos libros de temas distintos: 15 + 10 + 6 = 31;
  - números de 4 cifras distintas entre 3500 y 9500: 36 + 180 + 36 = 252.
- **Permutaciones** Pₙ = n!. Ejemplo: 3 hombres y 2 mujeres en fila, 120 en total; mujeres juntas, 48; hombres juntos, 36; ambos grupos juntos, 24.
- **Permutaciones con repetición**: CAMPAÑA, 840; ESTADÍSTICA, 2.494.800; PASAMANOS, 30.240.
- **Variaciones** Vₙ,ᵣ = n!/(n−r)!. Ejemplos:
  - números de 3 cifras sin repetir con {2,3,5,6,7,8,9}: 210 en total, 60 menores que 400, 90 pares, 30 múltiplos de 5;
  - comité de 7 que elige presidente, secretario y tesorero: 210 / 60 / 90 / 30.
- **Combinaciones** C(n, r): el comité sin cargos (asamblea) da 7·6·5/3! = 35 = C(7,3). Problema de los pisos de una empresa: 16.860 si son todos del mismo piso; 36.750 si hay un hombre de cada piso.

Todas las resoluciones son correctas. Ver [[conceptos/tecnicas-de-conteo]]. Clase anterior: [[fuentes/matematica-discreta-clase5]].
