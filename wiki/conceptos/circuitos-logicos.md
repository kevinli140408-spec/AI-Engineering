---
titulo: "Circuitos lógicos (de interruptores)"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [logica, matematica-discreta, algebra-de-boole]
fuentes: ["[[fuentes/matematica-discreta-clase1]]"]
aliases: ["Circuitos lógicos (de interruptores)", "Circuitos de interruptores"]
---

# Circuitos lógicos

Representación de una proposición de la [[conceptos/logica-proposicional]] como un cable con interruptores: cada proposición simple es un interruptor, y "pasa corriente" equivale a V ([[fuentes/matematica-discreta-clase1]]).

| Circuito | Conexión | Fórmula | Pasa corriente si… |
|---|---|---|---|
| Serie | p y q uno detrás del otro | p ∧ q | ambos están cerrados |
| Paralelo | p y q en ramas distintas | p ∨ q | al menos uno está cerrado |

Un interruptor ¬p está cerrado cuando p es F.

## Procedimiento

1. **De fórmula a circuito**: los circuitos solo tienen ∧, ∨ y ¬, así que primero hay que eliminar → y ↔ con las leyes lógicas. Ejemplo de clase: (p ∨ ¬q) → r ⇔ ¬(p ∨ ¬q) ∨ r ⇔ (¬p ∧ q) ∨ r (equivalencia del condicional y De Morgan). Queda una rama con ¬p y q en serie, en paralelo con r.
2. **De circuito a fórmula**: leer cada rama (serie = ∧, paralelo = ∨) y luego simplificar con las leyes lógicas ([[conceptos/metodo-demostrativo]]). Ejemplo de clase: [p ∧ (r ∨ (r ∧ ¬q))] ∨ [(r ∨ ¬r) ∧ ¬q]. Por absorción, r ∨ (r ∧ ¬q) = r. Por la ley inversa, r ∨ ¬r = V, y V ∧ ¬q = ¬q (neutro). Resultado: **(p ∧ r) ∨ ¬q**, un circuito más chico que funciona igual.

## Relación con el hardware

Es la misma lógica que implementan las compuertas AND, OR y NOT de la electrónica digital ([[conceptos/compuertas-logicas]]): una cadena serie se comporta como un AND y ramas en paralelo como un OR. Simplificar la fórmula equivale a ahorrar interruptores o compuertas.

La estructura algebraica común está en [[conceptos/algebra-de-boole]]; los circuitos de compuertas que usan el álgebra binaria se ven en [[fuentes/matematica-discreta-clase4]].
