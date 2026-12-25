# El modelo de datos de Python

Código de ejemplo del capítulo 1 de _Fluent Python 2e_, de Luciano Ramalho (O'Reilly, 2020).

## Ejecutar las pruebas

### Pruebas doctest

Usa el módulo estándar `doctest` de Python para comprobar el archivo independiente:

    $ python3 -m doctest frenchdeck.doctest -v

Para comprobar las pruebas incluidas en un módulo:

    $ python3 -m doctest vector2d.py -v

### Jupyter Notebook

Instala `pytest` y el complemento `nbval`:

    $ pip install pytest nbval

Ejecuta:

    $ pytest --nbval
