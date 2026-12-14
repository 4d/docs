---
id: cs-connect
title: Conexão do cliente
slug: /Desktop/client-server-connection

---

Esta página descreve como conectar um 4D remoto a um projeto publicado pelo [4D Server](../server/overview.md), como usar o modo de desenvolvimento para editar o projeto e como os arquivos do projeto são sincronizados entre o servidor e as máquinas remotas.


## Conectando ao 4D Server

### Caixa de diálogo de conexão padrão

Na primeira vez que você se conecta a um projeto 4D Server via um 4D remoto, normalmente você usará a caixa de diálogo de conexão padrão. Depois disso, você poderá se conectar diretamente usando o menu **Abrir Projetos Recentes** ou um arquivo de atalho 4DLink.


Para se conectar remotamente a um projeto 4D Server:

1. Faça uma das seguintes ações:

   - Selecione **Conectar ao 4D Server** na caixa de diálogo do Assistente de Boas-vindas
   - Selecione **Abrir/Projeto Remoto...** no menu **Arquivo** ou no botão **Abrir** da barra de ferramentas.

A caixa de diálogo de conexão do 4D Server aparece. Esta caixa de diálogo possui três abas: **Recentes**, **Disponíveis** e **Personalizado**.

Se o 4D Server estiver conectado à mesma sub-rede que o 4D remoto, selecione **Disponíveis**. O 4D Server inclui um sistema de broadcast integrado que, por padrão, publica o nome dos projetos 4D Server disponíveis na rede. A lista é ordenada por ordem de aparição e atualizada dinamicamente.

![](../assets/en/getStart/serverConnect.png)

Para se conectar a um servidor da lista, clique duas vezes em seu nome ou selecione-o e clique no botão **OK**.

Se o projeto publicado não for exibido na lista **Disponíveis**, selecione **Personalizado**. A página Personalizado permite conectar-se a um servidor publicado na rede usando seu endereço de rede e atribuindo-lhe um nome personalizado.

![](../assets/en/Desktop/serverConnect2.png)

- **Nome do projeto**: Define o nome local do projeto 4D Server. Este nome será usado na página **Recentes** ao se referir ao projeto.
- **Endereço de rede**: O endereço IP da máquina onde o 4D Server foi iniciado.
  - Se dois servidores forem executados simultaneamente na mesma máquina, o endereço IP deve ser seguido por dois pontos e o número da porta, por exemplo: `192.168.92.104:19814`.
  - Por padrão, a porta de publicação de um 4D Server é 19813. Este número pode ser modificado nas configurações do Projeto.
