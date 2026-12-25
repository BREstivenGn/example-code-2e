# Originales de Norvig y modificaciones

Este directorio contiene lo siguiente.

* `original/`:
Los archivos de Norvig [`lis.py`](https://github.com/norvig/pytudes/blob/c33cd6835a506a57d9fe73e3a8317d49babb13e8/py/lis.py),
[`lispy.py`](https://github.com/norvig/pytudes/blob/c33cd6835a506a57d9fe73e3a8317d49babb13e8/py/lispy.py), y el script de pruebas personalizado `lispytest.py` para probar ambos.
* `py3.10/`: `lis.py` con anotaciones de tipos, coincidencia de patrones y pequeños cambios. Requiere Python 3.10.

El directorio `py3.10/` también incluye `lis_test.py` para ejecutar con
[pytest](https://docs.pytest.org), including the
[`lis_tests` suite](https://github.com/norvig/pytudes/blob/60168bce8cdfacf57c92a5b2979f0b2e95367753/py/lispytest.py#L5)
de `original/lispytest.py`,
y pruebas adicionales para cada expresión y forma especial que maneja `evaluate`.


## Procedencia, derechos de autor y licencia

`lis.py` se [publicó](https://github.com/norvig/pytudes/blob/c33cd6835a506a57d9fe73e3a8317d49babb13e8/py/lis.py)
en el repositorio [norvig/pytudes](https://github.com/norvig/pytudes) de GitHub.
Los derechos de autor pertenecen a Peter Norvig y el código se distribuye bajo la
[MIT license](https://github.com/norvig/pytudes/blob/60168bce8cdfacf57c92a5b2979f0b2e95367753/LICENSE).


## Cambios en el código de Norvig

Hice pequeños cambios en los programas de `original/`.

* En `lis.py`:
  * La clase `Procedure` acepta una lista de expresiones como `body`. `__call__` las evalúa en orden y devuelve el valor de la última. Esto coincide con la sintaxis de `lambda` en Scheme y ofrece un ejemplo útil de coincidencia de patrones.
  * En el bloque `elif` de `'lambda'` añadí `*` delante de `body` al desempaquetar la tupla para capturar las expresiones como lista antes de llamar al constructor `Procedure`.

* En `lispy.py` hice [cambios y una solicitud de incorporación](https://github.com/norvig/pytudes/pull/106) para que funcionara en Python 3.

_Luciano Ramalho<br/>29 de junio de 2021_
