# Repositorio de código (AgroSmart-Web)

Hasta el momento, el proyecto ha usado una versión menos estricta de [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). Gitflow usa varios tipos de branches en un repositorio:
* La rama principal de desarrollo, generalmente `develop` pero en este proyecto es `master` por motivos de compatibilidad.
* La rama de despliegue o release, generalmente `master` pero en este proyecto `deploy`.
* "Feature Branches", donde se desarrollan nuevas funcionalidades. Se sugiere que el nombre comience con `feature/???`. Deben nacer de `master` (`develop` en Gitflow original). Cuando la funcionalidad esté completa, se abre un Pull Request contra `master`, se verifica que los tests pasen y se hace merge. Cuando el merge esté completo, se puede eliminar la rama de `origin`, como lo sugiere GitHub en cada PR cerrado.
* "Bugfix Branches", donde se resuelven bugs. Se tratan igual que las Feature Branches, pero el nombre debería ser `bugfix/XYZ`, donde XYZ es el nombre del Issue que describe el bug. Cuando el merge esté completo, se debe resolver el Issue. Alternativamente, se puede usar [la funcionalidad de GitHub que cierra Issues automáticamente](https://docs.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword): si el mensaje de un commit o la descripción de un PR incluyen alguna de las palabras "close", "fix" o "resolve" seguidas del número de un Issue (por ejemplo, "Closes #121"), cuando se cierre el PR que incluye ese commit el Issue será resuelto automáticamente.

![Diagrama de Gitflow](https://wac-cdn.atlassian.com/dam/jcr:61ccc620-5249-4338-be66-94d563f2843c/05%20(2).svg?cdnVersion=1521)

![](https://raw.githubusercontent.com/IS-AgroSmart/docs/master/gitflow.png)

# Repositorio raíz (AgroSmart-Top)

TODO resumen submodules

TODO explicar diferencia entre deploy y master, y cómo mantenerlas sincronizadas