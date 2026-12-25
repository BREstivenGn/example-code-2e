# Cambios respecto al original

Al adaptar el archivo de Peter Norvig [lis.py](https://github.com/norvig/pytudes/blob/705c0a335c1811a203e79587d7d41865cf7f41c7/py/lis.py) para su uso en _Fluent Python, Second Edition_, hice algunos cambios por motivos didácticos.

_Luciano Ramalho_

## Cambios principales

* Hacer que la forma `lambda` acepte más de una expresión en el cuerpo. Esto coincide con la [sintaxis de Scheme](https://web.mit.edu/scheme_v9.2/doc/mit-scheme-ref/Lambda-Expressions.html) y ofrece un ejemplo útil para el libro. Para implementarlo:
    * En `Procedure.__call__`: evaluar `self.body` como una lista de expresiones y devolver el valor de la última.
    * En `evaluate()`: al procesar `lambda`, desempaquetar la expresión en `(_, parms, *body)` para aceptar una lista de expresiones.
* Eliminar el diccionario global `global_env`. Solo se usa como valor predeterminado de `env` en `evaluate()`, pero usar estructuras mutables como valores predeterminados no es seguro. Para implementarlo:
    * En `repl()`: crear la variable local `global_env` y pasarla como parámetro `env` a `evaluate()`.
    * En `evaluate()`, eliminar `global_env` como valor predeterminado de `env`.
* Reescribir el script de pruebas personalizado
[lispytest.py](https://github.com/norvig/pytudes/blob/705c0a335c1811a203e79587d7d41865cf7f41c7/py/lispytest.py) as 
[lis_test.py](https://github.com/fluentpython/example-code-2e/blob/master/02-array-seq/lispy/py3.9/lis_test.py):
una suite estándar de [pytest](https://docs.pytest.org) con casos nuevos, conservando todos los casos de Norvig para
[lis.py](https://github.com/norvig/pytudes/blob/705c0a335c1811a203e79587d7d41865cf7f41c7/py/lis.py)
y eliminando los casos de funciones implementadas solo en
[lispy.py](https://github.com/norvig/pytudes/blob/705c0a335c1811a203e79587d7d41865cf7f41c7/py/lispy.py).


## Cambios menores

Cambios de estilo para que el código resulte más familiar a los programadores de Python, el público de _Fluent Python_.

* Renombrar `eval()` como `evaluate()` para evitar confusiones con la función incorporada `eval` de Python.
* Usar `list` para la clase de listas en vez del alias `List`, que suele usarse para importar `typing.List`.
* Importar `collections.ChainMap` como `ChainMap` en lugar de `Environment`.

