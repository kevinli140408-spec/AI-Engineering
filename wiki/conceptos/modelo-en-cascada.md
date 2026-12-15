---
titulo: "Modelo en cascada"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [ingenieria-de-software, uml]
fuentes: ["[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/teoria-sistemas-clase6-uade]]"]
---

# Modelo en cascada

> Subpágina de [[conceptos/ciclo-de-vida-del-software|Ciclo de Vida del Software]].

## Modelo en cascada
Modelo tradicional y más simple: ejecuta las actividades de forma secuencial, la salida de una etapa es la entrada de la siguiente.

1. **Análisis** — se subdivide en *análisis de requisitos* (definir qué debe hacer el sistema mediante un documento de especificaciones: entradas, salidas, casos especiales, mensajes de error) y *análisis* propiamente dicho (entradas/salidas e interacción con el usuario). Un prototipo simple del sistema suele ayudar a validar la especificación con el usuario antes de invertir en la implementación completa.
2. **Diseño** — determina *cómo* construir lo que el análisis definió: arquitectura del sistema (componentes, interfaces, relaciones — **diseño arquitectónico**) y luego algoritmos/estructuras de datos concretos de cada módulo (**diseño detallado**), usando precondiciones/postcondiciones para especificar cada módulo. Puede abordarse con diseño descendente (orientado a procesos) o diseño orientado a objetos (identifica primero los objetos y sus interacciones) — ver [[conceptos/principios-diseno-software]].
3. **Implementación (construcción)** — traduce el diseño a código en un lenguaje concreto.
4. **Pruebas (testing)** — comprueba que el sistema cumple los requisitos — ver [[conceptos/depuracion-y-pruebas]].
5. **Instalación (despliegue)** — entrega e instalación en el cliente.
6. **Mantenimiento** — corrección de fallos (*correctivo*) y adaptación a cambios del entorno (*adaptativo*).

Pressman y Sommerville nombran las etapas de forma distinta (p. ej. Pressman: Requisitos/Planeación/Modelado/Construcción/Despliegue; Sommerville: Ingeniería de sistemas/Análisis de requisitos/Diseño/Construcción/Instalación), pero el resultado es equivalente.

### Críticas al modelo en cascada
- Los proyectos reales rara vez son puramente secuenciales: las fases se solapan y hay que repetir actividades.
- Las iteraciones son casi inevitables: deficiencias del análisis de requisitos suelen aparecer recién en diseño, construcción o pruebas.
- Los requisitos cambian con el tiempo, y el modelo no da respuesta fácil a esos cambios ni a innovaciones tecnológicas.

Por esto el ciclo de vida real es **iterativo**, con bucles de realimentación entre etapas. Alternativas propuestas: prototipado, modelo iterativo e incremental, DRA (desarrollo rápido de aplicaciones), modelo en espiral, y el **Proceso Unificado**.

## Referencias
- [[fuentes/joyanes-aguilar-fundamentos-de-programacion]]
- [[fuentes/teoria-sistemas-clase6-uade]]
- [[conceptos/metodologia-de-la-programacion]]
- [[conceptos/uml]]
- [[conceptos/principios-diseno-software]]
- [[conceptos/depuracion-y-pruebas]]
- [[conceptos/proceso-proyecto-modelo]]
- [[conceptos/metodologias-desarrollo-software]]
