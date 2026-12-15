---
titulo: "Cadenas: pseudocódigo, copia y referencias"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [cadenas, python]
fuentes: ["[[fuentes/cadenas-caracteres-mm]]", "[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]", "[[fuentes/programacion1-cadenas1-thompson]]", "[[fuentes/programacion1-cadenas2-thompson]]"]
aliases: ["Cadenas: pseudocódigo, copia y referencias"]
---

# Cadenas: pseudocódigo, copia y referencias

> Subpágina de [[conceptos/cadenas-de-caracteres|Cadenas de Caracteres (Strings)]].

## Variantes en pseudocódigo algorítmico (Joyanes Aguilar)

### Comparación basada en código de carácter
Dos cadenas se comparan carácter a carácter según el **código numérico** del juego de caracteres del lenguaje (ASCII de 7/8 bits, o Unicode de 16 bits — ver [[conceptos/representacion-de-la-informacion]]). La comparación se detiene en el primer par de caracteres distintos: `'GARCIA' < 'GOMEZ'` porque, comparando posición a posición, `A` (código 65) `<` `O` (código 79). Una cadena más larga que comparte el mismo prefijo es siempre mayor (`'LUIS ' > 'LUIS'`). Python compara cadenas exactamente de la misma forma (orden lexicográfico por código Unicode de cada carácter).

### Operaciones formales y su equivalente en Python
| Pseudocódigo (Joyanes) | Equivalente en Python |
|---|---|
| `longitud(cadena)` | `len(cadena)` |
| `cadena1 & cadena2` (concatenación) | `cadena1 + cadena2` |
| `subcadena(cadena, inicio, longitud)` | slicing: `cadena[inicio-1 : inicio-1+longitud]` |
| `indice(cadena, subcadena)` / `posicion(...)` | `cadena.find(subcadena)` (Python devuelve -1 si no la encuentra; el pseudocódigo devuelve 0) |
| `insertar(t, p, s)` | `t[:p-1] + s + t[p-1:]` (Python no tiene función `insert` nativa para strings — son inmutables) |
| `borrar(t, p, l)` | `t[:p-1] + t[p-1+l:]` |
| `cambiar(t, s1, s2)` | `t.replace(s1, s2)` |
| `valor(cadena)` / `cad(valor)` | `int(cadena)` / `str(valor)` |
| `código(car)` / `car(codigo)` | `ord(car)` / `chr(codigo)` |

A diferencia de Python (donde los strings son **inmutables** y estas operaciones se resuelven con slicing/métodos incorporados de una sola línea), el pseudocódigo algorítmico las trata como funciones explícitas que el programador puede tener que implementar manualmente combinando `subcadena`, `indice` y concatenación — ver el algoritmo de `insertar`/`borrar`/`cambiar` como ejemplo de composición de funciones más simples.

### Representación interna
En [[entidades/lenguaje-c|C/C]]++, una cadena es internamente un **array de caracteres** terminado en el carácter nulo `'\0'` — ver [[conceptos/arrays-vectores-matrices]]. Otras representaciones clásicas: longitud fija (relleno con blancos), longitud variable con máximo (puntero + longitud actual), o longitud indefinida (lista enlazada de caracteres). Python abstrae completamente esta representación: el tipo `str` se gestiona internamente sin que el programador deba pensar en arrays ni en terminadores.

## Copia de cadenas: siempre es una referencia
A diferencia de las listas (donde hay que elegir una técnica específica para lograr una copia independiente), copiar una cadena **siempre** copia solo la referencia, sin importar la técnica: `b = a`, `c = a[:]`, `d = str(a)` y `e = a + ""` producen todas el mismo `id()` que `a`. Esto es consistente y no representa un riesgo (a diferencia del aliasing en listas) porque las cadenas son **inmutables**: no existe una operación que module el contenido de la cadena original a través de una de esas referencias, así que Python evita crear copias idénticas innecesarias en memoria. También carecen de método `reverse()` (no aplicable a un tipo inmutable); para invertir una cadena se usa la misma técnica de rebanada que en listas: `original[::-1]`.

## Cadena vs. identificador
Error común al empezar a programar: confundir una cadena con el nombre de una variable. `a = 1` crea una variable; `'a'` es una cadena de un carácter que no tiene relación alguna con la variable `a`. Olvidar las comillas de una cadena provoca que Python la interprete como un identificador (y falle con `NameError` si no existe); poner comillas de más alrededor de un nombre de variable hace que Python la trate como texto literal en vez de evaluarla ([[fuentes/introduccion-a-la-programacion-con-python-3]]).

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
