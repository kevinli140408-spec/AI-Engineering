---
titulo: "Estequiometría (balanceo, reactivo limitante, pureza, rendimiento)"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [quimica, reacciones-quimicas]
fuentes: ["[[fuentes/fundamentos-quimica-clase3-uade]]"]
aliases: ["Estequiometría (balanceo, reactivo limitante, pureza, rendimiento)", "Reactivo limitante", "Balanceo de ecuaciones"]
---

# Estequiometría

Cálculo de las cantidades que reaccionan y se producen en una reacción química ([[fuentes/fundamentos-quimica-clase3-uade]]). Se apoya en la **Ley de Lavoisier**: la masa no se crea ni se destruye, y por eso la **cantidad de átomos de cada elemento es la misma a ambos lados** (ver [[conceptos/sistemas-materiales]]).

## Ecuación química

**aA + bB → cC + dD**: reactivos a la izquierda, productos a la derecha. Los **coeficientes estequiométricos** a, b, c, d son proporciones **en moles** ([[conceptos/mol-y-masa-molar]]). El estado de cada sustancia se indica con (s), (l), (g) o (aq).

Tipos de reacción: síntesis, descomposición, desplazamiento, combustión, disociación, óxido-reducción y neutralización (ácido + base → sal + agua; ver [[conceptos/nomenclatura-quimica]]).

## Procedimiento de 5 pasos

1. **Balancear en moles**: igualar los átomos de cada elemento.
2. **Balance de masa**: pasar los moles a gramos con la masa molar y **comprobar que la masa de los reactivos es igual a la de los productos** (Lavoisier).
3. **Incorporar los datos** del problema.
4. **Identificar el reactivo limitante**, el que se agota primero, y el que está en exceso.
5. **Calcular lo pedido** a partir del limitante, corrigiendo por la **pureza** de los reactivos y el **rendimiento** de la reacción.

### Balanceo algebraico

Se asigna una incógnita a cada coeficiente, se plantea una ecuación por elemento, se fija uno de los coeficientes y se resuelve el sistema ([[conceptos/sistema-de-ecuaciones-lineales]]).

Ejemplo: a KMnO₄ + b HCl → c KCl + d MnCl₂ + e Cl₂ + f H₂O. Las ecuaciones por elemento son:
- K: a = c
- Mn: a = d
- O: 4a = f
- H: b = 2f
- Cl: b = c + 2d + 2e

Con a = 2: c = d = 2, f = 8, b = 16, e = 5. Resultado: **2 KMnO₄ + 16 HCl → 2 KCl + 2 MnCl₂ + 5 Cl₂ + 8 H₂O**.

## Reactivo limitante, pureza y rendimiento

- **Pureza**: masa útil = masa de la muestra × % de pureza. Las impurezas inertes no reaccionan.
- **Limitante**: para cada reactivo, dividir los moles disponibles por su coeficiente. El menor cociente indica el limitante.
- **Rendimiento**: producto real = producto teórico × rendimiento %.

**Ejemplo: aluminotermia**, 2 Al + Fe₂O₃ → Al₂O₃ + 2 Fe. Datos: 10 t de Al; 15 t de mineral con 80 % de Fe₂O₃; rendimiento 65 %.
1. Fe₂O₃ útil = 15 × 0,80 = 12 t, es decir, 12·10⁶ g / 159,7 g/mol ≈ 75.100 mol.
2. Al disponible = 10·10⁶ / 27 ≈ 370.000 mol. Para todo el Fe₂O₃ harían falta 2 × 75.100 ≈ 150.000 mol, así que **sobra Al y el Fe₂O₃ es el limitante**.
3. Fe teórico = 2 × 75.100 mol × 55,85 g/mol ≈ 8,39 t.
4. **Fe real = 8,39 × 0,65 ≈ 5,46 t.**

Los gases que intervienen se calculan con [[conceptos/gases-ideales]] (n = PV/RT) y las soluciones con su molaridad ([[conceptos/soluciones-quimicas]]). Más ejercicios resueltos en [[fuentes/artefacto-guia-fundamentos-quimica]].
