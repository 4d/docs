---
id: processerror
title: ProcessError
---

# ProcessError

`ProcessError` は、[ProcessResult](ProcessResult.md) の `errors` コレクションに格納される、構造化・型付けされた1件のエントリーです。型付けされたプロパティにより、メッセージ文字列を解析することなく、特定の失敗パターンに応じた処理をプログラムで行うことができます (一時的な失敗のリトライ、致命的なモデル障害時の中断、保存失敗の件数カウントなど)。

これらのインスタンスは、[ProcessResult](ProcessResult.md)`.errors` から直接、またはクエリ用のヘルパー関数 (`errorsByCode`、`errorsByScope`、`retryableErrors`) を通して取得します。

## プロパティ

| プロパティ名      | 型       | 説明                                                                                         |
| ----------- | ------- | ------------------------------------------------------------------------------------------ |
| `scope`     | Text    | エラーの発生元: `"pipeline"`、`"definition"`、`"chunk"`、または `"entity"`。                              |
| `severity`  | Text    | `"warning"`、`"error"`、または `"fatal"`。`code` によって決まります ([ProcessErrorCode](ProcessErrorCode.md) 参照)。 |
| `code`      | Integer | 機械可読なエラーコード。[ProcessErrorCode](ProcessErrorCode.md) の定数と比較してください。                         |
| `ref`       | Variant | スコープに応じた参照: `"Dataclass.vector"`、エンティティのプライマリーキー、モデルのエイリアス、または `Null`。                      |
| `message`   | Text    | 人間が読める形式のローカライズされたメッセージ。                                                                   |
| `retryable` | Boolean | 操作を再実行すれば成功する可能性がある場合に `True`。`code` によって決まります。                                            |

### scope の値

| スコープ           | 意味                                                          |
| -------------- | ----------------------------------------------------------- |
| `"pipeline"`   | 実行全体に影響する最上位レベルの失敗 (selection が null、モデルが利用不可になった場合など)。 |
| `"definition"` | [Definition](Definition.md) の検証に失敗した、またはスキップされた。            |
| `"chunk"`      | 1回の API 呼び出しで、エンティティのバッチ全体 (チャンク) が失敗した。                    |
| `"entity"`     | 1つのエンティティのエンベディングまたは保存に失敗した。                                |

### severity の値

| Severity    | 意味                                                                                          |
| ----------- | ------------------------------------------------------------------------------------------- |
| `"warning"` | 処理を妨げない警告。[ProcessResult](ProcessResult.md)`.success` を false に**しません**。                   |
| `"error"`   | 1つのエンティティ、チャンク、または Definition に限定された、回復可能な失敗。`success` が false になります。                      |
| `"fatal"`   | 以降の実行を妨げる失敗 (例: モデルが利用不可)。`hasFatal` にも反映されます。                                              |

## 計算プロパティ

| プロパティ     | 型       | 説明                             |
| --------- | ------- | ------------------------------ |
| `isFatal` | Boolean | `severity = "fatal"` の場合に `True`。 |

## 関数

### toObject()

**toObject**() : Object

ログ出力や JSON シリアライズに適した、単純なオブジェクト (`{scope, severity, code, ref, message, retryable}`) を返します。

| 引数  | 型      | 説明                          |
| --- | ------ | --------------------------- |
| 戻り値 | Object | JSON に適した、エラーのスナップショット。 |

## 例題

メッセージのテキストではなく、種類に応じて失敗に対処します:

```4d
var $r:=$p.process()

If (Not($r.success))

	If ($r.hasFatal)
		ALERT("A model became unavailable — aborting until it recovers.")
	End if

	var $codes:=cs.EmbeddingStudio.ProcessErrorCode.me
	var $saveFailures:=$r.errorsByCode($codes.SAVE_FAILED)
	If ($saveFailures.length>0)
		ALERT(String($saveFailures.length)+" entities failed to save.")
	End if

	// Collect entity keys worth retrying later
	var $retry:=$r.retryableErrors().query("scope = :1"; "entity").extract("ref")

End if
```

## 参照

- [ProcessErrorCode](ProcessErrorCode.md) — `code` の値の一覧と、その重大度・リトライ可否。
- [ProcessResult](ProcessResult.md) — `errors` コレクションと、クエリ用のヘルパー関数 (`errorsByCode`、`errorsByScope`、`retryableErrors`) を持ちます。
- [Process](Process.md) — これらのエラーを生成します。
