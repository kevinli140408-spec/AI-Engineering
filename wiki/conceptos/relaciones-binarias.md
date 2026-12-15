---
titulo: "Relaciones binarias (producto cartesiano, dominio, inversa, propiedades)"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, relaciones, conjuntos]
fuentes: ["[[fuentes/matematica-discreta-clase7-8]]"]
aliases: ["Relaciones binarias (producto cartesiano, dominio, inversa, propiedades)", "Producto cartesiano", "Relación binaria"]
---

# Relaciones binarias

Unidad 5 de Matemática Discreta ([[fuentes/matematica-discreta-clase7-8]]). No confundir con las [[conceptos/relaciones-logicas]] entre fórmulas ni con las [[conceptos/relaciones-entre-clases]] de la POO.

## Producto cartesiano y relación

- **A × B = {(x, y) / x ∈ A ∧ y ∈ B}**: todos los pares ordenados. #(A×B) = #A·#B, y A×B ≠ B×A.
- Una **relación** R: A → B es cualquier subconjunto R ⊆ A×B. A es el conjunto de **salida** y B el de **llegada**. (x, y) ∈ R se escribe también **xRy**.
- **Conjunto gráfico**: los pares de R por extensión. Ejemplo con A = {1,2,3}, B = {4,6} y R = {(x,y) / y = 2x}: R = {(2,4),(3,6)}.
- **Dominio**: Dom(R) = {x ∈ A / ∃y (x,y) ∈ R} ⊆ A. **Imagen**: Im(R) = {y ∈ B / ∃x (x,y) ∈ R} ⊆ B.
- **Relación inversa**: R⁻¹ = {(y,x) / (x,y) ∈ R} ⊆ B×A, con Dom(R⁻¹) = Im(R) e Im(R⁻¹) = Dom(R).

## Representaciones (conjuntos finitos)

| Forma | Cómo |
|---|---|
| Diagrama de Venn | Flechas de cada x a sus y; en R ⊆ A², flechas dentro de un solo conjunto y bucles en (x,x) |
| Matriz booleana | Filas A, columnas B; 1 si el par está en R |
| Gráfico cartesiano | Un punto por par |

Una relación en un conjunto es un **grafo dirigido**: la matriz booleana es su matriz de adyacencia ([[conceptos/grafos]]).

## Propiedades de R ⊆ A²

| Propiedad | Definición | En el diagrama |
|---|---|---|
| **Reflexiva** | ∀x ∈ A: (x,x) ∈ R | Bucle en cada elemento; diagonal de 1 en la matriz |
| **Simétrica** | (x,y) ∈ R → (y,x) ∈ R | Toda flecha tiene su vuelta; matriz simétrica |
| **Antisimétrica** | (x,y) ∈ R ∧ (y,x) ∈ R → x = y | Ninguna flecha de ida y vuelta entre elementos distintos |
| **Transitiva** | (x,y) ∈ R ∧ (y,z) ∈ R → (x,z) ∈ R | Todo "camino de dos pasos" tiene su atajo |

- **Para probar** una propiedad sobre un conjunto infinito (ℤ, ℝ), se toma x, y, z genéricos y se usa la definición. Ejemplo: si x − y = 5q e y − z = 5t, entonces x − z = 5(q + t).
- **Para refutar** alcanza un contraejemplo ([[conceptos/validez]]): en x + y = 1 sobre ℝ, (1,0) y (0,1) están en S pero (1,1) no, así que no es transitiva.
- Simétrica y antisimétrica **no son opuestas**: una relación puede no ser ninguna de las dos, o ser ambas (por ejemplo, la identidad).
- Una propiedad cuya hipótesis nunca se cumple vale **por vacuidad**: {(1,2),(3,2)} es antisimétrica y transitiva.

Combinaciones de propiedades: [[conceptos/relaciones-de-equivalencia-y-orden]].
