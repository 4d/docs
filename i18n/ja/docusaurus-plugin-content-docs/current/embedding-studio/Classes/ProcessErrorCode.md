---
id: processerrorcode
title: ProcessErrorCode
---

# ProcessErrorCode

[ProcessError](ProcessError.md) の `.code` に格納される、安定した機械可読なエラーコードを公開する `singleton` です。各コードに対応する既定の `severity` および `retryable` フラグを返す `meta()` 関数も提供します。 メッセージ文字列を解析する代わりに、これらの定数と比較してください。

共有インスタンスには `.me` を介してアクセスします:

```4d
var $codes:=cs.EmbeddingStudio.ProcessErrorCode.me
If ($error.code=$codes.SAVE_FAILED)
	// …
End if
```

## コード {#codes}

| 定数                      | 値   | 既定の severity | リトライ可否 | 発生条件                                                    |
| ----------------------- | --- | ------------ | ------ | ------------------------------------------------------- |
| `NULL_INPUT`            | 100 | error        | ×      | 必須のエンティティ、セレクション、またはデフィニションが `Null` でした。                |
| `INVALID_DEFINITION`    | 101 | error        | ×      | 値が使用可能な [Definition](Definition.md) インスタンスではありません。      |
| `VALIDATION_FAILED`     | 102 | error        | ×      | `Definition.validate()` が問題を報告しました。                      |
| `MODEL_UNAVAILABLE`     | 200 | fatal        | ◯      | 致命的な API エラーにより、実行の残りの間モデルが使用できなくなりました。                 |
| `MODEL_SKIPPED`         | 201 | error        | ◯      | モデルがすでに致命的な失敗をしているため、デフィニションがスキップされました。                 |
| `EMBED_FAILED`          | 202 | error        | ◯      | 致命的ではないエンベディング呼び出し (単一のエンティティまたはチャンク) が失敗しました。          |
| `VECTOR_COUNT_MISMATCH` | 300 | error        | ×      | プロバイダーが、要求された数とは異なる数のベクトルを返しました。                        |
| `SAVE_FAILED`           | 400 | error        | ◯      | `entity.save()` が失敗しました (検証、ロックなど)。                     |

コードは百の位でグループ化されています: `1xx` は入力/設定、`2xx` はモデル/API、`3xx` はデータの整合性、`4xx` は永続化です。 未知のコードは `{severity: "error"; retryable: False; label: "UNKNOWN"}` として解決されます。

## 関数 {#functions}

### meta()

**meta**( $code : Integer ) : Object

コードに関連付けられた `severity` および `retryable` フラグを返します。これらは、その `code` を持つ [ProcessError](ProcessError.md) に格納される値と同じです。

| 引数      | 型       | 説明                                                      |
| ------- | ------- | ------------------------------------------------------- |
| `$code` | Integer | 上記のコード定数のいずれか。                                          |
| 戻り値     | Object  | `{severity : Text; retryable : Boolean; label : Text}`。 |

```4d
var $m:=cs.EmbeddingStudio.ProcessErrorCode.me.meta(cs.EmbeddingStudio.ProcessErrorCode.me.MODEL_UNAVAILABLE)
// $m = {severity: "fatal"; retryable: True; label: "MODEL_UNAVAILABLE"}
```

## 参照

- [ProcessError](ProcessError.md) — この一覧の `.code` を保持します。
- [ProcessResult](ProcessResult.md) — `errorsByCode()` はコードでエラーを絞り込みます。
