---
id: overview
title: Clés XML
sidebar_label: Clés XML
sidebar_position: 0
description: "Liste des clés XML du fichier buildApp.4DSettings utilisé par le Générateur d'applications de 4D."
keywords: ["BuildApplication", "XML key", "buildApp.4DSettings", "BUILD APPLICATION"]
---

Le Générateur d'applications de 4D stocke ses paramètres sous forme de clés XML dans le fichier [`buildApp.4DSettings`](../Desktop/building.md#buildapp4dsettings). Des clés supplémentaires proposent également des options en plus de celles disponibles dans la boîte de dialogue du Générateur d'applications.

Pour utiliser un fichier de paramètres personnalisé, passez son chemin à la commande [`BUILD APPLICATION`](../commands/build-application).

## Structure

Toutes les clés sont situées sous la racine `<Preferences4D><BuildApp>` :

```xml
<Preferences4D>
  <BuildApp>
    <!-- Clés générales -->
    <RuntimeVL/>       <!-- application monoposte -->
    <CS/>              <!-- application client/serveur -->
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

| Page | Nœuds XML |
|---|---|
| [Général](./general.md) | `BuildApp` |
| [RuntimeVL](./runtime-vl.md) | `RuntimeVL` |
| [Client/Serveur](./client-server.md) | `CS` |
| [Fichiers sources](./source-files.md) | `SourcesFiles/RuntimeVL`, `SourcesFiles/CS` |
| [Versionnage](./versioning.md) | `Versioning/Common`, `Versioning/RuntimeVL`, `Versioning/Client`, `Versioning/Server` |
| [AutoUpdate](./auto-update.md) | `AutoUpdate/RuntimeVL`, `AutoUpdate/CS` |
| [Licences & signature](./licenses-signature.md) | `Licenses`, `SignApplication` |

Les clés de type tableau (telles que `ArrayLicenseWin` ou `ArrayExcludedPluginName`) contiennent un élément `ItemsCount` suivi d'éléments `Item1`, `Item2`... :

```xml
<ArrayExcludedComponentName>
  <ItemsCount>2</ItemsCount>
  <Item1>MyComponent</Item1>
  <Item2>MyOtherComponent</Item2>
