---
id: cs-overview
title: クライアント/サーバー
slug: /Desktop/client-server
---

4D Desktop applications can be used in a client/server configuration, either as merged client/server applications or as remote projects.

- **組み込みクライアント/サーバーアプリケーション** は [アプリケーションビルダー](building.md#クライアントサーバーページ) を使って生成します。これらは、アプリケーションの運用に使います。

- **リモートプロジェクト** とは、4D Server 上で開いた [.4DProject](../Project/architecture.md) ファイルのことで、リモートモードの 4D を使って接続します。 4D Server は、プロジェクトの [圧縮形式](building.md#コンパイル済みストラクチャーをビルド) である .4dz ファイルをリモートの 4D に送信します。つまり、ストラクチャーファイルは読み取り専用です。この構成は通常、アプリケーションのテストに使います。

  ![](../assets/en/getStart/localremote.png)

> Connecting from a 4D client to 4D Server project [**from the same machine as the server**](./cs-connect.md#using-4d-and-4d-server-on-the-same-machine) or [**in development mode**](./cs-connect.md#development-mode) are specific features allowing you to modify the project files.
