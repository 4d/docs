---
id: studioembedder
title: StudioEmbedder
---

# StudioEmbedder

`StudioEmbedder` クラスは、Studio の設定に基づいて、レンダリングとエンベディングをオンデマンドで実行します。保存済みの定義からフレーズとモデルが決定されるため、計算されるベクトルは [Process](Process.md) によって保存されるベクトルと一致します。 何も永続化されません。 典型的な用途は、検索クエリのベクトルの生成、指定したエンティティに類似したエンティティの検索、エンティティに対して送信されるテキストのプレビューです。

エンティティにベクトルを永続化する完全なバッチパイプラインについては、[Process](Process.md) を参照してください。

## プロパティ

| プロパティ名     | 型                       | 説明                                  |
| ---------- | ----------------------- | ----------------------------------- |
| `settings` | [Settings](Settings.md) | 設定 (ベクトル、バッチサイズ、フレーズ検証オプション)。       |
| `embedder` | [Embedder](Embedder.md) | API を呼び出すエンジン。 ステートレスで、差し替え可能です。    |
| `options`  | Object                  | 実行時オプションオブジェクト。                     |

## Class constructor

| 引数名       | 型                       | 説明                                                                          |
| --------- | ----------------------- | --------------------------------------------------------------------------- |
| *settings* | [Settings](Settings.md) | 任意。 省略した場合、設定はデフォルトの `Settings/embeddings.json` から読み込まれます。 |
| *options* | Object                  | 任意の実行時オプション。 `embedder` を指定して注入することができます。                                   |

```4d
var $studioEmbedder:=cs.EmbeddingStudio.StudioEmbedder.new()
var $studioEmbedder:=cs.EmbeddingStudio.StudioEmbedder.new($settings)
var $studioEmbedder:=cs.EmbeddingStudio.StudioEmbedder.new($settings; {embedder: $mockEmbedder})
```

## 関数

### render()

**render**(*entity* : 4D.Entity ; *definitionOrPhrase* : Variant) : Text

