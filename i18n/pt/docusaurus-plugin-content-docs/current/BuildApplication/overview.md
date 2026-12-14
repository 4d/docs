---
id: overview
title: Chaves XML
sidebar_label: Chaves XML
sidebar_position: 0
description: "Lista das chaves XML do arquivo buildApp.4DSettings utilizado pelo gerador de aplicações 4D."
keywords: ["BuildApplication", "XML key", "buildApp.4DSettings", "BUILD APPLICATION"]
---

O gerador de aplicações 4D armazena seus parâmetros como chaves XML no arquivo [`buildApp.4DSettings`](../Desktop/building.md#buildapp4dsettings). Chaves adicionais também oferecem opções além das disponíveis na caixa de diálogo Criar aplicação.

Para usar um arquivo de configurações personalizado, passe seu caminho para o comando [`BUILD APPLICATION`](../commands/build-application).

## Estrutura

Todas as chaves estão localizadas sob a raiz `<Preferences4D><BuildApp>`:

```xml
<Preferences4D>
  <BuildApp>
    <!-- Chaves gerais -->
    <RuntimeVL/>       <!-- aplicação usuário único -->
    <CS/>              <!-- aplicação cliente/servidor -->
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

| Página | Nós XML |
|---|---|
| [Geral](./general.md) | `BuildApp` |
| [RuntimeVL](./runtime-vl.md) | `RuntimeVL` |
| [Cliente/Servidor](./client-server.md) | `CS` |
| [Arquivos fonte](./source-files.md) | `SourcesFiles/RuntimeVL`, `SourcesFiles/CS` |
| [Versionamento](./versioning.md) | `Versioning/Common`, `Versioning/RuntimeVL`, `Versioning/Client`, `Versioning/Server` |
| [AutoUpdate](./auto-update.md) | `AutoUpdate/RuntimeVL`, `AutoUpdate/CS` |
| [Licenças e assinatura](./licenses-signature.md) | `Licenses`, `SignApplication` |

As chaves de tipo array (como `ArrayLicenseWin` ou `ArrayExcludedPluginName`) contêm um elemento `ItemsCount` seguido dos elementos `Item1`, `Item2`...:

```xml
<ArrayExcludedComponentName>
  <ItemsCount>2</ItemsCount>
  <Item1>MyComponent</Item1>
  <Item2>MyOtherComponent</Item2>
</ArrayExcludedComponentName>
```

## Índice das chaves

| Chave | Nó | Página |
|---|---|---|
| AdHocSign | `SignApplication` | [Licenças e assinatura](./licenses-signature.md#macos-signature) |
| ArrayExcludedComponentName | `BuildApp` | [Geral](./general.md#arrayexcludedcomponentname) |
| ArrayExcludedModuleName | `BuildApp` | [Geral](./general.md#arrayexcludedmodulename) |
| ArrayExcludedPluginID | `BuildApp` | [Geral](./general.md#arrayexcludedpluginid) |
| ArrayExcludedPluginName | `BuildApp` | [Geral](./general.md#arrayexcludedpluginname) |
| ArrayLicenseMac | `Licenses` | [Licenças e assinatura](./licenses-signature.md#licenses) |
| ArrayLicenseWin | `Licenses` | [Licenças e assinatura](./licenses-signature.md#licenses) |
| AutomaticLicenseIntegration | `Licenses` | [Licenças e assinatura](./licenses-signature.md#licenses) |
| BuildApplicationName | `BuildApp` | [Geral](./general.md#buildapplicationname) |
| BuildApplicationSerialized | `BuildApp` | [Geral](./general.md#buildapplicationserialized) |
| BuildCompiled | `BuildApp` | [Geral](./general.md#buildcompiled) |
| BuildComponent | `BuildApp` | [Geral](./general.md#buildcomponent) |
| BuildCSUpgradeable | `CS` | [Cliente/Servidor](./client-server.md#buildcsupgradeable) |
| BuildMacDestFolder | `BuildApp` | [Geral](./general.md#buildmacdestfolder) |
| BuildServerApplication | `CS` | [Cliente/Servidor](./client-server.md#buildserverapplication) |
| BuildWinDestFolder | `BuildApp` | [Geral](./general.md#buildwindestfolder) |
| CertificateAuthoritiesCertificates | `CS` | [Cliente/Servidor](./client-server.md#certificateauthoritiescertificates) |
| CertificateDomainName | `CS` | [Cliente/Servidor](./client-server.md#certificatedomainname) |
| ClientComment | `Versioning/Client` | [Versionamento](./versioning.md#keys) |
| ClientCompanyName | `Versioning/Client` | [Versionamento](./versioning.md#keys) |
| ClientCopyright | `Versioning/Client` | [Versionamento](./versioning.md#keys) |
| ClientCreator | `Versioning/Client` | [Versionamento](./versioning.md#keys) |
| ClientFileDescription | `Versioning/Client` | [Versionamento](./versioning.md#keys) |
| ClientInternalName | `Versioning/Client` | [Versionamento](./versioning.md#keys) |
| ClientLegalTrademark | `Versioning/Client` | [Versionamento](./versioning.md#keys) |
| ClientMacFolderToMac | `SourcesFiles/CS` | [Arquivos fonte](./source-files.md#clients) |
| ClientMacFolderToWin | `SourcesFiles/CS` | [Arquivos fonte](./source-files.md#clients) |
| ClientMacIconForMacPath | `SourcesFiles/CS` | [Arquivos fonte](./source-files.md#clients) |
| ClientMacIconForWinPath | `SourcesFiles/CS` | [Arquivos fonte](./source-files.md#clients) |
| ClientMacIncludeIt | `SourcesFiles/CS` | [Arquivos fonte](./source-files.md#clients) |
| ClientPrivateBuild | `Versioning/Client` | [Versionamento](./versioning.md#keys) |
| ClientServerSystemFolderName | `CS` | [Cliente/Servidor](./client-server.md#clientserversystemfoldername) |
| ClientSpecialBuild | `Versioning/Client` | [Versionamento](./versioning.md#keys) |
| ClientUserPreferencesFolderByPath | `CS` | [Cliente/Servidor](./client-server.md#clientuserpreferencesfolderbypath) |
| ClientVersion | `Versioning/Client` | [Versionamento](./versioning.md#keys) |
| ClientWinFolderToMac | `SourcesFiles/CS` | [Arquivos fonte](./source-files.md#clients) |
| ClientWinFolderToWin | `SourcesFiles/CS` | [Arquivos fonte](./source-files.md#clients) |
| ClientWinIconForMacPath | `SourcesFiles/CS` | [Arquivos fonte](./source-files.md#clients) |
| ClientWinIconForWinPath | `SourcesFiles/CS` | [Arquivos fonte](./source-files.md#clients) |
| ClientWinIncludeIt | `SourcesFiles/CS` | [Arquivos fonte](./source-files.md#clients) |
| ClientWinSingleInstance | `CS` | [Cliente/Servidor](./client-server.md#clientwinsingleinstance) |
| CommonComment | `Versioning/Common` | [Versionamento](./versioning.md#keys) |
| CommonCompanyName | `Versioning/Common` | [Versionamento](./versioning.md#keys) |
| CommonCopyright | `Versioning/Common` | [Versionamento](./versioning.md#keys) |
| CommonCreator | `Versioning/Common` | [Versionamento](./versioning.md#keys) |
| CommonFileDescription | `Versioning/Common` | [Versionamento](./versioning.md#keys) |
| CommonInternalName | `Versioning/Common` | [Versionamento](./versioning.md#keys) |
| CommonLegalTrademark | `Versioning/Common` | [Versionamento](./versioning.md#keys) |
| CommonPrivateBuild | `Versioning/Common` | [Versionamento](./versioning.md#keys) |
| CommonSpecialBuild | `Versioning/Common` | [Versionamento](./versioning.md#keys) |
| CommonVersion | `Versioning/Common` | [Versionamento](./versioning.md#keys) |
| CurrentVers | `CS` | [Cliente/Servidor](./client-server.md#currentvers) |
| DatabaseToEmbedInClientMacFolder | `SourcesFiles/CS` | [Arquivos fonte](./source-files.md#clients) |
| DatabaseToEmbedInClientWinFolder | `SourcesFiles/CS` | [Arquivos fonte](./source-files.md#clients) |
| DataFilePath | `BuildApp` | [Geral](./general.md#datafilepath) |
| EvaluationMode | `Licenses` | [Licenças e assinatura](./licenses-signature.md#licenses) |
| HardLink | `CS` | [Cliente/Servidor](./client-server.md#hardlink) |
| HideAdministrationMenuItem | `CS` | [Cliente/Servidor](./client-server.md#hideadministrationmenuitem) |
| HideDataExplorerMenuItem | `CS` | [Cliente/Servidor](./client-server.md#hidedataexplorermenuitem) |
| HideRuntimeExplorerMenuItem | `CS` | [Cliente/Servidor](./client-server.md#hideruntimeexplorermenuitem) |
| IncludeAssociatedFolders | `BuildApp` | [Geral](./general.md#includeassociatedfolders) |
| IPAddress | `CS` | [Cliente/Servidor](./client-server.md#ipaddress) |
| IsOEM | `SourcesFiles/CS` | [Arquivos fonte](./source-files.md#isoem) |
| IsOEM | `SourcesFiles/RuntimeVL` | [Arquivos fonte](./source-files.md#isoem) |
| LastDataPathLookup | `CS` | [Cliente/Servidor](./client-server.md#lastdatapathlookup) |
| LastDataPathLookup | `RuntimeVL` | [RuntimeVL](./runtime-vl.md#lastdatapathlookup) |
| MacCertificate | `SignApplication` | [Licenças e assinatura](./licenses-signature.md#macos-signature) |
| MacCompiledDatabaseToWin | `CS` | [Cliente/Servidor](./client-server.md#maccompileddatabasetowin) |
| MacCompiledDatabaseToWinIncludeIt | `CS` | [Cliente/Servidor](./client-server.md#maccompileddatabasetowinincludeit) |
| MacSignature | `SignApplication` | [Licenças e assinatura](./licenses-signature.md#macos-signature) |
| PackProject | `BuildApp` | [Geral](./general.md#packproject) |
| PortNumber | `CS` | [Cliente/Servidor](./client-server.md#portnumber) |
| RangeVersMax | `CS` | [Cliente/Servidor](./client-server.md#rangeversmax) |
| RangeVersMin | `CS` | [Cliente/Servidor](./client-server.md#rangeversmin) |
| RuntimeVLComment | `Versioning/RuntimeVL` | [Versionamento](./versioning.md#keys) |
| RuntimeVLCompanyName | `Versioning/RuntimeVL` | [Versionamento](./versioning.md#keys) |
| RuntimeVLCopyright | `Versioning/RuntimeVL` | [Versionamento](./versioning.md#keys) |
| RuntimeVLCreator | `Versioning/RuntimeVL` | [Versionamento](./versioning.md#keys) |
| RuntimeVLFileDescription | `Versioning/RuntimeVL` | [Versionamento](./versioning.md#keys) |
| RuntimeVLIconMacPath | `SourcesFiles/RuntimeVL` | [Arquivos fonte](./source-files.md#single-user-application-runtimevl) |
| RuntimeVLIconWinPath | `SourcesFiles/RuntimeVL` | [Arquivos fonte](./source-files.md#single-user-application-runtimevl) |
| RuntimeVLIncludeIt | `SourcesFiles/RuntimeVL` | [Arquivos fonte](./source-files.md#single-user-application-runtimevl) |
| RuntimeVLInternalName | `Versioning/RuntimeVL` | [Versionamento](./versioning.md#keys) |
| RuntimeVLLegalTrademark | `Versioning/RuntimeVL` | [Versionamento](./versioning.md#keys) |
| RuntimeVLMacFolder | `SourcesFiles/RuntimeVL` | [Arquivos fonte](./source-files.md#single-user-application-runtimevl) |
| RuntimeVLPrivateBuild | `Versioning/RuntimeVL` | [Versionamento](./versioning.md#keys) |
| RuntimeVLSpecialBuild | `Versioning/RuntimeVL` | [Versionamento](./versioning.md#keys) |
| RuntimeVLVersion | `Versioning/RuntimeVL` | [Versionamento](./versioning.md#keys) |
| RuntimeVLWinFolder | `SourcesFiles/RuntimeVL` | [Arquivos fonte](./source-files.md#single-user-application-runtimevl) |
| ServerComment | `Versioning/Server` | [Versionamento](./versioning.md#keys) |
| ServerCompanyName | `Versioning/Server` | [Versionamento](./versioning.md#keys) |
| ServerCopyright | `Versioning/Server` | [Versionamento](./versioning.md#keys) |
| ServerCreator | `Versioning/Server` | [Versionamento](./versioning.md#keys) |
| ServerDataCollection | `CS` | [Cliente/Servidor](./client-server.md#serverdatacollection) |
| ServerEmbedsProjectDirectoryFile | `CS` | [Cliente/Servidor](./client-server.md#serverembedsprojectdirectoryfile) |
| ServerFileDescription | `Versioning/Server` | [Versionamento](./versioning.md#keys) |
| ServerIconMacPath | `SourcesFiles/CS` | [Arquivos fonte](./source-files.md#server) |
| ServerIconWinPath | `SourcesFiles/CS` | [Arquivos fonte](./source-files.md#server) |
| ServerIncludeIt | `SourcesFiles/CS` | [Arquivos fonte](./source-files.md#server) |
| ServerInternalName | `Versioning/Server` | [Versionamento](./versioning.md#keys) |
| ServerLegalTrademark | `Versioning/Server` | [Versionamento](./versioning.md#keys) |
| ServerMacFolder | `SourcesFiles/CS` | [Arquivos fonte](./source-files.md#server) |
| ServerPrivateBuild | `Versioning/Server` | [Versionamento](./versioning.md#keys) |
| ServerSelectionAllowed | `CS` | [Cliente/Servidor](./client-server.md#serverselectionallowed) |
| ServerSpecialBuild | `Versioning/Server` | [Versionamento](./versioning.md#keys) |
| ServerStructureFolderName | `CS` | [Cliente/Servidor](./client-server.md#serverstructurefoldername) |
| ServerVersion | `Versioning/Server` | [Versionamento](./versioning.md#keys) |
| ServerWinFolder | `SourcesFiles/CS` | [Arquivos fonte](./source-files.md#server) |
| ShareLocalResourcesOnWindowsClient | `CS` | [Cliente/Servidor](./client-server.md#sharelocalresourcesonwindowsclient) |
| StartElevated | `AutoUpdate/CS/ClientUpdateWin` | [AutoUpdate](./auto-update.md#startelevated) |
| StartElevated | `AutoUpdate/CS/Client` | [AutoUpdate](./auto-update.md#startelevated) |
| StartElevated | `AutoUpdate/CS/Server` | [AutoUpdate](./auto-update.md#startelevated) |
| StartElevated | `AutoUpdate/RuntimeVL` | [AutoUpdate](./auto-update.md#startelevated) |
| UseStandardZipFormat | `BuildApp` | [Geral](./general.md#usestandardzipformat) |
