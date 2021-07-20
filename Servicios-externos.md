# WebODM Lightning
El procesamiento de las imágenes es delegado a [WebODM Lightning](https://webodm.net/), que expone una API de NodeODM. Cuando se recibe un request al endpoint de la API que maneja la subida de imágenes de un vuelo (`/api/upload_files/<uuid>`), la aplicación de Django guarda las imágenes en un directorio temporal, compone un request para NodeODM que contiene las imágenes, espera a que este segundo request retorne y elimina las imágenes temporales. 

En principio, NodeODM permite configurar un _webhook_, esto es, hacer que cuando el procesamiento de una tarea termine (ya sea exitosamente, con un error o cancelada manualmente), el servidor de NodeODM haga un request POST a la URL especificada en el webhook, en cuyo cuerpo hay detalles del vuelo (el UUID, el estado con el que terminó, el tiempo de procesamiento, entre otros). Por alguna razón, WebODM Lightning no implementa esta opción y por lo tanto el servidor de Django no tiene forma de saber cuándo ha terminado de procesarse un vuelo.

Para corregir este problema, se usa un contenedor de [webhook-adapter](https://github.com/IS-AgroSmart/webhook_adapter). Esta aplicación "observa" diferentes URLs e invoca un webhook cuando alguna de las URLs que monitorea presenta un cambio (aquí, el campo `status` de la respuesta cambia a un valor que indica que el procesamiento ha terminado). Cuando se inicia el procesamiento de una tarea, Django envía un request POST a `webhook-adapter` para que observe la URL de NodeODM que retorna la información de esa tarea. `webhook-adapter` envía un request GET a esa URL cada 15 segundos, procesa el JSON que ese request retorna, y verifica si la tarea ha terminado. Si es así, envía un request POST a la URL configurada como webhook, pasándole la información que el webhook espera recibir.

De esta forma, cuando el procesamiento de un vuelo termina, el servidor de `webhook-adapter` hace un request POST al servidor de Django. En el handler de este request (`webhook_processing_complete` en la aplicación `core`) se descargan los resultados del vuelo (en un archivo ZIP) y se descomprimen en la carpeta `/flights/<uuid>`. De esta forma, el código subsiguiente, que asume que hay resultados (ortomosaicos, por ejemplo) en esta carpeta local, puede funcionar correctamente.

# Google Firebase

Se usa [Firebase](https://firebase.google.com) para enviar notificaciones a la aplicación móvil (no descrita en este manual). Las credenciales de acceso a la [consola de Firebase](https://console.firebase.google.com/) son las mismas de la aplicación de Gmail, descrita en la siguiente sección. 

# E-mail

Se usa una cuenta de Gmail para enviar correos electrónicos de recuperación de contraseña. Las credenciales de acceso están en el archivo settings.ini, que no debe ser subido jamás al repositorio de Github (está agregado a `.gitignore` por este motivo). 

**UPDATE:** En caso de necesitarse una solución dedicada, se puede usar [SendInBlue](https://www.sendinblue.com/) o [Mailjet](https://www.mailjet.com/). Ninguno de estos servicios requiere tarjeta de crédito. Mailjet tiene un servicio SMTP. Ambos permiten enviar emails desde un dominio personalizado (en este caso, `...@flysensorec.com)

# SonarCloud

[SonarCloud](https://sonarcloud.io/) está enlazado con la organización de Github y analiza automáticamente el código en cada commit. En el caso de un PR, el bot de SonarCloud deja un comentario sobre la calidad del código, y es necesario que el análisis termine antes de que se pueda hacer merge. SonarCloud sólo analiza el backend (la carpeta app/frontend está ignorada manualmente), porque SonarCloud no soporta Vue.
El análisis más reciente puede monitorearse en <https://sonarcloud.io/dashboard?id=IS-AgroSmart_MVP>.

# ~Stripe~

**~Aún no está implementado~**

~Hay planes para usar Stripe como procesador de pagos, de forma que los clientes puedan pagar sus suscripciones mensuales directamente en línea.~

UPDATE: Stripe no opera en Ecuador, por lo que no sería posible usarlos. Es posible que PayPal for Business sí opere en Ecuador (5.4% + 0.30 USD por transacción). De ser así, algunos links de interés son:

* https://developer.paypal.com/docs/business/subscriptions/#3-create-payment-button
* https://developer.paypal.com/docs/subscriptions/integrate/

UPDATE 2: Podría ser que [Paddle](https://paddle.com/) también opere en Ecuador, y sí soporta suscripciones (5% + 0.50 USD por transacción). Los links de interés en este caso son:
* https://developer.paddle.com/getting-started/intro
* https://developer.paddle.com/guides/how-tos/checkout/pass-parameters#sending-additional-user-data para enviar el ID del usuario en la suscripción, y pre-llenar el email del usuario en el diálogo de pago.
* https://developer.paddle.com/webhook-reference/subscription-alerts/subscription-created
