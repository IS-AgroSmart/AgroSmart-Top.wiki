La aplicación puede iniciarse con un solo comando (`PREFIX=$(pwd) docker-compose up`). 

# Estado de los contenedores

El comando `docker ps` imprime una lista de todos los contenedores en ejecución. Debe ser revisado si alguno de los servicios no está disponible, de forma que se puedan revisar los logs con más detalle.

# Logs

Se puede acceder a los logs de un contenedor específico con `docker logs <nombre_container>`. Los nombres de los contenedores están especificados en el archivo `docker-compose.yml`. La variante `docker logs <nombre_container> -f` funciona como `tail -f` y permite ver los logs de un contenedor en tiempo real.

# Actualizar el código

Si se ha actualizado el código en el repositorio y hay que desplegar la nueva versión, se deben seguir las instrucciones de [esta página](https://github.com/IS-AgroSmart/AgroSmart-Top/wiki/Continuous-Deployment-(CD)). En resumen: Github Actions despliega automáticamente las nuevas versiones del código, cada vez que se crea un Release. 

Si por alguna razón hay que desplegar manualmente una nueva versión, se necesitan los siguientes pasos (más detallados en [el README de AgroSmart-Top](https://github.com/IS-AgroSmart/AgroSmart-Top/blob/master/README.md)):
1. Detener los contenedores con Ctrl+C en la ventana apropiada.
1. En la misma ventana, ejecutar git pull con los flags apropiados (`git pull --recurse-submodules`)
1. Ejecutar `npm install` en `~/AgroSmart/app/frontend`
1. Volver a ejecutar los contenedores
1. Si hace falta, aplicar las migraciones de Django ejecutando `docker exec container-django python3 manage.py migrate` en un nuevo terminal mientras los contenedores estén activos. Posteriormente, reiniciar los contenedores (Ctrl+C en la ventana de Docker, y luego `PREFIX=$(pwd) docker-compose up`)
