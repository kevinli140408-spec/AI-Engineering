---
titulo: "Archivos en Python: protocolo, modos de apertura y cierre"
tipo: concepto
creado: 2026-12-15
actualizado: 2026-12-15
tags: [archivos, algoritmia]
fuentes: ["[[fuentes/joyanes-aguilar-fundamentos-de-programacion]]", "[[fuentes/introduccion-a-la-programacion-con-python-3]]", "[[fuentes/programacion1-archivos-thompson]]"]
aliases: ["Archivos en Python: protocolo, modos de apertura y cierre"]
---

# Archivos en Python: protocolo, modos de apertura y cierre

> Subpágina de [[conceptos/archivos-ficheros|Archivos (Ficheros)]].

## El protocolo abrir → leer/escribir → cerrar en Python ([[fuentes/introduccion-a-la-programacion-con-python-3]])
```python
fichero = open('datos.txt')        # modo 'r' (lectura) por defecto
for linea in fichero:              # recorre línea a línea (incluye el '\n' final)
    print(linea.rstrip())
fichero.close()
```
Modos de apertura: `'r'` (lectura, falla con `IOError`/`FileNotFoundError` si no existe), `'w'` (escritura — **borra** el contenido previo si el fichero ya existía), `'a'` (adición, añade al final sin borrar), `'r+'`/similares (lectura/escritura combinada). Formas de leer:
- `for linea in fichero:` — la más habitual, recorre línea a línea sin cargar todo el fichero en memoria.
- `fichero.readline()` — lee una sola línea; devuelve cadena vacía `''` al llegar al final (condición de parada de un `while`).
- `fichero.read()` / `fichero.read(n)` — lee todo el fichero (o `n` caracteres) de una vez como una única cadena.
- `fichero.readlines()` — lee todo el fichero de una vez como lista de líneas.

Los tres últimos métodos cargan contenido íntegro en memoria: evitarlos con ficheros grandes. Para escribir: `fichero.write(cadena)` (no añade salto de línea automáticamente — hay que incluir `'\n'` explícitamente si se quiere).

#### Persistencia de estructuras de datos: el módulo `pickle`
Guardar y recuperar una lista o un diccionario completo, dato a dato, es tedioso. El módulo `pickle` serializa cualquier estructura de datos Python directamente a un fichero binario y la reconstruye tal cual: `pickle.dump(lista, open('f.dat', 'wb'))` para guardar, `pickle.load(open('f.dat', 'rb'))` para recuperar. Es la forma más simple de que un programa "recuerde" información entre distintas ejecuciones sin diseñar un formato de texto propio.

#### Modo de apertura en detalle y rutas de Windows
El modo de apertura combina un carácter básico (`r`/`w`/`a`) con un modificador opcional `t` (texto, el valor por defecto si se omite el modo completo: `open(archivo)` equivale a `"rt"`). En Windows, una ruta con barras invertidas simples puede chocar con secuencias de escape (`"c:\nuevo\datos.txt"` contiene un `\n` real, es decir un salto de línea, y produce una ruta inválida). Tres soluciones equivalentes: doble barra invertida (`"c:\\nuevo\\datos.txt"`), barra normal —Windows la acepta igual que `/` (`"c:/nuevo/datos.txt"`), o declarar la cadena como *raw* (`open(r"c:\nuevo\datos.txt", "wt")`).

#### Patrón try/except/finally recomendado (sin `with`)
Como `open()` puede fallar por múltiples motivos (ruta inválida, archivo inexistente en modo `r`, disco lleno o protegido, permisos insuficientes, archivo ya abierto por otro proceso), la apertura debe ir siempre dentro de un bloque protegido — ver [[conceptos/manejo-de-excepciones]]. Encadenar excepciones de más específica a más genérica: primero `FileNotFoundError`, luego `OSError` (sinónimo `IOError`) como red de contención final. El cierre va en `finally`, envuelto a su vez en un `try`/`except NameError: pass` — porque si `open()` nunca llegó a asignar la variable (falló antes), intentar `arch.close()` lanzaría `NameError`:

```python
try:
    arch = open("alumnos.txt", "wt")
    # ... procesamiento ...
except FileNotFoundError as mensaje:
    print("No se puede abrir el archivo:", mensaje)
except OSError as mensaje:
    print("Error de E/S:", mensaje)
finally:
    try:
        arch.close()
    except NameError:
        pass
```

#### Por qué siempre hay que cerrar el fichero
Las lecturas/escrituras a disco pasan primero por un **buffer** en RAM (mucho más rápida que el disco); el contenido no se vuelca físicamente al disco hasta que el buffer se llena o el fichero se cierra. Un programa que termina sin cerrar un fichero corre el riesgo de perder los últimos cambios o corromper el fichero. `with open(...) as f:` es la forma recomendada precisamente porque garantiza el cierre incluso si ocurre una excepción a mitad de la operación.

## Referencias
- [[fuentes/joyanes-aguilar-fundamentos-de-programacion]]
- [[fuentes/introduccion-a-la-programacion-con-python-3]]
- [[fuentes/programacion1-archivos-thompson]]
- [[conceptos/estructuras-registros]]
- [[conceptos/arrays-vectores-matrices]]
- [[conceptos/algoritmos-archivos]]
- [[conceptos/diccionarios-python]]
- [[conceptos/manejo-de-excepciones]]
- [[conceptos/json]]
