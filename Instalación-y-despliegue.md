# Instalación para desarrolladores (development)

**Nota:** Estas instrucciones no han sido probadas, ya que el autor no tiene acceso a una computadora con una instalación limpia de Ubuntu para verificarlas. En caso de errores o dudas, Google+StackOverflow pueden ayudar.

1. Instalar un IDE de Python (Pycharm recomendado) y un IDE para Vue (Visual Studio Code recomendado).
1. Instalar Docker y Docker Compose.
1. Instalar NPM y Git.
1. Clonar el repositorio raíz en alguna carpeta (p. ej., `~/AgroSmart`): `git clone --recurse-submodules https://github.com/IS-AgroSmart/AgroSmart-Top ~/AgroSmart`. Atención: el flag `--recurse-submodules` es indispensable.
1. Instalar los paquetes de NPM necesarios para el frontend: `cd ~/AgroSmart/app/frontend; npm install`. Verificar que se haya creado la carpeta `~/AgroSmart/app/frontend/node_modules`
1. Crear el archivo `~/AgroSmart/.env`, llenarlo con los secretos necesarios. Este archivo está agregado al .gitignore y NUNCA debe ser expuesto al mundo. Los desarrolladores anteriores tienen (o, al menos, deben tener) una copia.
1. Abrir un shell en `~/AgroSmart` y ejecutar `docker-compose up`. La primera ejecución tomará bastante tiempo en iniciar, ya que se deben descargar y compilar imágenes de Docker relativamente grandes.
1. Cuando todos los contenedores se hayan iniciado y http://localhost muestre la página de login, configurar el contenedor de Django:
    1. Abrir otro shell y ejecutar `docker exec container-django python3 manage.py migrate`
    1. En el mismo shell, ejecutar `docker exec container-django python3 manage.py collectstatic`
    1. En el mismo shell, ejecutar `docker exec -it container-django python3 manage.py createsuperuser`, responder las preguntas. Esto crea un primer usuario en Django.
    1. Cerrar el nuevo shell.
