---
titulo: "Cinética y equilibrio químico"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [quimica, reacciones-quimicas]
fuentes: ["[[fuentes/fundamentos-quimica-clase6-uade]]"]
aliases: ["Cinética y equilibrio químico", "Ley de velocidad", "Principio de Le Chatelier", "Constante de equilibrio"]
---

# Cinética y equilibrio químico

Unidad 7 de Fundamentos de Química ([[fuentes/fundamentos-quimica-clase6-uade]]). La **cinética** estudia qué tan rápido ocurre una reacción y el **equilibrio**, hasta dónde llega. Son preguntas independientes: un catalizador cambia la primera pero no la segunda.

## Velocidad de reacción

Para aA + bB → cC + dD a volumen constante:

**v = −(1/a)·d[A]/dt = −(1/b)·d[B]/dt = (1/c)·d[C]/dt = (1/d)·d[D]/dt**

El signo − indica consumo; dividir por el coeficiente da la misma v para toda especie ([[conceptos/estequiometria]]).

Depende de la naturaleza de los reactivos, la **concentración**, la presión, la **temperatura**, la superficie de contacto, los **catalizadores** y el medio.

## Ley de velocidad y orden

**v = k·[A]ᵐ·[B]ⁿ**. k es la constante de velocidad, m y n son los órdenes parciales y m + n es el orden global. Los órdenes se determinan **experimentalmente**. Solo en una etapa elemental coinciden con los coeficientes estequiométricos.

| Orden | Si [A] se duplica, v… | Ley integrada (se grafica una recta) |
|---|---|---|
| 0 | no cambia | [A] = [A]₀ − a·k·t |
| 1 | se duplica | ln([A]/[A]₀) = −a·k·t |
| 2 | se cuadruplica | 1/[A] = 1/[A]₀ + a·k·t |

**Método integral**: se supone un orden y se ve qué gráfico da una recta. Ejemplo: 2 HI → H₂ + I₂ sobre oro, con [HI] = 5,46; 4,10; 2,73; 1,37 mM a 0, 250, 500 y 750 s. Solo [HI] contra t es lineal, así que es de **orden 0**, con k ≈ 2,72·10⁻³ mM/s (pendiente a·k). A 600 s, [HI] ≈ 5,46 − 3,27 ≈ **2,19 mM** (el apunte da 2,196).

**Método de velocidades iniciales**: se varía una concentración inicial por vez y se comparan las velocidades. Ejemplo 2A + B + 2C → D + 2E:
- v₁/v₃: [A] se triplica y v no cambia, así que α = 0;
- v₁/v₂: [B] se triplica y v se triplica, así que β = 1;
- v₄/v₂: [C] se triplica y v se triplica, así que γ = 1.

Resultado: v = k[B][C], con **k = 2,5·10⁻² M⁻¹·min⁻¹**.

## Temperatura y catalizadores

- **Arrhenius**: **k = A·e^(−Eₐ/RT)**. A más temperatura o menos energía de activación Eₐ, k es mayor. R es la misma constante de [[conceptos/gases-ideales]].
- Un **catalizador** abre una vía con menor Eₐ, participa en el mecanismo y se regenera. Puede ser **homogéneo** (misma fase), **heterogéneo** (otra fase, como el hierro en la síntesis de NH₃ o los catalizadores de los autos) o **enzimático**.
- Los **inhibidores** (catalizadores negativos) la frenan: antioxidantes, anticorrosivos.

## Equilibrio químico

Las reacciones son reversibles: **aA + bB ⇌ cC + dD**. En el equilibrio, la reacción directa y la inversa van a la misma velocidad y las concentraciones dejan de cambiar.

**K_c = [C]^c·[D]^d / ([A]^a·[B]^b)**, con concentraciones de equilibrio y los coeficientes como exponentes. K_c depende solo de la temperatura. Sólidos y líquidos puros no aparecen en K.

## Principio de Le Chatelier

Si se perturba un sistema en equilibrio, este evoluciona para **contrarrestar parcialmente** la perturbación.

| Perturbación | Hacia dónde se desplaza | ¿Cambia K? |
|---|---|---|
| Agregar un reactivo o retirar un producto | productos | no |
| Agregar un producto o retirar un reactivo | reactivos | no |
| Bajar V / subir P (gases) | lado con **menos moles de gas** | no |
| Subir T en reacción **exotérmica** (ΔH < 0) | reactivos | K baja |
| Subir T en reacción **endotérmica** (ΔH > 0) | productos | K sube |
| Catalizador | ninguno (solo se llega antes) | no |

**Ejemplos del apunte, resueltos**:
- **2SO₂ + O₂ ⇌ 2SO₃** (exotérmica; 3 moles de gas → 2): bajar T, subir P o bajar V lo desplaza hacia el SO₃. Agregar SO₃ o retirar SO₂/O₂ lo desplaza hacia los reactivos.
- **CaCO₃(s) ⇌ CaO(s) + CO₂(g)** (endotérmica; 0 moles de gas → 1): bajar T, agregar CO₂, subir P o bajar V lo desplaza hacia el CaCO₃. Quitar CaCO₃ sólido **no lo desplaza**: no aparece en K (K_c = [CO₂]).
