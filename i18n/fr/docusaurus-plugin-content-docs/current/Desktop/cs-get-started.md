---
id: cs-get-started
title: Prise en main
slug: /Desktop/clent-server-getting-started
---

This tutorial quickly shows how to build and use a client/server desktop application with 4D Server, using:

- the [**project** architecture](../Project/architecture.md) (`.4DProject`);
- [**ORDA** technology](../ORDA/overview.md) (`ds`, dataclasses, entities, entity selections, data model classes) to access data;
- forms with [**list box**](../FormObjects/listbox_overview.md) bound to an entity selection.

You will create a server project directly from 4D Server, connect to it, define a table, enter and query data with ORDA, create a menu and a form, then work with several users and see how 4D Server handles concurrent access.

## Checking your installation

You need at least:

- one machine with **4D Server**, **4D** and a web browser installed;
- a second machine with **4D** installed and TCP/IP configured (optional for most of the tutorial, required for section "Working concurrently with several 4D clients").
- a 4D developer license to be able to open a 4D structure.

## Creating a blank project on the server

> Your 4D Server license must be activated. Using 4D in remote mode does not require a license on the client machine: licenses are managed on the 4D Server machine.

1. Launch **4D Server**. At the very first launch, the activation dialog box is displayed. Afterwards, a blank window is displayed at each startup ([configurable in the application Preferences](../Preferences/general.md#at-startup)).
2. Choose **File > New > Project...** in 4D Server. A standard save dialog box appears.
3. Choose a location, type **Employees** as the name, and click **Save**.

4D Server creates the project folder at the selected location, which contains in particular:

```
Employees/
├── Project/
│   ├── Employees.4DProject
│   └── Sources/            (catalog.4DCatalog, settings, Methods, Classes, Forms...)
├── Data/
└── Logs/
```

The [4D Server administration window](../ServerWindow/monitor.md) then appears on the **Monitor** page which displays dynamic information about the server. The **Sessions** and **Processes** pages indicate, respectively, the number of connected users (zero for now) and the processes currently running; they are created by the engine and the built-in servers (application, HTTP, SOAP, SQL).

The project is now available for remote 4D connections. HTTP/REST connections are not enabled by default.

## Connecting to the server project with a 4D client

A project opened by 4D Server can be accessed by a 4D client in three ways:

| Mode                                           | Utilisation                                           | Access to project files                                                                     |
| ---------------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **4D on the same machine as 4D Server**        | This tutorial, solo development in deployment context | Read/write (development mode is automatically activated)                                    |
| **Remote 4D, standard**                        | Application testing                                   | Read-only (receives the `.4dz` version of the project)                                      |
| **Remote 4D with "Activate development mode"** | Team development                                      | Read/write; the project folder must be shared on the network and reachable from the clients |

For this tutorial, **connect 4D on the same machine as the server**:

1. Launch the **4D** application installed on the same machine as 4D Server.
2. In the Welcome Wizard dialog, click **Connect to 4D Server**, or choose **File > Open > Remote Project...**.
3. Open the **Available** tab: the **Employees** project should appear. Select it and click **OK**.

The project opens in the Design mode. Since [4D and 4D Server run on the same machine](./cs-connect.md#using-4d-and-4d-server-on-the-same-machine), you can modify the project files.

### Server activity

In the 4D Server administration window, the number of connected users is now one (1), and new processes appear (the main process and the design process). You can filter the list with the **User processes**, **4D processes**, **Spare processes** buttons and the filter area.

### Saving and reloading

Each time you perform **Save all** in the Design environment (from the **File** menu, or implicitly when switching to Application mode), 4D Server synchronously **reloads** the project files. Other connected remote 4D machines must disconnect and reconnect to get the updated version.

## Defining the structure

1. In the 4D client, choose **Design > Database Structure**. The Structure window is empty.
2. Create a table: click the **+** button of the Structure window and choose **Table**, or right-click and choose **Add table**.
3. Rename it **Employee**.
4. Add the following fields:

    | Champ        | Type |
    | ------------ | ---- |
    | `LastName`   | Text |
    | `FirstName`  | Text |
    | `Salary`     | Real |
    | `Department` | Text |

> **Naming**: with ORDA, table and field names become dataclass and attribute names (`ds.Employee`, `$emp.FirstName`) used in code, forms and REST requests. Use simple names without spaces or accented characters.

5. Notice that the table gets automatically a **primary key** (by default an `ID` field, Longint, auto-incremented). ORDA uses it to identify entities (`ds.Employee.get(1)`).

    ![](../assets/en/Desktop/getstart-server-table.png)

6. Choose **File > Save all**: 4D Server reloads the project.

### Data model classes

[Data model classes](../ORDA/ordaClasses.md) can be extended with user classes. 4D automatically pre-creates an empty class in memory for each object of the data model (the datastore, each dataclass, and its entity and entity selection). You create the actual `.4dm` class file from the Explorer.

For this tutorial, we'll create some basic dataclass functions that we'll use later:

1. Open the **Explorer** and go to the **Methods** page.
2. Click the options menu at the bottom of the Explorer window and select **Show all data classes**. By default, empty ORDA classes are not displayed.
3. Expand the **Classes** category. The ORDA classes of the `Employee` table appear dimmed (empty classes), with a specific icon:
   - `Employee`: the dataclass class;
   - `EmployeeSelection`: the entity selection class;
   - `EmployeeEntity`: the entity class.
4. Double-click **`Employee`**. 4D creates the `Employee.4dm` file in `Project\Sources\Classes\`, adds the line `Class extends DataClass` and opens it in the Code Editor. The class name is no longer dimmed in the Explorer.
5. Add the dataclass function `importSamples()` below the `Class extends DataClass` line (see the code below).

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
6. Double-click **`EmployeeSelection`** and add the following code below the `Class extends EntitySelection` line:

```4d title="Project\Sources\Classes\EmployeeSelection.4dm"
Class extends EntitySelection

Function byDepartment($department : Text) : cs.EmployeeSelection
	return This.query("Department = :1"; $department).orderBy("LastName")
```

7. Double-click **`EmployeeEntity`** and add the following function below the `Class extends Entity` line. It creates a `fullName` [computed attribute](../ORDA/ordaClasses.md#computed-attributes):

```4d title="Project\Sources\Classes\EmployeeEntity.4dm"
Class extends Entity

Function get fullName() : Text
	return This.FirstName+" "+This.LastName
```

Once saved, `cs.EmployeeSelection` and `cs.EmployeeEntity` are available objects. The computed attribute `fullName` can be used like any other attribute: `$emp.fullName`.

## Data manipulation with ORDA

With ORDA, you handle data through objects. You can create as many entities and entity selections as you need, at the same time. An entity is modified in memory and explicitly saved with `save()`.

### Entering entities

1. Create a project method named **`Tutorial_Data`** (**File > New > Method...** or use the Explorer):

```4d title="Project\Sources\Methods\Tutorial_Data.4dm"
var $count : Integer

$count:=ds.Employee.importSamples() //our function
ALERT(String($count)+" employees created.")
```

2. Click the **Execute the method** button at the top left of the method editor. The six entities are created on the server.

### Viewing entities on the server

The **Data Explorer** is a web page that lets you browse, search and sort the entities of your datastore.

1. In 4D Server, choose **Data Explorer In Browser** in the **Window** menu. The Web Administration Server is started automatically if necessary, and your default browser opens the Data Explorer directly.
2. Select the **Employee** dataclass in the left pane: the six entities are listed. Use the attribute list to choose the columns to display, and click a column header to sort.

    ![](../assets/en/Desktop/getstart-server-data-explorer.png)

3. To search, enter a query in the query area, for example `Department = "Engineering"` or `Salary > 33000`, then press **Enter**.

After a change on the 4D side (new or modified entities), refresh the page in the browser (**F5**).

:::note

Opening the Data Explorer from 4D Server is only used here to keep this tutorial simple. In practice, the Data Explorer is used from a remote 4D (**Data Explorer** or **Data Explorer In Browser** in the **Records** menu). Since the connection uses HTTPS, this requires installing a custom TLS certificate beforehand (set its folder in the **Certificate folder path** of the Web Administration settings).

:::

## Adding a custom menu bar and a form

In this section you will create two forms, a form class, two methods and a custom menu bar. In short, you will build a complete 4D application.

### The list form class

Back to 4D, create the **`EmployeeList`** user class:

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

### The "List" form

1. Create a project form named **List** (**File > New > Form...**), with no table.
2. In the form properties, set **Form Class** to `EmployeeList`: 4D automatically instantiates the class when the form is opened and exposes its properties and functions through `Form`.
3. In the Form Editor toolbar, click the **Builder for entity selection list box** tool and configure the list box:
   - **Table**: `Employee`
   - **Fields**: `LastName`, `FirstName`, `Salary`, `Department` -- order them by drag and drop and uncheck others
   - **Expression**: `Form.employees`

   Click **Build widget** to insert the list box, then set its **Current item** property to `Form.currentEmployee`.
4. Add an input field **Department** bound to `Form.department` along with a label.
5. Add three buttons. For each button, click on the **[...]** button in the "Method" area of the Property List to create an object method, and write calls to the corresponding function of the form class:

| Bouton     | Object method code |
| ---------- | ------------------ |
| Rechercher | `Form.search()`    |
| Show all   | `Form.showAll()`   |
| Add...     | `Form.add()`       |

The form looks like:

![](../assets/en/Desktop/getstart-server-listform.png)

Since `Form.employees` is an entity selection, the list box is refreshed as soon as a function assigns a new selection to this property.

### The "Entry" form

1. Create a project form named **Entry**.
2. Add four input fields bound to `Form.employee.LastName`, `Form.employee.FirstName`, `Form.employee.Salary` and `Form.employee.Department` along with their labels.
3. Add a **Save** button with the following object method code:

```4d title="\Project\Sources\Forms\Entry\ObjectMethods\Button.4dm"
var $status : Object

$status:=Form.employee.save()
If ($status.success)
	ACCEPT
Else
	ALERT($status.statusText)
End if
```

4. Add a **Cancel** button with standard action **Cancel**.

The form looks like:

![](../assets/en/Desktop/getstart-server-entryform.png)

### The two menu methods

In the Explorer, create the following project methods:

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

### The menu bar

1. Choose **Design > Toolbox > Menus**. The [Menu bar editor](../Menus/overview.md#menu-editor) contains a default menu bar.
2. Select "Menu Bar #1" and click the add button.
3. Name the menu **Tutorial**.
4. Right-click "Tutorial" and add two lines: **Add employee...** and **Employee list...**.
5. Associate **M_ADD_EMPLOYEE** and **M_LIST_EMPLOYEES** with these lines (use **Method Name** combo box).
6. Close the Toolbox window, then choose **Run > Test Application**.

The **Tutorial** menu is operational. Forms, methods, the form class and menus are project files: they are shared by all clients, on Windows as well as on macOS.

## Working concurrently with several 4D clients

For this section, connect a **second 4D** (preferably on another machine, running another operating system) in **remote mode**, using **File > Open > Remote Project...**. The second user appears in the **Session** page of 4D Server (the first column shows the operating system of the remote machine).

> **Troubleshooting**: if the project does not appear, check that 4D Server is still running, that both machines are connected to the network, and that TCP/IP is configured correctly. You can also use the **Custom** tab with the server IP address (default publishing port: 19813).

Each client receives the project from the server: the table, classes, forms, methods and menus are all there. The data (your employees) is stored on the server and shared by everyone.

> In standard remote mode the project is received as read-only. To let **several developers** modify the project at the same time, connect with the **Activate development mode** option (the project folder must be accessible from the remote 4D).

### Working concurrently with data: optimistic locking (default)

ORDA applies **no automatic lock**: each entity carries an internal *stamp*. A `save()` fails if the entity was modified by someone else in the meantime.

1. On both machines, in **Test Application** mode, choose **Tutorial > Employee list...** and search for the **Engineering** department (three employees).
2. On both machines, select the employee "Parker, Arthur" (it fills `Form.currentEmployee`).
3. On machine 1, change the first name to **Arthur Jr** and save; then on machine 2, change the salary and save the entity loaded before the change: the `save()` fails with the status `dk status stamp has changed` ("Stamp has changed").

To handle this case in code:

```4d
var $emp : cs.EmployeeEntity
var $status : Object

$emp:=ds.Employee.query("LastName = :1"; "Parker").first()
$emp.Salary:=41000

$status:=$emp.save(dk auto merge)   // automatically merges when modified attributes differ

If (Not($status.success))
	Case of
		: ($status.status=dk status stamp has changed)
			ALERT("Conflict: the employee was modified by another user.")
		: ($status.status=dk status entity does not exist anymore)
			ALERT("The employee was deleted.")
		Else
			ALERT($status.statusText)
	End case
End if
```

To refresh an outdated entity, use `$emp.reload()`.

### Pessimistic locking

To explicitly reserve an entity, use `lock()` and `unlock()`:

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
	ALERT("Employee in use by "+String($lock.lockInfo.user_name)+" ("+String($lock.lockInfo.host_name)+")")
End if
```

If machine 1 has locked the entity, machine 2 gets `success = False`, the status `dk status locked`, and information about the lock owner in `lockInfo`. The entity can still be read.

Lists are not automatically refreshed on other machines: click **Search** (`Form.search()`) to reload up-to-date values from the server.

:::info

For more information, read the [Entity Locking](../ORDA/entities#entity-locking) section.

:::

### Quitting the server

While both clients are still connected, choose **Quit** on the server machine (**File** menu on Windows, **4D Server** menu on macOS). In the shutdown dialog box, click **OK**. Both clients are almost instantly informed that the server is about to quit, and have enough time to finish and validate any data entry in progress. You can also choose **Wait for all users to quit** (optionally with a message) or **Disconnect clients and quit**.

## Conclusion

In this tutorial you have:

- created a server **project** directly from 4D Server and connected to it with 4D;
- defined an `Employee` **dataclass** and its data model classes (`DataClass`, `EntitySelection`, `Entity`);
- created, queried and modified data with **ORDA** (`ds`, `new()`, `save()`, `query()`, `orderBy()`...);
- built **forms** based on an entity selection or entity and a **form class**, available through a custom menu bar;
- observed **optimistic locking** (stamp, `dk auto merge`), **pessimistic locking** (`lock()`, `unlock()`);
- quit the server cleanly.


