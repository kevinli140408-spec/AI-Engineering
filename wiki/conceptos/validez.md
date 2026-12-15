---
titulo: "Validez de Razonamientos"
tipo: concepto
creado: 2026-06-29
actualizado: 2026-12-15
tags: [logica, validez, razonamiento]
fuentes: ["[[fuentes/validez-razonamientos-mm]]", "[[fuentes/matematica-discreta-clase2]]"]
aliases: ["Validez de Razonamientos"]
---

# Validez de Razonamientos

Un [[conceptos/razonamiento]] es **válido** si sus premisas **implican lógicamente** su conclusión: no existe caso donde todas las premisas sean verdaderas y la conclusión falsa. Ver [[conceptos/relaciones-logicas]].

## Validez ≠ verdad

| Situación | ¿Posible en razonamiento válido? | ¿Posible en razonamiento inválido? |
|-----------|:---:|:---:|
| Premisas V, Conclusión V | ✓ | ✓ |
| Premisas V, Conclusión F | ✗ | ✓ |
| Premisas F, Conclusión V | ✓ | ✓ |
| Premisas F, Conclusión F | ✓ | ✓ |

La validez **no garantiza** que premisas ni conclusión sean verdaderas; garantiza que **si** las premisas son verdaderas, la conclusión **necesariamente** lo es.

## Métodos de evaluación

### 1. Tablas veritativas completas
1. Simbolizar el razonamiento.
2. Hacer la [[conceptos/tabla-de-verdad]] de premisas y conclusión.
3. Buscar renglón con todas las premisas V y conclusión F → si existe: **inválido**; si no: **válido**.

### 2. Técnica del condicional asociado
1. Simbolizar.
2. Formar `[P₁ • P₂ • ...] → C`.
3. Hacer tabla: **tautología** → válido; contingencia/contradicción → inválido.

> No confundir con los [[conceptos/condicionales-asociados]] (recíproco, contrario y contrarrecíproco) de Matemática Discreta: el nombre se parece, pero son conceptos distintos.

### 3. [[conceptos/metodo-demostrativo|Método demostrativo]]
Usa reglas y leyes lógicas para derivar la conclusión paso a paso, sin tablas.

## En Matemática Discreta

[[fuentes/matematica-discreta-clase2]] define la validez igual ("no es posible obtener de premisas verdaderas una conclusión falsa") pero agrupa los métodos de otro modo: **condicional asociado**, **contraejemplo** y **demostrativo**.

- **Contraejemplo**: en lugar de hacer la tabla completa, se busca una asignación de valores que haga V todas las premisas y F la conclusión. Conviene empezar por la conclusión, que tiene que ser F. Si la asignación existe, el razonamiento no es válido; si es imposible, es válido.
- Si el condicional asociado es tautológico, se dice que las premisas **implican lógicamente** la conclusión: (p₁ ∧ … ∧ pₙ) ⇒ q.

## Referencias

- [[fuentes/validez-razonamientos-mm]]
- [[conceptos/razonamiento]]
- [[conceptos/relaciones-logicas]]
- [[conceptos/metodo-demostrativo]]
- [[fuentes/matematica-discreta-clase2]]
