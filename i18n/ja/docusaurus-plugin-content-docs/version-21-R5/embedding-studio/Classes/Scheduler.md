---
id: scheduler
title: スケジューラー
---

# スケジューラー

`Scheduler` クラスは、**エンベディングの自動再計算** サービスの公開エントリーポイントです。 このクラスはバックグラウンドタスクを保持し、設定された間隔または毎日の固定時刻にエンベディングのパイプライン ([Process](Process.md) を参照) を実行します。再計算バッチが同時に実行されるのは **最大で 1 つだけ** であることを保証し、管理・監視用のインターフェースに向けて実行時のステータスを公開します。

これは **シングルトン** であり、`cs.EmbeddingStudio.Scheduler.me` を通じてアクセスします。

スケジューラーは、名前付きの 2 つのワーカーを実行します:

| ワーカー                       | 役割                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------- |
| `EmbeddingStudioScheduler` | サイクルごとに設定を再読み込みし、次回の実行を計算して、時刻が来たら実行するバックグラウンドループです。                                  |
| `EmbeddingStudio`          | 再計算バッチを 1 つ実行する実行用ワーカーです (Studio UI と共有されるため、スケジュール実行と手動実行は直列化されます)。 |

## 設定 {#configuration}

設定は `Settings/embeddings.json` の `scheduler` キーに記述します:

```json
{
  "scheduler": {
    "mode": "interval",
    "intervalHours": 3,
    "startFrom": "reference",
    "startReference": "2026-09-02T14:00:00",
    "dailyTime": "00:00"
  }
}
```

| キー               | 型       | 値 / 範囲                                 | 説明                                                                                                                                                                                  |
| ---------------- | ------- | -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `mode`           | Text    | `"never"` \| `"interval"` \| `"daily"` | スケジュールのモードです。 指定がない、または不明な値の場合は `never` となります (自動実行なし)。                                                                                                                             |
| `intervalHours`  | Integer | `1`..`24`                              | インターバルモードのみ。 範囲外の場合はデフォルトの `3` になります。                                                                                                                                              |
| `startFrom`      | Text    | `"reference"` \| `"lastExecution"`     | インターバルモードのみ。 インターバルの基準点です (後述)。 `"lastExecution"` 以外の値 (従来の `"now"` を含む) は `reference` に正規化されます。 デフォルトは `reference` です。                                                            |
| `startReference` | Text    | `"YYYY-MM-DDThh:mm:ss"`                | `startFrom = "reference"` のインターバルモードで使用します。 インターバルの起点となる固定の日時です。 指定がない場合は、スケジューラーが起動 (arm) された時点、それもなければ現在の日時が使われます。                                                           |
| `dailyTime`      | Text    | `"HH:MM"`                              | デイリーモードのみ。 再計算を実行する時刻です。 デフォルトは `"00:00"` です。                                                                                                                                       |

**インターバルの基準点 (`startFrom`)**

- `reference` — **固定レート**: インターバルは固定の `startReference` を基準とするため、実行にかかる時間にかかわらず、実行枠 (スロット) がずれることはありません。 スロットは、現在より後で最初のものになるまで `intervalHours` ずつ進められます。 `startReference` がない場合 (新規または従来の設定)、基準点はスケジューラーが起動 (`start()`) された時点、それもなければ現在の日時になります。
- `lastExecution` — **固定ディレイ**: インターバルは、最後に完了した再計算を基準とします。 前回の実行からの経過時間がすでにインターバルを超えている場合 (たとえば再起動後)、実行はただちにトリガーされます。 それ以前の実行がない場合も、ただちに実行されます。

有効な設定は **ループのサイクルごと** にファイルから読み込まれるため、変更はスケジューラーを再起動しなくても反映されます。

## スケジューラーの開始 {#starting-the-scheduler}

`mode` を設定するだけでは **不十分** です。スケジューラーが開始されるまで、何も実行されません。 開始する方法は 2 つあり、どちらが適用されるかは、ホストデータベースの 1 つのオプションによって決まります。

### 1. 自動 — ホストデータベースに開始させる

ホストデータベースで **設定 > セキュリティ** を開き、**"コンポーネントの On Host Database Event メソッドを実行"** (英語版: "Execute 'On Host Database Event' method of the components") にチェックを入れます (セキュリティ上の理由から、デフォルトでは *チェックされていません*)。

