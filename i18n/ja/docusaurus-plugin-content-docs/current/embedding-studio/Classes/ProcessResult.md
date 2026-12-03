---
id: processresult
title: ProcessResult
---

# ProcessResult

`ProcessResult` クラスは、[Process](Process.md) のすべてのバッチエントリポイント (`process`、`processEntity`、`processEntitySelection`) の戻り値です。 このクラスには、統計情報、エラーごとの内訳、および実時間での経過時間が蓄積されます。

オーケストレーターは、公開されているバッチ API から例外をスローすることはありません。失敗はここに記録され、ジョブは続行されます。 記録された失敗をどう扱うかは、呼び出し側が決定します。

## プロパティ

| プロパティ名                 | 型          | 説明                                                                                    |
| ---------------------- | ---------- | ------------------------------------------------------------------------------------- |
| `definitionsProcessed` | Integer    | 処理された [Definition](Definition.md) エントリの数。                                             |
| `entitiesConsidered`   | Integer    | 「再計算が必要」フィルターを通過したエンティティの数。                                                           |
| `entitiesUpdated`      | Integer    | ベクトルが正常に書き込まれ、保存されたエンティティの数。                                                          |
| `entitiesSkipped`      | Integer    | 処理できなかったエンティティの数。個々のエンベディングまたは保存エラー、あるいはチャンク全体の API 失敗によるものです (これらのエンティティは変更されず、次回の実行に持ち越されます)。 |
| `apiCalls`             | Integer    | 実行されたエンベディング API の呼び出し回数。                                                             |
| `promptTokens`         | Integer    | この実行中のすべての API 呼び出しで消費されたプロンプトトークンの合計。                                                |
| `totalTokens`          | Integer    | この実行中のすべての API 呼び出しで消費されたトークンの合計。                                                     |
| `duration`             | Integer    | ジョブの合計経過時間 (ミリ秒単位)。                                                                   |
| `errors`               | Collection | 実行中に記録された [ProcessError](ProcessError.md) エントリのリスト。                                  |

### 計算プロパティ

| プロパティ      | 型       | 説明                                                                         |
| ---------- | ------- | -------------------------------------------------------------------------- |
| `success`  | Boolean | `"error"` または `"fatal"` のエントリが記録されなかった場合に `True`。 `"warning"` のエントリは実行を失敗とはみなしません。 |
| `hasFatal` | Boolean | `"fatal"` のエントリが少なくとも 1 件記録された場合に `True` (例: モデルが利用できなくなった場合)。            |

### エラーエントリ

`errors` の各項目は、`scope`、`severity`、`code`、`ref`、`message`、`retryable` を持つ [ProcessError](ProcessError.md) です。 各フィールドの意味については [ProcessError](ProcessError.md) を、`code` の一覧については [ProcessErrorCode](ProcessErrorCode.md) を参照してください。

## 関数

### errorsByScope()

**errorsByScope**( $scope : Text ) : Collection

`scope` (`"pipeline"`、`"definition"`、`"chunk"`、`"entity"`) で絞り込んだエラーを返します。

### errorsByCode()

**errorsByCode**( $code : Integer ) : Collection

機械可読なコードで絞り込んだエラーを返します。[ProcessErrorCode](ProcessErrorCode.md) を参照してください。

### retryableErrors()

**retryableErrors**() : Collection

`retryable` フラグが設定されたエラー (操作を再実行すれば成功する可能性があるもの) を返します。

### toObject()

**toObject**() : Object

ログ出力や JSON シリアライズに適したプレーンオブジェクトを返します。

| 引数  | 型      | 説明                           |
| --- | ------ | ---------------------------- |
| 戻り値 | Object | レポートの JSON 形式のスナップショット。      |

```4d
var $r:=$p.process()
LOG EVENT(Into 4D log file; JSON Stringify($r.toObject()))
```

## 例題

```4d
var $r:=$p.processEntitySelection(ds.Students.all(); $def)

If ($r.success)
	ALERT("Updated "+String($r.entitiesUpdated)+" students in "+String($r.duration)+" ms")
Else
	var $err : Object
	For each ($err; $r.errors)
		ALERT("[" + $err.scope + "] " + String($err.ref) + " — " + $err.message)
	End for each
End if
```

## 参照

- [Process](Process.md)
- [ProcessError](ProcessError.md) — `errors` の各エントリの型付き構造。
- [ProcessErrorCode](ProcessErrorCode.md) — `code` の一覧。
