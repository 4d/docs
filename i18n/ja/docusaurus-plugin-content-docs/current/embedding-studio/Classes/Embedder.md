---
id: embedder
title: Embedder
---

# Embedder

`Embedder` クラスは、エンベディングに特化した [4D AIKit](https://developer.4d.com/docs/aikit/Classes/openai) の薄いラッパーです。 単一のテキスト用とバッチ用の 2 つの関数を提供し、指数バックオフによるリトライを処理します (`Retry-After` ヘッダーが存在する場合はそれに従います)。

設定以外の状態は保持せず、プロセス間で安全に共有できます。

## プロパティ {#properties}

| プロパティ名       | 型               | 説明                                         |
| ------------ | --------------- | ------------------------------------------ |
| `client`     | cs.AIKit.OpenAI | HTTP リクエストに使用される、基盤となる AIKit クライアント。       |
| `maxRetries` | Integer         | 一時的なエラー発生時の最大リトライ回数。 デフォルト: `3`            |
| `backoffMs`  | Integer         | リトライ間の基本遅延時間 (ミリ秒)。 試行ごとに 2 倍になります。         |

## Class constructor {#class-constructor}

エンベダーを作成します。 すべてのオプションは省略可能です。

| 引数名       | 型      | 説明                                                       |
| --------- | ------ | -------------------------------------------------------- |
| *options* | Object | `{client, maxRetries, backoffMs}` — 任意のフィールドを省略できます。 |

```4d
// Default — uses cs.AIKit.OpenAI.new() internally
var $proc:=cs.EmbeddingStudio.Embedder.new()

// Provide a pre-configured AIKit client (custom API key, base URL, etc.)
var $client:=cs.AIKit.OpenAI.new({apiKey: "…"; baseURL: "https://server.ai"})
var $proc:=cs.EmbeddingStudio.Embedder.new({client: $client; maxRetries: 5; backoffMs: 1000})
```

> 4D AIKit コンポーネントがロードされていない場合 (または `OpenAIProviders` を提供するには古すぎる場合) でも、コンストラクターは `Null` のクライアントで正常に完了します。 その場合、最初の `embed()` / `embedBatch()` の呼び出しでエラーがスローされます。このエラーの `message` には不足している内容が説明され、`isAIKitMissing` プロパティは `True` になります。

## 関数 {#functions}

### embed()

**embed**(*text* : Text ; *model* : Text) : [cs.EmbeddingStudio.EmbedderResult](EmbedderResult.md)

単一のテキストをエンベディングに変換します。 エンベディングベクトル、トークン使用量、およびレート制限の状態を含む型付きの結果を返します。

| 引数      | 型                                                                                      | 説明                                                                                                           |
| ------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| *text*  | Text                                                                                   | ベクトル化するテキスト。                                                                                                 |
| *model* | Text                                                                                   | 使用するエンベディングモデル (例: `"text-embedding-3-small"`)。                                                              |
| 戻り値     | [cs.EmbeddingStudio.EmbedderResult](EmbedderResult.md) | 型付きラッパー — `.vector` にエンベディングが、`.promptTokens` / `.totalTokens` に使用量が格納されます。レート制限関連のフィールドはフラットなキャメルケースです。 |

リトライ回数を使い切った場合、または API が再試行不可能なエラーを返した場合にエラーをスローします。

```4d
var $result:=$proc.embed("it rains cats and dogs"; "text-embedding-3-small")
// $result.vector          → 4D.Vector
// $result.promptTokens    → Integer
// $result.totalTokens     → Integer
// $result.remainingTokens → Integer (-1 if unknown)
```

### embedBatch()

**embedBatch**(*texts* : Collection ; *model* : Text) : [cs.EmbedderResult](EmbedderResult.md)

テキストのコレクションを 1 回の API 呼び出しでエンベディングに変換します。 入力と同じ順序のベクトル、トークン使用量、およびレート制限の状態を含む型付きの結果を返します。

| 引数      | 型                                      | 説明                                                                           |
| ------- | -------------------------------------- | ---------------------------------------------------------------------------- |
| *texts* | Collection                             | ベクトル化するテキストのコレクション。 空または `Null` の場合は、空の結果を返します。                              |
| *model* | Text                                   | 使用するエンベディングモデル。                                                              |
| 戻り値     | [cs.EmbedderResult](EmbedderResult.md) | 型付きラッパー — `.vectors` にエンベディングのコレクションが格納されます。トークンおよびレート制限関連のフィールドはフラットなキャメルケースです。 |

```4d
var $result:=$proc.embedBatch(["hello"; "world"]; "text-embedding-3-small")
// $result.vectors[0]      → 4D.Vector for "hello"
// $result.vectors[1]      → 4D.Vector for "world"
// $result.totalTokens     → Integer (sum for the batch)
// $result.remainingTokens → Integer (after this call)
```

## リトライポリシー {#retry-policy}

一時的なエラー (HTTP 408、409、429、5xx) は、最大 `maxRetries` 回までリトライされます。

- レスポンスに `Retry-After` または `retry-after-ms` ヘッダーが含まれている場合、エンベダーはその時間だけ待機します。
- それ以外の場合は、`backoffMs * 2^attempt` だけ待機します。

再試行不可能なエラーは即座にスローされます。スローされるエラーの形式については [OpenAIError](https://developer.4d.com/docs/aikit/Classes/openaierror) を参照してください。

## 参照 {#see-also}

- [EmbedderResult](EmbedderResult.md)
- [Process](Process.md)
- [OpenAIEmbeddingsAPI](https://developer.4d.com/docs/aikit/Classes/openaiembeddingsapi) (AIKit)
