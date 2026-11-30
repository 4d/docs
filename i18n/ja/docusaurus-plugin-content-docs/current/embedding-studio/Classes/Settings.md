---
id: settings
title: 設定
---

# 設定

`Settings` クラスは、エンベディングパイプラインの永続化された設定を管理します。 このクラスは JSON ファイル (デフォルト: `Settings/embeddings.json`。`EMBEDDINGS_SETTINGS_PATH` 環境変数で上書き可能) を読み込み・保存します。このファイルには、[Definition](Definition.md) エントリーのリスト、バッチサイズ、およびフレーズ検証オプションが含まれます。

## プロパティ

| プロパティ名        | 型                                         | 説明                                                                                       |
| ------------- | ----------------------------------------- | ---------------------------------------------------------------------------------------- |
| `definitions` | Collection of [Definition](Definition.md) | 設定された Definition。                                                                        |
| `batchSize`   | Integer                                   | [Process.processEntitySelection](Process.md#processentityselection) で使用されるチャンクサイズ。 デフォルト: `50` |
| `phrase`      | Object                                    | フレーズ検証オプション (後述)。                                                                        |
| `embedder`    | Object                                    | 任意の embedder 設定 (後述)。                                                                    |
| `file`        | 4D.File *(読み取り専用)*                       | 設定の読み込み元および保存先となるファイル。                                                                   |

### phraseオプション {#phrase-options}

パイプラインが Definition を検証する際は常に、これらのオプションがそのまま [Phrase.validate()](Phrase.md#validate) に渡されます。

| フィールド             | 型       | デフォルト   | 説明                                    |
| ----------------- | ------- | ------- | ------------------------------------- |
| `allowRelations`  | Boolean | `false` | N:1 / 1:1 リレーションを介したドット記法を許可します。     |
| `allowCalculated` | Boolean | `false` | フレーズ内で計算属性を許可します。                     |
| `allowAlias`      | Boolean | `false` | フレーズ内でエイリアス属性を許可します。                  |
| `allowObject`     | Boolean | `false` | フレーズ内でオブジェクト属性を許可します。                 |

> **無効化に関する注意事項** ダーティフラグの追跡は、エンティティの直接のスカラーフィールドのみを対象とします。 これらのオプションを使用しないとアクセスできないフィールド (リレートエンティティの属性、計算値、エイリアス、オブジェクトのサブプロパティなど) は、変更されても、エンティティを自動的にダーティとしてマークすることは **ありません**。 このようなフィールドがフレーズに含まれており、その元データが変更された場合、`invalidateVectors()` を明示的に呼び出すか、処理時に `force: true` を使用しない限り、ベクトルは再計算されません。

### embedderオプション {#embedder-options}

[Process](Process.md) が embedder を構築する方法を制御します。 指定がない場合は、デフォルト設定の `Embedder` が作成されます。

| フィールド        | 型       | デフォルト | 説明                                                                                                                                                                         |
| ------------ | ------- | ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `className`  | Text    | —     | 組み込みの `Embedder` の代わりにインスタンス化するプロジェクトクラスの名前。 このクラスは `embed` および `embedBatch` 関数を公開している必要があります。 インスタンス化に失敗した場合、またはインターフェースが存在しない場合は、診断エラーがログに記録され、デフォルトの `Embedder` がフォールバックとして使用されます。 |
| `maxRetries` | Integer | `3`   | レート制限エラー時のリトライ回数 (`Embedder` に転送されます)。                                                                                                                                      |
| `backoffMs`  | Integer | `500` | 基本のバックオフ遅延 (ミリ秒)。リトライごとに 2 倍になります (`Embedder` に転送されます)。                                                                                                                    |

これら以外のキーは、(組み込みまたはカスタムの) 対象クラスのコンストラクターにそのまま転送されます。

## ファイル形式

```json
{
  "batchSize": 50,
  "phrase": {
    "allowRelations": false,
    "allowCalculated": false,
    "allowAlias": false,
    "allowObject": false
  },
  "embedder": {
    "maxRetries": 5,
    "backoffMs": 200
  },
  "definitions": [
    {
      "dataclassName": "Students",
      "vectorName": "student_vector_1",
      "modelAlias": "text-embedding-3-small",
      "phrase": "Student {firstName} {lastName}",
      "autoInvalidate": true
    }
  ]
}
```

各 Definition には `autoInvalidate` (デフォルトは `true`) を含めることができ、保存時の自動無効化を制御します。

同じファイルには `scheduler` キー ([Scheduler](Scheduler.md#configuration) を参照) や、追加したその他のトップレベルキーも含まれます。`Settings` は上記に挙げたキーのみを読み書きし、それ以外はそのまま残します。

カスタム embedder クラスを使用する場合:

```json
{
  "embedder": {
    "className": "MyCustomEmbedder"
  },
  "definitions": [...]
}
```

## クラスコンストラクター {#class-constructor}

設定インスタンスを作成します。 設定ファイルはすぐに読み込まれます。

| 引数名    | 型       | 説明                                                                                                                                         |
| ------ | ------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| *file* | 4D.File | 任意。 デフォルトの場所の代わりに使用するファイル。 この上書きは、以降の設定アクセスに対してプロセス全体に適用されます。 **4D Remote モードではサポートされません** — ローカルまたはサーバー上で実行している場合にのみ渡してください。 |

*file* を省略した場合は、デフォルトの場所 (`Settings/embeddings.json`、または `EMBEDDINGS_SETTINGS_PATH` 環境変数で指定されたパス) が使用されます。

```4d
// デフォルトの場所
var $settings:=cs.EmbeddingStudio.Settings.new()

// カスタムファイル (サーバー / シングルユーザーのみ)
var $settings:=cs.EmbeddingStudio.Settings.new(File("/some/path/custom.json"))
```

## 関数

### load()

**load**()

バックアップファイルをメモリに再読み込みし、メモリ内の状態を上書きします。 ファイルが存在しない場合は、エラーを発生させずにデフォルトにリセットされます。

**ファイルは存在するが解析できない** 場合も、インスタンスはデフォルトのままになりますが、その状態は記憶されます。エラーがログに記録され、以降 [`save()`](#save) は書き込みを拒否します。これにより、不正な形式のファイルがデフォルト値で黙って置き換えられることはありません。

### save()

**save**() : Boolean

メモリ内の現在の状態をバックアップファイルにシリアライズします。 このクラスが管理するキー (`batchSize`、`phrase`、`embedder`、`definitions`) のみが書き込まれ、ファイルに存在するその他のトップレベルキー (`scheduler` 設定、モデルエイリアスなど) はそのまま保持されます。 値がデフォルトに戻ったキーは、書き込まれるのではなくファイルから *削除* されます。

Definition は、その時点でファイルに保存されている内容とマージされます。このとき、読み込み時に取得したスナップショットが共通の祖先として使用されます。したがって、同時に開かれた 2 つのエディターが互いの Definition を失わせることはありません。

| 戻り値 | 型       | 説明                                                                      |
| --- | ------- | ----------------------------------------------------------------------- |
| 戻り値 | Boolean | 書き込まれた場合は `True`。 読み込み時にファイルを読み取れなかった場合は `False` (何も書き込まれません)。 |

```4d
$settings.definitions.push(cs.EmbeddingStudio.Definition.new("Students"; "student_vector_1"; "text-embedding-3-small"; "{firstName}"))
$settings.batchSize:=100
$settings.save()
```

### find()

**find**(*dataclassName* : Text ; *vectorName* : Text) : [Definition](Definition.md)

指定されたデータクラスとベクトルの組み合わせに対して保存されている Definition を検索します。

| 引数              | 型                           | 説明                                    |
| --------------- | --------------------------- | ------------------------------------- |
| *dataclassName* | Text                        | データクラスの名称。                            |
| *vectorName*    | Text                        | そのデータクラス上のベクトルフィールドの名称。               |
| 戻り値             | [Definition](Definition.md) | 一致する Definition。一致するものがない場合は `Null`。 |

```4d
var $def:=$settings.find("Students"; "student_vector_1")
```

### findAll()

**findAll**(*dataclassName* : Text) : Collection of [Definition](Definition.md)

指定されたデータクラスに対して設定されている、保存済みのすべての Definition を返します。

| 引数              | 型                                         | 説明                                         |
| --------------- | ----------------------------------------- | ------------------------------------------ |
| *dataclassName* | Text                                      | データクラスの名称。                                 |
| 戻り値             | Collection of [Definition](Definition.md) | 一致するすべての Definition (一致するものがない場合は空のコレクション)。 |

```4d
var $defs:=$settings.findAll("Students")
// → Students のすべての Definition。Process.process(ds.Students) で使用されます
```

### invalidateVectors()

**invalidateVectors**() : Object

`definitions` 内のすべての Definition に対して [`invalidateVectors()`](Definition.md#invalidatevectors) を呼び出し、その結果を 1 つのステータスオブジェクトにマージします。

| 引数  | 型      | 説明                                                                           |
| --- | ------ | ---------------------------------------------------------------------------- |
| 戻り値 | Object | `{updated: Integer, skipped: Integer, errors: Collection of Text}` — すべての Definition にわたる集計結果。 |

```4d
var $result:=cs.EmbeddingStudio.Settings.new().invalidateVectors()
// → { updated: 120; skipped: 0; errors: [] }
```

## 参照

- [Definition](Definition.md)
- [Process](Process.md)
- [Phrase](Phrase.md)
