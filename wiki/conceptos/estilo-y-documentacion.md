---
titulo: "Estilo de Programación y Documentación"
tipo: concepto
creado: 2026-07-01
actualizado: 2026-12-15
tags: [programacion, ingenieria-de-software]
fuentes: ["[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]"]
aliases: ["Estilo de Programación y Documentación"]
---

# Estilo de Programación y Documentación

Convenciones de escritura y documentación que hacen un programa legible y mantenible por personas distintas de quien lo escribió — complementan los [[conceptos/principios-diseno-software|principios de diseño de software]].

## Reglas de estilo de programación
1. **Modularizar** ampliamente el programa (uso extensivo de subprogramas).
2. **Evitar variables globales** en subprogramas — rompen el aislamiento de los módulos y provocan efectos laterales.
3. **Nombres significativos para identificadores**: sustantivos para datos (`Salario`), verbos para procedimientos (`LeerCaracter`), formas de "ser/estar" para funciones lógicas (`EsVacio`). Convención: identificadores propios en mayúsculas/minúsculas alternadas (`SalarioMes`), tipos definidos por el usuario en minúscula inicial, identificadores cortos (`i`, `j`, `k`) solo para variables locales muy acotadas (contadores de bucle).
4. **Definir constantes con nombre** (`constante Pi = 3.141592`) en vez de literales sueltos en el código.
5. **Evitar `goto`** — casi siempre viola el flujo de control ordenado (entrada única al módulo, salida única, condiciones de terminación claras) y dificulta verificar la corrección del programa.
6. **Uso adecuado de parámetros valor/variable**: parámetros valor cuando el subprograma no necesita devolver cambios (comunicación de un solo sentido); parámetros variable solo cuando el procedimiento debe devolver más de un valor.
7. **Funciones sin efectos laterales**: una función solo debe devolver un valor — no debe modificar variables globales ni usar parámetros variable; si se necesita eso, usar un procedimiento.
8. **Tratamiento de errores**: cada subprograma debe comprobar entradas/parámetros no válidos y decidir con claridad si resuelve el error él mismo o delega la decisión a quien lo llamó (p. ej. devolviendo un indicador lógico).
9. **Legibilidad**: buena elección de identificadores, sangrado (indentación) consistente de 3 a 5 espacios por nivel, alineación de palabras clave compuestas (`inicio`/`fin`), líneas en blanco que separen bloques lógicos.

## Ejemplo ilustrativo de legibilidad (Python)
El libro contrasta dos programas equivalentes que calculan área y perímetro de un rectángulo: uno con variables de una sola letra reutilizadas para propósitos distintos (`h`, `v`, `z`) y sin separación entre lectura/cálculo/impresión, y otro con identificadores descriptivos (`altura`, `anchura`, `área`, `perímetro`), líneas en blanco que separan las tres zonas del programa (entrada → proceso → salida) y mensajes informativos en cada `input()`/`print()`. La lección: nombrar bien y estructurar en zonas claras cuesta poco esfuerzo extra y paga dividendos cada vez que el código se vuelve a leer.

## Comentarios en Python
Empiezan con `#` y se extienden hasta el final de la línea; el intérprete los ignora por completo. Usos recomendados: cabecera del programa (nombre, propósito, autor, fecha), inicio de cada "zona" del programa indicando qué hace, y anotaciones puntuales al final de una línea compleja.

## Subpáginas
- [[conceptos/documentacion-de-programas]] — Documentación interna y externa; programa vs. sesión interactiva

## Referencias
- [[fuentes/joyanes-aguilar-fundamentos-de-programacion]]
- [[fuentes/introduccion-a-la-programacion-con-python-3]]
- [[conceptos/principios-diseno-software]]
- [[conceptos/ciclo-de-vida-del-software]]
- [[conceptos/depuracion-y-pruebas]]
- [[conceptos/algoritmo]]
- [[conceptos/graficos-de-tortuga]]
