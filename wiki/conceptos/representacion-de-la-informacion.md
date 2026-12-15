---
titulo: "Representación de la Información"
tipo: concepto
creado: 2026-06-30
actualizado: 2026-12-15
tags: [sistemas-de-numeracion, representacion]
fuentes: ["[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]", "[[fuentes/arquitectura-computadoras-clase3-uade]]", "[[fuentes/arquitectura-computadoras-clase4-uade]]"]
aliases: ["Representación de la Información", "ASCII", "Unicode", "UTF-8"]
---

# Representación de la Información

Las computadoras solo entienden información descompuesta en **bits** (dígitos binarios: 0 o 1). Toda forma de información — texto, números, imágenes, sonido — se codifica como patrones de bits. Ver también [[conceptos/organizacion-de-computadoras]].

## Sistemas de numeración
| Sistema | Base | Dígitos |
|---|---|---|
| Decimal | 10 | 0-9 |
| Binario | 2 | 0, 1 |
| Octal | 8 | 0-7 |
| Hexadecimal | 16 | 0-9, A-F |

Ejemplo: 54 en decimal equivale a `00110110` en binario. Desarrollo completo de algoritmos de conversión entre bases, aritmética binaria y unidades (bit/nibble/byte/palabra) en [[conceptos/sistemas-de-numeracion]].

## Codificación de caracteres
- **ASCII** (American Standard Code for Information Interchange): 7 bits → 128 caracteres; ampliado a 8 bits → 256. El más usado históricamente.
- **Unicode**: estándar de *code points* que indexa todos los caracteres posibles (idiomas, emoji), mantenido por el UTC (Unicode Technical Committee); llamado a reemplazar a ASCII y a otros códigos regionales como Latin-1. **UTF-8** es su codificación más usada: 1 a 4 bytes por carácter, compatible con ASCII ([[fuentes/arquitectura-computadoras-clase4-uade]]).
- **EBCDIC**: código de 8 bits, pionero de IBM, hoy en desuso.

> Las tablas completas de códigos ASCII (incluidos códigos de control y de teclado) están en el Apéndice C del libro — son datos de referencia (lookup), no contenido conceptual, por lo que no se vuelcan a una página propia del wiki.

## Representación de imágenes y sonido
- **Imágenes**: mapas de bits (píxeles; formatos BMP/JPEG/GIF) o mapas de vectores (líneas, polígonos con atributos).
- **Sonido**: muestreo y digitalización de la señal analógica (p. ej. CD de audio: 44.000 muestras/segundo, 16 bits por muestra).

## Subpáginas
- [[conceptos/representacion-de-datos-numericos]] — Enteros, reales y formatos numéricos en memoria

## Referencias
- [[fuentes/joyanes-aguilar-fundamentos-de-programacion]]
- [[fuentes/introduccion-a-la-programacion-con-python-3]]
- [[fuentes/arquitectura-computadoras-clase3-uade]]
- [[conceptos/variable-programacion]]
- [[conceptos/organizacion-de-computadoras]]
- [[conceptos/sistemas-de-numeracion]]
