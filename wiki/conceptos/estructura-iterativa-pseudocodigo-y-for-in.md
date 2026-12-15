---
titulo: "Estructura iterativa: pseudocódigo y for…in"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [estructuras-de-control, python]
fuentes: ["[[fuentes/control-flujo-ciclos-mm]]", "[[fuentes/guia-estudio-algoritmia-mm]]", "[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]"]
aliases: ["Estructura iterativa: pseudocódigo y for…in"]
---

# Estructura iterativa: pseudocódigo y for…in

> Subpágina de [[conceptos/estructura-iterativa|Estructura de Control Iterativa]].

## Variantes en pseudocódigo algorítmico (Joyanes Aguilar)

Joyanes formaliza **cuatro** estructuras repetitivas, dos controladas por entrada (*pretest*) y dos por salida (*posttest*):

| Estructura | Control | Evaluación de condición | Se ejecuta al menos 1 vez | Equivalente Python |
|---|---|---|---|---|
| `mientras...fin_mientras` | Pretest | Antes de cada iteración | No | `while` |
| `hacer...mientras` (do-while) | Posttest | Al final, continúa si es **verdadera** | Sí | No tiene nativo — se simula con `while True:` + `if cond: break` |
| `repetir...hasta_que` | Posttest | Al final, continúa si es **falsa** (sale cuando se vuelve verdadera) | Sí | No tiene nativo — misma simulación, condición invertida |
| `desde...fin_desde` (`para`) | Pretest, conteo fijo | Variable de control con `desde v ← vi hasta vf [inc/dec p]` | Depende del rango | `for ... in range(...)` |

Nótese la diferencia sutil entre `hacer-mientras` y `repetir-hasta_que`: ambos ejecutan el cuerpo al menos una vez (post-test), pero **el primero continúa mientras la condición es verdadera** y **el segundo continúa mientras es falsa** (termina cuando se cumple).

### Sentencias de salto dentro de un bucle
- **`interrumpir`** (equivalente a `break`): fuerza la salida inmediata del bucle, sin esperar a que la condición se evalúe.
- **`continuar`** (equivalente a `continue`): salta el resto del cuerpo y pasa a la siguiente iteración.
- Nota de contraste: la página ya documentaba que la cátedra de Algoritmia/UADE no usa `break` en sus ejercicios (ver "Banderas" arriba) — eso es una **restricción pedagógica del curso**, no una ausencia del lenguaje: Python sí implementa `break`/`continue` de forma nativa, igual que la mayoría de los lenguajes estructurados que describe Joyanes.

### Métodos de terminación de un bucle controlado por datos leídos
1. Preguntar antes de cada iteración si hay que continuar.
2. Usar una lista encabezada por su tamaño (se lee primero cuántos elementos vienen).
3. Usar un **valor centinela** (un dato que no es válido como entrada real, p. ej. `-1` o `'***'`) que marca el final.
4. Detectar el agotamiento de los datos de entrada (fin de archivo).

### Bucles anidados
Un bucle dentro de otro (`para` dentro de `repetir`, `para` dentro de `para`, etc.) — el bucle interno completa **todas** sus iteraciones por cada iteración del externo. Caso típico: tablas de multiplicar o matrices con doble índice (`i`, `j`).

## `for...in` sobre cualquier secuencia (no solo `range`)
El `for...in` de Python recorre cualquier serie de valores, no solo rangos numéricos: `for nombre in ['Ana', 'Luis', 'Eva']:` asigna a `nombre` cada elemento de la lista en cada iteración ([[fuentes/introduccion-a-la-programacion-con-python-3]]). `range(inicio, fin, paso)` es solo el caso más común: genera un objeto "perezoso" (no una lista materializada) con los enteros de `inicio` a `fin` **sin incluir `fin`**, opcionalmente con `paso` (que puede ser negativo, para recorrer en orden descendente).

### El "error Obi-Wan" (off-by-one)
Equivocarse en un extremo de un rango — iterar una vez de más o de menos — es tan frecuente al programar que tiene nombre propio: **error Obi-Wan** ("off by one", que suena parecido a "Obi Wan" Kenobi). `range(a, b)` produce exactamente `b - a` elementos porque `b` queda excluido; olvidar ese detalle es la causa más común de este tipo de error.

## Referencias

- [[fuentes/control-flujo-ciclos-mm]]
- [[fuentes/guia-estudio-algoritmia-mm]]
- [[fuentes/joyanes-aguilar-fundamentos-de-programacion]]
- [[fuentes/introduccion-a-la-programacion-con-python-3]]
- [[conceptos/estructura-condicional]]
- [[conceptos/listas-python]]
