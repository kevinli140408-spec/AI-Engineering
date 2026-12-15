---
titulo: "Matemática Discreta — Clase 10: Grafos, caminos, conexidad e isomorfismo"
tipo: fuente
creado: 2026-12-15
actualizado: 2026-12-15
tags: [matematica-discreta, grafos, apunte]
aliases: ["Matemática Discreta — Clase 10: Grafos, caminos, conexidad e isomorfismo"]
---

# Matemática Discreta — Clase 10: Grafos, caminos, conexidad e isomorfismo

> **Origen**: `Clase 10.pdf` (10 páginas, escaneo con CamScanner). El encabezado impreso dice "Clase 12" (numeración de la cátedra); corresponde al TP 7, ejercicios 1 a 14. Archivado en `raw/assets/Matemática Discreta/`.

## Contenido

- **Grafo y dígrafo**: V vértices, A aristas; en el grafo cada arista es un par no ordenado, en el dígrafo un par ordenado (incidencia positiva y negativa).
- **Definiciones**, con ejemplos en grafo y dígrafo: vértices y aristas adyacentes, lados paralelos (y estrictamente paralelos en dígrafos), lazo o bucle, grafo simple.
- **Grado** g(v), con el lazo contado como 2 y el vértice aislado con g = 0. **Lema del apretón de manos**: Σ g(v) = 2·|A|, así que la suma es siempre par. Ejercicio tipo examen: no existe un grafo de 5 vértices de grado 3, porque 15 es impar.
- **Grados en dígrafos**: g⁺ (entrada), g⁻ (salida), total g⁺ + g⁻ y neto g⁺ − g⁻. Σg⁺ = Σg⁻ = |A|.
- **Caminos**: camino, circuito, camino simple, circuito simple, camino euleriano; ciclo (nota a mano).
- **Conexidad**: grafo conexo y componentes conexas; dígrafo conexo y fuertemente conexo.
- **Representación matricial**: matriz de adyacencia (n×n) y de incidencia (n×m) en grafos; matriz de adyacencia en dígrafos, que puede no ser simétrica.
- **Isomorfismo** de grafos simples e invariantes. Hay dos ejercicios: uno isomorfo, con la asignación de vértices, y otro que no lo es porque sus ciclos tienen longitudes distintas (5 vs. 3).

Ver [[conceptos/teoria-de-grafos]].

> **Errata en el apunte**: en el ejercicio de grados del primer dígrafo, la columna del grado total gᵀ completada a mano tiene tres valores mal: v₂ = 3, v₃ = 4 y v₄ = 2, no 2, 2 y 1. La suma correcta es 16 = 2·8 aristas, como indica la cuenta tachada al pie. Los grados de entrada, de salida y netos están bien, igual que las matrices del ejercicio 4 y los grados del grafo.
