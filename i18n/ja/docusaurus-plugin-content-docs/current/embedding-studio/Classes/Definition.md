---
id: definition
title: 定義
---

# 定義

`Definition` クラスは、データクラス上の 1 つのベクトルフィールドをどのように計算するかを記述します。具体的には、どのデータクラスの、どのベクトルフィールドを、どのモデルエイリアスで、各エンティティからどのテキストテンプレート ([Phrase](Phrase.md)) を生成して計算するかを指定します。

これらのコレクションが [Settings](Settings.md) によって永続化されます。

## プロパティ

| プロパティ名           | 型                   | 説明                                                  |
| ---------------- | ------------------- | --------------------------------------------------- |
| `dataclassName`  | Text                | 対象データクラスの名前。                                        |
| `vectorName`     | Text                | そのデータクラス上の `4D.Vector` フィールドの名前。                    |
| `modelAlias`     | Text                | エンベディングモデルのエイリアス (例: `"text-embedding-3-small"`)。 |
| `phrase`         | [Phrase](Phrase.md) | エンベディング対象のテキストを生成するためにコンパイルされたテンプレート。               |
| `autoInvalidate` | Boolean             | エンティティ保存時の自動無効化を制御します。デフォルト: `True`。                |

## Class constructor

定義を作成します。

| 引数名              | 型    | 説明                                                                          |
| ---------------- | ---- | --------------------------------------------------------------------------- |
| *dataclassName*  | Text | 対象データクラスの名前。                                                                |
| *vectorName*     | Text | 対象ベクトルフィールドの名前。                                                             |
| *modelAlias*     | Text | エンベディングモデルのエイリアス。                                                           |
| *phraseTemplate* | Text | `{field}` プレースホルダーを含むフレーズテンプレート。[Phrase](Phrase.md) にコンパイルされます。 |

```4d
var $def:=cs.EmbeddingStudio.Definition.new(\
	"Students"; \
	"student_vector_1"; \
	"text-embedding-3-small"; \
	"Student {firstName} {lastName}")
```

## 計算プロパティ

### hasDefinition

**hasDefinition** : Boolean *(読み取り専用)*

モデルまたはフレーズテンプレートの少なくとも一方が設定されている場合に `True` を返します。どちらも設定されていない定義には、処理すべき内容がありません。

```4d
If ($def.hasDefinition)
    // worth validating further
End if
```

## 関数

### validate()

**validate**( *settings* : Settings ) : Object

ライブのデータストアモデルおよび既知のエンベディングモデルに対して、定義を検証します。すべてのエラーを収集してから結果を返すため、結果には検出されたすべての問題が常に含まれます。

| 引数   | 型                               | 説明                                                                                 |
| ---- | ------------------------------- | ---------------------------------------------------------------------------------- |
| *設定* | [Settings](Settings.md) \| Null | フレーズの検証オプションを渡すために使用します。フレーズオプションをスキップするには `Null` を渡します。                           |
| 戻り値  | Object                          | `{success: Boolean, errors: Collection}`。各エラーは `{field: Text, message: Text}` の形式です。 |

次の順序でチェックされます:

| チェック内容                       | `field` の値        |
| ---------------------------- | ----------------- |
| `dataclassName` が空でない        | `"dataclassName"` |
| `vectorName` が空でない           | `"vectorName"`    |
| `modelAlias` が設定されており、認識されている | `"modelAlias"`    |
| データクラスが `ds` に存在する           | `"dataclassName"` |
| ベクトルフィールドが存在する               | `"vectorName"`    |
| フィールドの型が `4D.Vector` である     | `"vectorName"`    |
| フレーズテンプレートが空でない              | `"phrase"`        |
| フレーズのキーがデータクラス内で解決される        | `"phrase"`        |

最初の 2 つのチェック (識別情報) は、失敗した時点で即座に結果を返します。残りのチェックは蓄積されるため、すべての問題が 1 回の処理で報告されます。

```4d
var $result:=$def.validate(cs.EmbeddingStudio.Settings.new())

If (Not($result.success))
    var $err : Object
    For each ($err; $result.errors)
        TRACE  // $err.field, $err.message
    End for each
End if
```

### invalidateVectors()

**invalidateVectors**() : Object

計算済みのすべてのエンティティを再エンベディング対象としてマークし、次回の実行時に完全な再構築を強制します。処理されるのはすでにベクトル値を持つエンティティのみで、ベクトルが `Null` のエンティティはスキップされます。

開発中や、モデルまたはフレーズを変更した後に、すべてのベクトルをクリーンに再構築するために便利です。

方法は、データクラスに対応する `_dirty` フィールドが存在するかどうかによって異なります:

| 対応する `_dirty` フィールド | 実行される処理                                       |
| ------------------ | --------------------------------------------- |
| あり                 | `<vectorName>_dirty` を `True` に設定します。ベクトルはそのまま残ります |
| なし                 | ベクトルフィールドを Null にします                          |

| 引数  | 型      | 説明                                                                 |
| --- | ------ | ------------------------------------------------------------------ |
| 戻り値 | Object | `{updated: Integer, skipped: Integer, errors: Collection of Text}` |

- `updated` — 正常にマークされたエンティティの数
- `skipped` — 保存できなかったエンティティの数
- `errors` — 保存の失敗ごとに 1 件。`"DataclassName: statusText"` の形式

```4d
var $result:=$def.invalidateVectors()

If ($result.skipped > 0)
    var $e : Text
    For each ($e; $result.errors)
       // $e
    End for each
End if
// → { updated: 42; skipped: 0; errors: [] }
```

### toObject()

**toObject**() : Object

JSON として永続化するのに適したプレーンなオブジェクトを返します。フレーズはそのテンプレートテキストに平坦化されます。

| 引数  | 型      | 説明                                                                                                          |
| --- | ------ | ----------------------------------------------------------------------------------------------------------- |
| 戻り値 | Object | `{version, dataclassName, vectorName, modelAlias, phrase, autoInvalidate}`。`phrase` はテンプレート文字列です。 |

```4d
$def.toObject()
// → { version: 0; dataclassName: "Students"; vectorName: "student_vector_1";
//     modelAlias: "text-embedding-3-small"; phrase: "Student {firstName} {lastName}";
//     autoInvalidate: true }
```

## 自動無効化 {#automatic-invalidation}

`autoInvalidate` は、この定義に対して保存時の自動無効化を有効にするかどうかを制御します。

- `True` (デフォルト): エンティティの保存時に関連する属性が変更されると、ベクトルが自動的に無効化されます。
- `False`: この定義に対しては、保存時の自動無効化はスキップされます。

この設定は、`invalidateVectors()` による手動の無効化には影響しません。

## ダーティフラグの規約 {#dirty-flag-convention}

[Process](Process.md) のパイプラインは、対象ベクトルが `Null` の場合、またはデータクラスに兄弟フィールド `<vectorName>_dirty` が存在し、その値が `True` の場合に、エンティティを再計算します。

ダーティフラグの宣言は任意です。宣言されていない場合は、ベクトルが Null の場合にのみ再計算されます。宣言されている場合、保存に成功すると自動的にクリアされます。

## 参照

- [Settings](Settings.md)
- [Process](Process.md)
- [Phrase](Phrase.md)
