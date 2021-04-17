# Introducción

Esta página resume las consideraciones de seguridad empleadas en el diseño y desarrollo de la aplicación. 

# Docker

Las variables de entorno son expuestas a Docker en el archivo `.env` en el directorio raíz de la aplicación. Algunas variables de entorno son sensibles:
* `SECRET_KEY`
* `GEOSERVER_PASSWORD`
* `EMAIL_HOST_PASSWORD`
* `DB_PASSWORD` si se usa MySQL
* `NODEODM_SERVER_TOKEN` si se usa WebODM Lightning
* Tal vez `FCM_API_KEY`

`.env` _nunca_ debe ser subido a Git. Está incluido en `.gitignore` por esta razón.

Docker aísla los contenedores en una red privada. Sólo los puertos 80 y 443 están expuestos al host y por lo tanto a Internet (esto se puede verificar en `docker-compose.yml`. Los sistemas de archivos de cada container también están aislados unos de otros, excepto los volúmenes montados en cada container.

# Proxy reverso (Traefik)

El dashboard de Traefik está expuesto al mundo, porque no contiene información sensible. En principio, desde este dashboard no es posible cambiar configuraciones o desviar tráfico.

# Backend (Django)

## Autenticación por tokens

Django usa la [autenticación por tokens de Django Rest Framework](https://www.django-rest-framework.org/api-guide/authentication/#tokenauthentication), porque es necesario usar una forma de autenticación que funcione igualmente para un frontend independiente y para una aplicación móvil. El token de cada usuario es un valor aleatorio, se genera la primera vez que el usuario inicia sesión, y nunca expira. El token debe ser incluido en todos los requests a la API, en el header "Authorization", de la forma "Authorization: Token abcde".

# Frontend (Vue)

En el frontend, el token del usuario se guarda en [localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage), para que no expire. Esto es [menos seguro que usar una cookie con `httpOnly`](https://dev.to/rdegges/please-stop-using-local-storage-1i04), pero es un riesgo aceptado para simplificar la interacción con la SPA y la aplicación móvil.

Básicamente, a menos que la aplicación sufra un [ataque XSS](https://owasp.org/www-community/attacks/xss/), las credenciales estarán seguras. Como la aplicación usa Vue y Webpack, no incluye ningún script en la forma `<script src="..."></script>`, lo que reduce la superficie de ataque. Una vulnerabilidad XSS probablemente requeriría que alguno de los paquetes de NPM de los que depende AgroSmart sea hackeado y reemplazado con una versión que exfiltre `localStorage`, y que luego los desarrolladores de AgroSmart actualicen ese paquete a la versión maliciosa.

# Geoserver

Geoserver tiene [un sistema de autenticación propio con usuarios, grupos y roles](https://docs.geoserver.org/stable/en/user/security/webadmin/ugr.html), pero no se usa porque requeriría mantener un directorio de usuarios paralelo al de Django. Además, Geoserver tiene [Data Security](https://docs.geoserver.org/stable/en/user/security/webadmin/data.html), que permite agregar reglas de seguridad por capas, y [Service Security](https://docs.geoserver.org/stable/en/user/security/webadmin/services.html), que limita el acceso a diferentes servicios (WMS, WFS, etc).

La aplicación usa un único usuario de Geoserver (`admin`) para todas las operaciones. 

* Los servicios OWS globales están desactivados, lo que impide listar todos los workspaces existentes. En su lugar, están activados los [servicios virtuales](https://docs.geoserver.org/latest/en/user/configuration/virtual-services.html), que requieren conocer el nombre del workspace que contiene la capa. De esta forma, el acceso a una capa requiere conocer (o adivinar) el [UUID](https://www.intl-spectrum.com/Article/r848/IS_UUID_V4_UUID_V4_Random_Generation) de la capa, que tiene 128 bits de longitud. 
* El acceso a las capas por medio de WMS/WFS/etc no tiene limitaciones, salvo la derivada de tener que conocer el UUID del workspace (vuelo o proyecto) que contiene la capa. 
* El servicio WMS/WCS (que sirve imágenes georreferenciadas) es de sólo lectura por naturaleza (esto es, no permite editar o eliminar capas)
* El servicio WFS (que sirve capas vectoriales) es de lectura-escritura, pero puede configurarse para que sólo soporte las operaciones básicas (básicamente, leer los datos vectoriales) [rebajando el Service Level de Complete a Basic en Geoserver](https://geoserver-pdf.readthedocs.io/en/latest/services/wfs/webadmin.html#service-levels)
* El acceso a toda la API REST (que permite crear, editar y eliminar cualquier recurso: workspace, capa, etc) está limitado a usuarios que tengan el rol `ROLE_ADMIN` (efectivamente, sólo el usuario `admin`). La contraseña de este usuario debe cambiarse manualmente al instalar Geoserver (ya que su valor por defecto es `geoserver`) y el nuevo valor debe pasarse a Django como la variable de entorno `GEOSERVER_PASSWORD`.

El uso de UUIDs para ocultar los workspaces no es perfecto, pero es un compromiso entre la seguridad del sistema y la facilidad de programación. WebODM Lightning parece usar el mismo sistema para generar los tokens de las cuentas.

# NodeODM

El contenedor de NodeODM está aislado del exterior (Traefik no contiene ninguna regla que enrute requests a `container-nodeodm`). Los requests a `/nodeodm/...` son dirigidos a la app `nodeodm_proxy` de la aplicación de Django. Esta aplicación reenvía los requests al servidor de NodeODM en uso (que puede ser `container-nodeodm` en la misma computadora, o WebODM Lightning), después de agregarles el token de NodeODM. 

Para evitar que cualquier persona pueda acceder a los datos de cualquier vuelo, Django verifica primero que el request contenga credenciales para un usuario, y que alguna de las tres opciones siguientes se cumpla:
* El usuario cuyo token fue pasado como header del request es el dueño del vuelo (`flight.user == user`), o bien
* El usuario cuyo token fue pasado como header es un administrador (`user.type == "ADMIN"`), o bien
* El vuelo es un vuelo demo (`flight.is_demo == true`)

La única excepción a estas reglas ocurre en `/nodeodm/task/uuid/info`, ya que el container `container-webhook-adapter` necesita monitorear esta URL para detectar cuándo el vuelo ha terminado de procesarse y enviar el webhook. Sin embargo, este container no tiene una credencial válida. Por lo tanto, hay una excepción en esta URL: si el header `Remote-Addr` contiene la IP de `container-webhook-adapter`, se ignora la autorización de las credenciales.

En principio, [es imposible falsificar `Remote-Addr`](https://security.stackexchange.com/a/124186) para abusar de este caso. Si un atacante compone un request con `Remote-Addr` igual a la IP de `container-webhook-adapter`, el handshake TCP debería fallar. Aunque el handshake no falle, el servidor responderá a la IP de `container-webhook-adapter` y no a la IP del atacante, que no podrá ver la información que quería.

Adicionalmente, la IP de `container-webhook-adapter` es una IP de Docker, que [por defecto usa el rango `172.17.0.0/16`](https://support.hyperglance.com/knowledge/changing-the-default-docker-subnet). Este rango pertenece a las redes privadas, y por lo tanto cualquier router debería rechazar automáticamente paquetes con estas IPs. 

# Servicios externos
## Gmail
La aplicación usa una cuenta de Gmail para enviar los correos de recuperación de contraseña. El acceso a esta cuenta requiere un nombre de usuario (a efectos prácticos, la dirección de correo) y contraseña (la contraseña de la cuenta). Esta credencial está guardada en `.env` y sólo se expone al contenedor de Django, para reducir al máximo los riesgos.

## WebODM Lightning
Aún no se está usando WebODM Lightning, pero se puede activar cambiando dos variables de entorno (`NODEODM_SERVER_URL` y `NODEODM_SERVER_TOKEN`). Si se usa Lightning, `NODEODM_SERVER_TOKEN` es una variable sensible (es una credencial suficiente para realizar requests a NodeODM, en nombre de la cuenta que posee el token, y gastar los créditos que tenga la cuenta).