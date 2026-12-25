# Ejemplos antiguos de descriptores de clase y metaclases

Ejemplos del capítulo 21, _Metaprogramación de clases_, de _Fluent Python, First Edition_, mencionados en el capítulo 25 de la segunda edición.

Estos ejemplos se desarrollaron con Python 3.4 y funcionan en Python 3.9. Hoy resulta más sencillo satisfacer los mismos requisitos mediante una clase base con `__init_subclass__` y decoradores que implementen `__set_name__`.

Los conservo como ejemplos de técnicas de metaprogramación que pueden aparecer en código antiguo y que se pueden simplificar.

## Ejercicio sugerido

Para practicar los conceptos de los capítulos 24 y 25 de la segunda edición, puedes refactorizar `model_v8.py` así.

1. Simplifica el descriptor `AutoStorage` implementando `__set_name__`. Esto permitirá simplificar también la metaclase `EntityMeta`.
2. Reescribe `Entity` para usar `__init_subclass__` y elimina la metaclase `EntityMeta`.

El comportamiento de `bulkfood_v8.py` debe permanecer igual y sus pruebas doctest deben seguir pasando.

Durante la refactorización puedes usar `-f` para detener la ejecución en la primera prueba fallida.

```
$ python3 -m doctest -f bulkfood_v8.py
```
