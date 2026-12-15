---
titulo: "Cadenas de Caracteres (Strings)"
tipo: concepto
creado: 2026-06-30
actualizado: 2026-12-15
tags: [cadenas, python]
fuentes: ["[[fuentes/cadenas-caracteres-mm]]", "[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]", "[[fuentes/programacion1-cadenas1-thompson]]", "[[fuentes/programacion1-cadenas2-thompson]]"]
aliases: ["Cadenas de Caracteres (Strings)", "Strings"]
---

# Cadenas de Caracteres (Strings)

Una cadena (`string`, tipo `str`) es una **secuencia de caracteres**. En Python es **case sensitive** (distingue mayúsculas de minúsculas) y se delimita con comillas simples o dobles.

```python
cad1 = "Lunes"
cad2 = 'Martes'
```

Python 3 usa codificación **UTF-8**, que admite caracteres regionales (`ñ`, vocales acentuadas) sin configuración adicional — a diferencia de Python 2, que usaba ASCII por defecto. Usar comillas distintas a las de apertura permite incluir el otro tipo sin escapar (`"Mc. Donald's"`); una cadena larga puede partirse en varias líneas de código con `\` al final de cada línea (sin que eso inserte un salto de línea en el resultado), a diferencia de las cadenas multilínea con `'''`/`"""` (que sí conservan los saltos de línea reales).

## Operadores

| Operador | Función |
|----------|---------|
| `+` | Concatenar (unir cadenas) |
| `*` | Replicar (`"*" * 10` → `**********`) |
| `in` | Buscar subcadena (`"te" in cad`) |
| `==` | Comparar igualdad |

Para concatenar un número a una cadena, primero debe convertirse: `"La edad es " + str(edad)`.

## Iteración
Una cadena es **iterable**: se puede recorrer carácter por carácter con `for letra in cad:`.

## Métodos comunes

| Método | Función |
|--------|---------|
| `.isalpha()` | ¿Solo letras? |
| `.isdigit()` | ¿Solo dígitos? |
| `.isalnum()` | ¿Letras o dígitos? |
| `.isupper()` / `.islower()` | ¿Mayúsculas / minúsculas? |
| `.upper()` / `.lower()` | Convierte a mayúsculas / minúsculas |
| `.capitalize()` | Mayúscula solo la primera letra de la primera palabra |
| `.title()` | Mayúscula la primera letra de cada palabra |
| `.center(ancho, relleno)` | Centra rellenando con un carácter |
| `.ljust(ancho, relleno)` / `.rjust(ancho, relleno)` | Justifica a izquierda/derecha |
| `.zfill(ancho)` | Rellena con ceros a la izquierda (`"3".zfill(5)` → `"00003"`) |
| `.lstrip([cad])` / `.rstrip([cad])` / `.strip([cad])` | Elimina los caracteres de `cad` (por defecto, espacios) al comienzo / al final / en ambos extremos |
| `.find(cad, ini, fin)` / `.rfind(...)` | Como `.index()`, pero devuelve `-1` en vez de lanzar error si no encuentra la subcadena (`rfind` busca desde el final) |

## Subpáginas
- [[conceptos/cadenas-formato-y-escape]] — f-strings, format, secuencias de escape y conversión cadena ↔ lista
- [[conceptos/cadenas-pseudocodigo-y-referencias]] — Cadenas en pseudocódigo UPSAM, copia por referencia, cadena vs. identificador

## Referencias

- [[fuentes/cadenas-caracteres-mm]]
- [[fuentes/joyanes-aguilar-fundamentos-de-programacion]]
- [[fuentes/introduccion-a-la-programacion-con-python-3]]
- [[fuentes/programacion1-cadenas1-thompson]]
- [[fuentes/programacion1-cadenas2-thompson]]
- [[entidades/python]]
- [[conceptos/representacion-de-la-informacion]]
- [[conceptos/arrays-vectores-matrices]]
- [[conceptos/expresiones-regulares]]
