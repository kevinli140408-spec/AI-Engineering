---
titulo: "Relaciones Lógicas"
tipo: concepto
creado: 2026-06-29
actualizado: 2026-12-15
tags: [logica, relaciones-logicas, tablas-de-verdad]
fuentes: ["[[fuentes/relaciones-logicas-mm]]", "[[fuentes/matematica-discreta-clase1]]", "[[fuentes/matematica-discreta-clase2]]"]
aliases: ["Relaciones Lógicas"]
---

# Relaciones Lógicas

Vínculos formales entre pares de fórmulas de la [[conceptos/logica-proposicional]], verificables mediante [[conceptos/tabla-de-verdad|tablas de verdad]]. Fundamentales para evaluar la [[conceptos/validez]] de [[conceptos/razonamiento|razonamientos]].

## Las seis relaciones

### 1. Implicación lógica
A **implica** B si en ningún renglón A es V y B es F.
> "Si llueve, el piso se moja" — la lluvia implica piso mojado.

### 2. Deducibilidad
B **se deduce de** A si A implica B. Es la **inversa** de la implicación.

### 3. Equivalencia lógica
A y B son **equivalentes** si se implican mutuamente (tablas idénticas).
> Ejemplo: `~p v q` y `p → q` son equivalentes.

Definición formal en Matemática Discreta ([[fuentes/matematica-discreta-clase1]]): A y B son lógicamente equivalentes, y se escribe **A ⇔ B** (flecha doble), si el bicondicional A ↔ B es una tautología. Para demostrarlo se hace la tabla del bicondicional o se transforma una fórmula en la otra con leyes lógicas ([[conceptos/metodo-demostrativo]]). Ejemplos: p → q ⇔ ¬p ∨ q, y (p ∧ q) → r ⇔ p → (q → r). Las equivalencias entre condicionales están en [[conceptos/condicionales-asociados]].

### 4. Contrariedad (incompatibilidad)
A y B son **contrarias** si en ningún renglón resultan **ambas V**.
> No pueden ser verdaderas a la vez, pero sí falsas a la vez.

### 5. Subcontrariedad
A y B son **subcontrarias** si en ningún renglón resultan **ambas F**.
> No pueden ser falsas a la vez, pero sí verdaderas a la vez.

### 6. Contradictoriedad
A y B son **contradictorias** si en ningún renglón resultan ambas V **ni** ambas F.
> En cada renglón, exactamente una es V y la otra F.

## Propiedades especiales

- Una **tautología** es implicada por cualquier fórmula.
- Una **contradicción** implica cualquier fórmula.

## Implicación como condicional tautológico

En Matemática Discreta ([[fuentes/matematica-discreta-clase2]]): **A ⇒ B** si el condicional A → B es tautológico, y **A ⇔ B** si el bicondicional es tautológico. La flecha simple (→) es un conectivo que puede dar V o F; la doble (⇒, ⇔) es una afirmación sobre todas las filas. Toda equivalencia es una tautología, pero no al revés, y A ⇒ B no alcanza para A ⇔ B.

## Referencias

- [[fuentes/relaciones-logicas-mm]]
- [[fuentes/matematica-discreta-clase1]]
- [[conceptos/logica-proposicional]]
- [[conceptos/tabla-de-verdad]]
- [[conceptos/clasificacion-proposiciones]]
- [[fuentes/matematica-discreta-clase2]]
