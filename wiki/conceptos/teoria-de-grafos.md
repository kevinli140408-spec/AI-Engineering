---
titulo: "Teoría de grafos (Matemática Discreta)"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, grafos]
fuentes: ["[[fuentes/matematica-discreta-clase10]]"]
aliases: ["Teoría de grafos (Matemática Discreta)", "Dígrafo", "Grafos isomorfos", "Lema del apretón de manos"]
---

# Teoría de grafos (Matemática Discreta)

Visión matemática de los grafos ([[fuentes/matematica-discreta-clase10]]). La versión como estructura de datos de programación está en [[conceptos/grafos]]. Una [[conceptos/relaciones-binarias|relación binaria]] en un conjunto es un dígrafo.

## Grafo y dígrafo

- **Grafo** G = (V, A): cada arista tiene como extremos un par **no ordenado** de vértices, {v₁, v₂} = {v₂, v₁}.
- **Dígrafo**: cada arista es un par **ordenado** (vᵢ, vⱼ). Incide **negativamente** en vᵢ (sale) y **positivamente** en vⱼ (llega).

| Término | Significado |
|---|---|
| Vértices adyacentes | Hay al menos una arista entre ellos |
| Aristas adyacentes | Tienen un único extremo en común |
| Lados paralelos | Inciden en el mismo par de vértices (en dígrafos, "estrictamente paralelos" si además tienen el mismo sentido) |
| Lazo o bucle | Arista que incide en un único vértice |
| Grafo simple | Sin lazos ni aristas paralelas |

## Grados

- **g(v)**: cantidad de incidencias en v. **Un lazo cuenta 2.** Si g(v) = 0, v es un vértice aislado.
- **Lema del apretón de manos**: **Σ g(v) = 2·|A|**, porque cada arista aporta 2. La suma de grados siempre es par y la cantidad de vértices de grado impar también.
- Uso típico para decidir si un grafo existe:
  - 5 vértices de grado 3: la suma da 15, que es impar, así que es imposible.
  - 6 vértices de grado 3: posible.
  - Un grafo **simple** con grados 1, 2, 3, 4, 5, 5 en 6 vértices: la suma es 20, par, pero los dos vértices de grado 5 tendrían que conectarse con todos los demás, y entonces ningún vértice podría tener grado 1. Imposible.
- En dígrafos: **g⁺(v)** son las flechas que llegan y **g⁻(v)** las que salen. Total gᵀ = g⁺ + g⁻; neto gᴺ = g⁺ − g⁻. Se cumple **Σ g⁺ = Σ g⁻ = |A|**.

## Caminos

| Tipo | Definición |
|---|---|
| Camino | Sucesión alternada vértice–arista–vértice; la **longitud** es la cantidad de aristas. En dígrafos se respeta el sentido |
| Circuito | Camino cerrado (empieza y termina en el mismo vértice) |
| Camino simple | No repite vértices |
| Circuito simple | No repite vértices salvo el inicial y el final |
| Ciclo | Circuito simple de longitud > 2 en grafos (> 1 en dígrafos) |
| Camino euleriano | Pasa exactamente una vez por cada arista |

## Conexidad

- **Grafo conexo**: entre cualquier par de vértices distintos hay un camino. Si no, se parte en **componentes conexas**.
- **Dígrafo conexo**: es conexo pensado como grafo, ignorando el sentido. **Fuertemente conexo**: hay camino de u a v y de v a u para todo par.

## Representación matricial

| Matriz | Tamaño | Mᵢⱼ = 1 si… | Observaciones |
|---|---|---|---|
| Adyacencia (grafo) | n×n | hay una arista entre vᵢ y vⱼ | Simétrica; los lazos aparecen en la diagonal; un vértice aislado tiene su fila y su columna en 0 |
| Incidencia (grafo) | n×m | la arista aⱼ incide en vᵢ | Las columnas de lazos tienen un solo 1; las columnas iguales indican aristas paralelas |
| Adyacencia (dígrafo) | n×n | hay una arista de vᵢ a vⱼ | Puede no ser simétrica; no muestra aristas paralelas |

## Isomorfismo

G₁ y G₂ (simples) son **isomorfos** si existe una biyección f: V₁ → V₂ que conserva la adyacencia: v₁ y v₂ son adyacentes si y solo si f(v₁) y f(v₂) lo son.

**Invariantes**: cantidad de vértices, cantidad de aristas, grados de cada vértice, componentes conexas y longitud de los ciclos. Si un invariante difiere, los grafos **no son isomorfos**. Si todos coinciden, hay que construir f emparejando vértices del mismo grado.

Repaso: [[fuentes/artefacto-matematica-discreta-clases-6-12]].