- A opção [**Ativar modo de desenvolvimento**](#development-mode) abre a conexão remota em um modo especial de leitura/gravação e requer acesso à pasta do projeto a partir do 4D remoto.
- A opção [**Forçar a atualização dos recursos locais**](#force-the-update-of-the-local-resources) atualiza sistematicamente os recursos locais na máquina cliente ao conectar.

Depois que esta página atribuir um servidor, clicar no botão **OK** permitirá que você se conecte ao servidor.

Uma vez estabelecida a conexão com o servidor, o projeto remoto será listado na aba **Recentes**.


### Aplicativos cliente/servidor mesclados

A conexão de um [**aplicativo cliente/servidor mesclado**](building.md#what-is-a-clientserver-application) é personalizada e seu início é simplificado:

- Para iniciar a parte do servidor, o usuário simplesmente clica duas vezes no [aplicativo servidor](./building.md#build-server-application). O arquivo do projeto não precisa ser selecionado.
- Para iniciar a parte do cliente, o usuário simplesmente clica duas vezes no [aplicativo cliente](./building.md#build-client-application), que se conecta diretamente ao aplicativo servidor. Você pode configurar [**como gerenciar casos em que o servidor não está disponível**](./merged-client-connections.md). 


## Modo de desenvolvimento

### Visão geral e princípios

O **Modo de desenvolvimento** no 4D Server é um modo especial de abertura de projeto que permite acesso de leitura/gravação para aplicações 4D remotas conectadas. O projeto deve estar disponível em modo [**interpretado**](../Concepts/interpreted.md).

Este modo permite que um ou mais desenvolvedores trabalhem simultaneamente no mesmo projeto no ambiente de Design. Quando um projeto é aberto em **Modo de desenvolvimento**:

- Os arquivos do projeto ficam disponíveis para leitura/gravação, permitindo editar métodos, formulários, etc.
- Vários 4D remotos podem abrir simultaneamente os mesmos arquivos de projeto interpretados e editá-los. Um sistema automático de bloqueio impede o acesso concorrente ao mesmo recurso.
- As modificações ficam disponíveis para todos os desenvolvedores remotos. No entanto, não há push automático para os desenvolvedores remotos; eles precisam atualizar para obter as versões mais recentes dos arquivos (uma atualização é feita cada vez que o desenvolvedor alterna do modo design para o modo aplicação, por exemplo, ou seleciona **Salvar tudo** no menu **Arquivo**).

Aqui está uma visão geral da arquitetura do modo de desenvolvimento:

![](../assets/en/Desktop/develop-mode.png)


:::note Compatibilidade

Este recurso foi projetado para equipes de desenvolvimento de pequeno porte que estão acostumadas a trabalhar com bancos de dados binários e desejam se beneficiar dos recursos de projeto mantendo sua organização atual. No entanto, para desenvolvimento multiusuário em projetos 4D, recomendamos o uso de uma arquitetura padrão onde os desenvolvedores trabalham em suas máquinas e gerenciam seu trabalho usando ferramentas de repositório de controle de versão (Git, SVN, etc.). Esta organização oferece grande flexibilidade, permitindo que os desenvolvedores trabalhem em diferentes branches, além de comparar, mesclar ou reverter modificações.

:::


:::tip Post relacionado no blog

[Desenvolvendo Concorrentemente no 4D Server em Modo Projeto](https://blog.4d.com/developing-concurrently-on-4d-server-in-project-mode/)

:::


### Ativando o modo de desenvolvimento

Para usar este modo, selecione a opção **Ativar modo de desenvolvimento** na [caixa de diálogo de conexão](#standard-connection-dialog) a partir do seu 4D remoto. Você será solicitado a **Selecionar arquivo de projeto 4D**: é necessário selecionar o arquivo [.project](../Project/architecture.md#applicationname4dproject-file) que o 4D Server abriu. Se você selecionar um arquivo diferente, uma caixa de diálogo de alerta avisará que o modo de desenvolvimento não está disponível. Isso significa que o 4D remoto deve ter acesso à pasta do projeto pela rede (toda a pasta do projeto deve ser compartilhada, ou seja, a pasta raiz do projeto).

:::caution

Por razões de desempenho com esta configuração, é altamente recomendado que a pasta do projeto seja armazenada em um servidor de arquivos dedicado (por exemplo, um NAS) em uma rede local.

:::

:::note

Quando tanto o servidor quanto o 4D remoto estão na mesma máquina, [regras adicionais se aplicam](#using-4d-and-4d-server-on-the-same-machine).

:::

### Usando 4D e 4D Server na mesma máquina

Quando o 4D se conecta a um 4D Server na mesma máquina, o aplicativo se comporta como o 4D em modo monousuário e o ambiente de design permite editar os arquivos do projeto. Este recurso permite desenvolver um aplicativo cliente/servidor no mesmo contexto do contexto de implantação.

> Quando o 4D se conecta a um 4D Server na mesma máquina, o **modo de desenvolvimento** é ativado automaticamente, independentemente do status do [Modo de desenvolvimento](#development-mode).

Cada vez que o 4D executa uma ação **Salvar tudo** a partir do ambiente de design (explicitamente pelo menu **Arquivo** ou implicitamente ao alternar para o modo aplicação, por exemplo), o 4D Server recarrega os arquivos do projeto de forma síncrona. O 4D aguarda o 4D Server terminar de recarregar os arquivos do projeto antes de continuar.

No entanto, é preciso prestar atenção às seguintes diferenças de comportamento em relação à [arquitetura padrão de projeto](../Project/architecture.md):

- a pasta userPreferences.{username} usada pelo 4D não é a mesma pasta usada pelo 4D Server na pasta do projeto. Em vez disso, é uma pasta dedicada, chamada "userPreferences", armazenada na pasta de sistema do projeto (ou seja, o mesmo local de quando se abre um projeto .4dz).
- a pasta usada pelo 4D para dados derivados não é a pasta chamada "DerivedData" na pasta do projeto. Em vez disso, é uma pasta dedicada chamada "DerivedDataRemote" localizada na pasta de sistema do projeto.
- o arquivo catalog.4DCatalog não é editado pelo 4D, mas pelo 4D Server. As informações do catálogo são sincronizadas usando requisições cliente/servidor
- o arquivo directory.json não é editado pelo 4D, mas pelo 4D Server. As informações do diretório são sincronizadas usando requisições cliente/servidor
- o 4D utiliza seus próprios componentes e plug-ins internos em vez dos do 4D Server.

> Não é recomendado instalar plug-ins ou componentes no nível do aplicativo 4D ou 4D Server.


## Sincronizando arquivos do projeto

### Atualizando arquivos do projeto no servidor

O 4D Server cria automaticamente e envia para as máquinas remotas uma versão [.4dz](building.md#build-compiled-structure) do arquivo de projeto *.4DProject* (não compactado) em modo interpretado.

- Uma versão .4dz atualizada do projeto é produzida automaticamente quando necessário, *ou seja*, quando o projeto foi modificado e recarregado pelo 4D Server. O projeto é recarregado:
  - automaticamente, quando a janela do aplicativo 4D Server vem para frente do sistema operacional ou quando o aplicativo 4D na mesma máquina salva uma modificação (veja abaixo).
  - quando o comando [`RELOAD PROJECT`](../commands/reload-project) é executado. Chamar este comando é necessário, por exemplo, quando você fez pull de uma nova versão do projeto da plataforma de controle de versão.

### Atualizando arquivos do projeto em máquinas remotas

Quando uma versão .4dz atualizada do projeto foi produzida no 4D Server, as máquinas 4D remotas conectadas devem sair e reconectar ao 4D Server para se beneficiarem da versão atualizada.

### Forçar a atualização dos recursos locais  

Esta opção provoca a atualização sistemática dos recursos locais na máquina cliente ao conectar. Os recursos locais são as informações estruturais relacionadas ao projeto que são armazenadas em cada máquina cliente.

Como regra, a atualização dos recursos locais é automática na máquina remota cada vez que ela se conecta, quando a estrutura do banco de dados foi modificada entre duas conexões. Na maioria das vezes, esta opção é desnecessária. No entanto, em certos casos específicos, pode ser necessário forçar a atualização.


