---
id: cs-overview
title: Cliente/Servidor
slug: /Desktop/client-server

---

Aplicações 4D Desktop podem ser usadas em uma configuração cliente/servidor, seja como aplicações cliente/servidor mescladas ou como projetos remotos.

- **aplicações cliente/servidor mescladas** são geradas pelo [Gerenciador de Compilação de Aplicação](building.md#clientserver-page). Elas são usadas para implantações de aplicações.

- **projetos remotos** são arquivos [.4DProject](../Project/architecture.md) abertos pelo 4D Server e acessados com o 4D em modo remoto. O servidor envia uma versão .4dz do projeto ([formato compactado](building.md#build-compiled-structure)) para o 4D remoto, portanto os arquivos de estrutura são somente leitura. Essa configuração geralmente é usada para testes de aplicações.

  ![](../assets/en/getStart/localremote.png)

> Conectar-se de um cliente 4D a um projeto 4D Server [**a partir da mesma máquina do servidor**](./cs-connect.md#using-4d-and-4d-server-on-the-same-machine) ou [**em modo de desenvolvimento**](./cs-connect.md#development-mode) são recursos específicos que permitem modificar os arquivos do projeto.
