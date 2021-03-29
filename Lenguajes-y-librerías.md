La aplicación está desarrollada en dos lenguajes de programación diferentes:

* El backend y sus pruebas están escritos en Python.
* La aplicación de frontend está escrita en Javascript, más las extensiones que agregan los [Single File Components](https://v3.vuejs.org/guide/single-file-component.html) de Vue. Las pruebas unitarias del frontend están escritas en Javascript puro.

Adicionalmente, hay varios lenguajes (no necesariamente de programación) que son usados puntualmente:

* Docker Compose usa archivos YAML para describir los contenedores.
* Geoserver usa una mezcla de archivos XML y JSON para crear y describir las imágenes que almacena.
* [NodeODM](https://github.com/OpenDroneMap/NodeODM) reporta información en formato JSON.

El backend usa las siguientes librerías principales:

* Django para el servidor web, los modelos y como base para la API.
* [Django Rest Framework (DRF)](https://www.django-rest-framework.org/) para implementar la API REST. Se usan los serializadores, vistas, permisos y autenticación de DRF.
* [Requests](https://requests.readthedocs.io/) para hacer llamadas a otras APIs (NodeODM y Geoserver).
* [Numpy](https://numpy.org/), [Matplotlib](https://matplotlib.org/) y [Pillow](https://python-pillow.org/) para manipular imágenes, tanto geométricamente (escalar, rotar, cortar, etc) como punto a punto (por ejemplo, calcular índices de vegetación a partir de dos bandas).
* [WeasyPrint](https://weasyprint.org/) para generar reportes PDF a partir de archivos HTML, preprocesados con el sistema de templating de Django.
* [GeoExt](https://geoext.org/) para mostrar los mapas de los proyectos (compuestos de uno o varios vuelos), realizar mediciones sobre ellos, activar o desactivar capas y visualizar la evolución en el tiempo.
* [pytest](https://pytest.org/), [pytest-django](https://pytest-django.readthedocs.io/) y el módulo de pruebas de DRF para las pruebas unitarias.

El frontend usa la siguientes librerías principales:

* Vue para la funcionalidad base.
* [Bootstrap-Vue](https://bootstrap-vue.org/) para dar estilo a toda la aplicación en base a [Bootstrap](https://getbootstrap.com/).
* [Axios](https://github.com/axios/axios) para realizar los requests HTTP al backend.
* [Vuelayers](https://vuelayers.github.io/) (que envuelve [OpenLayers](https://openlayers.org/)) para mostrar los mapas de los vuelos.
* [vue-jest](https://github.com/vuejs/vue-jest) para las pruebas unitarias. 