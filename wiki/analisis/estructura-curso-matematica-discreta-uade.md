---
titulo: "Estructura del Curso: Matemática Discreta (UADE)"
tipo: analisis
creado: 2026-12-15
actualizado: 2026-12-15
tags: [sintesis, matematica-discreta, uade]
fuentes: ["[[fuentes/matematica-discreta-clase1]]", "[[fuentes/matematica-discreta-clase2]]", "[[fuentes/matematica-discreta-clase3]]", "[[fuentes/matematica-discreta-clase4]]", "[[fuentes/matematica-discreta-clase5]]", "[[fuentes/matematica-discreta-clase6]]", "[[fuentes/matematica-discreta-clase7-8]]", "[[fuentes/matematica-discreta-clase9]]", "[[fuentes/matematica-discreta-clase10]]", "[[fuentes/matematica-discreta-clase11]]", "[[fuentes/matematica-discreta-clase12]]", "[[fuentes/artefacto-matematica-discreta-guia-parcial]]", "[[fuentes/artefacto-matematica-discreta-clases-6-12]]"]
aliases: ["Estructura del Curso: Matemática Discreta (UADE)"]
---

# Estructura del Curso: Matemática Discreta

Síntesis de los 11 apuntes de clase (Clases 1 a 12; la 7 y la 8 son un solo apunte) de Matemática Discreta en [[entidades/uade]].

## Mapa clase → concepto

| Clase | Tema | Conceptos |
|---|---|---|
| [[fuentes/matematica-discreta-clase1\|1]] | Proposiciones, conectivos, equivalencias, circuitos | [[conceptos/logica-proposicional]], [[conceptos/condicionales-asociados]], [[conceptos/circuitos-logicos]] |
| [[fuentes/matematica-discreta-clase2\|2]] | Implicación, validez, predicados | [[conceptos/relaciones-logicas]], [[conceptos/validez]], [[conceptos/metodo-demostrativo]], [[conceptos/logica-de-predicados]] |
| [[fuentes/matematica-discreta-clase3\|3]] | Conjuntos | [[conceptos/conjuntos]], [[conceptos/operaciones-entre-conjuntos]] |
| [[fuentes/matematica-discreta-clase4\|4]] | Álgebra de Boole | [[conceptos/algebra-de-boole]], [[conceptos/compuertas-logicas]] |
| [[fuentes/matematica-discreta-clase5\|5]] | Combinatorios, binomio | [[conceptos/binomio-de-newton]] |
| [[fuentes/matematica-discreta-clase6\|6]] | Conteo | [[conceptos/tecnicas-de-conteo]] |
| [[fuentes/matematica-discreta-clase7-8\|7-8]] | Relaciones | [[conceptos/relaciones-binarias]], [[conceptos/relaciones-de-equivalencia-y-orden]] |
| [[fuentes/matematica-discreta-clase9\|9]] | Inducción | [[conceptos/induccion-matematica]] |
| [[fuentes/matematica-discreta-clase10\|10]] | Grafos | [[conceptos/teoria-de-grafos]] |
| [[fuentes/matematica-discreta-clase11\|11]] | Recurrencias | [[conceptos/ecuaciones-en-recurrencia]] |
| [[fuentes/matematica-discreta-clase12\|12]] | Grupos | [[conceptos/estructuras-algebraicas]] |

## Arquitectura: tres bloques

1. **Lógica y estructuras booleanas (1-4)**. La lógica proposicional, el álgebra de conjuntos y los circuitos son **tres modelos de la misma álgebra de Boole** (∧ ↔ ∩ ↔ ·, ∨ ↔ ∪ ↔ +, ¬ ↔ complemento). La Clase 4 lo hace explícito con los axiomas. La validez de razonamientos (Clase 2) aporta las herramientas de demostración del resto del curso.
2. **Contar (5-6)**. El número combinatorio aparece dos veces: como coeficiente del binomio y como cantidad de subconjuntos de k elementos. Con eso, |P(A)| = 2ⁿ (Clase 3) es la suma de una fila del triángulo de Pascal.
3. **Estructuras discretas (7-12)**:
   - las relaciones son subconjuntos de A × B;
   - un grafo es una relación simétrica representada con dibujos y matrices;
   - la inducción demuestra propiedades de sucesiones;
   - las recurrencias definen sucesiones;
   - los grupos abstraen las operaciones con sus propiedades.

## Conexiones con otras materias

- Boole y circuitos se conectan con [[conceptos/compuertas-logicas]], de Arquitectura de Computadoras.
- La inducción y las recurrencias se conectan con [[conceptos/recursividad]], de Programación.
- La teoría de grafos se conecta con [[conceptos/grafos]] como estructura de datos.
- Los morfismos de grupos se conectan con las [[conceptos/transformacion-lineal|transformaciones lineales]].

## Recursos de estudio

- [[fuentes/artefacto-matematica-discreta-guia-parcial]]: guía del parcial, clases 1-5.
- [[fuentes/artefacto-matematica-discreta-clases-6-12]]: guía de las clases 5-12.

## Erratas detectadas en los apuntes

Las que señalan las fuentes:
- Clase 3: la diferencia simétrica A Δ B escrita a mano.
- Clase 4: la tabla del producto binario.
- Clases 7-8: dos erratas.
- Clase 10: grados del dígrafo.
- Clase 11: el ejercicio 4; lo correcto es aₙ = (1 + 2n)·3ⁿ.

Cada errata está detallada en su página de fuente.
