---
id: overview
title: XML キー
sidebar_label: XML キー
sidebar_position: 0
description: "4D アプリケーションビルダーが使用する buildApp.4DSettings ファイルの XML キーの一覧。"
keywords: ["BuildApplication", "XML key", "buildApp.4DSettings", "BUILD APPLICATION"]
---

4D のアプリケーションビルダーは、各パラメーターを XML キーの形で [`buildApp.4DSettings`](../Desktop/building.md#buildapp4dsettings) ファイルに保存します。また、追加のキーを使用すれば、アプリケーションビルドダイアログで利用可能なオプション以外の設定をおこなうこともできます。

カスタムの設定ファイルを使用するには、そのパスを [`BUILD APPLICATION`](../commands/build-application) コマンドに渡します。

## 構造

すべてのキーは `<Preferences4D><BuildApp>` ルートの下に配置されます:

```xml
<Preferences4D>
  <BuildApp>
    <!-- 一般キー -->
    <RuntimeVL/>       <!-- シングルユーザーアプリケーション -->
    <CS/>              <!-- クライアント/サーバーアプリケーション -->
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

| ページ | XML ノード |
|---|---|
| [一般](./general.md) | `BuildApp` |
| [RuntimeVL](./runtime-vl.md) | `RuntimeVL` |
| [クライアント/サーバー](./client-server.md) | `CS` |
| [ソースファイル](./source-files.md) | `SourcesFiles/RuntimeVL`, `SourcesFiles/CS` |
| [バージョン管理](./versioning.md) | `Versioning/Common`, `Versioning/RuntimeVL`, `Versioning/Client`, `Versioning/Server` |
| [AutoUpdate](./auto-update.md) | `AutoUpdate/RuntimeVL`, `AutoUpdate/CS` |
| [ライセンス＆署名](./licenses-signature.md) | `Licenses`, `SignApplication` |

配列キー (`ArrayLicenseWin` や `ArrayExcludedPluginName` など) は、`ItemsCount` 要素と、それに続く `Item1`、`Item2`... 要素を含みます:

```xml
<ArrayExcludedComponentName>
  <ItemsCount>2</ItemsCount>
  <Item1>MyComponent</Item1>
  <Item2>MyOtherComponent</Item2>
</ArrayExcludedComponentName>
```

## キーの索引

| キー | ノード | ページ |
|---|---|---|
| AdHocSign | `SignApplication` | [ライセンス＆署名](./licenses-signature.md#macos-署名) |
| ArrayExcludedComponentName | `BuildApp` | [一般](./general.md#arrayexcludedcomponentname) |
| ArrayExcludedModuleName | `BuildApp` | [一般](./general.md#arrayexcludedmodulename) |
| ArrayExcludedPluginID | `BuildApp` | [一般](./general.md#arrayexcludedpluginid) |
| ArrayExcludedPluginName | `BuildApp` | [一般](./general.md#arrayexcludedpluginname) |
| ArrayLicenseMac | `Licenses` | [ライセンス＆署名](./licenses-signature.md#ライセンス) |
| ArrayLicenseWin | `Licenses` | [ライセンス＆署名](./licenses-signature.md#ライセンス) |
| AutomaticLicenseIntegration | `Licenses` | [ライセンス＆署名](./licenses-signature.md#ライセンス) |
| BuildApplicationName | `BuildApp` | [一般](./general.md#buildapplicationname) |
| BuildApplicationSerialized | `BuildApp` | [一般](./general.md#buildapplicationserialized) |
| BuildCompiled | `BuildApp` | [一般](./general.md#buildcompiled) |
| BuildComponent | `BuildApp` | [一般](./general.md#buildcomponent) |
| BuildCSUpgradeable | `CS` | [クライアント/サーバー](./client-server.md#buildcsupgradeable) |
| BuildMacDestFolder | `BuildApp` | [一般](./general.md#buildmacdestfolder) |
| BuildServerApplication | `CS` | [クライアント/サーバー](./client-server.md#buildserverapplication) |
| BuildWinDestFolder | `BuildApp` | [一般](./general.md#buildwindestfolder) |
| CertificateAuthoritiesCertificates | `CS` | [クライアント/サーバー](./client-server.md#certificateauthoritiescertificates) |
| CertificateDomainName | `CS` | [クライアント/サーバー](./client-server.md#certificatedomainname) |
| ClientComment | `Versioning/Client` | [バージョン管理](./versioning.md#キー) |
| ClientCompanyName | `Versioning/Client` | [バージョン管理](./versioning.md#キー) |
| ClientCopyright | `Versioning/Client` | [バージョン管理](./versioning.md#キー) |
| ClientCreator | `Versioning/Client` | [バージョン管理](./versioning.md#キー) |
| ClientFileDescription | `Versioning/Client` | [バージョン管理](./versioning.md#キー) |
| ClientInternalName | `Versioning/Client` | [バージョン管理](./versioning.md#キー) |
| ClientLegalTrademark | `Versioning/Client` | [バージョン管理](./versioning.md#キー) |
| ClientMacFolderToMac | `SourcesFiles/CS` | [ソースファイル](./source-files.md#クライアント) |
| ClientMacFolderToWin | `SourcesFiles/CS` | [ソースファイル](./source-files.md#クライアント) |
| ClientMacIconForMacPath | `SourcesFiles/CS` | [ソースファイル](./source-files.md#クライアント) |
| ClientMacIconForWinPath | `SourcesFiles/CS` | [ソースファイル](./source-files.md#クライアント) |
| ClientMacIncludeIt | `SourcesFiles/CS` | [ソースファイル](./source-files.md#クライアント) |
| ClientPrivateBuild | `Versioning/Client` | [バージョン管理](./versioning.md#キー) |
| ClientServerSystemFolderName | `CS` | [クライアント/サーバー](./client-server.md#clientserversystemfoldername) |
| ClientSpecialBuild | `Versioning/Client` | [バージョン管理](./versioning.md#キー) |
| ClientUserPreferencesFolderByPath | `CS` | [クライアント/サーバー](./client-server.md#clientuserpreferencesfolderbypath) |
| ClientVersion | `Versioning/Client` | [バージョン管理](./versioning.md#キー) |
| ClientWinFolderToMac | `SourcesFiles/CS` | [ソースファイル](./source-files.md#クライアント) |
| ClientWinFolderToWin | `SourcesFiles/CS` | [ソースファイル](./source-files.md#クライアント) |
| ClientWinIconForMacPath | `SourcesFiles/CS` | [ソースファイル](./source-files.md#クライアント) |
| ClientWinIconForWinPath | `SourcesFiles/CS` | [ソースファイル](./source-files.md#クライアント) |
| ClientWinIncludeIt | `SourcesFiles/CS` | [ソースファイル](./source-files.md#クライアント) |
| ClientWinSingleInstance | `CS` | [クライアント/サーバー](./client-server.md#clientwinsingleinstance) |
| CommonComment | `Versioning/Common` | [バージョン管理](./versioning.md#キー) |
| CommonCompanyName | `Versioning/Common` | [バージョン管理](./versioning.md#キー) |
| CommonCopyright | `Versioning/Common` | [バージョン管理](./versioning.md#キー) |
| CommonCreator | `Versioning/Common` | [バージョン管理](./versioning.md#キー) |
| CommonFileDescription | `Versioning/Common` | [バージョン管理](./versioning.md#キー) |
| CommonInternalName | `Versioning/Common` | [バージョン管理](./versioning.md#キー) |
| CommonLegalTrademark | `Versioning/Common` | [バージョン管理](./versioning.md#キー) |
| CommonPrivateBuild | `Versioning/Common` | [バージョン管理](./versioning.md#キー) |
| CommonSpecialBuild | `Versioning/Common` | [バージョン管理](./versioning.md#キー) |
| CommonVersion | `Versioning/Common` | [バージョン管理](./versioning.md#キー) |
| CurrentVers | `CS` | [クライアント/サーバー](./client-server.md#currentvers) |
| DatabaseToEmbedInClientMacFolder | `SourcesFiles/CS` | [ソースファイル](./source-files.md#クライアント) |
| DatabaseToEmbedInClientWinFolder | `SourcesFiles/CS` | [ソースファイル](./source-files.md#クライアント) |
| DataFilePath | `BuildApp` | [一般](./general.md#datafilepath) |
| EvaluationMode | `Licenses` | [ライセンス＆署名](./licenses-signature.md#ライセンス) |
| HardLink | `CS` | [クライアント/サーバー](./client-server.md#hardlink) |
| HideAdministrationMenuItem | `CS` | [クライアント/サーバー](./client-server.md#hideadministrationmenuitem) |
| HideDataExplorerMenuItem | `CS` | [クライアント/サーバー](./client-server.md#hidedataexplorermenuitem) |
| HideRuntimeExplorerMenuItem | `CS` | [クライアント/サーバー](./client-server.md#hideruntimeexplorermenuitem) |
| IncludeAssociatedFolders | `BuildApp` | [一般](./general.md#includeassociatedfolders) |
| IPAddress | `CS` | [クライアント/サーバー](./client-server.md#ipaddress) |
| IsOEM | `SourcesFiles/CS` | [ソースファイル](./source-files.md#isoem) |
| IsOEM | `SourcesFiles/RuntimeVL` | [ソースファイル](./source-files.md#isoem) |
| LastDataPathLookup | `CS` | [クライアント/サーバー](./client-server.md#lastdatapathlookup) |
| LastDataPathLookup | `RuntimeVL` | [RuntimeVL](./runtime-vl.md#lastdatapathlookup) |
| MacCertificate | `SignApplication` | [ライセンス＆署名](./licenses-signature.md#macos-署名) |
| MacCompiledDatabaseToWin | `CS` | [クライアント/サーバー](./client-server.md#maccompileddatabasetowin) |
| MacCompiledDatabaseToWinIncludeIt | `CS` | [クライアント/サーバー](./client-server.md#maccompileddatabasetowinincludeit) |
| MacSignature | `SignApplication` | [ライセンス＆署名](./licenses-signature.md#macos-署名) |
| PackProject | `BuildApp` | [一般](./general.md#packproject) |
| PortNumber | `CS` | [クライアント/サーバー](./client-server.md#portnumber) |
| RangeVersMax | `CS` | [クライアント/サーバー](./client-server.md#rangeversmax) |
| RangeVersMin | `CS` | [クライアント/サーバー](./client-server.md#rangeversmin) |
| RuntimeVLComment | `Versioning/RuntimeVL` | [バージョン管理](./versioning.md#キー) |
| RuntimeVLCompanyName | `Versioning/RuntimeVL` | [バージョン管理](./versioning.md#キー) |
| RuntimeVLCopyright | `Versioning/RuntimeVL` | [バージョン管理](./versioning.md#キー) |
| RuntimeVLCreator | `Versioning/RuntimeVL` | [バージョン管理](./versioning.md#キー) |
| RuntimeVLFileDescription | `Versioning/RuntimeVL` | [バージョン管理](./versioning.md#キー) |
| RuntimeVLIconMacPath | `SourcesFiles/RuntimeVL` | [ソースファイル](./source-files.md#シングルユーザーアプリケーション-runtimevl) |
| RuntimeVLIconWinPath | `SourcesFiles/RuntimeVL` | [ソースファイル](./source-files.md#シングルユーザーアプリケーション-runtimevl) |
| RuntimeVLIncludeIt | `SourcesFiles/RuntimeVL` | [ソースファイル](./source-files.md#シングルユーザーアプリケーション-runtimevl) |
| RuntimeVLInternalName | `Versioning/RuntimeVL` | [バージョン管理](./versioning.md#キー) |
| RuntimeVLLegalTrademark | `Versioning/RuntimeVL` | [バージョン管理](./versioning.md#キー) |
| RuntimeVLMacFolder | `SourcesFiles/RuntimeVL` | [ソースファイル](./source-files.md#シングルユーザーアプリケーション-runtimevl) |
| RuntimeVLPrivateBuild | `Versioning/RuntimeVL` | [バージョン管理](./versioning.md#キー) |
| RuntimeVLSpecialBuild | `Versioning/RuntimeVL` | [バージョン管理](./versioning.md#キー) |
| RuntimeVLVersion | `Versioning/RuntimeVL` | [バージョン管理](./versioning.md#キー) |
| RuntimeVLWinFolder | `SourcesFiles/RuntimeVL` | [ソースファイル](./source-files.md#シングルユーザーアプリケーション-runtimevl) |
| ServerComment | `Versioning/Server` | [バージョン管理](./versioning.md#キー) |
| ServerCompanyName | `Versioning/Server` | [バージョン管理](./versioning.md#キー) |
| ServerCopyright | `Versioning/Server` | [バージョン管理](./versioning.md#キー) |
| ServerCreator | `Versioning/Server` | [バージョン管理](./versioning.md#キー) |
| ServerDataCollection | `CS` | [クライアント/サーバー](./client-server.md#serverdatacollection) |
| ServerEmbedsProjectDirectoryFile | `CS` | [クライアント/サーバー](./client-server.md#serverembedsprojectdirectoryfile) |
| ServerFileDescription | `Versioning/Server` | [バージョン管理](./versioning.md#キー) |
| ServerIconMacPath | `SourcesFiles/CS` | [ソースファイル](./source-files.md#サーバー) |
| ServerIconWinPath | `SourcesFiles/CS` | [ソースファイル](./source-files.md#サーバー) |
| ServerIncludeIt | `SourcesFiles/CS` | [ソースファイル](./source-files.md#サーバー) |
| ServerInternalName | `Versioning/Server` | [バージョン管理](./versioning.md#キー) |
| ServerLegalTrademark | `Versioning/Server` | [バージョン管理](./versioning.md#キー) |
| ServerMacFolder | `SourcesFiles/CS` | [ソースファイル](./source-files.md#サーバー) |
| ServerPrivateBuild | `Versioning/Server` | [バージョン管理](./versioning.md#キー) |
| ServerSelectionAllowed | `CS` | [クライアント/サーバー](./client-server.md#serverselectionallowed) |
| ServerSpecialBuild | `Versioning/Server` | [バージョン管理](./versioning.md#キー) |
| ServerStructureFolderName | `CS` | [クライアント/サーバー](./client-server.md#serverstructurefoldername) |
| ServerVersion | `Versioning/Server` | [バージョン管理](./versioning.md#キー) |
| ServerWinFolder | `SourcesFiles/CS` | [ソースファイル](./source-files.md#サーバー) |
| ShareLocalResourcesOnWindowsClient | `CS` | [クライアント/サーバー](./client-server.md#sharelocalresourcesonwindowsclient) |
| StartElevated | `AutoUpdate/CS/ClientUpdateWin` | [AutoUpdate](./auto-update.md#startelevated) |
| StartElevated | `AutoUpdate/CS/Client` | [AutoUpdate](./auto-update.md#startelevated) |
| StartElevated | `AutoUpdate/CS/Server` | [AutoUpdate](./auto-update.md#startelevated) |
| StartElevated | `AutoUpdate/RuntimeVL` | [AutoUpdate](./auto-update.md#startelevated) |
| UseStandardZipFormat | `BuildApp` | [一般](./general.md#usestandardzipformat) |
