---
id: cs-get-started
title: Primeiros passos
slug: /Desktop/clent-server-getting-started
description: Este tutorial mostra rapidamente como construir e usar um aplicativo desktop cliente/servidor com 4D Server, utilizando arquitetura de projeto, tecnologia ORDA e formulários vinculados a uma entity selection.

---

Este tutorial mostra rapidamente como construir e usar um aplicativo desktop cliente/servidor com 4D Server, utilizando:

- a [**arquitetura de projeto**](../Project/architecture.md) (`.4DProject`);
- a tecnologia [**ORDA**](../ORDA/overview.md) (`ds`, dataclasses, entities, entity selections, classes do modelo de dados) para acessar dados;
- formulários com [**list box**](../FormObjects/listbox_overview.md) vinculados a uma entity selection.

Você irá criar um projeto no servidor diretamente pelo 4D Server, conectar-se a ele, definir uma tabela, inserir e consultar dados com ORDA, criar um menu e um formulário, depois trabalhar com vários usuários e ver como o 4D Server gerencia o acesso concorrente.


## Verificando sua instalação

Você precisa de pelo menos:

- uma máquina com **4D Server**, **4D** e um navegador web instalados;
- uma segunda máquina com **4D** instalado e TCP/IP configurado (opcional para a maior parte do tutorial, necessário para a seção "Trabalhando simultaneamente com vários clientes 4D").
- uma licença de desenvolvedor 4D para poder abrir uma estrutura 4D.


## Criando um projeto em branco no servidor

> Sua licença do 4D Server deve estar ativada. Usar o 4D em modo remoto não requer licença na máquina cliente: as licenças são gerenciadas na máquina do 4D Server.

