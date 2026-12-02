---
id: set-index
title: SET INDEX
slug: /commands/set-index
displayed_sidebar: docs
---

<!--REF #_command_.SET INDEX.Syntax-->**SET INDEX** ( *aField* : Field ; *index* : Boolean, Integer {; *} )<!-- END REF-->
<!--REF #_command_.SET INDEX.Params-->
<div class="no-index">

| 引数 | 型 |  | 説明 |
| --- | --- | --- | --- |
| aField | Field | &#8594; | インデックスを作成または削除するフィールド |
| index | Boolean, Integer | &#8594; | True = インデックスを作成、False = インデックスを削除、または<br/>次のタイプのインデックスを作成: -1 = キーワード、0 = デフォルト、1 = 標準B-Tree、3 = クラスタB-Tree、4 = コサイン、5 = ドット、6 = ユークリッド、7 = オブジェクト標準 |
| * | Operator | &#8594; | *を渡すと非同期にインデックスを作成 |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>履歴</summary>

|リリース|内容|
|---|---|
|21 R6|オブジェクト標準インデックスの新しい値|
|21 R5|コサイン、ドット、ユークリッドのベクターインデックスに対応|
|11 SQL|変更|
|<6|初出|

</details>
</div>

## 互換性に関する注意 

**SET INDEX** は旧式のコマンドではありますが、これは完全にサポートされており、既存のコードを書き換えることなくアプリケーション内で維持してよいコマンドです。しかしながら、インデックスを管理するためには[CREATE INDEX](../commands/create-index) および [DELETE INDEX](../commands/delete-index) コマンドを使用した方が、より多くの機能が提供されるため、推奨されています。

## 説明 

<!--REF #_command_.SET INDEX.Summary-->**SET INDEX** には2つのシンタックスがあります。  
* 引数*index*にブールを渡す場合、コマンドは*aField*に渡したフィールド用のインデックスを作成したり、削除したりします。
* 引数*index*に整数を渡す場合、コマンドは指定されたタイプのインデックスを作成します。<!-- END REF-->

**index = ブール**  
フィールドをインデックスするには、*index*にTrueを渡します。コマンドはデフォルトタイプのインデックスを作成します。インデックスが既に存在する場合、呼び出しは機能しません。  
*index*にFalesを渡すと、コマンドはフィールドに関連づけられたすべての標準インデックス (非複合、非キーワード) を削除します。インデックスが存在しない場合、呼び出しは機能しません。

**index = 整数**  
コマンドは*aField*に対して[指定されたタイプのインデックス](../../Develop/structure-indexes.md#インデックスのタイプ)を作成します。以下の定数のいずれか1つを渡します。

| 定数                   | 型    | 値   | コメント                                                                                    |
| -------------------- | ---- | --- | --------------------------------------------------------------------------------------- |
| Cluster BTree Index  | 倍長整数 | 3   | クラスタを使用するB-Treeタイプのインデックス。このインデックスタイプは、インデックスが少数のキーを持つ場合、つまり同じ値がデータ内で頻繁に生じる場合に最も適しています。 |
| Default Index Type   | 倍長整数 | 0   | 4Dはフィールドに応じて最適なインデックスのタイプを設定します (キーワードインデックスを除く) 。                                      |
| Keywords Index       | 倍長整数 | \-1 | キーワードタイプのインデックス。キーワードを複合タイプにすることはできません。*fieldsArray*配列にはひとつだけフィールドを渡します。                |
| Standard BTree Index | 倍長整数 | 1   | 標準 B-Treeタイプのインデックス。この多目的用のインデックスタイプは4Dの以前のバージョンで使用されています。                              |
| Vector cosine index | 倍長整数 | 4 | [コサイン類似度](../../API/VectorClass.md#cosinesimilarity)を使用するAIクエリに最適化されたインデックス |
| Vector dot index | 倍長整数 | 5 | [内積類似度](../../API/VectorClass.md#dotsimilarity)を使用するAIクエリに最適化されたインデックス |
| Vector euclidean index | 倍長整数 | 6 | [ユークリッド距離](../../API/VectorClass.md#euclideandistance)を使用するAIクエリに最適化されたインデックス |
| Object standard index | 倍長整数 | 7 | オブジェクトフィールド用の標準インデックス |

:::note

テキスト型フィールドに設定されたBツリーインデックスは、フィールドの先頭から最大1024文字を格納します。そのため、この場合、1024文字を超える文字列の検索は失敗します。

:::

**SET INDEX**コマンドはロックされたレコードにはインデックスを作成せず、レコードのロックが解除されるまで待機します。

オプション引数*\**を用いて、非同期に（同時に）インデックスが付けられるようになりました。非同期なインデックス付けにより、インデックス付けが終了したかどうかに関係なく、呼び出し側のメソッドの実行をそのまま続行できます。ただし、インデックスが必要なコマンドを実行すると失敗します。

**注**:

* このコマンドで作成されたインデックスには名前がありません。名前に基づくシンタックスを用いている[DELETE INDEX](../commands/delete-index) コマンドでそれらのインデックスを削除することはできません。
* 複合インデックスを作成したり削除するために、このコマンドを使用することはできません。
* このコマンドを使用して、[CREATE INDEX](../commands/create-index) で作成されたキーワードインデックスを削除することはできません。

## 配布に関する注意 

このコマンドはデータベースストラクチャーを変更するため、読み出し専用のパッケージアプリ(*Program Files* フォルダー内にまたは.4dz ファイル内にインストールされている.4dc ファイル)のコンテキストにおいては使用することができません。

## 例題 1 

以下の例は、*\[Customers\]ID*フィールドにインデックスを付けます。

```4d
 UNLOAD RECORD([Customers])
 SET INDEX([Customers]ID;True)
```

## 例題 2 

*\[Customers\]Name* フィールドを非同期モードでインデックスします:

```4d
 SET INDEX([Customers]Name;True;*)
```

## 例題 3 

キーワードインデックスを作成します:

```4d
 SET INDEX([Books]Summary;Keywords Index)
```

## 参照 

[CREATE INDEX](../commands/create-index)  
[DELETE INDEX](../commands/delete-index)  
[GET FIELD PROPERTIES](../commands/get-field-properties)  
[ORDER BY](../commands/order-by)  
[QUERY](../commands/query)  

## プロパティ

|  |  |
| --- | --- |
| コマンド番号 | 344 |
| スレッドセーフである | yes |
