La aplicación incluye monitoreo de la computadora host, mediante una combinación de:

* [node-exporter](https://github.com/prometheus/node_exporter) para recopilar estadísticas de la computadora host. 
* [cadvisor](https://github.com/google/cadvisor) para recopilar estadísticas de Docker y los diferentes contenedores.
* [El sistema de métricas de Traefik](https://doc.traefik.io/traefik/observability/metrics/overview/), para estadísticas desconocidas (?).
* Una aplicación en el servidor de Django, para exponer métricas de alto nivel relacionadas con la aplicación (número de usuarios, creación de vuelos, espacio en disco usado por cada usuario, entre otros)
* [Prometheus](https://prometheus.io/) para ingestión y almacenamiento de las métricas expuestas por todos los servicios anteriores.
* [Grafana](https://grafana.com/) para mostrar dashboards con la información almacenada en Prometheus.

El dashboard de Grafana está disponible en <https://flysensorec.com/grafana>. Las credenciales necesarias para entrar son secretas (obviamente).

![Dashboard de Grafana. Muestra el uso de recursos (CPU, RAM, disco duro)](https://raw.githubusercontent.com/IS-AgroSmart/docs/master/grafana_dashboard.png)

![Detalle del deashboard de Grafana](https://raw.githubusercontent.com/IS-AgroSmart/docs/master/grafana_app_metrics.png)