1. Inicie o **4D Server**. No primeiro lançamento, a caixa de diálogo de ativação é exibida. Depois disso, uma janela em branco é exibida a cada inicialização ([configurável nas Preferências do aplicativo](../Preferences/general.md#at-startup)).
2. Escolha **Arquivo > Novo > Projeto...** no 4D Server. Uma caixa de diálogo padrão de salvamento aparece.
3. Escolha um local, digite **Employees** como nome e clique em **Salvar**.

O 4D Server cria a pasta do projeto no local selecionado, que contém em particular:

```
Employees/
├── Project/
│   ├── Employees.4DProject
│   └── Sources/            (catalog.4DCatalog, settings, Methods, Classes, Forms...)
├── Data/
└── Logs/
```

A [janela de administração do 4D Server](../ServerWindow/monitor.md) aparece então na página **Monitor**, que exibe informações dinâmicas sobre o servidor. As páginas **Sessions** e **Processes** indicam, respectivamente, o número de usuários conectados (zero por enquanto) e os processos atualmente em execução; eles são criados pelo engine e pelos servidores integrados (aplicação, HTTP, SOAP, SQL).

O projeto agora está disponível para conexões remotas do 4D. Conexões HTTP/REST não estão habilitadas por padrão.


## Conectando ao projeto do servidor com um cliente 4D

Um projeto aberto pelo 4D Server pode ser acessado por um cliente 4D de três maneiras:

| Modo | Uso | Acesso aos arquivos do projeto |
|---|---|---|
| **4D na mesma máquina que o 4D Server** | Este tutorial, desenvolvimento solo em contexto de implantação | Leitura/escrita (modo de desenvolvimento ativado automaticamente) |
| **4D remoto, padrão** | Teste de aplicação | Somente leitura (recebe a versão `.4dz` do projeto) |
| **4D remoto com "Ativar modo de desenvolvimento"** | Desenvolvimento em equipe | Leitura/escrita; a pasta do projeto deve ser compartilhada na rede e acessível pelos clientes |

Para este tutorial, **conecte o 4D na mesma máquina do servidor**:

1. Inicie o aplicativo **4D** instalado na mesma máquina do 4D Server.
2. Na caixa de diálogo do Assistente de Boas-vindas, clique em **Conectar ao 4D Server**, ou escolha **Arquivo > Abrir > Projeto Remoto...**.
3. Abra a guia **Disponível**: o projeto **Employees** deve aparecer. Selecione-o e clique em **OK**.

O projeto é aberto no modo Design. Como [4D e 4D Server estão rodando na mesma máquina](./cs-connect.md#using-4d-and-4d-server-on-the-same-machine), você pode modificar os arquivos do projeto.


### Atividade do servidor

Na janela de administração do 4D Server, o número de usuários conectados agora é um (1), e novos processos aparecem (o processo principal e o processo de design). Você pode filtrar a lista com os botões **User processes**, **4D processes**, **Spare processes** e a área de filtro.

### Salvando e recarregando

Cada vez que você executa **Salvar tudo** no ambiente Design (no menu **Arquivo**, ou implicitamente ao alternar para o modo Aplicação), o 4D Server **recarrega** os arquivos do projeto de forma síncrona. Outras máquinas 4D remotas conectadas devem se desconectar e reconectar para obter a versão atualizada.


## Definindo a estrutura

1. No cliente 4D, escolha **Design > Estrutura do Banco de Dados**. A janela de Estrutura está vazia.
2. Crie uma tabela: clique no botão **+** da janela de Estrutura e escolha **Tabela**, ou clique com o botão direito e escolha **Adicionar tabela**.
3. Renomeie para **Employee**.
4. Adicione os seguintes campos:

	| Campo | Tipo |
	|---|---|
	| `LastName` | Texto |
	| `FirstName` | Texto |
	| `Salary` | Real |
	| `Department` | Texto |

> **Nomenclatura**: com ORDA, nomes de tabelas e campos tornam-se nomes de dataclass e atributos (`ds.Employee`, `$emp.FirstName`) usados em código, formulários e requisições REST. Use nomes simples, sem espaços ou caracteres acentuados.

5. Observe que a tabela recebe automaticamente uma **chave primária** (por padrão um campo `ID`, Longint, auto-incrementado). O ORDA a utiliza para identificar entities (`ds.Employee.get(1)`).

	![](../assets/en/Desktop/getstart-server-table.png)  

6. Escolha **Arquivo > Salvar tudo**: o 4D Server recarrega o projeto.

### Classes do modelo de dados

[Classes do modelo de dados](../ORDA/ordaClasses.md) podem ser estendidas com classes do usuário. O 4D cria automaticamente uma classe vazia em memória para cada objeto do modelo de dados (o datastore, cada dataclass, e sua entity e entity selection). Você cria o arquivo de classe `.4dm` real a partir do Explorer.

Para este tutorial, vamos criar algumas funções básicas de dataclass que usaremos depois:

1. Abra o **Explorer** e vá para a página **Methods**.
2. Clique no menu de opções na parte inferior da janela do Explorer e selecione **Mostrar todas as data classes**. Por padrão, classes ORDA vazias não são exibidas.
3. Expanda a categoria **Classes**. As classes ORDA da tabela `Employee` aparecem esmaecidas (classes vazias), com um ícone específico:
   - `Employee`: a classe dataclass;
   - `EmployeeSelection`: a classe entity selection;
   - `EmployeeEntity`: a classe entity.
4. Clique duas vezes em **`Employee`**. O 4D cria o arquivo `Employee.4dm` em `Project\Sources\Classes\`, adiciona a linha `Class extends DataClass` e o abre no Editor de Código. O nome da classe não fica mais esmaecido no Explorer.
5. Adicione a função de dataclass `importSamples()` abaixo da linha `Class extends DataClass` (veja o código abaixo).


```4d title="Project\Sources\Classes\Employee.4dm"
Class extends DataClass

Function importSamples() : Integer
	var $rows : Collection
	var $sel : cs.EmployeeSelection

	$rows:=New collection
	$rows.push(New object("LastName"; "Parker"; "FirstName"; "Arthur"; "Salary"; 40000; "Department"; "Engineering"))
	$rows.push(New object("LastName"; "Howard"; "FirstName"; "Mike"; "Salary"; 39500; "Department"; "Engineering"))
	$rows.push(New object("LastName"; "Smith"; "FirstName"; "John"; "Salary"; 32500; "Department"; "Production"))
	$rows.push(New object("LastName"; "Doe"; "FirstName"; "Jane"; "Salary"; 43000; "Department"; "Engineering"))
	$rows.push(New object("LastName"; "Harrison"; "FirstName"; "Bill"; "Salary"; 34250; "Department"; "Production"))
	$rows.push(New object("LastName"; "Jones"; "FirstName"; "Louise"; "Salary"; 35000; "Department"; "Production"))

	$sel:=This.fromCollection($rows)
	return $sel.length
```
6. Clique duas vezes em **`EmployeeSelection`** e adicione o seguinte código abaixo da linha `Class extends EntitySelection`:

```4d title="Project\Sources\Classes\EmployeeSelection.4dm"
Class extends EntitySelection

Function byDepartment($department : Text) : cs.EmployeeSelection
	return This.query("Department = :1"; $department).orderBy("LastName")
```

7. Clique duas vezes em **`EmployeeEntity`** e adicione a seguinte função abaixo da linha `Class extends Entity`. Ela cria um atributo calculado `fullName` [computed attribute](../ORDA/ordaClasses.md#computed-attributes):

```4d title="Project\Sources\Classes\EmployeeEntity.4dm"
Class extends Entity

Function get fullName() : Text
	return This.FirstName+" "+This.LastName
```

Depois de salvar, `cs.EmployeeSelection` e `cs.EmployeeEntity` estão disponíveis como objetos. O atributo calculado `fullName` pode ser usado como qualquer outro atributo: `$emp.fullName`.


## Manipulação de dados com ORDA

Com ORDA, você manipula dados através de objetos. Você pode criar quantas entities e entity selections precisar, ao mesmo tempo. Uma entity é modificada em memória e salva explicitamente com `save()`.

### Inserindo entities

1. Crie um método de projeto chamado **`Tutorial_Data`** (**Arquivo > Novo > Método...** ou use o Explorer):

```4d title="Project\Sources\Methods\Tutorial_Data.4dm"
var $count : Integer

$count:=ds.Employee.importSamples() //nossa função
ALERT(String($count)+" employees created.")
```

2. Clique no botão **Executar o método** no canto superior esquerdo do editor de métodos. As seis entities são criadas no servidor.


### Visualizando entities no servidor

O **Data Explorer** é uma página web que permite navegar, pesquisar e ordenar as entities do seu datastore.

1. No 4D Server, escolha **Data Explorer In Browser** no menu **Window**. O Web Administration Server é iniciado automaticamente se necessário, e seu navegador padrão abre o Data Explorer diretamente.
2. Selecione a dataclass **Employee** no painel esquerdo: as seis entities são listadas. Use a lista de atributos para escolher as colunas a exibir e clique no cabeçalho de uma coluna para ordenar.

	![](../assets/en/Desktop/getstart-server-data-explorer.png)  


3. Para pesquisar, digite uma consulta na área de pesquisa, por exemplo `Department = "Engineering"` ou `Salary > 33000`, depois pressione **Enter**.

Após uma alteração no lado do 4D (entities novas ou modificadas), atualize a página no navegador (**F5**).

:::note

Abrir o Data Explorer a partir do 4D Server é usado aqui apenas para manter este tutorial simples. Na prática, o Data Explorer é utilizado a partir de um 4D remoto (**Data Explorer** ou **Data Explorer In Browser** no menu **Records**). Como a conexão usa HTTPS, é necessário instalar um certificado TLS personalizado previamente (defina sua pasta em **Certificate folder path** nas configurações do Web Administration).

:::


## Adicionando uma barra de menu personalizada e um formulário

Nesta seção você irá criar dois formulários, uma classe de formulário, dois métodos e uma barra de menu personalizada. Em resumo, você irá construir um aplicativo 4D completo.

### A classe de formulário de lista

De volta ao 4D, crie a classe de usuário **`EmployeeList`**:

```4d title="Project\Sources\Classes\EmployeeList.4dm"
property department : Text
property employees : cs.EmployeeSelection
property currentEmployee : cs.EmployeeEntity

Class constructor
	This.department:=""
	This.employees:=ds.Employee.all().orderBy("LastName")
	This.currentEmployee:=Null

Function search()
	If (This.department#"")
		This.employees:=ds.Employee.all().byDepartment(This.department)
	Else
		This.employees:=ds.Employee.all().orderBy("LastName")
	End if

Function showAll()
	This.department:=""
	This.employees:=ds.Employee.all().orderBy("LastName")

Function add()
	M_ADD_EMPLOYEE
	This.search()
```


### O formulário "List"

1. Crie um formulário de projeto chamado **List** (**Arquivo > Novo > Formulário...**), sem tabela.
2. Nas propriedades do formulário, defina **Form Class** como `EmployeeList`: o 4D instancia automaticamente a classe ao abrir o formulário e expõe suas propriedades e funções através de `Form`.
3. Na barra de ferramentas do Editor de Formulários, clique na ferramenta **Builder for entity selection list box** e configure o list box:
   - **Tabela**: `Employee`
   - **Campos**: `LastName`, `FirstName`, `Salary`, `Department` -- ordene-os por arrastar e soltar e desmarque os outros
   - **Expressão**: `Form.employees`

   Clique em **Build widget** para inserir o list box, depois defina sua propriedade **Current item** como `Form.currentEmployee`.
4. Adicione um campo de entrada **Department** vinculado a `Form.department` junto com um rótulo.
5. Adicione três botões. Para cada botão, clique no botão **[...]** na área "Method" da Lista de Propriedades para criar um método de objeto e escreva chamadas para a função correspondente da classe do formulário:

| Botão | Código do método do objeto |
|---|---|
| Search | `Form.search()` |
| Show all | `Form.showAll()` |
| Add... | `Form.add()` |

O formulário fica assim:

![](../assets/en/Desktop/getstart-server-listform.png)  


Como `Form.employees` é uma entity selection, o list box é atualizado assim que uma função atribui uma nova seleção a essa propriedade.

### O formulário "Entry"

1. Crie um formulário de projeto chamado **Entry**.
2. Adicione quatro campos de entrada vinculados a `Form.employee.LastName`, `Form.employee.FirstName`, `Form.employee.Salary` e `Form.employee.Department` junto com seus rótulos.
3. Adicione um botão **Save** com o seguinte código de método de objeto:

```4d title="\Project\Sources\Forms\Entry\ObjectMethods\Button.4dm"
var $status : Object

$status:=Form.employee.save()
If ($status.success)
	ACCEPT
Else
	ALERT($status.statusText)
End if
```

4. Adicione um botão **Cancel** com a ação padrão **Cancel**.


O formulário fica assim:

![](../assets/en/Desktop/getstart-server-entryform.png)  




### Os dois métodos de menu

No Explorer, crie os seguintes métodos de projeto:

**`M_ADD_EMPLOYEE`**

```4d title="\Project\Sources\Methods\M_ADD_EMPLOYEE.4dm"
var $window : Integer
var $formData : Object

$formData:=New object("employee"; ds.Employee.new())
$window:=Open form window("Entry"; Plain form window)
DIALOG("Entry"; $formData)
CLOSE WINDOW($window)
```

**`M_LIST_EMPLOYEES`**

```4d title="\Project\Sources\Methods\M_LIST_EMPLOYEES.4dm"
var $window : Integer

$window:=Open form window("List"; Plain form window)
DIALOG("List")
CLOSE WINDOW($window)
```

### A barra de menu

1. Escolha **Design > Caixa de Ferramentas > Menus**. O [editor de barra de menu](../Menus/overview.md#menu-editor) contém uma barra de menu padrão.
2. Selecione "Menu Bar #1" e clique no botão de adicionar.
3. Nomeie o menu como **Tutorial**.
4. Clique com o botão direito em "Tutorial" e adicione duas linhas: **Add employee...** e **Employee list...**.
5. Associe **M_ADD_EMPLOYEE** e **M_LIST_EMPLOYEES** a essas linhas (use o combo box **Method Name**).
6. Feche a janela da Caixa de Ferramentas, depois escolha **Executar > Testar Aplicação**.

O menu **Tutorial** está operacional. Formulários, métodos, a classe de formulário e menus são arquivos de projeto: eles são compartilhados por todos os clientes, tanto no Windows quanto no macOS.


## Trabalhando simultaneamente com vários clientes 4D

Para esta seção, conecte um **segundo 4D** (de preferência em outra máquina, rodando outro sistema operacional) em **modo remoto**, usando **Arquivo > Abrir > Projeto Remoto...**. O segundo usuário aparece na página **Session** do 4D Server (a primeira coluna mostra o sistema operacional da máquina remota).

> **Solução de problemas**: se o projeto não aparecer, verifique se o 4D Server ainda está em execução, se ambas as máquinas estão conectadas à rede e se o TCP/IP está configurado corretamente. Você também pode usar a guia **Custom** com o endereço IP do servidor (porta padrão de publicação: 19813).


Cada cliente recebe o projeto do servidor: a tabela, classes, formulários, métodos e menus estão todos lá. Os dados (seus funcionários) são armazenados no servidor e compartilhados por todos.

> No modo remoto padrão o projeto é recebido como somente leitura. Para permitir que **vários desenvolvedores** modifiquem o projeto ao mesmo tempo, conecte-se com a opção **Ativar modo de desenvolvimento** (a pasta do projeto deve ser acessível pelo 4D remoto).

### Trabalhando simultaneamente com dados: locking otimista (padrão)

O ORDA não aplica **nenhum lock automático**: cada entity carrega um *stamp* interno. Um `save()` falha se a entity foi modificada por outra pessoa nesse meio tempo.

1. Em ambas as máquinas, no modo **Testar Aplicação**, escolha **Tutorial > Employee list...** e pesquise pelo departamento **Engineering** (três funcionários).
2. Em ambas as máquinas, selecione o funcionário "Parker, Arthur" (isso preenche `Form.currentEmployee`).
3. Na máquina 1, altere o primeiro nome para **Arthur Jr** e salve; depois, na máquina 2, altere o salário e salve a entity carregada antes da alteração: o `save()` falha com o status `dk status stamp has changed` ("Stamp has changed").

Para tratar esse caso em código:

```4d
var $emp : cs.EmployeeEntity
var $status : Object

$emp:=ds.Employee.query("LastName = :1"; "Parker").first()
$emp.Salary:=41000

$status:=$emp.save(dk auto merge)   // faz merge automático quando atributos modificados diferem

If (Not($status.success))
	Case of
		: ($status.status=dk status stamp has changed)
			ALERT("Conflito: o funcionário foi modificado por outro usuário.")
		: ($status.status=dk status entity does not exist anymore)
			ALERT("O funcionário foi excluído.")
		Else
			ALERT($status.statusText)
	End case
End if
```

Para atualizar uma entity desatualizada, use `$emp.reload()`.

### Locking pessimista

Para reservar explicitamente uma entity, use `lock()` e `unlock()`:

```4d
var $emp : cs.EmployeeEntity
var $lock; $status : Object

$emp:=ds.Employee.query("LastName = :1"; "Parker").first()
$lock:=$emp.lock()

If ($lock.success)
	$emp.FirstName:="Arthur Jr"
	$status:=$emp.save()
	$emp.unlock()
Else
	ALERT("Funcionário em uso por "+String($lock.lockInfo.user_name)+" ("+String($lock.lockInfo.host_name)+")")
End if
```

Se a máquina 1 bloqueou a entity, a máquina 2 recebe `success = False`, o status `dk status locked` e informações sobre o proprietário do lock em `lockInfo`. A entity ainda pode ser lida.

As listas não são atualizadas automaticamente em outras máquinas: clique em **Search** (`Form.search()`) para recarregar os valores atualizados do servidor.

:::info

Para mais informações, leia a seção [Entity Locking](../ORDA/entities#entity-locking).

:::


### Encerrando o servidor

Enquanto ambos os clientes ainda estão conectados, escolha **Sair** na máquina do servidor (menu **Arquivo** no Windows, menu **4D Server** no macOS). Na caixa de diálogo de desligamento, clique em **OK**. Ambos os clientes são informados quase instantaneamente de que o servidor está prestes a encerrar, e têm tempo suficiente para finalizar e validar qualquer entrada de dados em andamento. Você também pode escolher **Aguardar todos os usuários saírem** (opcionalmente com uma mensagem) ou **Desconectar clientes e sair**.


## Conclusão

Neste tutorial você:

- criou um **projeto** no servidor diretamente pelo 4D Server e conectou-se a ele com o 4D;
- definiu uma **dataclass** `Employee` e suas classes do modelo de dados (`DataClass`, `EntitySelection`, `Entity`);
- criou, consultou e modificou dados com **ORDA** (`ds`, `new()`, `save()`, `query()`, `orderBy()`...);
- construiu **formulários** baseados em uma entity selection ou entity e uma **classe de formulário**, disponíveis através de uma barra de menu personalizada;
- observou o **locking otimista** (stamp, `dk auto merge`), **locking pessimista** (`lock()`, `unlock()`);
- encerrou o servidor de forma limpa.


