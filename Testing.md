# Backend

La aplicación de Django tiene pruebas unitarias para los modelos y las vistas.

## Mocks

Gran parte de la aplicación tiene efectos colaterales como interacciones con el disco duro o con APIs externas. Estos efectos colaterales deben ser suprimidos tanto como sea posible. 

Se usa [HTTPretty](https://httpretty.readthedocs.io/) para simular los requests HTTP. Esta librería parcha la librería estándar de Python a muy bajo nivel, de forma que no es necesario ningún cambio en el código de aplicación. La librería permite especificar una URL y qué respuesta se debe retornar cuando se realice un request a esta URL. En las pruebas se simulan las respuestas a los servidores de NodeODM y Geoserver cuando son necesarios, de forma que retornen valores fijos, y se verifica que el código de Django reporte los mismos valores.

Para evitar que el código de pruebas escriba al disco duro, se usa [pyfakefs](http://jmcgeheeiv.github.io/pyfakefs/release/), que crea un sistema de archivos temporal, en memoria, y tampoco requiere cambios al código de aplicación. En los casos de prueba que necesitan leer y/o escribir archivos (principalmente imágenes), se crean archivos simulados en el path en el que normalmente se encuentran las imágenes reales.

Además, ocasionalmente es necesario o conveniente reemplazar algunos métodos de una librería por funciones falsas, por razones de rendimiento o porque el código real es innecesariamente complejo. Así, por ejemplo, en test_views.py se reemplazan algunas funciones de Pillow, Numpy y Matplotlib, porque no es deseable que el código de prueba llame realmente a las funciones de manipulación de imágenes: es innecesario, agrega tiempo a la ejecución y las imágenes sobre las que trabajar no existen. Por lo tanto, [monkeypatch](https://docs.pytest.org/en/stable/monkeypatch.html) permite reemplazar las implementaciones de las funciones llamadas por implementaciones falsas que no hacen nada (o, tal vez, registran que han sido ejecutadas, para poder verificar posteriormente si las funciones son invocadas o no).

## Pruebas de modelos

Las pruebas de los modelos no deberían acceder a las vistas, sino crear directamente las instancias de los modelos con `Model.objects.create(...)`. Posteriormente, se llaman métodos de los objetos y se evalúan los valores retornados. 

## Pruebas de vistas y viewsets

En las pruebas de vistas y viewsets se accede a URLs específicas de la aplicación y se evalúa si el JSON retornado (únicamente JSON, porque la aplicación sólo expone una API) contiene los datos esperados. Para establecer cuáles son los datos deseados, previamente se deben haber creado instancias de los modelos de la misma forma que en las pruebas de modelos, de manera que se pueda evaluar si, por ejemplo, el array de vuelos que pertenecen al usuario actual que se encuentra en el JSON retornado coincide con la lista de vuelos que se asignaron manualmente al usuario.

# Frontend

Las pruebas del frontend verifican que se hagan requests HTTP a las URLs correctas, que las llamadas (¡no las respuestas!) contengan los datos esperados, y que la interfaz gráfica muestre los elementos correspondientes a las respuestas. Hay un archivo de pruebas por cada página de la aplicación.

## Mocks

Las pruebas del frontend están aisladas de las pruebas del backend. Por consiguiente, las llamadas a la API no llegan al servidor real, y es necesario simularlas. Se usa [axios-mock-adapter](https://github.com/ctimmerm/axios-mock-adapter) para interceptar los requests y responder con datos predefinidos, o con un error si conviene. De forma similar a las pruebas del backend, la librería permite indicar una URL y qué valor JSON se desea retornar cuando el código haga un request a esa URL. 
La librería también permite inspeccionar los requests interceptados. Esto permite, por ejemplo, verificar que las llamadas a la API que requieren autenticación tengan los headers requeridos, o que se haya realizado un número específico de llamadas a una URL específica.

## Flujo de operaciones

La mayoría de archivos de prueba siguen un patrón similar:
1. `beforeEach()` configura mocks para las URLs a las que la página hará requests GET o POST, además de mocks para algunas funciones de Vue (por ejemplo, la función `push()` del router, o la función para mostrar una alerta modal) que permitirán verificar posteriormente que se haya hecho `push()` para navegar a una nueva página después de que se haya creado un vuelo exitosamente, o que se haya mostrado una alerta después de un error.
1. En cada caso de prueba se instancia y monta el componente y se verifica que aparezcan o no ciertos elementos (texto, botones, etc.).
1. Algunos casos de prueba terminan aquí. En otros, posteriormente se interactúa con algún elemento (por ejemplo, se rellena un campo de texto y se simula un clic en un botón), se espera a que la aplicación se estabilice (esto es, que terminen las transiciones y animaciones y que todos los requests HTTP sean resueltos) y luego se realizan más aserciones.
1. En las aserciones se puede verificar, por ejemplo, que la aplicación haya navegado a otra página, que el request a la API haya incluido el valor ingresado en el campo de texto, que se haya mostrado un mensaje de error o que la página ahora muestre los valores retornados por la API (simulada).
