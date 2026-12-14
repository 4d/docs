---
id: clientServer
title: Desenvolvimento
---

Esta seção descreve especificidades e recursos relacionados ao desenvolvimento de aplicações 4D cliente/servidor.

:::info

Veja também [Otimizações ORDA cliente/servidor](../ORDA/client-server-optimization.md).   

:::


## Local de execução do código

Em uma aplicação cliente/servidor, é importante saber onde seu código será realmente executado: **lado do servidor** ou **lado do cliente**. O local de execução é crucial quando você deseja implementar código relacionado à sessão do usuário, compartilhar informações entre processos, acessar dados, etc.

A tabela a seguir resume onde o código é executado por padrão e como alternar seu local de execução (se permitido). Observe que **local** significa que o código será executado na máquina de onde ele é realmente chamado.

|Code|Default execution|How to switch|
|---|---|---|
|[ORDA data model functions](../ORDA/ordaClasses.md)|server|use `local` keyword in function definition|
|ORDA computed attribute functions [`get()`](../ORDA/ordaClasses.md#function-get-attributename), [`set()`](../ORDA/ordaClasses.md#function-set-attributename)|server|use `local` keyword in function definition|
|ORDA computed attribute functions [`query()`](../ORDA/ordaClasses.md#function-query-attributename), [`orderBy()`](../ORDA/ordaClasses.md#function-orderby-attributename)|server|n/a|
|ORDA event functions [(general)](../ORDA/orda-events.md)|server|n/a|
|ORDA event function [`constructor()`](../ORDA/ordaClasses.md#class-constructor-1)|local|n/a|
|ORDA event function [`event touched()`](../ORDA/orda-events.md#function-event-touched)|server|use `local` keyword in function definition|
|[User class functions](../Concepts/classes.md#function)|local|n/a|
|[Shared or session singleton function](../Concepts/classes.md#singleton-classes)|local|use `server` keyword in function definition|
|[Trigger](#triggers)|server|n/a|
|Project method called from a client|client|check [**Execute on server** option](../Project/project-method-properties.md#execute-on-server). The code is executed in the twin process of the [user session process](./sessions.md#remote-user-sessions)|
|||call [`Execute on server`](../commands/execute-on-server) command. The code is executed in the [Stored procedures session](./sessions.md#stored-procedure-sessions) |
|Project method called from a [stored procedure](#stored-procedures) on the server|server|call [`EXECUTE ON CLIENT`](../commands/execute-on-client) command. The target client must have been [registered](../commands/register-client) |
|Object method|local|n/a|
|Database methods:<ul><li>[On Backup Shutdown](../commands-legacy/on-backup-shutdown-database-method.md)</li><li>[On Backup Startup](../commands-legacy/on-backup-startup-database-method.md)</li><li>[On Server Close Connection](../commands-legacy/on-server-close-connection-database-method.md)</li><li>[On Server Open Connection](../commands-legacy/on-server-open-connection-database-method.md)</li><li>[On Server Shutdown](../commands-legacy/on-server-shutdown-database-method.md)</li><li>[On Server Startup](../commands-legacy/on-server-startup-database-method.md)</li><li>[On SQL Authentication](../commands-legacy/on-sql-authentication-database-method.md)</li><li>[On Web Authentication](../commands-legacy/on-web-authentication-database-method.md)</li><li>[On Web Connection](../commands-legacy/on-web-connection-database-method.md)</li></ul>|server|n/a|
|Database methods:<ul><li>[On Startup](../commands-legacy/on-startup-database-method.md)</li><li>[On Exit](../commands-legacy/on-exit-database-method.md)</li><li>[On Drop](../commands-legacy/on-drop-database-method.md)</li></ul>|client|n/a|

## Triggers

[Triggers](../Develop/triggers) são executados na máquina onde o mecanismo do banco de dados está realmente localizado. Com o 4D Server, triggers são executados no contexto de processos em execução na máquina do servidor, e não na máquina do cliente. Mais especificamente, eles são executados no contexto dos processos "gêmeos" dos processos de usuário que chamam a operação do banco de dados. Esses processos gêmeos compartilham o contexto do banco de dados com o processo do usuário na máquina cliente (em particular, o estado das transações e o bloqueio de registros), mas não compartilham o contexto da linguagem (variáveis, processos, conjuntos, seleções atuais). Note, no entanto, que o registro atual da tabela do trigger é o mesmo em todos os contextos.

:::note

No servidor, um trigger é executado no processo responsável pela ação associada (criar/atualizar/excluir). Se a ação foi disparada a partir de um [processo preemptivo no servidor](../Develop/preemptive.md) (por exemplo, um stored procedure, uma requisição http em modo de sessão escalável), então o trigger será executado no mesmo processo preemptivo. Mas, se a ação foi disparada a partir de um 4D remoto, então o trigger será executado no processo gêmeo, que está sempre em modo cooperativo (um processo gêmeo é compartilhado para todas as chamadas de um usuário).

:::


## Stored procedures

A stored procedure do 4D é um método de projeto que executa um método de processo em um processo em execução na máquina do servidor (ou em qualquer máquina cliente registrada), em vez de na máquina cliente que lançou o método.

Com o 4D em modo local, ao usar um comando como [`New process`](../commands/new-process), você pode iniciar um processo de usuário no qual pode executar um método. Este método é chamado de [process method](../Project/project-method-properties.md#process-methods). Você pode fazer o mesmo com o 4D Server, em uma máquina cliente. Além disso, usando o comando [`Execute on server`](../commands/execute-on-server) na máquina do servidor, você pode iniciar um processo de usuário no qual pode executar um método. Além disso, ao usar o comando [`EXECUTE ON CLIENT`](../commands/execute-on-client), você pode executar um método em outro processo em um cliente diferente. Em ambos os casos, o método é chamado de **stored procedure**, e (por analogia) o processo iniciado na máquina do servidor ou em outro cliente também é chamado de stored procedure.

:::note

Todos os stored procedures em execução no servidor [compartilham a mesma sessão virtual de usuário](./sessions.md#stored-procedure-sessions).

:::

### Arquitetura

Como um processo regular, um stored procedure tem seu próprio ambiente:

- Seleção atual por tabela: Cada stored procedure tem uma seleção atual separada. Uma tabela pode ter uma seleção atual diferente em diferentes stored procedures.
- Registro atual por tabela: Cada tabela pode ter um registro atual diferente em cada stored procedure.
- Variáveis: Cada stored procedure tem suas próprias variáveis de processo. Variáveis de processo são reconhecidas apenas dentro do domínio de seu stored procedure nativo.
- Tabela padrão: Cada stored procedure tem sua própria tabela padrão.
- Conjuntos de processo: Cada stored procedure tem seus próprios conjuntos de processo.
- On Error Call: Cada stored procedure tem seu próprio método de tratamento de erro.
- Janela do depurador: Cada stored procedure pode ter sua própria janela do depurador.

Em termos de interface do usuário, um stored procedure pode abrir janelas e exibir dados (ou seja, [`DISPLAY RECORD`](../commands/display-records)). Um stored procedure executado em uma máquina cliente 4D permite entrada de dados. Por outro lado, um stored procedure executado no servidor não pode invocar interface de entrada de dados; não há kernel de entrada de dados na máquina do servidor.

Você pode iniciar tantos stored procedures quanto o sistema autorizar (hardware e memória). Na verdade, a máquina 4D Server deve ser vista como uma máquina que não apenas responde a clientes 4D e navegadores web, mas também executa processos que interagem com outros processos em execução na máquina do servidor e em máquinas 4D remotas.

:::note

A propriedade de método [**Execute on Server**](../Project/project-method-properties.md#execute-on-server) também pode ser usada para executar um método em um processo no servidor, mas o método usa o processo "gêmeo" do processo cliente neste caso, o que significa, mais particularmente, que ele pode aproveitar o ambiente desse processo cliente. Neste caso, não é um stored procedure do 4D.

:::

### O que um Stored Procedure faz?

Exceto pela entrada de dados para stored procedures executados no servidor, praticamente todas as capacidades de processos e da linguagem 4D se aplicam aos stored procedures.

Um stored procedure pode adicionar, consultar, ordenar, atualizar ou excluir dados. Um stored procedure pode acessar documentos em disco, trabalhar com BLOBs, imprimir registros e assim por diante. Basta pensar que, em vez de fazer algo em uma máquina 4D local, você está fazendo isso na máquina do servidor ou em uma ou várias máquinas cliente 4D.

Uma vantagem óbvia dos stored procedures executados no servidor é que, de fato, um stored procedure é executado localmente na máquina do servidor, a máquina onde o mecanismo do banco de dados está localizado. Por exemplo, um [`APPLY TO SELECTION`](../commands/apply-to-selection) não é eficiente pela rede, mas é dentro de um stored procedure.

Stored procedures executados em uma ou várias máquinas cliente permitem otimizar a repartição de tarefas e a comunicação entre várias máquinas cliente. Consulte o comando [`REGISTER CLIENT`](../commands/register-client) para um exemplo de stored procedures executados em vários clientes.

No entanto, a vantagem mais importante da arquitetura de stored procedure é a dimensão adicional que ela dá ao 4D Server. Usando stored procedures, você pode implementar seus próprios serviços personalizados do 4D Server. O único limite é sua imaginação.

### O que um stored procedure não faz?

De modo geral, stored procedures executados no servidor não devem lidar com itens de interface (como menus, janelas, formulários...). De fato, a interface não é gerenciada no lado do servidor.

Todos os comandos que podem gerar caixas de diálogo modais na máquina do servidor (por exemplo, [`Open document`](../commands/open-document) com uma string vazia como primeiro parâmetro) devem ser evitados. Lembre-se de que nem sempre há um usuário em frente à tela do servidor, e a exibição de uma caixa de diálogo modal que exige uma ação do usuário pode levar a aplicação a ficar bloqueada por algum tempo.

### Comandos proibidos no servidor

Aqui está a lista de comandos que NÃO devem ser usados dentro de stored procedures executados no servidor. Se um dos comandos a seguir for usado dentro de um stored procedure, um alerta será exibido indicando que este comando não pode ser executado no 4D Server. O erro #67 é retornado; ele pode ser interceptado por meio de um método instalado no comando [`ON ERR CALL`](../commands/on-err-call).

[`ADD RECORD`](../commands/add-record)   
[`APPEND MENU ITEM`](../commands/append-menu-item)   
[`POST OUTSIDE CALL`](../commands/post-outside-call)   
[`CHANGE LICENSES`](../commands/change-licenses)   
[`Count menu items`](../commands/count-menu-items)   
[`Count menus`](../commands/count-menus)   
[`DELETE MENU ITEM`](../commands/delete-menu-item)   
[`DISABLE MENU ITEM`](../commands/disable-menu-item)   
[`DISPLAY SELECTION`](../commands/display-selection)   
[`EDIT ACCESS`](../commands/edit-access)   
[`ENABLE MENU ITEM`](../commands/enable-menu-item)   
[`FILTER EVENT`](../commands/filter-event)   
[`Get menu item`](../commands/get-menu-item)   
[`Get menu item key`](../commands/get-menu-item-key)   
[`Get menu item mark`](../commands/get-menu-item-mark)   
[`Get menu item style`](../commands/get-menu-item-style)   
[`Get menu title`](../commands/get-menu-title)   
[`SET PICTURE TO LIBRARY`](../commands/set-picture-to-library)  
[`INSERT MENU ITEM`](../commands/insert-menu-item)   
[`Menu selected`](../commands/menu-selected)   
[`MODIFY RECORD`](../commands/modify-record)   
[`MODIFY SELECTION`](../commands/modify-selection)   
[`ON EVENT CALL`](../commands/on-event-call)   
[`QUERY BY EXAMPLE`](../commands/query-by-example)  
[`QR REPORT`](../commands/qr-report)   
[`REMOVE PICTURE FROM LIBRARY`](../commands/remove-picture-from-library)  
[`SET MENU ITEM`](../commands/set-menu-item)   
[`SET MENU ITEM SHORTCUT`](../commands/set-menu-item-shortcut)   
[`SET MENU ITEM MARK`](../commands/set-menu-item-mark)  
[`SET MENU ITEM STYLE`](../commands/set-menu-item-style)   
[`SET PICTURE TO LIBRARY`](../commands/set-picture-to-library)   
[`SET USER ALIAS`](../commands/set-user-alias)   
[`SHOW MENU BAR`](../commands/show-menu-bar)   

### Comandos sem efeito no servidor

Os seguintes comandos não têm efeito quando são executados dentro de um stored procedure no servidor. Nenhum código de erro específico é retornado.

[`GRAPH`](../commands/graph)   
[`MESSAGES OFF`](../commands/messages-off)   
[`MESSAGES ON`](../commands/messages-on)   
[`SET MENU BAR`](../commands/set-menu-bar)   
[`SHOW TOOL BAR`](../commands/show-tool-bar)   

### Como iniciar um Stored Procedure

No 4D, você pode iniciar manualmente um stored procedure na caixa de diálogo **Executar Método**:

![](../assets/en/Desktop/execute-method.png)

Você pode executá-lo no 4D Server ou em outra máquina cliente 4D. Observe que, para exibir as máquinas cliente 4D nesta lista, elas devem ter sido primeiro [registradas](#stored-procedures-on-client-machines).

- Também no 4D, você pode iniciar programaticamente um stored procedure usando os comandos [`Execute on server`](../commands/execute-on-server) ou [`EXECUTE ON CLIENT`](../commands/execute-on-client).
- Um método executado no 4D Server (método de banco de dados, método com o atributo **Execute on Server** ou stored procedure) pode iniciar um stored procedure usando [`Execute on server`](../commands/execute-on-server), [`New process`](../commands/new-process) ou [`EXECUTE ON CLIENT`](../commands/execute-on-client).

:::note

Não é possível usar os comandos de gerenciamento de processos [`DELAY PROCESS`](../commands/delay-process), [`PAUSE PROCESS`](../commands/pause-process) e [`RESUME PROCESS`](../commands/resume-process) a partir de um 4D remoto com stored procedures no servidor.

:::

### Comunicação entre Stored Procedures e processos de usuário

Stored procedures podem se comunicar entre si usando:

- o objeto compartilhado [`session.storage`](../API/SessionClass.md#storage) da [Stored Procedures Session](../Desktop/sessions.md#stored-procedure-sessions)
- [semaforos](../Develop/processes.md#semaphores) locais ou globais
- registros
- comandos [`GET PROCESS VARIABLE`](../commands/get-process-variable), [`SET PROCESS VARIABLE`](../commands/set-process-variable) e [`VARIABLE TO VARIABLE`](../commands/variable-to-variable)
- (*obsoleto*) variáveis interprocessos, conjuntos interprocessos e seleções nomeadas interprocessos

Lembre-se de que os comandos 4D atuam no escopo da máquina do servidor que está executando o stored procedure (servidor ou clientes) da mesma forma que atuam no escopo de uma máquina cliente.

:::note

O mecanismo [`POST OUTSIDE CALL`](../commands/post-outside-call) e [`Outside call`](../commands/outside-call) não tem significado na máquina do servidor, pois stored procedures não têm interface de usuário com entrada de dados.

:::

Processos de usuário cliente (processos em execução em uma máquina cliente) podem ler e escrever as variáveis de processo (\*) de um stored procedure, usando os comandos [`GET PROCESS VARIABLE`](../commands/get-process-variable), [`SET PROCESS VARIABLE`](../commands/set-process-variable) e [`VARIABLE TO VARIABLE`](../commands/variable-to-variable).

(\*) assim como a variável interprocesso da máquina do servidor.

Importante: a comunicação de processos "entre máquinas", fornecida pelos comandos [`GET PROCESS VARIABLE`](../commands/get-process-variable), [`SET PROCESS VARIABLE`](../commands/set-process-variable) e [`VARIABLE TO VARIABLE`](../commands/variable-to-variable), é possível apenas do cliente para o servidor. Sempre é um processo cliente que lê ou escreve as variáveis de um stored procedure.

### Stored procedures em máquinas cliente

Stored procedures podem ser executados em uma ou várias máquinas cliente 4D. Stored procedures em máquinas cliente são executados da mesma forma que stored procedures no servidor, exceto que no cliente eles podem invocar entrada de dados com comandos legados como [`ADD RECORD`](../commands/add-record).

Qualquer máquina cliente executando stored procedures disparados por um servidor ou outra máquina cliente deve ser explicitamente registrada para esta sessão. Existem duas maneiras de registrar um cliente: pode ser registrado automaticamente ao conectar ou via programação.

- Registrar automaticamente cada máquina cliente 4D conectando ao 4D Server: marque a caixa [**Register Clients at Startup For Execute On Client**](../settings/client-server.md#register-clients-at-startup-for-execute-on-client) na caixa de diálogo de configurações. Quando esta opção está marcada, cada máquina cliente 4D conectando à aplicação é automaticamente referenciada com o 4D Server como sendo capaz de executar stored procedures. Um processo do tipo 4D Client nomeado de acordo com a máquina cliente é criado no servidor. Um processo equivalente também é criado em cada máquina cliente.
- Registrar 4D Client via programação: você pode registrar uma ou várias máquinas cliente via programação, permitindo selecionar as máquinas cliente que precisam ser registradas e definir seu nome de registro. Use o comando [`REGISTER CLIENT`](../commands/register-client), que permite registrar uma máquina cliente com qualquer nome.
- Cancelar o registro do 4D Client: independentemente de como as máquinas cliente foram registradas, você pode cancelá-las para a sessão atual usando o comando [`UNREGISTER CLIENT`](../commands/unregister-cient) para um determinado cliente. O processo de registro (nomeado de acordo com o cliente) desaparece do grupo de processos de usuário na máquina do servidor, bem como no cliente.

Você pode obter a lista e a distribuição de tarefas (número de métodos ainda a serem executados) para os clientes registrados para uma determinada sessão usando o comando [`GET REGISTERED CLIENTS`](../commands/get-registered-clients).


## Variáveis

Como todos os processos, cada stored procedure, método de banco de dados e trigger tem sua própria tabela de variáveis de processo. Essas variáveis de processo podem ser criadas e usadas dinamicamente durante cada fase de execução.

O 4D Server mantém uma tabela de [variáveis interprocessos](../Concepts/variables.md#interprocess-variables) (*obsoleto*). O escopo dessas variáveis é a máquina do servidor. Ao executar um banco de dados compilado, a definição da tabela de variáveis interprocessos é comum entre o servidor e todas as máquinas clientes, cada máquina tendo sua própria instância.

## Sets e Seleções Nomeadas

- Sets/seleções nomeadas de processo: Um objeto de processo só pode ser acessado pelo processo em que foi criado e, se foi criado em um processo cliente, pelo processo "gêmeo" criado no servidor. Os conjuntos de processo são apagados assim que o método de processo termina. Objetos de processo não precisam de nenhum prefixo especial no nome.
- Sets/seleções nomeadas interprocessos (*obsoleto*): Um objeto interprocesso é visível para todos os processos na máquina (cliente ou servidor) onde foi criado. Um set ou seleção nomeada é um objeto interprocesso se o nome do set for precedido pelos símbolos (\<>) — um sinal de “menor que” seguido por um sinal de “maior que”.
- Sets/seleções nomeadas locais/cliente: Um objeto local/cliente só é visível no processo onde foi criado. O nome de um objeto local/cliente é precedido pelo cifrão ($).
  Nota: Embora seu nome não comece com `$`, o set de sistema `UserSet` é um set local/cliente.

A tabela a seguir indica os princípios relativos à visibilidade de seleções nomeadas e sets de acordo com onde são criados (a tabela é idêntica para ambos os tipos de objetos):

| | Client Process | Other client processes | Server process | Other server processes |
|--------------------------|----------------|------------------------|----------------|------------------------|
| **Created in a client process** | | | | |
| `$test` | x | | | |
| `test` | x | | x (Trigger) | |
| `<>test` | x | x | | |
| **Created in a server process** | | | | |
| `$test` | | | x | |
| `test` | | | x | |
| `<>test` | | | x | x |

x = visível

Você precisa manter essa matriz de visibilidade em mente dependendo das operações que deseja realizar. Por exemplo, se quiser fazer uma operação do tipo [`DIFFERENCE`](../commands/difference), [`INTERSECTION`](../commands/intersection) ou [`UNION`](../commands/union), certifique-se de que todos os sets estejam visíveis na máquina que está realizando a operação.

## Atributo Execute on Server

O atributo **Execute on Server** do método de projeto pode ser definido usando a caixa de diálogo de configuração em lote de atributos, bem como a [caixa de diálogo Propriedades do Método](../Project/project-method-properties.md#execute-on-server). Quando esta opção está marcada, o método de projeto é sempre executado no servidor, independentemente de como é chamado.

### Contexto de Execução

Quando este atributo está marcado, o contexto de execução do método de projeto é comparável ao dos [triggers](#triggers): o método no servidor compartilha o mesmo contexto de banco de dados que o contexto correspondente no lado do cliente para bloqueio de registros e para transações, mas não o mesmo contexto de linguagem (variáveis de processo, sets, seleções atuais). No entanto, ao contrário de um trigger, um método executado no servidor não compartilha o registro atual com o contexto do cliente.
Todos os [parâmetros do método](../Concepts/parameters.md) são enviados para o servidor e o valor de retorno, se houver, é retornado ao cliente.

Ao contrário do comando [`Execute on server`](../commands/execute-on-server), esta opção não cria um processo no servidor. O 4D Server usa o processo "gêmeo" do processo cliente que solicitou a execução. Além disso, esta opção simplifica o princípio de delegar a execução de um método no servidor, já que a transferência de parâmetros é realizada automaticamente em ambas as direções, como em uma chamada de método "normal". O comando [`Execute on server`](../commands/execute-on-server) funciona de forma assíncrona, portanto requer mais programação e faz uso de [semaforos](../Develop/processes.md#semaphores) para leitura dos resultados.

### Comandos utilizáveis

Métodos com o atributo "Execute on Server" estão sujeitos às mesmas regras que os [stored procedures](#stored-procedures) no que diz respeito ao uso de comandos da linguagem 4D.

### Ponteiros

Se você passar um ponteiro para uma variável (variável simples, array ou elemento de array), o valor apontado também é enviado para o servidor. Se o valor apontado for modificado no servidor pelo método, o valor modificado é retornado ao cliente para atualizar a variável correspondente no lado do cliente.
Ponteiros para uma tabela ou campo são enviados como referências (número da tabela, número do campo). O valor do registro atual não é trocado automaticamente.

:::note

Esta opção funciona da mesma forma em [modo interpretado e em modo compilado](../Concepts/interpreted.md).

:::

### Exemplo

Aqui está o código para o método de projeto *MyAppli* que possui o atributo "Execute on Server":

```4d
 #DECLARE($table: Pointer; $field: Pointer; $array: Pointer; $search: Text) -> $result : Integer
 
  //Search and send back values for each record
 QUERY($table->;$field->=$search)
 While(Not(End selection($table->)))
    APPEND TO ARRAY($array->;myFormula($table))
    NEXT RECORD($table->)
 End while
 UNLOAD RECORD($table->)
 $result:=Records in selection($table->)
```

No lado do cliente, o método é chamado da seguinte forma:

```4d
 ARRAY TEXT(myArray;0)
 var $vlnum:=MyAppli(->[Table_1] ;->[Table_1]Field_1 ;->myArray;"to find")
```

## Pasta Resources

A [pasta **Resources**](../Project/architecture.md#resources) de um projeto pode ser usada para compartilhar dados personalizados (imagens, arquivos, subpastas, etc.) entre a máquina do servidor e todas as máquinas cliente. Na máquina do servidor, a pasta **Resources** deve estar localizada simplesmente no primeiro nível da [pasta raiz do projeto](../Project/architecture.md).

Todos os mecanismos de referência associados à pasta **Resources** são suportados no modo cliente/servidor (pasta .lproj, XLIFF, imagens e assim por diante).

Cada cliente possui uma cópia local desta pasta. O conteúdo da pasta local é automaticamente sincronizado com o do servidor cada vez que o cliente se conecta.

Além disso, as máquinas cliente podem ser dinamicamente "notificadas" durante uma sessão quando o conteúdo da pasta **Resources** da aplicação do servidor é modificado por um desenvolvedor. Esta notificação pode ser disparada:

- automaticamente pelo servidor, dois minutos após a última modificação feita por um cliente (esse atraso ajuda a evitar notificações inoportunas no caso de muitos arquivos estarem sendo copiados).
- manualmente via o comando **Notify clients** no menu de ação do [**Resources explorer**](https://doc.4d.com/4Dv20/4D/20.2/Using-the-Resources-explorer.300-6750254.en.html) na Toolbox da máquina cliente de origem da modificação.
- por programação, via o comando [`NOTIFY RESOURCES FOLDER MODIFICATION`](../commands/notify-resources-folder-notification). Este comando é útil quando o conteúdo da pasta **Resources** é modificado na máquina do servidor via um stored procedure.

No lado do cliente, a forma como a notificação de quaisquer modificações será tratada depende do valor da configuração [**Update "Resources" folder during a session**](../settings/client-server.md#update-resources-folder-during-a-session). Isso também pode ser definido individualmente via o seletor [`Auto synchro resources folder`] do comando `SET DATABASE PARAMETER`](../commands/set-database-parameter#auto-synchro-resources-folder-48). Três opções estão disponíveis: **sem sincronização**, **sincronização automática** ou **perguntar**. Para mais informações, consulte a seção [**Network and Client-Server options**](../settings/client-server.md#update-resources-folder-during-a-session).

Por fim, cada máquina cliente pode se sincronizar com o servidor a qualquer momento via o comando **Update Local Resources** no menu de ação do [Resources explorer](https://doc.4d.com/4Dv20/4D/20.2/Resources-explorer.200-6750091.en.html).
