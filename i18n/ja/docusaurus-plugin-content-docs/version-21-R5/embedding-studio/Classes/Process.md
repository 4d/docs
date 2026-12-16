---
id: process
title: プロセス
---

# プロセス

`Process` クラスは、エンベディングパイプライン全体を統括します。4D のエンティティを走査し、[Definition](Definition.md) を使ってエンティティのフィールドからテキストを生成し、[Embedder](Embedder.md) を通じてエンベディング API を呼び出して、得られた `4D.Vector` を各エンティティに保存します。

永続化せずに、その場でテキストの生成やエンベディングを行いたい場合 (検索クエリのベクトルやフレーズのプレビューなど) は、[StudioEmbedder](StudioEmbedder.md) を参照してください。

## プロパティ

| プロパティ名     | 型                       | 説明                                                         |
| ---------- | ----------------------- | ---------------------------------------------------------- |
| `settings` | [Settings](Settings.md) | 設定 (定義、バッチサイズ、フレーズ検証オプション)。                                |
| `embedder` | [Embedder](Embedder.md) | API を呼び出すエンジン。 ステートレスで、入れ替え可能です。                           |
| `options`  | Object                  | 実行時オプションのオブジェクト (後述の [Options オブジェクト](#options-object) を参照)。 |

### Options オブジェクト {#options-object}

| キー               | 型                       | 説明                                                                                                                                                                                                                     |
| ---------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `onProgress`     | 4D.Function            | チャンクを処理するたびに呼び出され、`{definition, report}` が渡されます。                                                                                                                                                                         |
| `onSuccess`      | 4D.Function            | `report.success = True` の場合に、最後に一度だけ呼び出され、`{report, success, errors}` が渡されます。                                                                                                                                           |
| `onError`        | 4D.Function            | `report.success = False` の場合に、最後に一度だけ呼び出され、`{report, success, errors}` が渡されます。                                                                                                                                          |
| `onTerminate`    | 4D.Function            | 結果にかかわらず、最後に (`onSuccess`/`onError` の後で) 一度だけ呼び出され、`{report, success, errors}` が渡されます。                                                                                                                                  |
| `dryRun`         | Boolean                 | `True` の場合、選択/フィルターのロジックは実行しますが、API 呼び出しとエンティティの保存はスキップします。                                                                                                                                                           |
| `force`          | Boolean                 | `True` の場合、Null ベクトル/ダーティフラグによるフィルターを無視して、すべてのエンティティを再計算します。                                                                                                                                                           |
| `debug`          | Boolean                 | `True` の場合、追加の診断ログを出力します。                                                                                                                                                                                              |
| `pauseIndexes`   | Boolean                 | `True` の場合、`processEntitySelection` のバッチ実行中は対象テーブルのインデックス保守を一時停止し、実行後 (または早期終了/重大なエラー時) にすぐ再開します。 デフォルトは `False` で、インデックスには手を加えません。 有効にする前に [インデックスの一時停止](#pausing-indexes) を参照してください。 |
| `waitForIndexes` | Boolean                 | `pauseIndexes` と併用する場合のみ使用されます。 `True` の場合、インデックスの再開時にその再構築が完了するまで処理がブロックされます。 デフォルトは `False` で、再開は非同期に行われます (インデックスはバックグラウンドで再構築されます)。                                                                           |
| `shouldCancel`   | 4D.Function            | 選択の処理中、チャンクの間に呼び出される述語です。 `True` を返すと、実行が正常に停止します (協調的キャンセル)。 [`Scheduler.cancel()`](Scheduler.md#cancel) が使用するのはこの仕組みです。                                                                                          |
| `embedder`       | [Embedder](Embedder.md) | カスタムのエンベッダーを指定します (指定しない場合はデフォルトのものが作成されます)。                                                                                                                                                                           |

## Class constructor

オーケストレーターのインスタンスを作成します。

| 引数名       | 型                       | 説明                                                         |
| --------- | ----------------------- | ---------------------------------------------------------- |
| *settings* | [Settings](Settings.md) | 任意。 省略した場合、デフォルトの `Settings/embeddings.json` から設定が読み込まれます。 |
| *options* | Object                  | 任意の実行時オプション (上記の表を参照)。                                     |

```4d
// Simplest — uses defaults
var $p:=cs.EmbeddingStudio.Process.new()

// With explicit settings
var $p:=cs.EmbeddingStudio.Process.new($settings)

// With options
var $p:=cs.EmbeddingStudio.Process.new($settings; {\
	force: True; \
	onProgress: Formula(ALERT("chunk done: "+String($1.report.entitiesUpdated)))})
```

## バッチ処理関数

### process() {#process}

**process**(*definition* : Variant) : [ProcessResult](ProcessResult.md)

1つ、複数、またはすべての [Definition](Definition.md) エントリを、対象データクラスの全内容に対して処理します。

| 引数           | 型                                                                                | 説明                                                                                   |
| ------------ | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| *definition* | `Null`、[Definition](Definition.md)、`4D.DataClass`、プレーンオブジェクト、またはコレクション | [process() の解決規則](#process-resolution) を参照してください。 `Null` → 設定内のすべての定義。 |
| 戻り値          | [ProcessResult](ProcessResult.md)                                                | 統計情報と、エラーごとの内訳。                                                                      |

```4d
// Every definition in settings
var $r:=$p.process()

// One specific definition
var $r:=$p.process($def)

// Multiple definitions
var $r:=$p.process([$def1; $def2])

// Every definition configured for a whole dataclass
var $r:=$p.process(ds.Students)

// A plain descriptor — looked up in settings, or built on the fly
var $r:=$p.process({dataclassName: "Students"; vectorName: "student_vector_1"})

// Any mix — each item is resolved independently and flattened
var $r:=$p.process([ds.Students; $def; {dataclassName: "School"; vectorName: "school_vector_1"}])
```

#### process() の解決規則 {#process-resolution}

`process()` にはエンティティのコンテキストがないため、各入力を設定から直接、具体的な [Definition](Definition.md) オブジェクトへと解決します。

| 入力                                          | 動作                                                                                                                              |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `Null`                                      | 設定内のすべての定義。                                                                                                                     |
| [Definition](Definition.md)                 | そのまま使用されます。                                                                                                                     |
| `4D.DataClass` (例: `ds.Students`)           | 設定内の定義のうち、`dataclassName` がそのデータクラスと一致するものすべて。                                                                                  |
| `{dataclassName: "..."; vectorName: "..."}` | 一致する保存済みの定義。見つからない場合は、オブジェクトのフィールド (`modelAlias`、`phrase.template`) から作成された新しい `Definition`。                                    |
| コレクション                                      | 各要素が上記の規則で解決され、結果は 1つのコレクションに**フラット化**されます (`4D.DataClass` の要素は複数の定義に展開されることがあります)。 サポートされない要素は破棄されます。 |
| それ以外                                        | 空の結果。                                                                                                                           |

### processEntity() {#processentity}

**processEntity**(*entity* : 4D.Entity ; *definition* : Variant) : [ProcessResult](ProcessResult.md)

単一のエンティティを処理します。 軽量な経路で、チャンク分割もサーバー側のフィルターもありません。

| 引数           | 型                                                                      | 説明                                                                           |
| ------------ | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| *entity*     | 4D.Entity                                                              | ベクトルを (再) 計算する対象のエンティティ。                                                     |
| *definition* | `Null`、[Definition](Definition.md)、コレクション、または `{vectorName: ...}` | [解決規則](#definition-resolution-entity-context) を参照してください。 `Null` の場合は、エンティティのデータクラスから推測されます。 |
| 戻り値          | [ProcessResult](ProcessResult.md)                                      | 統計情報と、エラーごとの内訳。                                                              |

```4d
// Auto-resolve every definition matching this entity's dataclass
var $r:=$p.processEntity($entity)

// Specific definition
var $r:=$p.processEntity($entity; $def)

// By vector name only (looked up in settings against the entity's dataclass)
var $r:=$p.processEntity($entity; {vectorName: "student_vector_1"})
```

### processEntitySelection() {#processentityselection}

**processEntitySelection**(*selection* : 4D.EntitySelection ; *definition* : Variant) : [ProcessResult](ProcessResult.md)

大規模なジョブ向けの主力となる経路です。 `settings.batchSize` ごとに選択をチャンクに分割し、チャンクごとに API を 1回呼び出して、各エンティティを個別に保存します。

| 引数           | 型                                                                      | 説明                                                                                         |
| ------------ | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| *selection*  | 4D.EntitySelection                                                     | 処理するエンティティ。 呼び出し側で事前にフィルターしても構いません。パイプラインは引き続き Null/ダーティのフィルターを適用します。 |
| *definition* | `Null`、[Definition](Definition.md)、コレクション、または `{vectorName: ...}` | [解決規則](#definition-resolution-entity-context) を参照してください。                                                  |
| 戻り値          | [ProcessResult](ProcessResult.md)                                      | 統計情報と、エラーごとの内訳。                                                                            |

```4d
var $todo:=ds.Students.query("country = :1"; "FR")
var $r:=$p.processEntitySelection($todo; $def)
```

### 定義の解決 (エンティティのコンテキスト) {#definition-resolution}

`processEntity` と `processEntitySelection` が受け付ける、ポリモーフィックな *definition* 引数です。 [`process()`](#process-resolution) とは異なり、これらの関数ではデータクラスを推測できるエンティティ/選択があるため、`{vectorName: "..."}` だけのスタブで十分です。

| 入力                          | 動作                                                                  |
| --------------------------- | ------------------------------------------------------------------- |
| `Null`                      | 設定内の定義のうち、`dataclassName` がエンティティ/選択と一致するものすべて。                    |
| [Definition](Definition.md) | そのまま使用されます。`dataclassName` はエンティティ/選択と一致している必要があります。              |
| `{vectorName: "..."}`       | エンティティ/選択のデータクラスに対して、`vectorName` で設定内から検索されます。                    |
| コレクション                      | 各要素が上記の規則で解決されます。一致しないものは通知なく破棄されます。                                |

### 再計算の規則 {#recompute-rules}

次の条件の**いずれか**に当てはまる場合、エンティティは (再) 計算されます。

- 対象のベクトルフィールドが `Null` である。
- `{vectorName}_dirty` という名前の兄弟フィールドが存在し、かつ `True` である。
- `force` オプションが `True` である。

ダーティフィールドは、データクラスごとに任意です。 存在しない場合は、ベクトルが Null のケースのみが再計算のトリガーとなります。 保存に成功すると、パイプラインはダーティフラグをクリアします (存在する場合)。

`processEntitySelection` では、API 呼び出しの前にサーバー側の ORDA クエリとしてフィルターが実行されるため、実際に処理が必要な行だけがメモリに読み込まれます。 `processEntity` では、取得済みのエンティティに対してメモリ内でチェックが行われます。

### インデックスの一時停止 {#pausing-indexes}

デフォルトでは、ベクトルの保存中も対象テーブルのインデックスは通常どおり保守されます。 `pauseIndexes` オプションを使用すると、バッチ実行は書き込みの前にテーブルに対して [`PAUSE INDEXES`](https://developer.4d.com/docs/commands/pause-indexes) を呼び出し、完了後 (早期終了や重大なエラーの場合も含む) に [`RESUME INDEXES`](https://developer.4d.com/docs/commands/resume-indexes) を呼び出します。

これらのコマンドの動作について、次の点に注意してください。

- `PAUSE INDEXES` は、テーブルの (主キーのインデックスを除く) **すべての**インデックスを無効にします。ベクトルのインデックスだけではなく、テーブルの他のすべてのフィールドのインデックスも一時停止されます。 一時停止中は、他のプロセスのものも含め、そのテーブルに対するクエリや並べ替えはインデックスなしで実行されます。
- `RESUME INDEXES` は、再計算されたレコードだけでなく、テーブル全体について、これらの**すべてのインデックスを再構築**します。 複数のインデックスを持つテーブルでは、この再構築にかかるコストが、書き込み時に節約できた時間を上回ることがあります。
- `waitForIndexes` を `True` に設定すると、再構築が完了するまで実行がブロックされます。それ以外の場合、再構築はバックグラウンドで実行されます。
- これらのコマンドは 4D リモートクライアント上では実行できません。その場合、オプションは無視され (警告が一度だけログに記録されます)、再計算はインデックスを通常どおり保守したまま実行されます。 このオプションを使用するには、たとえば [Scheduler](Scheduler.md) を通じて、サーバー上で実行してください。

テーブル全体のベクトルを初めて計算する場合など、大規模な再計算にのみ有効にしてください。

## 参照

- [StudioEmbedder](StudioEmbedder.md)
- [Settings](Settings.md)
- [Definition](Definition.md)
- [Embedder](Embedder.md)
- [ProcessResult](ProcessResult.md)
- [Phrase](Phrase.md)
- [Rate Limiting](../ratelimit.md)
