Cuando se clona el repositorio principal (<https://github.com/IS-AgroSmart/AgroSmart-Top>) contiene los siguientes archivos y carpetas principales:

* docker-compose.yml: Contiene la configuración que permite a Docker Compose orquestar los contenedores.
* flights/: Almacena las imágenes y resultados del procesamiento. Django y Geoserver tienen acceso a esta carpeta y ocasionalmente leen/escriben en ella.
* projects/: Almacena la información requerida por Geoserver para crear proyectos (principalmente, imágenes GeoTIFF y archivos vectoriales, o Shapefiles). Django y Geoserver tienen acceso a esta carpeta.
* app/: Contiene el código fuente. Es un link a https://github.com/IS-AgroSmart/AgroSmart-Web (implementado como un submódulo de Git). Los archivos y carpetas principales son:
  * requirements.txt: Usado por pip para instalar las dependencias.
  * Dockerfile: Usado por Docker Compose para crear el contenedor del backend.
  * IngSoft1/: Es la carpeta principal de Django, contiene urls.py y settings.py
  * core/: Es la carpeta de la aplicación de Django. Contiene views.py, models.py y serializers.py, además de varios archivos que contienen tests.
  * templates/: Carpeta de templates para Django. 
    * email/ almacena los templates de los emails de recuperación de contraseña. 
    * reports/ contiene los HTMLs que son convertidos a PDFs usando [WeasyPrint](https://weasyprint.org/) para generar los reportes de los vuelos. 
    * geoext/ es una colección de archivos HTML y JS que se usan en el visualizador de proyectos. El visualizador de proyectos está en geoext/examples/tree/panel.html.
  * frontend: Contiene el código de la aplicación de Vue. Aunque está en la carpeta de Django, NO es parte de la aplicación del servidor. Los archivos y carpetas principales son:
    * package.json: Contiene las dependencias y comandos de NPM.
    * public/: `index.html` contiene el HTML base de la aplicación web.
    * src/components: Contiene los componentes de Vue. La mayoría de componentes corresponden a una ventana en la aplicación web. Las excepciones son los archivos terminados en *Partial.vue (AddNewFlightPartial, AdminElementListPartial, FlightPartial y ProjectPartial), AddNewProject, CustomFooter, DiskSpaceIndicator y Navbar, que son incluidos en otros componentes. Además:
    * App.vue es el punto de entrada de la aplicación y define el layout.
    * main.js contiene el router que mapea URLs a componentes, y algunas funciones que se asignan a Vue.prototype para que estén disponibles globalmente en la aplicación como propiedades del objeto `this`.
    * test/: Contiene tests unitarios para el frontend, en archivos `.spec.js` que usan [Jest](https://jestjs.io/) para realizar aserciones sobre la interfaz gráfica.