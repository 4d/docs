---
id: phrase
title: Phrase
---

# Phrase

`Phrase` クラスは軽量なテンプレートエンジンです。`{variable}` プレースホルダーを含むテンプレートを一度だけコンパイルし、さまざまなデータオブジェクトに対して効率的にレンダリングします。

## プロパティ {#properties}

| プロパティ名     | 型          | 説明                                                         |
| ---------- | ---------- | ---------------------------------------------------------- |
| `template` | Text       | 計算プロパティ — 元のテンプレート文字列を返します。                                |
| `keys`     | Collection | 計算プロパティ — テンプレート内で見つかった変数名を返します。ドット記法のキーは文字列に結合し直されます。     |

## Class constructor

テンプレートをコンパイルします。コンパイルではテンプレートを一度走査し、静的な部分と変数のパスを抽出します。

| 引数名        | 型    | 説明                                  |
| ---------- | ---- | ----------------------------------- |
| *template* | Text | `{variable}` マーカーを含むテンプレート文字列。 |

```4d
var $tpl:=cs.EmbeddingStudio.Phrase.new("Hello {firstName}, you study at {schoolName}.")
$tpl.keys // → ["firstName"; "schoolName"]
```

## 関数 {#functions}

### render()

**render**(*data* : Object) : Text

コンパイル済みのテンプレートをレンダリングします。変数は *data* の値に置き換えられます。存在しないキーは空の文字列になります。

| 引数     | 型      | 説明                                                  |
| ------ | ------ | --------------------------------------------------- |
| *data* | Object | 変数の値を提供するフィールドを持つ、通常のオブジェクトまたは 4D.Entity。 |
| 戻り値    | Text   | レンダリングされたテキスト。                                      |

```4d
var $text:=$tpl.render({firstName: "Alice"; school: {name: "MIT"}})
// → "Hello Alice, you study at MIT."

// Works directly on entities
$text:=$tpl.render(ds.Students.first())
```

### validate()

**validate**(*dataclass* : 4D.DataClass ; *options* : Object) : Object

フレーズ内のすべてのキーが、指定されたデータクラスに対して解決できるかどうかを検証します。N:1 / 1:1 リレーションを通じたドット記法のパスをたどります。

| 引数          | 型                            | 説明                                                                        |
| ----------- | ---------------------------- | ------------------------------------------------------------------------- |
| *dataclass* | 4D.DataClass | 検証対象のデータクラス。                                                              |
| *options*   | Object                       | 任意の検証フラグ (下記参照)。すべてデフォルトは `False` — ストレージ属性のみが対象です。 |
| 戻り値         | Object                       | `{success: Boolean, errors: Collection of {key, message}}`。              |

#### オプション {#options}

| フィールド             | 型       | デフォルト   | 説明                                     |
| ----------------- | ------- | ------- | -------------------------------------- |
| `allowRelations`  | Boolean | `False` | N:1 / 1:1 リレーションを通じたドット記法のパスを許可します。 |
| `allowCalculated` | Boolean | `False` | 計算属性を許可します。                            |
| `allowAlias`      | Boolean | `False` | エイリアス属性を許可します。                         |

```4d
var $tpl:=cs.EmbeddingStudio.Phrase.new("{firstName} at {school.name}")

// Storage-only validation — fails because {school.name} uses a relation
var $v:=$tpl.validate(ds.Students)
// $v.success → False
// $v.errors → [{key: "school.name"; message: "..."}]

// Allow relations
$v:=$tpl.validate(ds.Students; {allowRelations: True})
// $v.success → True
```

#### 拒否される形式 {#rejected-shapes}

オプションに関わらず、次のものは拒否されます:

- データクラスに存在しない属性。
- クラス ID が `4D.Vector` である属性。
- 最後のキーとなる 1:N リレーション (`relatedEntities`)。
- リレーションではない中間セグメント (ドット記法を使用している場合)。

### attributes()

**attributes**(*dataclass* : 4D.DataClass) : Collection

各フレーズキーを *dataclass* に対して解決し、ORDA 属性記述オブジェクトの順序付きコレクションを返します。キーごとに 1 つの要素が、`.keys` と同じ順序で格納されます。ドット記法のパスの場合は、N:1 リレーションをたどって最終的な属性に到達します。パスを解決できないキー (不明な属性、またはリレーションではない中間セグメント) については `Null` が追加されます。

| 引数          | 型                            | 説明                                              |
| ----------- | ---------------------------- | ----------------------------------------------- |
| *dataclass* | 4D.DataClass | 属性の解決対象となるデータクラス。                               |
| 戻り値         | Collection                   | ORDA 属性オブジェクト (または `Null`) の順序付きコレクション。 |

解決された各要素は、`.name`、`.kind` などを持つ ORDA 属性記述オブジェクトです — [DataClass.attributeName](https://developer.4d.com/docs/API/DataClassClass#attributename) を参照してください。

```4d
var $tpl:=cs.EmbeddingStudio.Phrase.new("{firstName} graduated from {school.name}")
var $attrs:=$tpl.attributes(ds.Students)
// $attrs[0].name → "firstName"   $attrs[0].type → "string"
// $attrs[1].name → "name"        $attrs[1].type → "string"   (from School dataclass)
// $attrs[1] is Null if school.name could not be resolved
```

## 参照 {#see-also}

- [Definition](Definition.md) — `Phrase` を保持します。
- [StudioEmbedder.render()](StudioEmbedder.md#render) — エンティティに対してフレーズをレンダリングします (永続化はしません)。
