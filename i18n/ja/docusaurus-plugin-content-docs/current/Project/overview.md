---
id: overview
title: 4Dの概要
slug: /GettingStarted/overview
---

Web やデスクトップ、モバイルの運用形態に関わらず、データベースストラクチャーからユーザーインターフェースまで (コード、Web ページ、フォーム、メニュー、ユーザー設定、その他必要なリソース含む) 、4D アプリケーションのすべてのソースコードが 4D プロジェクトには格納されています。 4D プロジェクトは主にテキストファイルによって構成されています。

## プロジェクトファイル

4D プロジェクトファイルはWindows またはmacOS 上では通常の4D プラットフォームアプリケーション(4D または 4D Server) で開いて編集します。 4D では、ファイルを管理するための機能を完全に備えたエディターが利用可能です。これには [コードエディター(メソッドエディター)](../code-editor/write-class-method.md)、 [Web インターフェースビルダー(4D Qodly Pro)](https://developer.4d.com/qodly/)、 [フォームエディター](../FormEditor/formEditor.md)、ストラクチャーエディター、メニューエディターなどのエディターが含まれます。

また、人間にも解読可能なテキストファイル (JSON、XML等) 形式で提供されているため、プロジェクトの読み書きは任意のコードエディターでおこなうことも可能です。

4D プロジェクトファイルによって、汎用的なコーディング、アプリケーションテンプレートの作成や、コードシェアリングが容易になります。プロジェクトは内部的に [フォルダーとファイル](../Project/architecture.md) で構成されています。

## 開発

4D プロジェクトは **4D** アプリケーションを使って作成します。 4D は 4D プロジェクト用の統合開発環境 (IDE) を提供するだけでなく、Webサーバー、Web インターフェースビルダー、モバイルプロジェクトジェネレーター、およびアプリケーションランタイムも提供し、プロジェクトの開発・テスト・デバッグに使います。

### ソース管理

マルチユーザー開発は標準的な **ソース管理** リポジトリツール (Perforce, Git, SVN 等) を使っておこないます。これによって、異なるブランチで開発し、比較してマージまたは変更を戻すといった処理が可能になります。

### 4D Serverにおける開発モード

If you are a small-size development team and you do not want to use a source control tool, you can use the [**Development mode**](../Desktop/cs-connect.md#development-mode) of 4D Server, allowing developers to work online on the same project with 4D in remote mode. ただしこの選択肢は特別なケースにおいてのみ使用されるべきであるという点に注意してください。一般的にはソース管理ツール(上記参照)に基づいた管理を行うことが推奨されます。

## 運用

プロジェクトファイルは [コンパイル](compiler.md) し、簡単に運用することができます。 4D では、 [Web](WebServer/webServer.md) アプリケーション、 [デスクトップ](Desktop/building.md) アプリケーション(クライアント/サーバーまたはシングルユーザー)、あるいは [モバイルアプリケーション](https://developer.4d.com/go-mobile/) など、プロジェクトから複数のアプリケーションを作成することができます。

バックエンドアプリケーションは、4D Server または 4D で運用するほか、[4D Volume Desktopライセンスと統合](../Desktop/building.md) することも可能です。

## 4D Server

4D Server is the multi-user, cross-platform data and application server for 4D.

With 4D Server, you can create and use multi-user projects and custom applications in a client/server architecture. The platform-independent client/server architecture seamlessly manages projects for both Windows and Macintosh 4D clients (4D in remote mode). 4D Server includes professional-strength development tools, full scalability, data security, and connectivity options for enterprise systems.

4D Server provides a completely integrated architecture whereby both client and server use a single 4D application. 4D Server frees developers from the need to design separate front-end and back-end applications. In addition, 4D Server is a ["zero admin" server](../ServerWindow/overview.md). It is easy to install, use, and administer, and is extremely cost-effective.

4D Server fills the gap between low-end file-sharing based systems and complex SQL-based RDBMS. Any 4D Server application smoothly interfaces with existing enterprise databases. 4D Server addresses the needs of workgroups in all size businesses.