# Mojifinder: ejemplos de búsqueda de caracteres Unicode

Ejemplos de _Fluent Python, Second Edition_, del capítulo 22, _Programación asíncrona_.

## Cómo ejecutar `web_mojifinder.py`

`web_mojifinder.py` es una aplicación web creada con [FastAPI](https://fastapi.tiangolo.com/).
Para ejecutarla, instala primero FastAPI y un servidor ASGI. La aplicación se probó con [Uvicorn](https://www.uvicorn.org/).

```
$ pip install fastapi uvicorn
$ uvicorn web_mojifinder:app
```

Visita http://127.0.0.1:8000/ en el navegador para ver el formulario de búsqueda.

## Contenido del directorio

Estos archivos se pueden ejecutar como scripts desde la línea de comandos.

- `charindex.py`: biblioteca usada por Mojifinder. También permite buscar desde la terminal.
- `tcp_mojifinder.py`: servidor de búsqueda Unicode por TCP/IP. Solo depende de la biblioteca estándar de Python 3.9. Usa un cliente telnet.
- `web_mojifinder_bottle.py`: servicio web Unicode. Depende de `bottle.py` y `static/form.html`. Usa un navegador HTTP como cliente.

Este programa requiere un servidor ASGI.

- `web_mojifinder.py`: servicio web Unicode. Depende de FastAPI y de `static/form.html`.

Archivos auxiliares:

- `bottle.py`: copia local del framework web de archivo único [Bottle](https://bottlepy.org/).
- `requirements.txt`: dependencias de `web_mojifinder.py`.
- `static/form.html`: formulario HTML usado por los ejemplos `web_*`.
- `README.md`: este archivo.
