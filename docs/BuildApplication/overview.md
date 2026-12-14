---
id: overview
title: XML keys
sidebar_label: xml-keys
sidebar_position: 0
description: "List of the XML keys of the buildApp.4DSettings file used by the 4D Application builder."
keywords: ["BuildApplication", "XML key", "buildApp.4DSettings", "BUILD APPLICATION"]
---

The 4D Application builder stores its parameters as XML keys in the [`buildApp.4DSettings`](../Desktop/building.md#buildapp4dsettings) file. Additional keys also provide options besides those available in the Build Application dialog box.

To use a custom settings file, pass its path to the [`BUILD APPLICATION`](../commands/build-application) command.

## Structure

All keys are located under the `<Preferences4D><BuildApp>` root:

```xml
<Preferences4D>
  <BuildApp>
    <!-- General keys -->
    <RuntimeVL/>       <!-- single-user application -->
    <CS/>              <!-- client/server application -->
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

| Page | XML nodes |
|---|---|
| [General](./general.md) | `BuildApp` |
| [RuntimeVL](./runtime-vl.md) | `RuntimeVL` |
| [Client/Server](./client-server.md) | `CS` |
| [Source files](./source-files.md) | `SourcesFiles/RuntimeVL`, `SourcesFiles/CS` |
| [Versioning](./versioning.md) | `Versioning/Common`, `Versioning/RuntimeVL`, `Versioning/Client`, `Versioning/Server` |
| [AutoUpdate](./auto-update.md) | `AutoUpdate/RuntimeVL`, `AutoUpdate/CS` |
| [Licenses & signature](./licenses-signature.md) | `Licenses`, `SignApplication` |

Array keys (such as `ArrayLicenseWin` or `ArrayExcludedPluginName`) contain an `ItemsCount` element followed by `Item1`, `Item2`... elements:

```xml
<ArrayExcludedComponentName>
  <ItemsCount>2</ItemsCount>
  <Item1>MyComponent</Item1>
  <Item2>MyOtherComponent</Item2>
</ArrayExcludedComponentName>
```

## Index of keys

| Key | Node | Page |
|---|---|---|
| AdHocSign | `SignApplication` | [Licenses & signature](./licenses-signature.md#macos-signature) |
| ArrayExcludedComponentName | `BuildApp` | [General](./general.md#arrayexcludedcomponentname) |
| ArrayExcludedModuleName | `BuildApp` | [General](./general.md#arrayexcludedmodulename) |
| ArrayExcludedPluginID | `BuildApp` | [General](./general.md#arrayexcludedpluginid) |
| ArrayExcludedPluginName | `BuildApp` | [General](./general.md#arrayexcludedpluginname) |
| ArrayLicenseMac | `Licenses` | [Licenses & signature](./licenses-signature.md#licenses) |
| ArrayLicenseWin | `Licenses` | [Licenses & signature](./licenses-signature.md#licenses) |
| AutomaticLicenseIntegration | `Licenses` | [Licenses & signature](./licenses-signature.md#licenses) |
| BuildApplicationName | `BuildApp` | [General](./general.md#buildapplicationname) |
| BuildApplicationSerialized | `BuildApp` | [General](./general.md#buildapplicationserialized) |
| BuildCompiled | `BuildApp` | [General](./general.md#buildcompiled) |
| BuildComponent | `BuildApp` | [General](./general.md#buildcomponent) |
| BuildCSUpgradeable | `CS` | [Client/Server](./client-server.md#buildcsupgradeable) |
| BuildMacDestFolder | `BuildApp` | [General](./general.md#buildmacdestfolder) |
| BuildServerApplication | `CS` | [Client/Server](./client-server.md#buildserverapplication) |
| BuildWinDestFolder | `BuildApp` | [General](./general.md#buildwindestfolder) |
| CertificateAuthoritiesCertificates | `CS` | [Client/Server](./client-server.md#certificateauthoritiescertificates) |
| CertificateDomainName | `CS` | [Client/Server](./client-server.md#certificatedomainname) |
| ClientComment | `Versioning/Client` | [Versioning](./versioning.md#keys) |
| ClientCompanyName | `Versioning/Client` | [Versioning](./versioning.md#keys) |
| ClientCopyright | `Versioning/Client` | [Versioning](./versioning.md#keys) |
| ClientCreator | `Versioning/Client` | [Versioning](./versioning.md#keys) |
| ClientFileDescription | `Versioning/Client` | [Versioning](./versioning.md#keys) |
| ClientInternalName | `Versioning/Client` | [Versioning](./versioning.md#keys) |
| ClientLegalTrademark | `Versioning/Client` | [Versioning](./versioning.md#keys) |
| ClientMacFolderToMac | `SourcesFiles/CS` | [Source files](./source-files.md#clients) |
| ClientMacFolderToWin | `SourcesFiles/CS` | [Source files](./source-files.md#clients) |
| ClientMacIconForMacPath | `SourcesFiles/CS` | [Source files](./source-files.md#clients) |
| ClientMacIconForWinPath | `SourcesFiles/CS` | [Source files](./source-files.md#clients) |
| ClientMacIncludeIt | `SourcesFiles/CS` | [Source files](./source-files.md#clients) |
| ClientPrivateBuild | `Versioning/Client` | [Versioning](./versioning.md#keys) |
| ClientServerSystemFolderName | `CS` | [Client/Server](./client-server.md#clientserversystemfoldername) |
| ClientSpecialBuild | `Versioning/Client` | [Versioning](./versioning.md#keys) |
| ClientUserPreferencesFolderByPath | `CS` | [Client/Server](./client-server.md#clientuserpreferencesfolderbypath) |
| ClientVersion | `Versioning/Client` | [Versioning](./versioning.md#keys) |
| ClientWinFolderToMac | `SourcesFiles/CS` | [Source files](./source-files.md#clients) |
| ClientWinFolderToWin | `SourcesFiles/CS` | [Source files](./source-files.md#clients) |
| ClientWinIconForMacPath | `SourcesFiles/CS` | [Source files](./source-files.md#clients) |
| ClientWinIconForWinPath | `SourcesFiles/CS` | [Source files](./source-files.md#clients) |
| ClientWinIncludeIt | `SourcesFiles/CS` | [Source files](./source-files.md#clients) |
| ClientWinSingleInstance | `CS` | [Client/Server](./client-server.md#clientwinsingleinstance) |
| CommonComment | `Versioning/Common` | [Versioning](./versioning.md#keys) |
| CommonCompanyName | `Versioning/Common` | [Versioning](./versioning.md#keys) |
| CommonCopyright | `Versioning/Common` | [Versioning](./versioning.md#keys) |
| CommonCreator | `Versioning/Common` | [Versioning](./versioning.md#keys) |
| CommonFileDescription | `Versioning/Common` | [Versioning](./versioning.md#keys) |
| CommonInternalName | `Versioning/Common` | [Versioning](./versioning.md#keys) |
| CommonLegalTrademark | `Versioning/Common` | [Versioning](./versioning.md#keys) |
| CommonPrivateBuild | `Versioning/Common` | [Versioning](./versioning.md#keys) |
| CommonSpecialBuild | `Versioning/Common` | [Versioning](./versioning.md#keys) |
| CommonVersion | `Versioning/Common` | [Versioning](./versioning.md#keys) |
| CurrentVers | `CS` | [Client/Server](./client-server.md#currentvers) |
| DatabaseToEmbedInClientMacFolder | `SourcesFiles/CS` | [Source files](./source-files.md#clients) |
| DatabaseToEmbedInClientWinFolder | `SourcesFiles/CS` | [Source files](./source-files.md#clients) |
| DataFilePath | `BuildApp` | [General](./general.md#datafilepath) |
| EvaluationMode | `Licenses` | [Licenses & signature](./licenses-signature.md#licenses) |
| HardLink | `CS` | [Client/Server](./client-server.md#hardlink) |
| HideAdministrationMenuItem | `CS` | [Client/Server](./client-server.md#hideadministrationmenuitem) |
| HideDataExplorerMenuItem | `CS` | [Client/Server](./client-server.md#hidedataexplorermenuitem) |
| HideRuntimeExplorerMenuItem | `CS` | [Client/Server](./client-server.md#hideruntimeexplorermenuitem) |
| IncludeAssociatedFolders | `BuildApp` | [General](./general.md#includeassociatedfolders) |
| IPAddress | `CS` | [Client/Server](./client-server.md#ipaddress) |
| IsOEM | `SourcesFiles/CS` | [Source files](./source-files.md#isoem) |
| IsOEM | `SourcesFiles/RuntimeVL` | [Source files](./source-files.md#isoem) |
| LastDataPathLookup | `CS` | [Client/Server](./client-server.md#lastdatapathlookup) |
| LastDataPathLookup | `RuntimeVL` | [RuntimeVL](./runtime-vl.md#lastdatapathlookup) |
| MacCertificate | `SignApplication` | [Licenses & signature](./licenses-signature.md#macos-signature) |
| MacCompiledDatabaseToWin | `CS` | [Client/Server](./client-server.md#maccompileddatabasetowin) |
| MacCompiledDatabaseToWinIncludeIt | `CS` | [Client/Server](./client-server.md#maccompileddatabasetowinincludeit) |
| MacSignature | `SignApplication` | [Licenses & signature](./licenses-signature.md#macos-signature) |
| PackProject | `BuildApp` | [General](./general.md#packproject) |
| PortNumber | `CS` | [Client/Server](./client-server.md#portnumber) |
| RangeVersMax | `CS` | [Client/Server](./client-server.md#rangeversmax) |
| RangeVersMin | `CS` | [Client/Server](./client-server.md#rangeversmin) |
| RuntimeVLComment | `Versioning/RuntimeVL` | [Versioning](./versioning.md#keys) |
| RuntimeVLCompanyName | `Versioning/RuntimeVL` | [Versioning](./versioning.md#keys) |
| RuntimeVLCopyright | `Versioning/RuntimeVL` | [Versioning](./versioning.md#keys) |
| RuntimeVLCreator | `Versioning/RuntimeVL` | [Versioning](./versioning.md#keys) |
| RuntimeVLFileDescription | `Versioning/RuntimeVL` | [Versioning](./versioning.md#keys) |
| RuntimeVLIconMacPath | `SourcesFiles/RuntimeVL` | [Source files](./source-files.md#single-user-application-runtimevl) |
| RuntimeVLIconWinPath | `SourcesFiles/RuntimeVL` | [Source files](./source-files.md#single-user-application-runtimevl) |
| RuntimeVLIncludeIt | `SourcesFiles/RuntimeVL` | [Source files](./source-files.md#single-user-application-runtimevl) |
| RuntimeVLInternalName | `Versioning/RuntimeVL` | [Versioning](./versioning.md#keys) |
| RuntimeVLLegalTrademark | `Versioning/RuntimeVL` | [Versioning](./versioning.md#keys) |
| RuntimeVLMacFolder | `SourcesFiles/RuntimeVL` | [Source files](./source-files.md#single-user-application-runtimevl) |
| RuntimeVLPrivateBuild | `Versioning/RuntimeVL` | [Versioning](./versioning.md#keys) |
| RuntimeVLSpecialBuild | `Versioning/RuntimeVL` | [Versioning](./versioning.md#keys) |
| RuntimeVLVersion | `Versioning/RuntimeVL` | [Versioning](./versioning.md#keys) |
| RuntimeVLWinFolder | `SourcesFiles/RuntimeVL` | [Source files](./source-files.md#single-user-application-runtimevl) |
| ServerComment | `Versioning/Server` | [Versioning](./versioning.md#keys) |
| ServerCompanyName | `Versioning/Server` | [Versioning](./versioning.md#keys) |
| ServerCopyright | `Versioning/Server` | [Versioning](./versioning.md#keys) |
| ServerCreator | `Versioning/Server` | [Versioning](./versioning.md#keys) |
| ServerDataCollection | `CS` | [Client/Server](./client-server.md#serverdatacollection) |
| ServerEmbedsProjectDirectoryFile | `CS` | [Client/Server](./client-server.md#serverembedsprojectdirectoryfile) |
| ServerFileDescription | `Versioning/Server` | [Versioning](./versioning.md#keys) |
| ServerIconMacPath | `SourcesFiles/CS` | [Source files](./source-files.md#server) |
| ServerIconWinPath | `SourcesFiles/CS` | [Source files](./source-files.md#server) |
| ServerIncludeIt | `SourcesFiles/CS` | [Source files](./source-files.md#server) |
| ServerInternalName | `Versioning/Server` | [Versioning](./versioning.md#keys) |
| ServerLegalTrademark | `Versioning/Server` | [Versioning](./versioning.md#keys) |
| ServerMacFolder | `SourcesFiles/CS` | [Source files](./source-files.md#server) |
| ServerPrivateBuild | `Versioning/Server` | [Versioning](./versioning.md#keys) |
| ServerSelectionAllowed | `CS` | [Client/Server](./client-server.md#serverselectionallowed) |
| ServerSpecialBuild | `Versioning/Server` | [Versioning](./versioning.md#keys) |
| ServerStructureFolderName | `CS` | [Client/Server](./client-server.md#serverstructurefoldername) |
| ServerVersion | `Versioning/Server` | [Versioning](./versioning.md#keys) |
| ServerWinFolder | `SourcesFiles/CS` | [Source files](./source-files.md#server) |
| ShareLocalResourcesOnWindowsClient | `CS` | [Client/Server](./client-server.md#sharelocalresourcesonwindowsclient) |
| StartElevated | `AutoUpdate/CS/ClientUpdateWin` | [AutoUpdate](./auto-update.md#startelevated) |
| StartElevated | `AutoUpdate/CS/Client` | [AutoUpdate](./auto-update.md#startelevated) |
| StartElevated | `AutoUpdate/CS/Server` | [AutoUpdate](./auto-update.md#startelevated) |
| StartElevated | `AutoUpdate/RuntimeVL` | [AutoUpdate](./auto-update.md#startelevated) |
| UseStandardZipFormat | `BuildApp` | [General](./general.md#usestandardzipformat) |
