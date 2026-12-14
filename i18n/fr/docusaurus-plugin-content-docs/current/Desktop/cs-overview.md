---
id: cs-overview
title: Client/Serveur
slug: /Desktop/client-server
---

4D Desktop applications can be used in a client/server configuration, either as merged client/server applications or as remote projects.

- Les **applications client/serveur fusionnées** sont générées par le [Générateur d'application](building.md#clientserver-page). Elles sont utilisées pour les déploiements d'applications.

- Les **projets distants** sont des fichiers [.4DProject](../Project/architecture.md) ouverts par 4D Server et accessibles avec 4D en mode distant. Le serveur envoie une version .4dz du projet ([format compressé](building.md#build-compiled-structure)) au 4D distant, donc les fichiers de structure sont en lecture seule. Cette configuration est généralement utilisée pour les tests d'application.

  ![](../assets/en/getStart/localremote.png)

> Connecting from a 4D client to 4D Server project [**from the same machine as the server**](./cs-connect.md#using-4d-and-4d-server-on-the-same-machine) or [**in development mode**](./cs-connect.md#development-mode) are specific features allowing you to modify the project files.