</ArrayExcludedComponentName>
```

## Index des clés

| Clé | Nœud | Page |
|---|---|---|
| AdHocSign | `SignApplication` | [Licences & signature](./licenses-signature.md#signature-macos) |
| ArrayExcludedComponentName | `BuildApp` | [Général](./general.md#arrayexcludedcomponentname) |
| ArrayExcludedModuleName | `BuildApp` | [Général](./general.md#arrayexcludedmodulename) |
| ArrayExcludedPluginID | `BuildApp` | [Général](./general.md#arrayexcludedpluginid) |
| ArrayExcludedPluginName | `BuildApp` | [Général](./general.md#arrayexcludedpluginname) |
| ArrayLicenseMac | `Licenses` | [Licences & signature](./licenses-signature.md#licences) |
| ArrayLicenseWin | `Licenses` | [Licences & signature](./licenses-signature.md#licences) |
| AutomaticLicenseIntegration | `Licenses` | [Licences & signature](./licenses-signature.md#licences) |
| BuildApplicationName | `BuildApp` | [Général](./general.md#buildapplicationname) |
| BuildApplicationSerialized | `BuildApp` | [Général](./general.md#buildapplicationserialized) |
| BuildCompiled | `BuildApp` | [Général](./general.md#buildcompiled) |
| BuildComponent | `BuildApp` | [Général](./general.md#buildcomponent) |
| BuildCSUpgradeable | `CS` | [Client/Serveur](./client-server.md#buildcsupgradeable) |
| BuildMacDestFolder | `BuildApp` | [Général](./general.md#buildmacdestfolder) |
| BuildServerApplication | `CS` | [Client/Serveur](./client-server.md#buildserverapplication) |
| BuildWinDestFolder | `BuildApp` | [Général](./general.md#buildwindestfolder) |
| CertificateAuthoritiesCertificates | `CS` | [Client/Serveur](./client-server.md#certificateauthoritiescertificates) |
| CertificateDomainName | `CS` | [Client/Serveur](./client-server.md#certificatedomainname) |
| ClientComment | `Versioning/Client` | [Versionnage](./versioning.md#clés) |
| ClientCompanyName | `Versioning/Client` | [Versionnage](./versioning.md#clés) |
| ClientCopyright | `Versioning/Client` | [Versionnage](./versioning.md#clés) |
| ClientCreator | `Versioning/Client` | [Versionnage](./versioning.md#clés) |
| ClientFileDescription | `Versioning/Client` | [Versionnage](./versioning.md#clés) |
| ClientInternalName | `Versioning/Client` | [Versionnage](./versioning.md#clés) |
| ClientLegalTrademark | `Versioning/Client` | [Versionnage](./versioning.md#clés) |
| ClientMacFolderToMac | `SourcesFiles/CS` | [Fichiers sources](./source-files.md#clients) |
| ClientMacFolderToWin | `SourcesFiles/CS` | [Fichiers sources](./source-files.md#clients) |
| ClientMacIconForMacPath | `SourcesFiles/CS` | [Fichiers sources](./source-files.md#clients) |
| ClientMacIconForWinPath | `SourcesFiles/CS` | [Fichiers sources](./source-files.md#clients) |
| ClientMacIncludeIt | `SourcesFiles/CS` | [Fichiers sources](./source-files.md#clients) |
| ClientPrivateBuild | `Versioning/Client` | [Versionnage](./versioning.md#clés) |
| ClientServerSystemFolderName | `CS` | [Client/Serveur](./client-server.md#clientserversystemfoldername) |
| ClientSpecialBuild | `Versioning/Client` | [Versionnage](./versioning.md#clés) |
| ClientUserPreferencesFolderByPath | `CS` | [Client/Serveur](./client-server.md#clientuserpreferencesfolderbypath) |
| ClientVersion | `Versioning/Client` | [Versionnage](./versioning.md#clés) |
| ClientWinFolderToMac | `SourcesFiles/CS` | [Fichiers sources](./source-files.md#clients) |
| ClientWinFolderToWin | `SourcesFiles/CS` | [Fichiers sources](./source-files.md#clients) |
| ClientWinIconForMacPath | `SourcesFiles/CS` | [Fichiers sources](./source-files.md#clients) |
| ClientWinIconForWinPath | `SourcesFiles/CS` | [Fichiers sources](./source-files.md#clients) |
| ClientWinIncludeIt | `SourcesFiles/CS` | [Fichiers sources](./source-files.md#clients) |
| ClientWinSingleInstance | `CS` | [Client/Serveur](./client-server.md#clientwinsingleinstance) |
| CommonComment | `Versioning/Common` | [Versionnage](./versioning.md#clés) |
| CommonCompanyName | `Versioning/Common` | [Versionnage](./versioning.md#clés) |
| CommonCopyright | `Versioning/Common` | [Versionnage](./versioning.md#clés) |
| CommonCreator | `Versioning/Common` | [Versionnage](./versioning.md#clés) |
| CommonFileDescription | `Versioning/Common` | [Versionnage](./versioning.md#clés) |
| CommonInternalName | `Versioning/Common` | [Versionnage](./versioning.md#clés) |
| CommonLegalTrademark | `Versioning/Common` | [Versionnage](./versioning.md#clés) |
| CommonPrivateBuild | `Versioning/Common` | [Versionnage](./versioning.md#clés) |
| CommonSpecialBuild | `Versioning/Common` | [Versionnage](./versioning.md#clés) |
| CommonVersion | `Versioning/Common` | [Versionnage](./versioning.md#clés) |
| CurrentVers | `CS` | [Client/Serveur](./client-server.md#currentvers) |
| DatabaseToEmbedInClientMacFolder | `SourcesFiles/CS` | [Fichiers sources](./source-files.md#clients) |
| DatabaseToEmbedInClientWinFolder | `SourcesFiles/CS` | [Fichiers sources](./source-files.md#clients) |
| DataFilePath | `BuildApp` | [Général](./general.md#datafilepath) |
| EvaluationMode | `Licenses` | [Licences & signature](./licenses-signature.md#licences) |
| HardLink | `CS` | [Client/Serveur](./client-server.md#hardlink) |
| HideAdministrationMenuItem | `CS` | [Client/Serveur](./client-server.md#hideadministrationmenuitem) |
| HideDataExplorerMenuItem | `CS` | [Client/Serveur](./client-server.md#hidedataexplorermenuitem) |
| HideRuntimeExplorerMenuItem | `CS` | [Client/Serveur](./client-server.md#hideruntimeexplorermenuitem) |
| IncludeAssociatedFolders | `BuildApp` | [Général](./general.md#includeassociatedfolders) |
| IPAddress | `CS` | [Client/Serveur](./client-server.md#ipaddress) |
| IsOEM | `SourcesFiles/CS` | [Fichiers sources](./source-files.md#isoem) |
| IsOEM | `SourcesFiles/RuntimeVL` | [Fichiers sources](./source-files.md#isoem) |
| LastDataPathLookup | `CS` | [Client/Serveur](./client-server.md#lastdatapathlookup) |
| LastDataPathLookup | `RuntimeVL` | [RuntimeVL](./runtime-vl.md#lastdatapathlookup) |
| MacCertificate | `SignApplication` | [Licences & signature](./licenses-signature.md#signature-macos) |
| MacCompiledDatabaseToWin | `CS` | [Client/Serveur](./client-server.md#maccompileddatabasetowin) |
| MacCompiledDatabaseToWinIncludeIt | `CS` | [Client/Serveur](./client-server.md#maccompileddatabasetowinincludeit) |
| MacSignature | `SignApplication` | [Licences & signature](./licenses-signature.md#signature-macos) |
| PackProject | `BuildApp` | [Général](./general.md#packproject) |
| PortNumber | `CS` | [Client/Serveur](./client-server.md#portnumber) |
| RangeVersMax | `CS` | [Client/Serveur](./client-server.md#rangeversmax) |
| RangeVersMin | `CS` | [Client/Serveur](./client-server.md#rangeversmin) |
| RuntimeVLComment | `Versioning/RuntimeVL` | [Versionnage](./versioning.md#clés) |
| RuntimeVLCompanyName | `Versioning/RuntimeVL` | [Versionnage](./versioning.md#clés) |
| RuntimeVLCopyright | `Versioning/RuntimeVL` | [Versionnage](./versioning.md#clés) |
| RuntimeVLCreator | `Versioning/RuntimeVL` | [Versionnage](./versioning.md#clés) |
| RuntimeVLFileDescription | `Versioning/RuntimeVL` | [Versionnage](./versioning.md#clés) |
| RuntimeVLIconMacPath | `SourcesFiles/RuntimeVL` | [Fichiers sources](./source-files.md#application-monoposte-runtimevl) |
| RuntimeVLIconWinPath | `SourcesFiles/RuntimeVL` | [Fichiers sources](./source-files.md#application-monoposte-runtimevl) |
| RuntimeVLIncludeIt | `SourcesFiles/RuntimeVL` | [Fichiers sources](./source-files.md#application-monoposte-runtimevl) |
| RuntimeVLInternalName | `Versioning/RuntimeVL` | [Versionnage](./versioning.md#clés) |
| RuntimeVLLegalTrademark | `Versioning/RuntimeVL` | [Versionnage](./versioning.md#clés) |
| RuntimeVLMacFolder | `SourcesFiles/RuntimeVL` | [Fichiers sources](./source-files.md#application-monoposte-runtimevl) |
| RuntimeVLPrivateBuild | `Versioning/RuntimeVL` | [Versionnage](./versioning.md#clés) |
| RuntimeVLSpecialBuild | `Versioning/RuntimeVL` | [Versionnage](./versioning.md#clés) |
| RuntimeVLVersion | `Versioning/RuntimeVL` | [Versionnage](./versioning.md#clés) |
| RuntimeVLWinFolder | `SourcesFiles/RuntimeVL` | [Fichiers sources](./source-files.md#application-monoposte-runtimevl) |
| ServerComment | `Versioning/Server` | [Versionnage](./versioning.md#clés) |
| ServerCompanyName | `Versioning/Server` | [Versionnage](./versioning.md#clés) |
| ServerCopyright | `Versioning/Server` | [Versionnage](./versioning.md#clés) |
| ServerCreator | `Versioning/Server` | [Versionnage](./versioning.md#clés) |
| ServerDataCollection | `CS` | [Client/Serveur](./client-server.md#serverdatacollection) |
| ServerEmbedsProjectDirectoryFile | `CS` | [Client/Serveur](./client-server.md#serverembedsprojectdirectoryfile) |
| ServerFileDescription | `Versioning/Server` | [Versionnage](./versioning.md#clés) |
| ServerIconMacPath | `SourcesFiles/CS` | [Fichiers sources](./source-files.md#serveur) |
| ServerIconWinPath | `SourcesFiles/CS` | [Fichiers sources](./source-files.md#serveur) |
| ServerIncludeIt | `SourcesFiles/CS` | [Fichiers sources](./source-files.md#serveur) |
| ServerInternalName | `Versioning/Server` | [Versionnage](./versioning.md#clés) |
| ServerLegalTrademark | `Versioning/Server` | [Versionnage](./versioning.md#clés) |
| ServerMacFolder | `SourcesFiles/CS` | [Fichiers sources](./source-files.md#serveur) |
| ServerPrivateBuild | `Versioning/Server` | [Versionnage](./versioning.md#clés) |
| ServerSelectionAllowed | `CS` | [Client/Serveur](./client-server.md#serverselectionallowed) |
| ServerSpecialBuild | `Versioning/Server` | [Versionnage](./versioning.md#clés) |
| ServerStructureFolderName | `CS` | [Client/Serveur](./client-server.md#serverstructurefoldername) |
| ServerVersion | `Versioning/Server` | [Versionnage](./versioning.md#clés) |
| ServerWinFolder | `SourcesFiles/CS` | [Fichiers sources](./source-files.md#serveur) |
| ShareLocalResourcesOnWindowsClient | `CS` | [Client/Serveur](./client-server.md#sharelocalresourcesonwindowsclient) |
| StartElevated | `AutoUpdate/CS/ClientUpdateWin` | [AutoUpdate](./auto-update.md#startelevated) |
| StartElevated | `AutoUpdate/CS/Client` | [AutoUpdate](./auto-update.md#startelevated) |
| StartElevated | `AutoUpdate/CS/Server` | [AutoUpdate](./auto-update.md#startelevated) |
| StartElevated | `AutoUpdate/RuntimeVL` | [AutoUpdate](./auto-update.md#startelevated) |
| UseStandardZipFormat | `BuildApp` | [Général](./general.md#usestandardzipformat) |
