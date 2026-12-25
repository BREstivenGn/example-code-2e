# Condición de carrera en el `procs.py` original

Gracias al lector Michael Albert, que detectó una condición de carrera en el código que publiqué durante la publicación anticipada.

Si tienes curiosidad, [esta comparación](https://github.com/fluentpython/example-code-2e/commit/2c1230579db99738a5e5e6802063bda585f6476d) muestra el error y cómo lo corregí. Más adelante refactoricé el ejemplo para delegar partes de `main` a las funciones `start_jobs` y `report`.

El problema era que terminaba el bucle `while` que recuperaba los resultados cuando la cola `jobs` estaba vacía. Sin embargo, podía haber procesos que siguieran trabajando aunque la cola estuviera vacía. En ese caso quedaban uno o más resultados sin informar.

No detecté el problema al probar el código original. Albert mostró que al añadir `sleep(1)` antes de la línea `if jobs.empty()` el error aparecía con frecuencia.

Adopté una de sus soluciones: hacer que `worker` devuelva un `PrimeResult` con `n = 0` como señal de finalización. Así el bucle principal sabe cuándo ha terminado cada proceso y puede finalizar cuando todos hayan acabado.
