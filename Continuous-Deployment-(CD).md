Desde [v1.3.5](https://github.com/IS-AgroSmart/AgroSmart-Top/releases/tag/v1.3.5), la aplicación implementa Continuous Deployment (CD). Esto es, cada vez que se crea un nuevo release en Github, se ejecuta [una acción](https://github.com/IS-AgroSmart/AgroSmart-Top/actions/workflows/deploy.yaml) que actualiza el código en el servidor.

# Ejecutar un nuevo despliegue

Para desplegar la aplicación, es necesario realizar los siguientes pasos:

1. Verificar que `deploy` esté al día con `master`, y que ambas ramas estén al día con `origin`.
2. [Crear un tag **anotado** de Git](https://www.atlassian.com/git/tutorials/inspecting-a-repository/git-tag) con la nueva versión del código como tag y una pequeña descripción como mensaje: `git tag -a v1.2.3 -m "Some great change"`. El número de versión debe seguir [las reglas de Semantic Versioning](https://semver.org/). El mensaje debe describir qué ha cambiado desde el último release.

    **ATENCIÓN:**  Es necesario que el tag sea anotado. Si se usa un _lightweight tag_, que no tiene un mensaje, el dashboard de Grafana no mostrará la versión del código.

3. Subir el tag a Github con `git push origin v1.2.3`, cambiando el nombre del tag al nombre del tag recién creado.
4. En [la lista de Tags en Github](https://github.com/IS-AgroSmart/AgroSmart-Top/tags), seleccionar el tag recién creado, hacer clic en el dropdown de la derecha, y seleccionar "Create Release"

![Crear nuevo release a partir de un tag](https://raw.githubusercontent.com/IS-AgroSmart/docs/master/create_release.png)

5. Llenar la descripción del release y crearla. El título puede quedar en blanco. La descripción debe contener una lista de los cambios desde el último release, especialmente los cambios que los usuarios verán. Ver [la lista de releases](https://github.com/IS-AgroSmart/AgroSmart-Top/releases) para ejemplos.

![Detalles de un release](https://raw.githubusercontent.com/IS-AgroSmart/docs/master/release_details.png)

6. Verificar que el release haya sido creado.

![Nuevo release en la página principal](https://raw.githubusercontent.com/IS-AgroSmart/docs/master/release_created.png)

7. Verificar que [la acción que despliega la nueva versión](https://github.com/IS-AgroSmart/AgroSmart-Top/actions/workflows/deploy.yaml) esté ejecutándose o haya terminado exitosamente.

![Acción de despliegue terminada con éxito](https://raw.githubusercontent.com/IS-AgroSmart/docs/master/release_action.png)

# Archivo de definición de la acción

<https://github.com/IS-AgroSmart/AgroSmart-Top/blob/master/.github/workflows/deploy.yaml> contiene el archivo que define la acción:
* `on: release` especifica que la acción se debe ejecutar cada vez que se crea un nuevo [Release](https://github.com/IS-AgroSmart/AgroSmart-Top/releases).
* El paso "Configure SSH" crea algunos archivos con información necesaria para que el agente SSH pueda conectarse a la aplicación:
  * La clave privada SSH se copia de una variable de entorno y se guarda en el archivo `~/.ssh/deploy.key`
  * En `~/.ssh/config` se configura el agente SSH: se especifica el host y el usuario (ambos también provenientes de variables de entorno) y el archivo que contiene la clave.
  * La clave `env: ...` provee las variables de entorno al comando. Estas variables provienen de [Secrets](https://docs.github.com/en/actions/reference/encrypted-secrets), y están encriptadas en reposo. De esta forma se evita guardar información sensible, especialmente la clave privada, en el repositorio. 
* El paso "Run the update commands via ssh" se conecta por SSH al servidor y ejecuta una serie de comandos de bash:
  * Se termina la sesión de tmux, lo que debería también detener los contenedores de Docker.
  * Se actualiza el código fuente con `git pull`
  * Se instalan los paquetes de NPM en la carpeta `app/frontend`. Si no hay paquetes nuevos, no se hace nada, pero de vez en cuando hace falta instalar nuevas dependencias.
  * Se detienen explícitamente los contenedores de Docker, por si acaso.
  * Se vuelven a compilar los contenedores de Docker. En la mayoría de casos, los Dockerfiles no habrán cambiado y el comando terminará rápidamente, ya que Docker cachea los contenedores.
  * Se vuelven a ejecutar los contenedores con `docker-compose up -d`. Es necesario daemonizar los contenedores con `-d`, de lo contrario este comando nunca retornaría.
  * Se ejecutan las migraciones en el contenedor de Django. Este paso debe ocurrir después de que los contenedores estén activos.
  * Se vuelve a crear la sesión de tmux.
  * Se recrean los paneles en la sesión de tmux: la salida de `docker-compose up` en el panel superior, y `htop` en el panel inferior.
  * Esta sesión queda corriendo en el servidor, para cuando un administrador se conecte por SSH.

# Secretos

La acción necesita tres secretos, que deben estar definidos en el contexto de [AgroSmart-Top](https://github.com/IS-AgroSmart/AgroSmart-Top):

* `STAGING_SSH_HOST`: El nombre de dominio o IP del servidor, en caso de no tener nombre de dominio.
* `STAGING_SSH_USER`: El nombre de usuario del servidor.
* `STAGING_SSH_KEY`: La clave privada que permite la conexión al servidor, en texto plano, incluyendo los headers `-----BEGIN SSH PRIVATE KEY-----` o similares.

El panel de control de los secretos está [aquí](https://github.com/IS-AgroSmart/AgroSmart-Top/settings/secrets/actions), sólo disponible para miembros de la organización.

Para verificar que los secretos estén siendo pasados a la acción, se pueden revisar los logs de la última ejecución. En el paso Configure SSH, la clave `env: ` debe contener tres asteriscos en cada variable de entorno (Github redacta automáticamente los secretos para que no aparezcan en los logs). Si las variables de entorno no tienen los tres asteriscos, los secretos no han sido configurados correctamente en el repositorio y el comando SSH del segundo paso fallará.

![Secretos en la acción](https://raw.githubusercontent.com/IS-AgroSmart/docs/master/deploy_action_secrets.png)