[`embed()`](#embed) がエンティティに対して送信するテキスト (エンティティに対してフレーズをレンダリングした結果) を返します。 API 呼び出しも永続化も行われません。

| 引数                   | 型                                                                                   | 説明                                                                                                                                                                                                                 |
| -------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| *entity*             | 4D.Entity                                                                           | レンダリング対象のエンティティ。                                                                                                                                                                                                   |
| *definitionOrPhrase* | `Null`、[Phrase](Phrase.md)、[Definition](Definition.md)、Text、またはプレーンなオブジェクトスタブ | `Null` → 設定から自動的に解決します (一意に一致する定義が必要です)。 Text → 使い捨ての `cs.EmbeddingStudio.Phrase` としてコンパイルされます。 オブジェクトスタブ → [スタブの解決](#stub-resolution) を参照してください。 |
| 戻り値                  | Text                                                                                | レンダリングされたテキスト。                                                                                                                                                                                                     |

```4d
var $studioEmbedder:=cs.EmbeddingStudio.StudioEmbedder.new()
var $text: Text
$text:=$studioEmbedder.render($student; $def)                        // use def's phrase
$text:=$studioEmbedder.render($student; cs.EmbeddingStudio.Phrase.new("Hi {firstName}"))
$text:=$studioEmbedder.render($student; "Student: {lastName}")       // raw template
$text:=$studioEmbedder.render($student)                              // auto-resolve
$text:=$studioEmbedder.render($student; {vectorName: "student_vector_1"})  // stub → saved definition's phrase
$text:=$studioEmbedder.render($student; {phrase: "Hi {firstName}"})        // ad-hoc stub → inline template
```

### embed()

**embed**(*input* : Variant ; *context* : Variant ; *model* : Text) : [cs.EmbeddingStudio.EmbedderResult](EmbedderResult.md)

任意の入力に対するベクトルを、どこにも永続化せずに計算します。

| 引数        | 型                                                                                                      | 説明                                                                                  |
| --------- | ------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| *input*   | Text または 4D.Entity                                                                                      | Text → そのままエンベディングされます。 エンティティ → フレーズがレンダリングされた後にエンベディングされます。                        |
| *context* | Text、[Phrase](Phrase.md)、[Definition](Definition.md)、Text のテンプレート、プレーンなオブジェクトスタブ、または `Null` | *input* に応じて、フレーズおよび/またはモデルを提供します。 オブジェクトスタブ → [スタブの解決](#stub-resolution) を参照してください。 |
| *model*   | Text                                                                                                   | 任意。モデル名を明示的に指定します。 *context* がモデルを持たない場合に使用されます。                                  |
| 戻り値       | [EmbedderResult](EmbedderResult.md)                                                                    | エンベディングの結果 (`.vector` を使用して 4D.Vector を取得します)。                                      |

モデルを決定できない場合はエラーがスローされます。

```4d
var $studioEmbedder:=cs.EmbeddingStudio.StudioEmbedder.new()
var $vector: 4D.Vector

// Text + model
$vector:=$studioEmbedder.embed("some text"; "text-embedding-3-small").vector

// Text + definition (picks up def.modelAlias)
$vector:=$studioEmbedder.embed("some text"; $def).vector

// Entity + definition (uses def.phrase + def.modelAlias)
$vector:=$studioEmbedder.embed($student; $def).vector

// Entity + phrase + explicit model
$vector:=$studioEmbedder.embed($student; $phrase; "text-embedding-3-small").vector

// Entity + ad-hoc template + model
$vector:=$studioEmbedder.embed($student; "Profile: {firstName} {lastName}"; "text-embedding-3-small").vector

// Entity alone (auto-resolve, only when exactly one def matches the dataclass)
$vector:=$studioEmbedder.embed($student).vector

// Entity + stub (deduces phrase + model from the matching saved definition)
$vector:=$studioEmbedder.embed($student; {vectorName: "student_vector_1"}).vector

// Entity + ad-hoc stub (phrase compiled inline, model taken from the stub)
$vector:=$studioEmbedder.embed($student; {phrase: "Hi {firstName}"; modelAlias: "text-embedding-3-small"}).vector

// Text + stub that only supplies the model
$vector:=$studioEmbedder.embed("some text"; {modelAlias: "text-embedding-3-small"}).vector
```

## スタブの解決 {#stub-resolution}

`render()` と `embed()` はどちらも、`Phrase`/`Definition` の代わりにプレーンなオブジェクトを受け付けます。 スタブは、[`Process`](Process.md#definition-resolution) が `definition` 引数を解決するのと同じ方法で解決されるため、動作は一致します。 次の 2 種類がサポートされています:

| スタブ                                                 | 解決結果                                                                                                                    |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `{vectorName: "..."}` (任意で `{dataclassName: "..."}`) | エンティティのデータクラスに対応する、一致する**保存済みの定義**。そのフレーズ (`embed` の場合はモデルも) が決定されます。 一意に一致するものがない場合は、何にも解決されません。 |
| `{phrase: "tpl {field}"}` または `{template: "tpl {field}"}` | インラインでコンパイルされる**アドホックな** `Phrase`。検索は行われません。 `embed()` にモデルを与えるには、`{modelAlias: "..."}` を組み合わせます。       |

`embed()` では、モデルは次の順序で決定されます: スタブ上の明示的な `{modelAlias}` → スタブに一致した保存済みの定義のモデル → *model* 引数 → エンティティの一意な定義。 明示的な `{modelAlias}` が常に優先されます。

[`Process.process()`](Process.md#process-resolution) とは異なり、スタブはそのフィールドから新しい `Definition` に変換されることは**ありません**。`StudioEmbedder` は何も永続化しないため、1 回限りのテンプレートには `{phrase}`/`{template}` を使用してください。

## 参照

- [Process](Process.md)
- [Settings](Settings.md)
- [Definition](Definition.md)
- [Embedder](Embedder.md)
- [EmbedderResult](EmbedderResult.md)
- [Phrase](Phrase.md)
