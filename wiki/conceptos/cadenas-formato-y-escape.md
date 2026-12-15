---
titulo: "Cadenas: formato, secuencias de escape y conversiones"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [cadenas, python]
fuentes: ["[[fuentes/cadenas-caracteres-mm]]", "[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]", "[[fuentes/programacion1-cadenas1-thompson]]", "[[fuentes/programacion1-cadenas2-thompson]]"]
aliases: ["Cadenas: formato, secuencias de escape y conversiones"]
---

# Cadenas: formato, secuencias de escape y conversiones

> Subpágina de [[conceptos/cadenas-de-caracteres|Cadenas de Caracteres (Strings)]].

## f-string (formato de cadenas)
Introducidas en Python 3.6 (2016), simplifican el formateo frente al operador `%` o `.format()`: una cadena precedida por `f` inserta el valor de cualquier variable, expresión o llamada a función/método escrita entre llaves (**marcador de posición**):

```python
dia, mes = 16, "Enero"
print(f"Sucedió el {dia} de {mes}.")   # Sucedió el 16 de Enero.
print(f"{2 * 37}")                      # 74 (expresión)
print(f"{mes.lower()}")                 # enero (método)
```

El formato de cada marcador admite las mismas opciones que `.format()` (ancho, alineación, relleno, decimales), escritas tras `:`:

```python
num, pal = 15, "Hola"
f"*{num:5}*"      # *   15*   ancho 5, alinea números a la derecha por defecto
f"*{num:05}*"     # *00015*   0 delante del ancho rellena con ceros
f"*{num:<8}*"     # *15      *  forzar alineación a la izquierda
f"*{pal:>8}*"     # *    Hola*  forzar alineación a la derecha (cadenas se alinean a la izquierda por defecto)
f"*{pal:^8}*"     # *  Hola  *  centrado
f"*{pal:=^8}*"    # *==Hola==*  carácter de relleno personalizado antes del símbolo de alineación
f"{3.1416:8.2f}"  # "    3.14"  ancho 8, 2 decimales, tipo f (punto fijo)
```

## Sintaxis reducida relacionada

### Operadores de asignación compuesta
| Operador | Equivale a |
|----------|-----------|
| `+=` `-=` `*=` `/=` `//=` `%=` `**=` | `x = x + y`, `x = x - y`, etc. |

## Conversión cadena ↔ lista
`cadena.split(sep=' ')` parte una cadena en una lista de subcadenas usando `sep` como separador (por defecto, espacio en blanco, e ignora espacios repetidos/al borde); `separador.join(lista)` hace lo inverso: une los elementos de una lista de cadenas en una sola, intercalando `separador` entre cada uno. `list(cadena)` convierte una cadena en una lista de sus caracteres individuales. Son las herramientas más usadas para pasar de texto libre a datos estructurados y viceversa ([[fuentes/introduccion-a-la-programacion-con-python-3]]).

## Secuencias de escape
La barra invertida `\` es el **carácter de escape**: indica que el carácter siguiente tiene un significado especial en vez de literal ([[fuentes/introduccion-a-la-programacion-con-python-3]]). Las más usadas: `\n` (salto de línea), `\t` (tabulador horizontal, útil para alinear en columnas), `\\` (barra invertida literal), `\'`/`\"` (comilla literal dentro de una cadena delimitada por el mismo tipo de comilla). También existen cadenas **raw** (`r'...'`), que desactivan por completo la interpretación de escapes (útiles para rutas de archivo o expresiones regulares), y **cadenas multilínea** delimitadas con `'''...'''` o `"""..."""`. Nota histórica: Unix marca fin de línea solo con `\n`, Windows con `\r\n`, y los Macintosh clásicos usaban solo `\r` — de ahí los problemas de compatibilidad al mover archivos de texto entre sistemas operativos.

## El método `format`
`'{0} tiene {1} años'.format(nombre, edad)` interpola valores en una cadena: cada marca `{n}` se sustituye por el argumento `n`-ésimo de `format` (contando desde 0). Puede controlarse con precisión el aspecto del valor mostrado mediante una **marca de formato**: `[[relleno]alineamiento][signo][#][0][ancho][.precisión][código de tipo]`, por ejemplo `'{0:>10.2f}'.format(x)` alinea a la derecha en 10 espacios con 2 decimales. Alineamiento: `<` izquierda, `>` derecha (por defecto), `^` centrado. Códigos de tipo comunes: `b`/`o`/`x` (binario/octal/hex para enteros), `f` (punto fijo), `e` (notación exponencial), `%` (porcentaje). Las llaves literales se escapan duplicándolas: `{{` y `}}`.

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
