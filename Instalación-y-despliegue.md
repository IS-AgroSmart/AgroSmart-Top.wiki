<https://github.com/IS-AgroSmart/AgroSmart-Top> contiene instrucciones detalladas para el despliegue de la aplicación. La versión simplificada es:

1. Clonar el repositorio con sus submódulos.
1. Crear el archivo settings.ini y llenarlo con los secretos.
1. Iniciar los contenedores de Docker.
1. Ejecutar las migraciones en el contenedor de Django y crear un primer superusuario.
1. Algunos pasos adicionales para configurar Geoserver, detallados en [el README](https://github.com/IS-AgroSmart/AgroSmart-Top/blob/master/README.md).

Puede ser conveniente programar el OS para que ejecute el comando para ejecutar los contenedores cada vez que el OS arranque.