1. Visitar la página de administración de Django (http://localhost/admin/core/user/) y proveer las credenciales del paso anterior. Editar el único usuario existente. Al final, en el dropdown que tiene el valor "type: DemoUser", cambiarlo a Admin. Esto permitirá que el usuario pueda crear vuelos y desbloqueará la página de administración. Guardar los cambios.
1. Agregar el estilo usado por los índices de vegetación a Geoserver:
    1. Visitar la página de administración de Geoserver (http://localhost/geoserver/geoserver/web)
    1. Iniciar sesión (las credenciales por defecto son `admin/geoserver`)
    1. Volver a la URL http://localhost/geoserver/geoserver/web (el servidor redirige automáticamente a http://localhost/geoserver/web después del login, pero esta URL no es válida)
    1. Hacer clic en la opción "Styles" en el sidebar de la izquierda, y en "Add a new Style"
![Hacer clic en la opción "Styles" en el sidebar de la izquierda](https://raw.githubusercontent.com/IS-AgroSmart/docs/master/geoserver_styles_1.png)
![Hacer clic en "Add a new Style"](https://raw.githubusercontent.com/IS-AgroSmart/docs/master/geoserver_styles_2.png)
    1. Rellenar el formulario. El nombre debe ser exactamente `gradient`. Dejar el Workspace en blanco y el formato en SLD, como debe ser por defecto. En el cuadro de texto, pegar los contenidos de <https://github.com/IS-AgroSmart/AgroSmart-Top/blob/master/gradient.xml>
![Completar el formulario para el nuevo estilo](https://raw.githubusercontent.com/IS-AgroSmart/docs/master/geoserver_styles_3.png)
    1. Hacer clic en Submit, abajo (no visible en la imagen). Verificar que la lista de estilos ahora contenga una nueva entrada llamada `gradient`.
1. Cambiar algunas configuraciones de Geoserver:
    1. Visitar la página de administración de Geoserver (http://localhost/geoserver/geoserver/web)
    1. Iniciar sesión, si hace falta (las credenciales por defecto son `admin/geoserver`)
    1. Volver a la URL http://localhost/geoserver/geoserver/web (el servidor redirige automáticamente a http://localhost/geoserver/web después del login, pero esta URL no es válida)
    1. Hacer clic en la opción "Global" en el sidebar de la izquierda, en la sección "Settings". En la ventana, desactivar el checkbox "Enable Global Services" (esto impide que se puedan listar todos los workspaces existentes, y obliga a conocer el UUID de un workspace para acceder a sus datos), y cambiar el "Number of decimals (GML and GeoJSON output)" de 4 a 6 (esto aumenta la precisión de las coordenadas retornadas por los archivos vectoriales).
![Cambiar las opciones globales](https://raw.githubusercontent.com/IS-AgroSmart/docs/master/geoserver_global_settings.png)
    1. Hacer clic en Submit, abajo (no visible en la imagen). Verificar que las configuraciones se hayan guardado.
    1. Hacer clic en la opción "WFS" en el sidebar de la izquierda, en la sección "Services". En el formulario, buscar la sección "Service Level" (aproximadamente a la mitad de la página) y cambiarla de "Complete" a "Basic". Esto hace que los archivos vectoriales sean de sólo lectura, al desactivar las operaciones que permiten cambiar las propiedades.
![Cambiar el Service Level en WFS de Complete a Basic](https://raw.githubusercontent.com/IS-AgroSmart/docs/master/geoserver_wfs_settings.png)
    1. Hacer clic en Submit, abajo (no visible en la imagen). Verificar que las configuraciones se hayan guardado.
1. Cambiar la contraseña de administrador de Geoserver:
    1. Visitar la página de administración de Geoserver (http://localhost/geoserver/geoserver/web)
    1. Iniciar sesión, si hace falta (las credenciales por defecto son `admin/geoserver`)
    1. Volver a la URL http://localhost/geoserver/geoserver/web (el servidor redirige automáticamente a http://localhost/geoserver/web después del login, pero esta URL no es válida)
    1. Hacer clic en la opción "Users, Groups, Roles" en el sidebar de la izquierda, en la sección "Security". Seleccionar la pestaña "Users/Groups" y hacer clic en el nombre de "admin", que debería ser el único usuario existente.
![Configurar el usuario admin](https://raw.githubusercontent.com/IS-AgroSmart/docs/master/geoserver_auth_page.png)
    1. Cambiar la contraseña por el valor del campo `GEOSERVER_PASSWORD` en `~/AgroSmart/.env`. Alternativamente, generar una contraseña aleatoria, escribirla en estos dos campos y luego guardarla en `~/AgroSmart/.env`. Esta contraseña será usada por Django para autenticar los requests a la API REST de Geoserver.
![Cambiar la contraseña de admin](https://github.com/IS-AgroSmart/docs/blob/master/geoserver_change_pw.png)
    1. Hacer clic en Submit, abajo (no visible en la imagen).
    1. Cerrar sesión en Geoserver, volver a iniciar sesión con la nueva contraseña y verificar que se haya guardado.
1. Subir la imagen de la leyenda al container de Geoserver: Con los containers activos, abrir un nuevo shell en `~/AgroSmart` y ejecutar `docker cp geoserver_data/gradient.png container-geoserver:/opt/geoserver/data_dir/styles/gradient.png`
1. Subir la configuración de seguridad de la API al container de Geoserver: Con los containers activos, abrir un nuevo shell en `~/AgroSmart` y ejecutar `docker cp geoserver_data/rest.properties container-geoserver:/opt/geoserver/data_dir/security/rest.properties`

# Ejecución

Cuando se desee ejecutar los contenedores, se debe abrir un shell en la carpeta raíz de la aplicación (aquí `~/AgroSmart`) y ejecutar `docker-compose up`. La aplicación estará disponible en el puerto 80 (<http://localhost>).

Para detener los contenedores, se presiona Ctrl+C en el shell que contiene los logs de Docker. Esto envía una señal de apagado a todos los contenedores.

# Instalación en servidor (production)

<https://github.com/IS-AgroSmart/AgroSmart-Top/blob/master/README.md> contiene instrucciones detalladas para el despliegue de la aplicación. Los pasos son muy similares a la instalación para desarrollo, con las diferencias de que no es necesario instalar IDEs y se deberían elegir contraseñas más seguras, y se sigue a la rama `deploy` en vez de `master`. La versión simplificada es:

1. Actualizar el OS, instalar los paquetes necesarios.
1. Clonar el repositorio con sus submódulos.
1. Cambiar a la rama `deploy`.
1. Instalar los paquetes de NPM.
1. Crear el archivo `.env` y llenarlo con los secretos.
1. Iniciar los contenedores de Docker.
1. Ejecutar las migraciones en el contenedor de Django, recolectar los archivos estáticos y crear un primer superusuario.
1. Los pasos adicionales para configurar Geoserver, detallados más arriba.

Puede ser conveniente programar el OS para que ejecute el comando para ejecutar los contenedores cada vez que el OS arranque.
