---
titulo: "Artefacto: Libro de texto de redstone de Minecraft (我的世界红石教科书)"
tipo: fuente
creado: 2026-12-15
actualizado: 2026-12-15
tags: [artefacto-claude, minecraft, redstone, compuertas-logicas]
aliases: ["Artefacto: Libro de texto de redstone de Minecraft (我的世界红石教科书)"]
---

# Artefacto: Libro de texto de redstone de Minecraft

> **Origen**: documento de [[entidades/claude-artifacts|Claude Artifacts]] titulado 我的世界红石教科书, escrito en chino, fechado 2026-10-16 (última edición 2026-10-16). [Abrir en claude.ai](https://claude.ai/artifact/PkjJovPXsrrSbVe6rgPhDL) — el enlace solo funciona para el dueño.

Manual de los circuitos de redstone de Minecraft Java 26.3 (con Fabric). La redstone transmite, retarda y almacena información con una intensidad de señal de 0 a 15. Es el único artefacto ajeno a la facultad, pero aplica a un juego la misma lógica digital que se estudia en Arquitectura de Computadoras.

## Capítulos

1. **Fundamentos**: la señal pierde 1 por bloque (máximo 15 bloques), carga fuerte vs. débil, tres reglas básicas.
2. **Fuentes de señal**: palanca, botones, placas de presión, sensor de luz solar, bloque de redstone. 1 tick de redstone = 0,1 s.
3. **Componentes centrales**: repetidor (retardo de 1-4 ticks, bloqueo), comparador (modos comparación y resta, lectura de contenedores), pistones, observador, dispensador.
4. **Compuertas lógicas**: NOT con antorcha y OR uniendo cables, el resto combinando ambas; tabla de verdad de OR, NOR, AND, NAND y XOR.
5. **Pulsos y relojes**: alargar y acortar pulsos, detección de flanco, relojes de antorchas, repetidores, tolvas y observadores.
6. **Memoria**: latch RS (dos NOR cruzadas), flip-flop T, latch de repetidor, memoria con comparador.
7. **Mecanismos clásicos**: puerta de pistones oculta, granja automática de caña, clasificador de ítems, máquina voladora.
8. **Particularidades de Java y depuración**: cuasi-conectividad, comportamiento según la posición, antorchas quemadas, orden de actualización; los mods Carpet y Alternate Current cambian el orden de actualización. Lista de 8 pasos para depurar.

Cierra con 6 ejercicios prácticos para hacer en modo creativo.

## Relación con el wiki

- Las compuertas y la tabla de verdad son las de [[conceptos/compuertas-logicas]] y [[conceptos/tabla-de-verdad]].
- El latch RS y el flip-flop T son memoria secuencial, el mismo principio que la celda [[conceptos/sram-y-dram|SRAM]].
