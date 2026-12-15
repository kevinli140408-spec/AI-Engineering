---
titulo: "Documentación de programas"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [programacion, ingenieria-de-software]
fuentes: ["[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]"]
aliases: ["Documentación de programas"]
---

# Documentación de programas

> Subpágina de [[conceptos/estilo-y-documentacion|Estilo de Programación y Documentación]].

## La documentación
Dos propósitos y audiencias distintas:
- **Documentación de usuario**: no técnica, explica cómo usar el software (también funciona como herramienta de marketing) — debe cubrir cómo arrancar el programa, archivos externos que usa, formato de mensajes de error, opciones de funcionamiento y ejemplos de salida.
- **Documentación del sistema (manual de mantenimiento)**: técnica, permite mantener el software durante todo su ciclo de vida — incluye especificaciones originales, diagramas de flujo de datos (DFD), diagramas entidad-relación (DER), diccionario de datos y diagramas de estructura.

La documentación del sistema se divide a su vez en:
- **Documentación interna**: contenida en el propio código como comentarios (cabecera del programa con autor/fecha/descripción, comentarios por módulo, comentarios en el cuerpo para partes complejas).
- **Documentación externa**: ajena al código fuente — especificación del programa, diagrama de estructura, formatos de datos y de pantallas, explicación de fórmulas complejas.

### Reglas de documentación
Un comentario de cabecera completo debe incluir: (1) descripción/propósito del programa; (2) autor y fecha; (3) descripción de entrada y salida; (4) cómo utilizar el programa; (5) hipótesis sobre los datos esperados; (6) descripción breve de algoritmos y estructuras de datos globales; (7) descripción de las variables importantes. Regla de oro: **documentar a medida que se progresa**, no como última etapa — y mantener siempre sincronizados comentario y código tras cualquier cambio.

## Un programa vs. una sesión interactiva
Un **programa** (o *script*) es el contenido de un fichero de texto (extensión `.py`) con una secuencia de sentencias que se ejecutan una tras otra de una sola vez, a diferencia de la sesión interactiva del intérprete, donde cada expresión se evalúa y muestra inmediatamente ([[fuentes/introduccion-a-la-programacion-con-python-3]]). Dentro de un fichero, mostrar un valor por pantalla requiere una llamada explícita a `print()` — a diferencia del modo interactivo, donde el resultado de cada expresión se imprime automáticamente. `print()` admite el parámetro `end=` para reemplazar el salto de línea por defecto (p. ej. `print(x, end=' ')`).

## Referencias
- [[fuentes/joyanes-aguilar-fundamentos-de-programacion]]
- [[fuentes/introduccion-a-la-programacion-con-python-3]]
- [[conceptos/principios-diseno-software]]
- [[conceptos/ciclo-de-vida-del-software]]
- [[conceptos/depuracion-y-pruebas]]
- [[conceptos/algoritmo]]
- [[conceptos/graficos-de-tortuga]]
