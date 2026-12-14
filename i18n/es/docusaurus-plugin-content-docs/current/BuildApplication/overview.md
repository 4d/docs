---
id: overview
title: Llaves XML
sidebar_label: Llaves XML
sidebar_position: 0
description: "Lista de las llaves XML del archivo buildApp.4DSettings utilizadas por el Creador de aplicaciones de 4D."
keywords: ["BuildApplication", "XML key", "buildApp.4DSettings", "BUILD APPLICATION"]
---

El Creador de aplicaciones de 4D almacena sus parámetros como llaves XML en el archivo [`buildApp.4DSettings`](../Desktop/building.md#buildapp4dsettings). Llaves adicionales también ofrecen opciones además de las disponibles en la caja de diálogo Generar aplicación.

Para utilizar un archivo de parámetros personalizado, pase su ruta al comando [`BUILD APPLICATION`](../commands/build-application).

## Estructura

Todas las llaves se encuentran bajo la raíz `<Preferences4D><BuildApp>`:

```xml
<Preferences4D>
  <BuildApp>
    <!-- Llaves generales -->
    <RuntimeVL/>       <!-- aplicación monopuesto -->
    <CS/>              <!-- aplicación cliente/servidor -->
    <SourcesFiles>
      <RuntimeVL/>
      <CS/>
    </SourcesFiles>
    <Versioning>
      <Common/>
      <RuntimeVL/>
      <Client/>
      <Server/>
    </Versioning>
    <AutoUpdate>
      <RuntimeVL/>
      <CS/>
    </AutoUpdate>
    <Licenses/>
    <SignApplication/>
  </BuildApp>
</Preferences4D>
```

| Página | Nodos XML |
|---|---|
| [General](./general.md) | `BuildApp` |
| [RuntimeVL](./runtime-vl.md) | `RuntimeVL` |
| [Cliente/Servidor](./client-server.md) | `CS` |
| [Archivos fuente](./source-files.md) | `SourcesFiles/RuntimeVL`, `SourcesFiles/CS` |
| [Versiones](./versioning.md) | `Versioning/Common`, `Versioning/RuntimeVL`, `Versioning/Client`, `Versioning/Server` |
| [AutoUpdate](./auto-update.md) | `AutoUpdate/RuntimeVL`, `AutoUpdate/CS` |
| [Licencias y firma](./licenses-signature.md) | `Licenses`, `SignApplication` |

Las llaves de tipo array (como `ArrayLicenseWin` o `ArrayExcludedPluginName`) contienen un elemento `ItemsCount` seguido de los elementos `Item1`, `Item2`...:

```xml
<ArrayExcludedComponentName>
  <ItemsCount>2</ItemsCount>
  <Item1>MyComponent</Item1>
  <Item2>MyOtherComponent</Item2>
</ArrayExcludedComponentName>
```

## Índice de llaves

| Llave | Nodo | Página |
|---|---|---|
| AdHocSign | `SignApplication` | [Licencias y firma](./licenses-signature.md#firma-macos) |
| ArrayExcludedComponentName | `BuildApp` | [General](./general.md#arrayexcludedcomponentname) |
| ArrayExcludedModuleName | `BuildApp` | [General](./general.md#arrayexcludedmodulename) |
| ArrayExcludedPluginID | `BuildApp` | [General](./general.md#arrayexcludedpluginid) |
| ArrayExcludedPluginName | `BuildApp` | [General](./general.md#arrayexcludedpluginname) |
| ArrayLicenseMac | `Licenses` | [Licencias y firma](./licenses-signature.md#licencias) |
| ArrayLicenseWin | `Licenses` | [Licencias y firma](./licenses-signature.md#licencias) |
| AutomaticLicenseIntegration | `Licenses` | [Licencias y firma](./licenses-signature.md#licencias) |
| BuildApplicationName | `BuildApp` | [General](./general.md#buildapplicationname) |
| BuildApplicationSerialized | `BuildApp` | [General](./general.md#buildapplicationserialized) |
| BuildCompiled | `BuildApp` | [General](./general.md#buildcompiled) |
| BuildComponent | `BuildApp` | [General](./general.md#buildcomponent) |
| BuildCSUpgradeable | `CS` | [Cliente/Servidor](./client-server.md#buildcsupgradeable) |
| BuildMacDestFolder | `BuildApp` | [General](./general.md#buildmacdestfolder) |
| BuildServerApplication | `CS` | [Cliente/Servidor](./client-server.md#buildserverapplication) |
| BuildWinDestFolder | `BuildApp` | [General](./general.md#buildwindestfolder) |
| CertificateAuthoritiesCertificates | `CS` | [Cliente/Servidor](./client-server.md#certificateauthoritiescertificates) |
| CertificateDomainName | `CS` | [Cliente/Servidor](./client-server.md#certificatedomainname) |
| ClientComment | `Versioning/Client` | [Versiones](./versioning.md#llaves) |
| ClientCompanyName | `Versioning/Client` | [Versiones](./versioning.md#llaves) |
| ClientCopyright | `Versioning/Client` | [Versiones](./versioning.md#llaves) |
| ClientCreator | `Versioning/Client` | [Versiones](./versioning.md#llaves) |
| ClientFileDescription | `Versioning/Client` | [Versiones](./versioning.md#llaves) |
| ClientInternalName | `Versioning/Client` | [Versiones](./versioning.md#llaves) |
| ClientLegalTrademark | `Versioning/Client` | [Versiones](./versioning.md#llaves) |
| ClientMacFolderToMac | `SourcesFiles/CS` | [Archivos fuente](./source-files.md#clientes) |
| ClientMacFolderToWin | `SourcesFiles/CS` | [Archivos fuente](./source-files.md#clientes) |
| ClientMacIconForMacPath | `SourcesFiles/CS` | [Archivos fuente](./source-files.md#clientes) |
| ClientMacIconForWinPath | `SourcesFiles/CS` | [Archivos fuente](./source-files.md#clientes) |
| ClientMacIncludeIt | `SourcesFiles/CS` | [Archivos fuente](./source-files.md#clientes) |
| ClientPrivateBuild | `Versioning/Client` | [Versiones](./versioning.md#llaves) |
| ClientServerSystemFolderName | `CS` | [Cliente/Servidor](./client-server.md#clientserversystemfoldername) |
| ClientSpecialBuild | `Versioning/Client` | [Versiones](./versioning.md#llaves) |
| ClientUserPreferencesFolderByPath | `CS` | [Cliente/Servidor](./client-server.md#clientuserpreferencesfolderbypath) |
| ClientVersion | `Versioning/Client` | [Versiones](./versioning.md#llaves) |
| ClientWinFolderToMac | `SourcesFiles/CS` | [Archivos fuente](./source-files.md#clientes) |
| ClientWinFolderToWin | `SourcesFiles/CS` | [Archivos fuente](./source-files.md#clientes) |
| ClientWinIconForMacPath | `SourcesFiles/CS` | [Archivos fuente](./source-files.md#clientes) |
| ClientWinIconForWinPath | `SourcesFiles/CS` | [Archivos fuente](./source-files.md#clientes) |
| ClientWinIncludeIt | `SourcesFiles/CS` | [Archivos fuente](./source-files.md#clientes) |
| ClientWinSingleInstance | `CS` | [Cliente/Servidor](./client-server.md#clientwinsingleinstance) |
| CommonComment | `Versioning/Common` | [Versiones](./versioning.md#llaves) |
| CommonCompanyName | `Versioning/Common` | [Versiones](./versioning.md#llaves) |
| CommonCopyright | `Versioning/Common` | [Versiones](./versioning.md#llaves) |
| CommonCreator | `Versioning/Common` | [Versiones](./versioning.md#llaves) |
| CommonFileDescription | `Versioning/Common` | [Versiones](./versioning.md#llaves) |
| CommonInternalName | `Versioning/Common` | [Versiones](./versioning.md#llaves) |
| CommonLegalTrademark | `Versioning/Common` | [Versiones](./versioning.md#llaves) |
| CommonPrivateBuild | `Versioning/Common` | [Versiones](./versioning.md#llaves) |
| CommonSpecialBuild | `Versioning/Common` | [Versiones](./versioning.md#llaves) |
| CommonVersion | `Versioning/Common` | [Versiones](./versioning.md#llaves) |
| CurrentVers | `CS` | [Cliente/Servidor](./client-server.md#currentvers) |
| DatabaseToEmbedInClientMacFolder | `SourcesFiles/CS` | [Archivos fuente](./source-files.md#clientes) |
| DatabaseToEmbedInClientWinFolder | `SourcesFiles/CS` | [Archivos fuente](./source-files.md#clientes) |
| DataFilePath | `BuildApp` | [General](./general.md#datafilepath) |
| EvaluationMode | `Licenses` | [Licencias y firma](./licenses-signature.md#licencias) |
| HardLink | `CS` | [Cliente/Servidor](./client-server.md#hardlink) |
| HideAdministrationMenuItem | `CS` | [Cliente/Servidor](./client-server.md#hideadministrationmenuitem) |
| HideDataExplorerMenuItem | `CS` | [Cliente/Servidor](./client-server.md#hidedataexplorermenuitem) |
| HideRuntimeExplorerMenuItem | `CS` | [Cliente/Servidor](./client-server.md#hideruntimeexplorermenuitem) |
| IncludeAssociatedFolders | `BuildApp` | [General](./general.md#includeassociatedfolders) |
| IPAddress | `CS` | [Cliente/Servidor](./client-server.md#ipaddress) |
| IsOEM | `SourcesFiles/CS` | [Archivos fuente](./source-files.md#isoem) |
| IsOEM | `SourcesFiles/RuntimeVL` | [Archivos fuente](./source-files.md#isoem) |
| LastDataPathLookup | `CS` | [Cliente/Servidor](./client-server.md#lastdatapathlookup) |
| LastDataPathLookup | `RuntimeVL` | [RuntimeVL](./runtime-vl.md#lastdatapathlookup) |
| MacCertificate | `SignApplication` | [Licencias y firma](./licenses-signature.md#firma-macos) |
| MacCompiledDatabaseToWin | `CS` | [Cliente/Servidor](./client-server.md#maccompileddatabasetowin) |
| MacCompiledDatabaseToWinIncludeIt | `CS` | [Cliente/Servidor](./client-server.md#maccompileddatabasetowinincludeit) |
| MacSignature | `SignApplication` | [Licencias y firma](./licenses-signature.md#firma-macos) |
| PackProject | `BuildApp` | [General](./general.md#packproject) |
| PortNumber | `CS` | [Cliente/Servidor](./client-server.md#portnumber) |
| RangeVersMax | `CS` | [Cliente/Servidor](./client-server.md#rangeversmax) |
| RangeVersMin | `CS` | [Cliente/Servidor](./client-server.md#rangeversmin) |
| RuntimeVLComment | `Versioning/RuntimeVL` | [Versiones](./versioning.md#llaves) |
| RuntimeVLCompanyName | `Versioning/RuntimeVL` | [Versiones](./versioning.md#llaves) |
| RuntimeVLCopyright | `Versioning/RuntimeVL` | [Versiones](./versioning.md#llaves) |
| RuntimeVLCreator | `Versioning/RuntimeVL` | [Versiones](./versioning.md#llaves) |
| RuntimeVLFileDescription | `Versioning/RuntimeVL` | [Versiones](./versioning.md#llaves) |
| RuntimeVLIconMacPath | `SourcesFiles/RuntimeVL` | [Archivos fuente](./source-files.md#aplicación-monopuesto-runtimevl) |
| RuntimeVLIconWinPath | `SourcesFiles/RuntimeVL` | [Archivos fuente](./source-files.md#aplicación-monopuesto-runtimevl) |
| RuntimeVLIncludeIt | `SourcesFiles/RuntimeVL` | [Archivos fuente](./source-files.md#aplicación-monopuesto-runtimevl) |
| RuntimeVLInternalName | `Versioning/RuntimeVL` | [Versiones](./versioning.md#llaves) |
| RuntimeVLLegalTrademark | `Versioning/RuntimeVL` | [Versiones](./versioning.md#llaves) |
| RuntimeVLMacFolder | `SourcesFiles/RuntimeVL` | [Archivos fuente](./source-files.md#aplicación-monopuesto-runtimevl) |
| RuntimeVLPrivateBuild | `Versioning/RuntimeVL` | [Versiones](./versioning.md#llaves) |
| RuntimeVLSpecialBuild | `Versioning/RuntimeVL` | [Versiones](./versioning.md#llaves) |
| RuntimeVLVersion | `Versioning/RuntimeVL` | [Versiones](./versioning.md#llaves) |
| RuntimeVLWinFolder | `SourcesFiles/RuntimeVL` | [Archivos fuente](./source-files.md#aplicación-monopuesto-runtimevl) |
| ServerComment | `Versioning/Server` | [Versiones](./versioning.md#llaves) |
| ServerCompanyName | `Versioning/Server` | [Versiones](./versioning.md#llaves) |
| ServerCopyright | `Versioning/Server` | [Versiones](./versioning.md#llaves) |
| ServerCreator | `Versioning/Server` | [Versiones](./versioning.md#llaves) |
| ServerDataCollection | `CS` | [Cliente/Servidor](./client-server.md#serverdatacollection) |
| ServerEmbedsProjectDirectoryFile | `CS` | [Cliente/Servidor](./client-server.md#serverembedsprojectdirectoryfile) |
| ServerFileDescription | `Versioning/Server` | [Versiones](./versioning.md#llaves) |
| ServerIconMacPath | `SourcesFiles/CS` | [Archivos fuente](./source-files.md#servidor) |
| ServerIconWinPath | `SourcesFiles/CS` | [Archivos fuente](./source-files.md#servidor) |
| ServerIncludeIt | `SourcesFiles/CS` | [Archivos fuente](./source-files.md#servidor) |
| ServerInternalName | `Versioning/Server` | [Versiones](./versioning.md#llaves) |
| ServerLegalTrademark | `Versioning/Server` | [Versiones](./versioning.md#llaves) |
| ServerMacFolder | `SourcesFiles/CS` | [Archivos fuente](./source-files.md#servidor) |
| ServerPrivateBuild | `Versioning/Server` | [Versiones](./versioning.md#llaves) |
| ServerSelectionAllowed | `CS` | [Cliente/Servidor](./client-server.md#serverselectionallowed) |
| ServerSpecialBuild | `Versioning/Server` | [Versiones](./versioning.md#llaves) |
| ServerStructureFolderName | `CS` | [Cliente/Servidor](./client-server.md#serverstructurefoldername) |
| ServerVersion | `Versioning/Server` | [Versiones](./versioning.md#llaves) |
| ServerWinFolder | `SourcesFiles/CS` | [Archivos fuente](./source-files.md#servidor) |
| ShareLocalResourcesOnWindowsClient | `CS` | [Cliente/Servidor](./client-server.md#sharelocalresourcesonwindowsclient) |
| StartElevated | `AutoUpdate/CS/ClientUpdateWin` | [AutoUpdate](./auto-update.md#startelevated) |
| StartElevated | `AutoUpdate/CS/Client` | [AutoUpdate](./auto-update.md#startelevated) |
| StartElevated | `AutoUpdate/CS/Server` | [AutoUpdate](./auto-update.md#startelevated) |
| StartElevated | `AutoUpdate/RuntimeVL` | [AutoUpdate](./auto-update.md#startelevated) |
| UseStandardZipFormat | `BuildApp` | [General](./general.md#usestandardzipformat) |
