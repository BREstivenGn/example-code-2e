# Ejemplos de Python in a Nutshell, 3.ª edición

El ejemplo de la metaclase `MetaBunch` en `original/bunch.py` reproduce el último ejemplo de la sección _How a Metaclass Creates a Class_, del capítulo 4 de [Python in a Nutshell, 3rd edition](https://learning.oreilly.com/library/view/python-in-a/9781491913833), de Alex Martelli, Anna Ravenscroft y Steve Holden.

La versión de `pre3.6/bunch.py` se simplifica usando `super()` de Python 3 y eliminando comentarios y docstrings para facilitar la comparación con `from3.6`.

La versión de `from3.6/bunch.py` aprovecha el orden de inserción de `dict` introducido en Python 3.6. También usa clausuras en `__init__` y `__repr__` para evitar añadir un mapa `__defaults__` a la clase.

El comportamiento externo de las tres versiones es igual y los archivos de prueba `bunch_test.py` son idénticos en los tres directorios.
