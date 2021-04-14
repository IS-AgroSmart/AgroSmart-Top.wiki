La aplicación de Django tiene pruebas unitarias para los modelos y las vistas.

# Mocks

Gran parte de la aplicación tiene efectos colaterales como interacciones con el disco duro o con APIs externas. Estos efectos colaterales deben ser suprimidos tanto como sea posible. 

Se usa [HTTPretty](https://httpretty.readthedocs.io/) para simular los requests HTTP. Esta librería parcha la librería estándar de Python a muy bajo nivel, de forma que no es necesario ningún cambio en el código de aplicación. La librería permite especificar una URL y qué respuesta se debe retornar cuando se realice un request a esta URL. En las pruebas se simulan las respuestas a los servidores de NodeODM y Geoserver cuando son necesarios, de forma que retornen valores fijos, y se verifica que el código de Django reporte los mismos valores.

Para evitar que el código de pruebas escriba al disco duro, se usa [pyfakefs](http://jmcgeheeiv.github.io/pyfakefs/release/), que crea un sistema de archivos temporal, en memoria, y tampoco requiere cambios al código de aplicación. En los casos de prueba que necesitan leer y/o escribir archivos (principalmente imágenes), se crean archivos simulados en el path en el que normalmente se encuentran las imágenes reales.

Además, ocasionalmente es necesario o conveniente reemplazar algunos métodos de una librería por funciones falsas, por razones de rendimiento o porque el código real es innecesariamente complejo. Así, por ejemplo, en test_views.py se reemplazan algunas funciones de Pillow, Numpy y Matplotlib, porque no es deseable que el código de prueba llame realmente a las funciones de manipulación de imágenes: es innecesario, agrega tiempo a la ejecución y las imágenes sobre las que trabajar no existen. Por lo tanto, [monkeypatch](https://docs.pytest.org/en/stable/monkeypatch.html) permite reemplazar las implementaciones de las funciones llamadas por implementaciones falsas que no hacen nada (o, tal vez, registran que han sido ejecutadas, para poder verificar posteriormente si las funciones son invocadas o no).

# Pruebas de modelos

Las pruebas de los modelos no deberían acceder a las vistas, sino crear directamente las instancias de los modelos con `Model.objects.create(...)`. Posteriormente, se llaman métodos de los objetos y se evalúan los valores retornados. 

# Pruebas de vistas y viewsets

En las pruebas de vistas y viewsets se accede a URLs específicas de la aplicación y se evalúa si el JSON retornado (únicamente JSON, porque la aplicación sólo expone una API) contiene los datos esperados. Para establecer cuáles son los datos deseados, previamente se deben haber creado instancias de los modelos de la misma forma que en las pruebas de modelos, de manera que se pueda evaluar si, por ejemplo, el array de vuelos que pertenecen al usuario actual que se encuentra en el JSON retornado coincide con la lista de vuelos que se asignaron manualmente al usuario.

# Ejecución de las pruebas

Para ejecutar las pruebas del backend, se debe ejecutar el comando `pytest` en la carpeta `app`. Para una mayor velocidad de ejecución, se puede usar `pytest -n 4`, reemplazando 4 con el número de núcleos de procesador disponibles. Este comando paraleliza los tests para un uso más eficiente del procesador.