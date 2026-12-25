# Diccionarios y conjuntos

Código de ejemplo del capítulo 3 de _Fluent Python 2e_, de Luciano Ramalho (O'Reilly, 2020).

## Ejecutar las pruebas

### Pruebas doctest

Usa el módulo estándar `doctest` de Python, por ejemplo:

    $ python3 -m doctest bisect_demo.py -v

### Jupyter Notebook

Instala `pytest` y el complemento `nbval`:

    $ pip install pytest nbval

Ejecuta:

    $ pytest --nbval
