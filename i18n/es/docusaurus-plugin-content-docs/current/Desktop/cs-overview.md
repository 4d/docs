---
id: cs-overview
title: Cliente/Servidor
slug: /Desktop/client-server
---

4D Desktop applications can be used in a client/server configuration, either as merged client/server applications or as remote projects.

- Las **aplicaciones cliente/servidor fusionadas** son generadas por el [gestor de creación de aplicaciones](building.md#clientserver-page). Se utilizan para el despliegue de aplicaciones.

- Los **proyectos remotos** son archivos [.4DProject](../Project/architecture.md) abiertos por 4D Server y a los que se accede con 4D en modo remoto. El servidor envía una versión .4dz del proyecto ([formato comprimido](building.md#build-compiled-structure)) al 4D remoto, por lo que los archivos de estructura son de sólo lectura. Esta configuración se suele utilizar para probar la aplicación.

  ![](../assets/en/getStart/localremote.png)

> Connecting from a 4D client to 4D Server project [**from the same machine as the server**](./cs-connect.md#using-4d-and-4d-server-on-the-same-machine) or [**in development mode**](./cs-connect.md#development-mode) are specific features allowing you to modify the project files.
