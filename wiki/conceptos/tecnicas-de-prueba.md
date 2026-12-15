---
titulo: "Técnicas y datos de prueba"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [depuracion, pruebas]
fuentes: ["[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]"]
aliases: ["Técnicas y datos de prueba"]
---

# Técnicas y datos de prueba

> Subpágina de [[conceptos/depuracion-y-pruebas|Depuración y Pruebas (Testing)]].

## Filosofía y selección de datos de prueba
Principios: suponer que el programa tiene errores hasta probar lo contrario; ningún test aislado prueba ausencia de errores; empezar las pruebas antes de terminar de codificar; cambiar solo una cosa a la vez. Buenos datos de prueba deben (1) tener una salida correcta conocida de antemano y (2) incluir las entradas con mayor probabilidad de producir errores — en particular **valores extremos o límite** (los bordes de un rango válido, p. ej. 0 y 23 para una hora del día) y asegurar que cada línea de código, y cada rama que a veces se salta por completo, se ejecute al menos una vez en algún caso de prueba.

## Técnicas de prueba
- **Prueba de ruta básica**: un conjunto de datos que garantiza que cada sentencia se ejecuta al menos una vez (apoyada en [[conceptos/teoria-de-grafos|teoría de grafos]]).
- **Caja negra**: prueba desde la interfaz/el punto de vista del usuario, sin conocer la implementación — verifica que el software cumple su función correctamente.
- **Caja blanca**: conoce la implementación y prueba las rutas lógicas internas con casos que cubren condiciones y bucles específicos.
- **Niveles de prueba**: de módulo/clase (caja blanca, por quien lo implementó), de integración (caja negra, interacción entre módulos), de aplicación (por quien hizo el análisis) y **beta** (versión preliminar entregada a usuarios expertos antes del lanzamiento final).
- **Principio de Pareto**: el 80% de los errores suele concentrarse en el 20% de los módulos — conviene identificarlos y probarlos con más profundidad que al resto.
- Reglas de Davis: toda prueba debe ser rastreable a un requisito del cliente; se planean con anticipación; progresan de lo pequeño a lo grande; la prueba exhaustiva no es posible.

## Verificación formal
Método complementario a las pruebas: usa reglas matemáticas para demostrar que un algoritmo cumple su especificación, partiendo de las **precondiciones** (como axiomas) y mostrando que los pasos conducen a las **postcondiciones**. Funciona bien en programas pequeños pero es muy compleja en programas grandes — desarrollo completo en [[conceptos/verificacion-formal]].

## Referencias
- [[fuentes/joyanes-aguilar-fundamentos-de-programacion]]
- [[fuentes/introduccion-a-la-programacion-con-python-3]]
- [[conceptos/algoritmo]]
- [[conceptos/principios-diseno-software]]
- [[conceptos/estilo-y-documentacion]]
- [[conceptos/ciclo-de-vida-del-software]]
- [[conceptos/verificacion-formal]]
- [[conceptos/manejo-de-excepciones]]
