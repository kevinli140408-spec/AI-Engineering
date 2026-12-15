---
titulo: "Soluciones (concentración, dilución, propiedades coligativas)"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [quimica, estequiometria]
fuentes: ["[[fuentes/fundamentos-quimica-clase5-uade]]"]
aliases: ["Soluciones (concentración, dilución, propiedades coligativas)", "Molaridad", "Molalidad", "Propiedades coligativas"]
---

# Soluciones

Unidad 6 de Fundamentos de Química ([[fuentes/fundamentos-quimica-clase5-uade]]). Una **solución** es una mezcla homogénea, sin interfase ([[conceptos/sistemas-materiales]]). Puede ser gaseosa (el aire), líquida o sólida (las aleaciones). El **solvente (sv)** es el componente mayoritario y el **soluto (st)**, el minoritario: **m_sc = m_st + m_sv**.

## Solubilidad y saturación

- **Solubilidad**: máxima cantidad de soluto que se disuelve a una temperatura dada, en **g de soluto/100 g de solvente**. La de las sales suele subir con la temperatura y la de los gases, bajar.
- Según su concentración, una solución es **no saturada** (diluida o concentrada), **saturada** (en la curva de solubilidad) o **sobresaturada** (por encima de la curva; es inestable).

## Expresiones de concentración

| Expresión | Definición | Unidad |
|---|---|---|
| %m/m | g st / 100 g sc | % |
| %m/V | g st / 100 mL sc | % |
| %V/V | mL st / 100 mL sc | % |
| ppm | partes por millón (≈ mg/kg o mg/L) | ppm |
| **Molaridad M** | n_st / **L de solución** | mol/L (M) |
| **Molalidad m** | n_st / **kg de solvente** | mol/kg (m) |
| Fracción molar x | n_st / n_total | adimensional |

La **densidad** permite pasar de masa a volumen de solución. Los moles salen de [[conceptos/mol-y-masa-molar]].

## Dilución y mezcla

- **Dilución** (agregar solvente): los moles de soluto no cambian, así que **M₁V₁ = M₂V₂**.
- **Mezcla** de dos soluciones del mismo soluto: **M₁V₁ + M₂V₂ = M₃V₃**, con V₃ ≈ V₁ + V₂ (volúmenes aditivos).

## Propiedades coligativas

Dependen de **cuántas** partículas de soluto hay, no de cuáles son:

| Propiedad | Fórmula |
|---|---|
| Descenso de la presión de vapor (Raoult) | p = x_sv·p°; Δp = −i·x_st·p° |
| Ascenso ebulloscópico | ΔT_eb = i·K_eb·m |
| Descenso crioscópico | ΔT_f = −i·K_c·m (agua: K_c = 1,86 °C/m) |
| Presión osmótica | π = i·(n/V)·R·T |

**Factor de Van't Hoff i**: moles de partículas por mol disuelto. Para no electrolitos (urea, azúcar), i = 1. Para electrolitos totalmente disociados: NaCl → Na⁺ + Cl⁻, i = 2; K₂SO₄, i = 3; MgSO₄, i = 2; FeCl₃, i = 4; CaCl₂, i = 3.

## Ejercicios de la guía (resueltos)

- **Ej. 1**: 24,0 g de soluto en 100 g de solvente, con densidad 1,20 g/cm³.
  - a) m_sc = 124 g, así que **19,4 % m/m**.
  - b) **194 g/kg** de solución.
  - c) V = 124/1,20 = 103,3 mL, así que **232 g/dm³**.
- **Ej. 3**: CaCl₂ 0,350 m (i = 3, efectivo 1,05 m) contra urea 0,700 m (i = 1, efectivo 0,70 m). El CaCl₂ tiene **mayor punto de ebullición** y **menor presión de vapor**. La urea tiene **mayor punto de congelación** y **menor presión osmótica**.
- **Ej. 9**: el HCl 39 % (densidad 1,60) es 1600·0,39/36,5 ≈ 17,1 M. Se plantea 0,937·1000 + 17,1·V = 1,00·(1000 + V), de donde **V ≈ 3,91 L**.
- **Ej. 22**: ΔT_f = 10 = 2·1,86·m, así que m = 2,69 mol/kg. En 0,250 kg son 0,672 mol × 58,5 g/mol ≈ **39,3 g de NaCl**. Es **posible**: la solubilidad permite ~89,8 g en 250 g de agua.

Estequiometría con soluciones: n = M·V ([[conceptos/estequiometria]]). Comparación con gases: π = (n/V)RT tiene la misma forma que PV = nRT ([[conceptos/gases-ideales]]).
