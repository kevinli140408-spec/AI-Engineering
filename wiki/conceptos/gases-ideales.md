---
titulo: "Gases ideales (leyes, PV = nRT, Dalton)"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [quimica, estequiometria]
fuentes: ["[[fuentes/fundamentos-quimica-clase4-uade]]"]
aliases: ["Gases ideales (leyes, PV = nRT, Dalton)", "Ecuación de estado", "Ley de Dalton", "Presión parcial"]
---

# Gases ideales

Unidad 5 de Fundamentos de Química ([[fuentes/fundamentos-quimica-clase4-uade]]). Un **gas** no tiene forma ni volumen propios, es muy compresible, poco denso y con fuerzas intermoleculares débiles ([[conceptos/sistemas-materiales]]).

## Modelo de gas ideal

Supuestos: partículas **puntuales** (sin volumen), movimiento aleatorio con **choques elásticos** y **sin fuerzas intermoleculares**. Describe bien a los gases reales a **presiones bajas** (pocas partículas por volumen) y **temperaturas moderadas o altas** (mucha energía cinética).

Variables:
- **n**: moles ([[conceptos/mol-y-masa-molar]]);
- **P**: presión, producida por los choques contra las paredes;
- **V**: el volumen del recipiente;
- **T**: temperatura absoluta, en kelvin; mide la energía cinética de las partículas.

## Leyes

| Ley | Constante | Relación |
|---|---|---|
| Boyle | T, n | P₁V₁ = P₂V₂ (inversa) |
| Charles | P, n | V₁/T₁ = V₂/T₂ |
| Gay-Lussac | V, n | P₁/T₁ = P₂/T₂ |
| Combinada | n | P₁V₁/T₁ = P₂V₂/T₂ |
| **General** | — | **PV = nRT** |

**R** = 0,082 L·atm/(mol·K) = 8,314 J/(mol·K) = 1,987 cal/(mol·K). Hay que usar el valor de R que corresponde a las unidades de P y V.

**Derivadas**:
- volumen molar V/n = RT/P, que da **22,4 L/mol** en condiciones normales (0 °C, 1 atm);
- densidad ρ = m/V = **PM/RT**;
- densidad molar n/V = P/RT.

## Errores frecuentes

1. **T siempre en kelvin**: T(K) = T(°C) + 273,15.
2. **Presión manométrica vs. absoluta**: el manómetro mide por encima de la atmosférica. P_abs = P_man + 1 atm.
3. Convertir mL a L y g a mol antes de reemplazar.

## Mezclas: Ley de Dalton

En una mezcla ideal, cada gas ocupa **todo el volumen** como si estuviera solo:
- **P = Σ pᵢ**;
- **pᵢ·V = nᵢ·R·T**;
- **xᵢ = nᵢ/n** (fracción molar);
- **pᵢ = xᵢ·P**.

## Vapor y temperatura crítica

- **Temperatura crítica T_c**: la máxima a la que la sustancia puede existir como líquido.
- **Vapor**: gas por debajo de su T_c, que **se puede condensar comprimiendo** a temperatura constante. Por encima de T_c es un gas propiamente dicho.
- Ejemplos: el agua (T_c = 374 °C) a temperatura ambiente es vapor; el N₂ (T_c = −147 °C) es gas.

## Ejercicios de la guía (resueltos)

- **Neumático** (V constante): 1,60 → 2,00 atm manométrica, a 25 °C. En presión absoluta son 2,60 y 3,00 atm, así que T₂ = 298 K × 3,00/2,60 ≈ **344 K (≈ 71 °C)**. Si se usa la manométrica directamente, sale 373 K, que está mal.
- **Presiones parciales** (25,0 L a 30 °C): RT/V = 0,082·303/25 ≈ 0,994 atm/mol.
  - N₂: 25/28 = 0,893 mol, p ≈ 0,89 atm;
  - He: 10/4 = 2,5 mol, p ≈ 2,49 atm;
  - O₂: 4,6/32 = 0,144 mol, p ≈ 0,14 atm;
  - **P ≈ 3,52 atm**.
- **Nitrato de plomo (II)**: 2 Pb(NO₃)₂ → 2 PbO + 4 NO₂ + O₂.
  - Gas recogido: n = PV/RT = 1·0,293/(0,082·473) ≈ 7,55·10⁻³ mol, que son 5 moles de gas por cada 2 de sal.
  - Pb(NO₃)₂ = 7,55·10⁻³·2/5 = 3,02·10⁻³ mol × 331,2 g/mol ≈ **1,00 g**.
  - Combina gases con [[conceptos/estequiometria]].
