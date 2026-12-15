---
titulo: "Joyanes Aguilar — Capítulos 14-16: recursividad, TAD y clases"
tipo: fuente
creado: 2026-12-15
actualizado: 2026-12-15
tags: [programacion, algoritmia, estructuras-de-datos, libro-de-texto, uade]
aliases: ["Joyanes Aguilar — Capítulos 14-16: recursividad, TAD y clases"]
---

# Joyanes Aguilar — Capítulos 14-16: recursividad, TAD y clases

> Parte del resumen de [[fuentes/joyanes-aguilar-fundamentos-de-programacion|Fundamentos de Programación (Joyanes Aguilar)]].

## Capítulo 14 — Recursividad
Capítulo dedicado enteramente a profundizar el tema introducido brevemente en el Cap. 6. Cubre recursión directa vs. indirecta/mutua, las 3 condiciones formales de un algoritmo recursivo correcto (no recursión infinita, caso base correcto, composición correcta), la comparación detallada recursión-vs-iteración (trade-offs de tiempo/memoria vs. claridad), recursión infinita y sus 3 requisitos para terminación normal, y una serie de problemas clásicos resueltos recursivamente: Torres de Hanoi, búsqueda binaria recursiva, y las implementaciones recursivas de quicksort y mergesort (con su función auxiliar de mezcla). Incluye 7 ejercicios y 5 problemas propuestos.

Página generada: [[conceptos/torres-de-hanoi]] (nueva — problema clásico de recursión "divide y vencerás"). Página ampliada significativamente: [[conceptos/recursividad]] (recursión directa/indirecta, condiciones de corrección, problemas clásicos). Páginas actualizadas con enlace cruzado: [[conceptos/algoritmos-busqueda]] (búsqueda binaria recursiva), [[conceptos/algoritmos-ordenamiento]] (mergesort recursivo, enlace a Torres de Hanoi).

## Capítulo 15 — Tipos abstractos de datos, objetos y modelado con UML 2.1
Formaliza y profundiza la introducción a POO ya hecha en el Cap. 2. Cubre las limitaciones de la programación estructurada (acceso global a datos, mal modelado de entidades del mundo real) como motivación; el **Tipo Abstracto de Dato (TAD)** como concepto formal del que la **clase** es la materialización en POO; el proceso de modelado de objetos en 4 pasos (identificar objetos → agrupar en clases → identificar atributos/operaciones → identificar relaciones); estado/comportamiento/identidad de un objeto; un desarrollo mucho más profundo de las 5 propiedades fundamentales (abstracción, encapsulamiento, ocultación de datos, herencia, polimorfismo) con analogías extendidas (control remoto, lavadora, jerarquías animal/vehículo) y la noción de ligadura dinámica; y **UML** como lenguaje de modelado: definición formal (sintaxis/semántica/pragmática), las dos categorías de diagramas (estructurales y de comportamiento), su propósito (gestionar la complejidad del diseño), su historia completa (OMT/Booch/OOSE → "los tres amigos" en Rational → UML 1.0 en 1997 → estandarización OMG → UML 2.0 en 2004 → UML 2.1.1 en 2007) y una mención a MDA como dirección futura. Incluye también una tabla comparativa de terminología OO entre 7 lenguajes. Incluye 11 ejercicios propuestos (identificación y diseño de objetos/clases), no volcados a páginas propias.

Página ampliada significativamente: [[conceptos/programacion-orientada-a-objetos]] (TAD formal, identificación de objetos en 4 pasos, propiedades con analogías extendidas, ligadura dinámica). Página generada: [[conceptos/uml]] (nueva — definición, tipos de diagramas, historia, MDA).

## Capítulo 16 — Diseño de clases y objetos: representaciones gráficas en UML
Desarrolla en profundidad la notación gráfica de UML que el Cap. 15 había dejado anunciada. Cubre la **representación de objetos** (rectángulo con nombre subrayado, instancias con nombre/anónimas, atributos con sintaxis `nombre: tipo = valor_por_defecto`, instancias múltiples), la definición de Booch de objeto como estado+comportamiento+identidad, los 5 tipos de mensaje (constructores, destructores, selectores, modificadores, iteradores), responsabilidad y restricciones formalizables con OCL; la **representación de clases** (rectángulo de 3 compartimentos, convenciones de nombre, reglas de visibilidad `+`/`#`/`-` con su tabla de acceso, sintaxis de declaración de clase en pseudocódigo UPSAM equivalente a C++/Java/C#); la **declaración de objetos** (operador `nuevo`/`new`, operador punto, especificadores de acceso público/privado/protegido con su tabla completa de alcance); y la mecánica de **constructores** (mismo nombre que la clase, sin retorno, constructor por defecto, sobrecarga), **destructores** (único por clase, `~`/`destructor`, contraste C++ manual con `delete` vs. recolección de basura automática en Java/C# y el método `finalize()`), **implementación en C++** (archivos de cabecera `.h`, clases compuestas) y **recolección de basura**. Incluye comparaciones de código en pseudocódigo, C++, Java, C# y Turbo Pascal (EJEMPLO 16.3: clase `Fecha` con validación, en 4 lenguajes). 15 ejercicios propuestos, no volcados a páginas propias.

Páginas generadas: [[conceptos/uml-diagrama-de-clases]] (nueva — notación de objetos/clases, visibilidad, declaración, OCL), [[conceptos/constructores-destructores]] (nueva — constructores, destructores, recolección de basura, clases compuestas). Página actualizada con enlaces cruzados: [[conceptos/programacion-orientada-a-objetos]] (secciones de modelado UML y ciclo de vida del objeto), [[conceptos/uml]] (enlace al nuevo desarrollo del diagrama de clases).
