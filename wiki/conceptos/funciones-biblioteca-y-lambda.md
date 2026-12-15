---
titulo: "Funciones: bibliotecas, docstrings y lambda"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [funciones, programacion-modular, python, modulos, lambda]
fuentes: ["[[fuentes/funciones-existentes-mm]]", "[[fuentes/funciones-listas-mm]]", "[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]", "[[fuentes/programacion1-funciones-thompson]]"]
aliases: ["Funciones: bibliotecas, docstrings y lambda"]
---

# Funciones: bibliotecas, docstrings y lambda

> Subpágina de [[conceptos/funciones-programacion|Funciones (Programación Modular)]].

## Funciones existentes (bibliotecas / módulos)
Funciones ya programadas, agrupadas en **módulos** que se importan con `import`.

| Módulo | Uso | Ejemplo |
|--------|-----|---------|
| `random` | Números al azar | `random.randint(1, 10)` |
| `math` | Funciones matemáticas | `math.sqrt(nro)` |
| `time` | Fecha y hora | `time.ctime()` |

Funciones **incorporadas (built-in)**: `print()`, `input()`, `int()`/`float()`/`str()`, `abs()`, `len()` — no requieren `import`.

### Formas de importar ([[fuentes/introduccion-a-la-programacion-con-python-3]])
- `from math import sin, cos` — importa funciones puntuales; se usan sin prefijo (`sin(x)`). Mejora la legibilidad porque se sabe de qué módulo proviene cada identificador.
- `from math import *` — importa todo el contenido del módulo. Cómodo, pero riesgoso: si el programa ya tenía una variable con el mismo nombre que una función del módulo (p. ej. `pow`), esta la sobrescribe silenciosamente y produce errores difíciles de rastrear.
- `import math` — importa el módulo completo bajo su propio espacio de nombres; se accede con prefijo (`math.sqrt(x)`). Evita por completo el problema de colisión de nombres.

Además de `math` (funciones trigonométricas, `exp`, `log`, `sqrt`, `ceil`, `floor`, constantes `pi`/`e`), el módulo `sys` da acceso a información del sistema: `sys.exit()` (aborta el intérprete), `sys.version` (versión de Python en uso), `sys.platform` (sistema operativo). Un módulo propio no es más que un fichero `.py` con funciones y/o constantes definidas dentro, que se importa igual que uno de la biblioteca estándar — agrupar así funciones reutilizables por ámbito de aplicación evita reescribir el mismo código en cada programa nuevo.

## Cadena de documentación (docstring)
Texto opcional, entre triple comilla (`"""..."""`), ubicado como primera línea del cuerpo de la función. Explica **qué** hace la función (no **cómo** lo hace) y aparece en la consola al invocar `help(<nombre>)`.

```python
def calcularFactorial(n):
    """ Devuelve el factorial de un número entero positivo """
    fact = 1
    for i in range(1, n + 1):
        fact = fact * i
    return fact
```

## Funciones lambda
Funciones pequeñas, anónimas y de una sola línea, incorporadas a Python por compatibilidad con Lisp. Se escriben en el lugar donde se necesitan, y pueden usarse en cualquier contexto donde se admita una función (particularmente útiles combinadas con `map()`, `filter()`, `sort()` sobre [[conceptos/listas-python|listas]]):

```python
<var> = lambda <parámetros> : <valor de retorno>

cuadrado = lambda x: x**2
print(cuadrado(3))              # 9

raiz = lambda x, y=2: x**(1/y)  # admite valores por omisión
print(raiz(81))                 # 9.0
```

## Funciones que modifican una lista
Si una función modifica el contenido de una [[conceptos/listas-python|lista]] recibida por parámetro, **no es necesario retornarla**: las listas se modifican "in place" (la lista original cambia).

```python
def duplicar(lista):
    for i in range(len(lista)):
        lista[i] = lista[i] * 2
```

## Funciones vs. procedimientos (pseudocódigo algorítmico, Joyanes Aguilar)
En lenguaje algorítmico se distinguen dos tipos de subprogramas (Python no hace esta distinción — toda función `def` puede o no devolver valor):
- **Función** (`función...fin_función`): siempre devuelve **exactamente un valor** mediante `devolver` (`return`). Cabecera: `<tipo_resultado> función <nombre>(lista_parámetros)`.
- **Procedimiento** (`procedimiento...fin_procedimiento`): no está asociado a ningún valor de retorno; puede entregar 0, 1 o varios resultados a través de su lista de parámetros. Se invoca con `llamar_a <nombre>(parámetros)`.

## Referencias

- [[fuentes/funciones-existentes-mm]]
- [[fuentes/funciones-listas-mm]]
- [[fuentes/joyanes-aguilar-fundamentos-de-programacion]]
- [[fuentes/introduccion-a-la-programacion-con-python-3]]
- [[fuentes/programacion1-funciones-thompson]]
- [[conceptos/listas-python]]
- [[conceptos/algoritmo]]
- [[conceptos/recursividad]]
- [[conceptos/mutabilidad-y-referencias]]