このオプションを有効にすると、4D Embedding Studio はホストデータベースの開始時にスケジューラーを自動で開始し、ホストデータベースの終了時に停止します。 ほかに記述するコードはありません。

このオプションが有効かどうかを確認するには、[`autoStart()`](#autostart) を使用します:

```4d
If (Not(cs.EmbeddingStudio.Scheduler.me.autoStart()))
	// the option is off — I must start the scheduler myself
	cs.EmbeddingStudio.Scheduler.me.start()
End if
```

### 2. 手動 — 自分のコードから開始する

オプションをオフのままにする場合、スケジューラーが自動で開始されることはありません。 都合のよい場所 (通常はホストの `On Startup` または `On Server Startup` データベースメソッド) から [`start()`](#start) を呼び出し、データベースの終了時 (`On Exit` / `On Server Shutdown`) に [`stop()`](#stop) を呼び出してください:

```4d
// Host "On Server Startup"
cs.EmbeddingStudio.Scheduler.me.start()

// Host "On Server Shutdown"
cs.EmbeddingStudio.Scheduler.me.stop()
```

:::note 注記

クライアント/サーバー環境では、スケジューラーは `On Startup` ではなく `On Server Startup` から起動してください。 `On Startup` はすべてのリモートクライアントで実行され、スケジューラーの状態はマシンごとに保持されるため、各クライアントが独自のループを起動して独自のバッチを実行してしまいます。 (シングルユーザー環境などで) [`start()`](#start) を `On Startup` から呼び出す場合は、`If (Application type#4D Remote mode)` でガードしてください。

:::

`start()` は冪等であるため、複数の場所から呼び出しても問題ありません。

### 実際に動作していることの確認 {#checking-that-it-really-runs}

[`isStarted()`](#isstarted) は、バックグラウンドループが現時点で動作しているかどうかを返します。つまり、"スケジュールが実際に監視されているか" という問いへの答えです:

```4d
var $s:=cs.EmbeddingStudio.Scheduler.me.status()
If ($s.enabled && Not($s.started))
	ALERT("A schedule is configured but the scheduler is not started.")
End if
```

## 関数

### start()

**start**() : Boolean

スケジューラーを起動 (arm) し、バックグラウンドループのワーカーがまだ実行されていない場合は開始します。 冪等です — すでに起動済みの状態で再度呼び出すと、"現在から開始" の基準点が更新されるだけです。

| 戻り値    | 型       | 説明             |
| ------ | ------- | -------------- |
| result | Boolean | 常に `True` です。 |

```4d
cs.EmbeddingStudio.Scheduler.me.start()
```

### stop()

**stop**()

スケジューラーを停止 (disarm) し、バックグラウンドループのワーカーを停止します。 実行中の再計算バッチは中断 **されず**、そのまま正常に完了します (早期に停止したい場合は [`cancel()`](#cancel) を使用します)。

```4d
cs.EmbeddingStudio.Scheduler.me.stop()
```

### cancel()

**cancel**()

現在実行中のバッチに対して、**協調的** なキャンセルを要求します。 実行中のバッチが強制終了されることはなく、2 つのチャンクの間で正常に停止します。 実行中のバッチがない場合は何も起こりません。

```4d
cs.EmbeddingStudio.Scheduler.me.cancel()
```

### force()

**force**() : Object

スケジュールにかかわらず、再計算を **今すぐ** 強制的に実行します。 単一バッチのルールは守られます。すでにバッチが実行中の場合、強制トリガーはスキップされます (ログにも記録されます)。 ノンブロッキングで、実行は実行用ワーカー上で行われます。

| 戻り値    | 型      | 説明                                |
| ------ | ------ | --------------------------------- |
| result | Object | 現在の [ステータス](#status) オブジェクトです。 |

```4d
var $status:=cs.EmbeddingStudio.Scheduler.me.force()
```

### status()

**status**() : Object

現在のスケジューラーのステータスを返します。引数は不要で、管理・監視用の表示に適しています。

| 戻り値    | 型      | 説明                                      |
| ------ | ------ | --------------------------------------- |
| result | Object | [ステータスオブジェクト](#status-object) を参照してください。 |

```4d
var $s:=cs.EmbeddingStudio.Scheduler.me.status()
If ($s.running)
	ALERT("A recalculation is running since "+$s.batchStart)
End if
```

#### ステータスオブジェクト {#status-object}

| キー                     | 型            | 説明                                                                                                            |
| ---------------------- | ------------ | ------------------------------------------------------------------------------------------------------------- |
| `enabled`              | Boolean      | `mode = "never"` の場合は `False` です。                                                                              |
| `mode`                 | Text         | 有効なモードです (`never` \| `interval` \| `daily`)。                                                                  |
| `armed`                | Boolean      | バックグラウンドループが起動 (arm) されている場合 (`start()` の後から `stop()` まで) は `True` です。                                        |
| `running`              | Boolean      | 再計算バッチの実行中は `True` です。                                                                                        |
| `batchStart`           | Text \| Null | 実行中のバッチの開始時刻を示す ISO タイムスタンプです (アイドル時は `Null`)。                                                                |
| `lastExecution`        | Text \| Null | 最後に完了した実行の ISO タイムスタンプです (まだ実行がない場合は `Null`)。 再起動後は保存された履歴から復元されるため、メモリ内の状態が失われても保持されます。                        |
| `lastRunBeforeRestart` | Boolean      | `lastExecution` が、現在のセッションでの実行ではなく、再起動後に履歴から復元されたものである場合は `True` です。                                           |
| `nextRun`              | Text \| Null | 次回のスケジュール実行を示す ISO タイムスタンプです (`never` モードでは `Null`)。                                                          |
| `lastResult`           | Text \| Null | 直近のトリガーの結果です: `started` \| `skipped` \| `completed` \| `failed`。                                             |
| `error`                | Text \| Null | 直近の実行が失敗した場合のエラーの概要です (管理画面に表示しても安全な内容)。それ以外は `Null` です。                                                      |
| `started`              | Boolean      | バックグラウンドループが実際に動作している場合は `True` です ([`isStarted()`](#isstarted) を参照)。                                        |
| `autoStart`            | Boolean      | ホストデータベースがスケジューラーを自動で開始する場合は `True` です ([`autoStart()`](#autostart) を参照)。                                      |

### isStarted()

**isStarted**() : Boolean

スケジューラーが **実質的に動作している** かどうか、つまりバックグラウンドループがまさに現時点で動作しているかどうかを返します。 [ステータス](#status-object) の `armed` フラグとは異なり、実際の状態を反映します。ループが一度も開始されていない、または強制終了された場合、結果は `False` になります。

| 戻り値    | 型       | 説明                              |
| ------ | ------- | ------------------------------- |
| result | Boolean | バックグラウンドループが動作している場合は `True` です。 |

```4d
If (Not(cs.EmbeddingStudio.Scheduler.me.isStarted()))
	cs.EmbeddingStudio.Scheduler.me.start()
End if
```

### autoStart()

**autoStart**() : Boolean

ホストデータベースが 4D Embedding Studio の自己起動を許可しているかどうか、つまりホストの **設定 > セキュリティ** で **"コンポーネントの On Host Database Event メソッドを実行"** (英語版: "Execute 'On Host Database Event' method of the components") オプションがチェックされているかどうかを返します ([スケジューラーの開始](#starting-the-scheduler) を参照)。

- `True` — スケジューラーはホストデータベースとともに開始・停止します。 呼び出す必要のあるものはありません。
- `False` — 自動的に開始されるものはありません。コードから [`start()`](#start) と [`stop()`](#stop) を呼び出す必要があります。

この結果は、ホストのストラクチャー設定から読み取られます。 読み取れない場合、結果は `False` になります — 開始済みのスケジューラーを再度開始しても問題ないため、これが安全な答えです。

| 戻り値    | 型       | 説明                                 |
| ------ | ------- | ---------------------------------- |
| result | Boolean | ホストがスケジューラーを自動で開始する場合は `True` です。 |

```4d
var $auto:=cs.EmbeddingStudio.Scheduler.me.autoStart()
```

### config()

**config**() : Object

デフォルト値を適用した、有効なスケジューラーの設定を返します (`embeddings.json` から解決されたもの)。

| 戻り値    | 型      | 説明                                                                                          |
| ------ | ------ | ------------------------------------------------------------------------------------------- |
| result | Object | `{mode; intervalHours; startFrom; startReference; dailyTime}` ([設定](#configuration) を参照)。 |

```4d
var $cfg:=cs.EmbeddingStudio.Scheduler.me.config()
```

### saveConfig()

**saveConfig**( *cfg* : Object ) : Object

スケジューラーの設定を検証・正規化し、`embeddings.json` の `scheduler` キーに **保存** したうえで、正規化された値を返します。 これは、スケジューラー設定ウィンドウに相当するプログラムからの手段であり、GUI を使わずにコードだけでスケジュールを変更できます。 書き込まれるのは `scheduler` キーのみで、設定ファイルのほかのキーは保持されます。

設定は **サーバー上で** 書き込まれます。4D Server / 4D リモートの構成では、ファイルは常にサーバーマシン上で編集されるため、リモートクライアントからでも安全にこのメソッドを呼び出せます。 ループはサイクルごとに設定を再読み込みするため、新しいスケジュールはスケジューラーを再起動しなくても反映されます。

| 引数  | 型      | 説明                                                                                                                                         |
| --- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| cfg | Object | 未加工の設定 `{mode; intervalHours; startFrom; startReference; dailyTime}` ([設定](#configuration) を参照)。 指定がない値や範囲外の値には、デフォルト値が適用されます。 |

| 戻り値    | 型      | 説明                  |
| ------ | ------ | ------------------- |
| result | Object | 保存された、正規化後の設定です。 |

```4d
// Switch to a 6-hour interval counting from the last execution
cs.EmbeddingStudio.Scheduler.me.saveConfig({mode: "interval"; intervalHours: 6; startFrom: "lastExecution"})

// Switch to a daily run at 02:30
cs.EmbeddingStudio.Scheduler.me.saveConfig({mode: "daily"; dailyTime: "02:30"})

// Disable the automatic schedule
cs.EmbeddingStudio.Scheduler.me.saveConfig({mode: "never"})
```

### nextRun()

**nextRun**() : Object

現在の設定と状態から、次回のスケジュール実行を計算します。

| 戻り値    | 型              | 説明                                                                                     |
| ------ | -------------- | -------------------------------------------------------------------------------------- |
| result | Object \| Null | `{date : Date; time : Time; timestamp : Text; immediate : Boolean}`。`never` モードの場合は `Null`。 |

```4d
var $next:=cs.EmbeddingStudio.Scheduler.me.nextRun()
```

### reload()

**reload**() : Object

何もしない補助関数です。設定はループのサイクルごとに自動で再読み込みされるため、この関数は単に現在の [ステータス](#status) を返します。 "設定を変更したので、最新のステータスがほしい" という明示的な呼び出しを行いたい場合のために用意されています。

| 戻り値    | 型      | 説明                                |
| ------ | ------ | --------------------------------- |
| result | Object | 現在の [ステータス](#status) オブジェクトです。 |

## 並行処理とログ {#concurrency--logging}

- **単一バッチ** — 再計算バッチが同時に実行されるのは、常に最大 1 つです。 バッチの実行中に発生したトリガー (スケジュール実行または強制実行) は、キューに入れられず **スキップ** されます。
- **スキップの追跡** — スキップされたトリガーは、タイムスタンプとともに実行履歴 (`Logs/embeddingHistory.json`) に記録されます。
- **協調的キャンセル** — `cancel()` は、実行中のバッチをチャンクの間で正常に停止します。強制終了されることはありません。
- **履歴** — 各実行について、開始/終了のタイムスタンプ、ステータス、トークン使用量、および計算された次回実行日が `Logs/embeddingHistory.json` に記録されます (実行ごとの詳細については [ProcessResult](ProcessResult.md) を参照してください)。

### 実行履歴ファイル {#execution-history-file}

`Logs/embeddingHistory.json` は、パイプライン自身によって (スケジュール実行・手動実行を問わず、`process()` の完全な実行ごとに) 書き込まれます。同時実行されるプロセスが書き込みを混在させないよう、セマフォで保護されています。 トップレベルには **現在の** 実行が、`previous` にはその 1 つ前の実行が保持され、`definitions` 以下には定義ごとに同じ組が保持されます。

```json
{
  "startTime": "2026-09-01T14:03:00",
  "endTime": "2026-09-01T14:03:00",
  "status": "completed",
  "trigger": "completed",
  "error": null,
  "nextComputeDate": "2026-09-02T14:03:00",
  "promptTokens": 0,
  "totalTokens": 0,
  "cumulativePromptTokens": 37802,
  "cumulativeTotalTokens": 37802,
  "previous": { "startTime": "…", "endTime": "…", "status": "completed", "error": null,
                "nextComputeDate": "…", "promptTokens": 12764, "totalTokens": 12764,
                "cumulativePromptTokens": 37802, "cumulativeTotalTokens": 37802 },
  "skipped": ["2026-09-01T12:00:00"],
  "definitions": {
    "Students.student_vector_1": {
      "startTime": "…", "endTime": "…", "status": "completed", "error": null,
      "promptTokens": 1054, "totalTokens": 1054,
      "cumulativePromptTokens": 4210, "cumulativeTotalTokens": 4210,
      "previous": { "…": "…" }
    }
  }
}
```

| キー                                                 | 型            | 説明                                                                                                                            |
| -------------------------------------------------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| `startTime` / `endTime`                            | Text \| Null | 実行の ISO タイムスタンプです (スケジューラーのローカル時刻基準)。 実行中は `endTime` が `null` になります。                                                          |
| `status`                                           | Text         | `running` \| `completed` \| `failed`                                                                                          |
| `trigger`                                          | Text         | ファイルを最後に更新したイベントです: `started` \| `skipped` \| `completed` \| `failed`。                                                      |
| `error`                                            | Text \| Null | 実行中のエラーの概要、または `null` です。 API キーが含まれることはありません。                                                                               |
| `nextComputeDate`                                  | Text \| Null | 実行の終了時に計算された次回のスケジュール実行です ([Process](Process.md) の `nextComputeDate` オプション)。                                                  |
| `promptTokens` / `totalTokens`                     | Integer      | この実行のみの使用量です。                                                                                                                 |
| `cumulativePromptTokens` / `cumulativeTotalTokens` | Integer      | 記録されたすべての実行にわたる累計です。                                                                                                          |
| `previous`                                         | Object       | 直前の実行のスナップショットです — キーは同じですが、`trigger`、`skipped`、`definitions` は含まれません。 保持されるのは 1 世代のみです。                                    |
| `skipped`                                          | Collection   | バッチがすでに実行中だったためにスキップされたトリガーの ISO タイムスタンプです。 **直近 50 件** までに制限されます。                                                             |
| `definitions`                                      | Object       | 定義ごとに 1 つのエントリーがあり、キーは `"<dataclassName>.<vectorName>"` です。それぞれに独自の `startTime`、`endTime`、`status` (`completed` \| `failed` \| `skipped`)、`error`、トークンカウンター、`previous` が含まれます。 |

[`status()`](#status) は、このファイルから `startTime`、`endTime`、`status`、`trigger`、`error`、`nextComputeDate` を読み戻します。これにより、サーバーの再起動後も `lastExecution` が保持されます。

## ライフサイクル {#lifecycle}

| ホストの設定                                                                           | 動作                                      | 必要な対応                                                    |
| -------------------------------------------------------------------------------- | --------------------------------------- | -------------------------------------------------------- |
| **"コンポーネントの On Host Database Event メソッドを実行"** (英語版: "Execute 'On Host Database Event' method of the components") にチェックあり | ホストデータベースの開始時にスケジューラーが開始され、終了時に停止します。   | 不要です。                                                    |
| オプションのチェックなし (デフォルト)                                                             | スケジューラーが自動で開始されることはありません。               | 起動時に [`start()`](#start)、終了時に [`stop()`](#stop) を呼び出します。 |

どちらの場合に該当するかは [`autoStart()`](#autostart) で、ループが現在動作しているかどうかは [`isStarted()`](#isstarted) で確認できます。 スケジューラーを停止しても、実行中のバッチが中断されることはなく、そのまま正常に完了します。

## 例題

```4d
// --- Start at server startup, unless the host does it for us ---
If (Not(cs.EmbeddingStudio.Scheduler.me.autoStart()))
	cs.EmbeddingStudio.Scheduler.me.start()
End if

// --- Admin panel: force a recalculation and read status ---
var $status:=cs.EmbeddingStudio.Scheduler.me.force()

// --- Monitoring: display last / next run and current state ---
$status:=cs.EmbeddingStudio.Scheduler.me.status()
var $info:="Mode: "+$status.mode\
	+" — Last: "+String($status.lastExecution)\
	+" — Next: "+String($status.nextRun)\
	+" — "+($status.running ? "running" : String($status.lastResult))

// --- Cancel a long-running batch ---
cs.EmbeddingStudio.Scheduler.me.cancel()

// --- Disable automatic runs ---
cs.EmbeddingStudio.Scheduler.me.stop()
```
