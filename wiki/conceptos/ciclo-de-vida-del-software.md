---
titulo: "Ciclo de Vida del Software"
tipo: concepto
creado: 2026-07-01
actualizado: 2026-12-15
tags: [ingenieria-de-software, uml]
fuentes: ["[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/teoria-sistemas-clase6-uade]]"]
---

# Ciclo de Vida del Software

Secuencia de etapas por las que pasa un producto de software desde su concepción hasta su retirada de uso. Es el marco formal de la **ingeniería del software** (programación a gran escala, con equipos y proyectos de más de 100.000 líneas de código), a diferencia de la programación a pequeña escala que resuelve [[conceptos/metodologia-de-la-programacion|el proceso de resolución de un problema]] individual.

## Modelos de desarrollo (según el curso de Teoría de Sistemas)

El curso de Teoría de Sistemas de [[entidades/uade]] agrupa las alternativas al modelo en cascada puro en cuatro grandes familias: **modelo cascada**, **modelo evolutivo**, **modelo espiral** y **modelo incremental** — coincidiendo con las críticas y alternativas ya descriptas arriba, pero enmarcándolas explícitamente como aplicación de la [[conceptos/proceso-proyecto-modelo|distinción entre proceso, proyecto y modelo]] a la ingeniería de software. La elección entre ellos se vincula directamente con qué [[conceptos/metodologias-desarrollo-software|metodología de gestión]] (tradicional o ágil) se adopte para el proyecto.

## El Proceso Unificado (PU / USDP)
Basado en los trabajos de [[entidades/tres-amigos-uml|Jacobson, Booch y Rumbaugh]] (creadores de [[conceptos/uml|UML]]), enfatiza el desarrollo **iterativo e incremental**. Organiza el trabajo en **fases** (eje horizontal) y **flujos de trabajo** —análisis, diseño, implementación, pruebas— (eje vertical), donde cada iteración es una mini-cascada:

- **Incepción**: determina el ámbito y propósito del proyecto (mayor esfuerzo en requisitos).
- **Elaboración**: captura de requisitos y estructura del sistema (comienza diseño e implementación).
- **Construcción**: objetivo principal es construir el software (mayor esfuerzo en diseño/implementación).
- **Transición**: instalación y despliegue del producto.

Las pruebas se realizan en todas las fases salvo la incepción, con mayor peso en construcción y transición.

## Roles: cliente, desarrollador y usuario
- **Cliente**: individuo u organización que encarga el producto.
- **Desarrolladores**: equipo responsable de construirlo (desde requisitos o solo implementación).
- **Usuario**: quien finalmente usa el producto (puede coincidir con el cliente).

Si cliente y desarrolladores pertenecen a la misma organización, se habla de **software interno**; si son independientes, de **software por contrato**. En software comercial masivo (procesadores de texto, hojas de cálculo), el fabricante recupera el costo de desarrollo vendiendo grandes volúmenes de copias.

## Iteración, evolución y obsolescencia
Las etapas del ciclo de vida forman un bucle, no una lista lineal: el mantenimiento suele obligar a revisar especificaciones ya cerradas. La **documentación** actúa como núcleo que atraviesa todas las etapas (no es una etapa aislada). Con el tiempo, todo software tiende a la **obsolescencia**: llega un punto en que resulta más eficiente reescribirlo que seguir modificándolo, aunque mientras sea razonable modificarlo se prefiere esa vía por el alto costo de capital invertido.

## Subpáginas
- [[conceptos/modelo-en-cascada]] — Fases del modelo en cascada del ciclo de vida del software

## Referencias
- [[fuentes/joyanes-aguilar-fundamentos-de-programacion]]
- [[fuentes/teoria-sistemas-clase6-uade]]
- [[conceptos/metodologia-de-la-programacion]]
- [[conceptos/uml]]
- [[conceptos/principios-diseno-software]]
- [[conceptos/depuracion-y-pruebas]]
- [[conceptos/proceso-proyecto-modelo]]
- [[conceptos/metodologias-desarrollo-software]]
