---
titulo: "Recursividad"
tipo: concepto
creado: 2026-06-30
actualizado: 2026-12-15
tags: [recursividad, funciones, algoritmia]
fuentes: ["[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]", "[[fuentes/programacion1-recursividad-thompson]]"]
---

# Recursividad

Una **función o procedimiento recursivo** es aquel que se llama a sí mismo, directa o indirectamente, durante su propia ejecución. Es una herramienta alternativa a la [[conceptos/estructura-iterativa|estructura iterativa]] para resolver problemas que se definen de forma natural en términos de versiones más simples de sí mismos.

## Recursión directa e indirecta
- **Directa**: una función `F` contiene una sentencia que invoca a `F` (los ejemplos de esta página).
- **Indirecta** (o **mutua**): `F` invoca a `G`, que a su vez invoca de nuevo a `F` — la cadena de llamadas vuelve al origen sin que ninguna función se llame literalmente a sí misma.

## Condiciones de un algoritmo recursivo correcto
1. **No hay recursión infinita**: cada llamada recursiva debe acercarse más a la condición de salida (de lo contrario, se agota la memoria de pila y el programa termina anormalmente).
2. **El caso base devuelve el valor correcto** directamente, sin recursión.
3. **Composición correcta**: si cada llamada recursiva individual devuelve un resultado correcto, el valor combinado que arma la función también debe ser correcto.

## Condición de terminación
Toda función recursiva necesita un **caso base** (condición de terminación) que detiene las llamadas; sin él, la recursión continúa indefinidamente (análogo al [[conceptos/estructura-iterativa|ciclo infinito]]) hasta agotar la memoria de pila.

## Caso base y caso recursivo (terminología)
En cada función recursiva se distinguen dos ramas: el **caso recursivo** (donde ocurre la llamada a sí misma; suele ejecutarse la mayoría de las veces) y el **caso base** (la salida no recursiva; suele ser único o limitado a pocas alternativas). Si el caso base nunca se alcanza — p. ej. invocar `factorial(-1)`, donde `n` nunca llega a `0` porque decrece indefinidamente — Python agota la pila de llamadas y lanza `RecursionError: maximum recursion depth exceeded`.

## El "teorema fundamental" de recursión/iteración
Formulado explícitamente: *"Todo problema que admite una solución iterativa admite también una solución recursiva, y viceversa"*. Es la misma idea que "recursión vs. iteración" más abajo, pero como garantía general: la elección entre ambas es una decisión de diseño, no una limitación del problema.

## Ventajas y desventajas
- **Ventajas**: elegancia y simplicidad — el código puede reflejar directamente la definición matemática o conceptual del problema (ver factorial, Fibonacci).
- **Desventajas**: lentitud y mayor consumo de memoria frente a la versión iterativa equivalente (cada llamada activa un nuevo marco en la pila).

## Recomendaciones prácticas
- El caso base **nunca** debe verificarse con `while` o `for` — mezclar recursión con iteración explícita para controlar la salida contradice la lógica recursiva.
- Las variables locales de una llamada recursiva tienen alcance acotado a esa llamada; para comunicar valores entre llamadas hay que usar **parámetros adicionales** (con valor por omisión) o el **valor de retorno**, no variables compartidas.

## Recursión vs. iteración
- Si un problema se puede resolver con igual facilidad de ambas formas, la solución **iterativa es preferible**: se ejecuta más rápido y usa menos memoria (no acumula llamadas en la pila).
- La recursión es preferible cuando simplifica notablemente la solución o el problema es naturalmente recursivo (p. ej. recorridos de árboles, algoritmos de "divide y vencerás").

## Mecanismo interno
Las llamadas recursivas se gestionan con una estructura de [[conceptos/pilas-y-colas|pila (stack)]]: cada llamada apila su dirección de retorno y su estado (variables locales); al alcanzar el caso base, se desapilan en orden inverso. Ver [[conceptos/funciones-programacion]] para el paso de parámetros y el ámbito de las variables locales involucradas.

## Subpáginas
- [[conceptos/recursividad-ejemplos-y-problemas]] — Factorial, Fibonacci, recursión sobre listas y problemas clásicos resueltos

Base matemática: la inducción ([[conceptos/induccion-matematica]]) demuestra propiedades de definiciones recursivas con el mismo esquema de caso base + paso.

## Referencias

- [[fuentes/joyanes-aguilar-fundamentos-de-programacion]]
- [[fuentes/introduccion-a-la-programacion-con-python-3]]
- [[fuentes/programacion1-recursividad-thompson]]
- [[conceptos/funciones-programacion]]
- [[conceptos/listas-python]]
- [[conceptos/estructura-iterativa]]
- [[conceptos/algoritmo]]
- [[conceptos/pilas-y-colas]]
- [[conceptos/torres-de-hanoi]]
- [[conceptos/algoritmos-busqueda]]
- [[conceptos/algoritmos-ordenamiento]]
- [[conceptos/graficos-de-tortuga]]
