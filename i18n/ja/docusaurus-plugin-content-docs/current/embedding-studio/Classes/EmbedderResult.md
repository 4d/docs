---
id: embedderresult
title: EmbedderResult
---

# EmbedderResult

`Embedder.embed()` および `Embedder.embedBatch()` のレスポンスを型付けしたラッパーです。OpenAI の snake_case 形式の API キー (`prompt_tokens`, `total_tokens`) を camelCase 形式のプロパティに正規化し、入れ子になったレート制限の構造を直接のプロパティとして平坦化します。

単一のクラスで単一結果とバッチ結果の両方を扱います。`embed()` は `.vector` を、`embedBatch()` は `.vectors` を設定します。

## プロパティ

### エンベディング結果

| プロパティ     | 型          | デフォルト | 説明                                  |
| --------- | ---------- | ----- | ----------------------------------- |
| `vector`  | 4D.Vector  | Null  | 単一のエンベディング結果。バッチ呼び出しの場合は Null です。 |
| `vectors` | Collection | `[]`  | バッチのエンベディング結果。                      |

### トークン使用量

| プロパティ          | 型       | デフォルト | 説明                      |
| -------------- | ------- | ----- | ----------------------- |
| `promptTokens` | Integer | `0`   | 消費された入力トークン数。           |
| `totalTokens`  | Integer | `0`   | 消費された合計トークン数 (入力 + 出力)。 |

### レート制限の状態

| プロパティ               | 型       | デフォルト | 説明                                                  |
| ------------------- | ------- | ----- | --------------------------------------------------- |
| `remainingTokens`   | Integer | `-1`  | 現在のウィンドウで残っているトークン数。`-1` = 不明。                      |
| `remainingRequests` | Integer | `-1`  | 現在のウィンドウで残っているリクエスト数。`-1` = 不明。                     |
| `limitTokens`       | Integer | `0`   | アカウントの TPM (1分あたりのトークン数) の上限。                       |
| `limitRequests`     | Integer | `0`   | アカウントの RPM (1分あたりのリクエスト数) の上限。                      |
| `resetTokens`       | Text    | `""`  | トークンバケットが補充されるまでの時間 (例: `"6m0s"`)。                  |
| `resetRequests`     | Text    | `""`  | リクエストバケットが補充されるまでの時間 (例: `"1s"`)。                   |

## Class constructor

```4d
// From a real API result (used by Embedder internally)
var $result:=cs.EmbedderResult.new($aikitResult; True)   // batch
var $result:=cs.EmbedderResult.new($aikitResult; False)   // single

// Empty result (no API call — e.g. empty batch)
var $result:=cs.EmbedderResult.new()
```

| 引数        | 型       | 説明                                                                       |
| --------- | ------- | ------------------------------------------------------------------------ |
| *result*  | Object  | `.vector`/`.vectors`、`.usage`、`.rateLimit` を持つオブジェクト (ダックタイピング)。 |
| *isBatch* | Boolean | `True` の場合は `.vectors` を読み取り、`False` の場合は `.vector` を読み取ります。 |

コンストラクターは、期待される形状を持つ任意のオブジェクトを受け付けます。特定のクラスは必要ありません。このため、テストでも簡単に生成できます。

## 使用例

```4d
// Single embedding
var $r:=$embedder.embed("hello world"; "text-embedding-3-small")
$r.vector         // → 4D.Vector
$r.promptTokens   // → 6
$r.totalTokens    // → 6

// Batch embedding
var $r:=$embedder.embedBatch(["hello"; "world"]; "text-embedding-3-small")
$r.vectors.length // → 2
$r.totalTokens    // → 10

// Rate-limit awareness
$r.remainingTokens   // → 148230 (or -1 if not yet known)
$r.resetTokens       // → "6m0s"
```

## 参照

- [Embedder](Embedder.md) — EmbedderResult インスタンスを作成します
- [ProcessResult](ProcessResult.md) — EmbedderResult の使用量を集計する、実行単位のレポートです
- [レート制限](../RateLimit.md) — パイプラインがレート制限フィールドをどのようにスロットリングとバッチサイズの調整に使用するかを説明します
