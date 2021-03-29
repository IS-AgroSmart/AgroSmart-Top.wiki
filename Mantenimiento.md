La aplicación puede iniciarse con un solo comando (`PREFIX=$(pwd) docker-compose up`). 

# Estado de los contenedores

El comando `docker ps` imprime una lista de todos los contenedores en ejecución. Debe ser revisado si alguno de los servicios no está disponible, de forma que se puedan revisar los logs con más detalle.

# Logs

Se puede acceder a los logs de un contenedor específico con `docker logs <nombre_container>`. Los nombres de los contenedores están especificados en el archivo `docker-compose.yml`. La variante `docker logs <nombre_container> -f` funciona como `tail -f` y permite ver los logs de un contenedor en tiempo real.

# Actualizar el código

Si se ha actualizado el código en el repositorio y hay que desplegar la nueva versión, se necesitan los siguientes pasos (más detallados en [el README de AgroSmart-Top](https://github.com/IS-AgroSmart/AgroSmart-Top/blob/master/README.md)):
1. Detener los contenedores con Ctrl+C en la ventana apropiada.
1. En la misma ventana, ejecutar git pull con los flags apropiados (`git pull --recurse-submodules`)
1. Si hace falta, ejecutar las migraciones de Django:
    1. `docker exec -it container-django /bin/sh` para acceder al shell del contenedor
    1. `python3 manage.my migrate` en el shell interno
    1. Ctrl+D o el comando `exit` para volver al shell del servidor
1. Volver a ejecutar los contenedores 
