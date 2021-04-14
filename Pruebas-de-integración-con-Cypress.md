Se usa [Cypress](https://cypress.io) para ejecutar pruebas de integración. A diferencia de las [pruebas unitarias en el frontend](https://github.com/IS-AgroSmart/AgroSmart-Top/wiki/Pruebas-unitarias-(frontend)), estas pruebas se ejecutan sobre un navegador real (actualmente Chrome) e interactúan con la aplicación de forma similar a un usuario (esto es, haciendo clic en botones, escribiendo con un teclado simulado y revisando si el elemento X es visible en la página). 

![Ejemplo de ejecución de pruebas en Cypress](https://raw.githubusercontent.com/IS-AgroSmart/docs/master/cypress_run.png)

Abajo se muestra un único testcase, con anotaciones. El testcase simula las llamadas API, de forma que no es necesario tener todo el servidor en ejecución. El testcase selecciona un elemento, verifica que contenga un cierto texto, busca un botón dentro del elemento, hace clic en el botón y verifica que la nueva ventana que se muestra contenga cierto texto (en este caso, partes de información que deben aparecer en un Vuelo completo).

![Detalle de un testcase, con simulación de backend](https://raw.githubusercontent.com/IS-AgroSmart/docs/master/cypress_testcase_breakdown.png)

# Ejecución de las pruebas

Las pruebas de integración pueden ejecutarse con `npm run test:e2e` en la carpeta `app/frontend`. Esto inicia el servidor de Vue y abre una ventana de Cypress. Desde esta ventana, se puede ejecutar un único archivo de pruebas, para mayor velocidad, o todas las pruebas. Los tests se ejecutan automáticamente cada vez que se cambia un archivo, de forma que es posible editar el código en paralelo con las pruebas.

![UI de Cypress](https://raw.githubusercontent.com/IS-AgroSmart/docs/master/cypress_ui.png)

# Estructura de las pruebas

