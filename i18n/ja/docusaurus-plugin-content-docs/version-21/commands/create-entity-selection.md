---
id: create-entity-selection
title: Create entity selection
displayed_sidebar: docs
---

<!--REF #_command_.Create entity selection.Syntax-->**Create entity selection** ( *dsTable* : Table { ; *settings* : Object } ) : 4D.EntitySelection<!-- END REF-->

<!--REF #_command_.Create entity selection.Params-->

<div class="no-index">

| 引数       | 型                                  |                             | 説明                                            |
| -------- | ---------------------------------- | --------------------------- | --------------------------------------------- |
| dsTable  | テーブル                               | &#8594; | エンティティセレクションの元となるカレントセレクションが属する 4Dデータベースのテーブル |
| settings | Object                             | &#8594; | ビルドオプション: context             |
| 戻り値      | 4D.EntitySelection | &#8592; | 指定したテーブルに対応するデータクラスのエンティティセレクション              |

</div>
<!-- END REF-->

<div class="no-index">
<details><summary>履歴</summary>

| リリース  | 内容      |
| ----- | ------- |
| 17 R5 | 変更      |
| 17    | Created |

</details>
</div>

## 説明

`Create entity selection` コマンドは、<!--REF #_command_.Create entity selection.Summary-->*dsTable* で指定したテーブルに対応するデータクラスの[追加可能な](../ORDA/entities.md#shareable-or-alterable-entity-selections)新規エンティティセレくションを、同テーブルのカレントセレクションに基づいてビルドして返します。<!-- END REF-->

ソートされたカレントセレクションの場合、[順列のある](ORDA/dsMapping.md#エンティティセレクションの順列あり順列なし) エンティティセレクションが作成されます (カレントセレクションの並び順が受け継がれます)。  カレントセレクションがソートされていない場合、順列のないエンティティセレクションが作成されます。カレントセレクションがソートされていない場合、順列のないエンティティセレクションが作成されます。

[`ds`](ds.md) において *dsTable* が公開されていない場合には、エラーが返されます。 リモートデータストアの場合は、このコマンドは使用できません。リモートデータストアの場合は、このコマンドは使用できません。

任意の *settings* には、以下のプロパティを持つオブジェクトを渡せます:

| プロパティ   | 型    | 説明                                                                            |
| ------- | ---- | ----------------------------------------------------------------------------- |
| context | Text | エンティティセレクションに適用されている [最適化コンテキスト](../ORDA/client-server-optimization.md) のラベル。 |

:::info

パフォーマンス上の理由から、シングルユーザー版4D と4D Server においては、返されたエンティティセレクションは*dsTable* のカレントセレクションと直接連動しています(つまりコピーではありません)。カレントセレクションが置き換えられるまで、どちらかに加えられた変更はもう片方にも反映されます。例えば、[`REDUCE SELECTION`](../commands-legacy/reduce-selection.md) を使用した場合にはエンティティセレクションも短くなり、[`.add()`](../API/EntitySelectionClass.md#add) をエンティティセレクションに使用した場合にはカレントセレクションにもエンティティが持つレコードが追加されます。独立したエンティティセレクションを取得するためには、結果のエンティティセレクションに対して[`.copy()`](../API/EntitySelectionClass.md#copy) を呼び出してください:

```4d
$es:=Create entity selection([Employee]).copy()
```

:::

## 例題

```4d
var $employees : cs.EmployeeSelection
ALL RECORDS([Employee])
$employees:=Create entity selection([Employee])
// $employees エンティティセレクションには、
// Employee データクラスの全エンティティへの参照が格納されています
```

## 参照

[USE ENTITY SELECTION](use-entity-selection.md)<br/>[`dataClass.newSelection()`](../API/DataClassClass.md#newselection)

## プロパティ

|         |      |
| ------- | ---- |
| コマンド番号  | 1512 |
| スレッドセーフ | ◯    |
