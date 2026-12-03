---
id: overview
title: 4D-Embedding-Studio
---

# 4D-Embedding-Studio

## 概要

4D Embedding Studio は、AI エンベディングベクトルを 4D のデータクラスのエンティティ内で直接定義・処理・管理するためのコンポーネントです。

コードを 1 行も書かずにコンポーネントを使用できます。データクラスの属性を選択してベクトル化する文章を組み立て、使用するモデルを指定するだけです。エンティティごとに、コンポーネントがエンベディング API を呼び出し、得られた `4D.Vector` 値を保存します。エンベディングのスケジューラーを設定すると、一定の間隔で、またはオンデマンドで、データのベクトルを (再) 計算することができます。

その後、ORDA の [`query()` のベクトルによる検索機能](https://developer.4d.com/docs/API/DataClassClass#query-by-vector-similarity)を使用して、意味に基づいてデータを検索できます。

エンベディングをより細かく制御したい場合、コンポーネントは豊富な API を提供しています。この API を使用して、データのベクトル化処理の各ステップをカスタマイズしたり、スケジューラーを管理したり、高性能な RAG (*Retrieval Augmented Generation*: 検索拡張生成) 機能を 4D アプリケーションに統合したりすることができます。


## 要件

- [4D-AIKit](https://github.com/4d/4D-AIKit) (依存関係として自動的に読み込まれます)。
- 次の構成を持つ 4D プロジェクト (21 R5 以降):
  - 有効なモデルエイリアス
  - `4D.Vector` 属性 (データベースレベルではオブジェクトフィールド) を持つデータクラス


## クイックスタート

**1. テーブルにオブジェクト型のフィールドを追加し、`4D.Vector` クラスに関連付けます。**  
**2. **デザイン** メニューから **Embedding Studio...** を選択して、Embedding Studio ウィンドウを表示します。**  

![menu](../assets/en/embedding-studio/menu.png)  

**3. 一覧に表示された `4D.Vector` 属性ごとに、データクラスの属性に基づいた説明文を記述します。**  
コンテキストメニューを使用して、適切な属性を挿入できます。  
この文章が、すべてのエンティティに対してベクトル化されます。  
**4. モデルエイリアスを選択します (または新規に作成します)。**   
**5. "今すぐ実行" を選択してデータのベクトル化を開始するか、スケジューラーを設定します。**   


## ユーザーガイド

### データクラスの設定

4D Embedding Studio のインターフェースを使用するには、データストア内に `4D.Vector` クラスに関連付けられたオブジェクト属性を少なくとも 1 つ作成する必要があります。この作業はデータベースレベルで行う必要があります (エンベディングにできるのはストレージ属性のみです)。

ストラクチャーエディターで、AI を使用して検索したいエンティティのデータクラス (テーブル) にオブジェクトフィールドを追加し、["4D.Vector" をクラスとして](https://developer.4d.com/docs/Develop/structure-fields#class)入力します。

#### ダーティフラグのサポート {#dirty-flag-support}

実運用のアプリケーションでは、データが静的であることはほとんどありません。エンベディングが、変更された属性値 (例: 商品の説明) に基づいている場合、そのエンベディングは古くなり、もはや適切ではなくなる可能性があります。デフォルトでは、4D は影響を受けるエンベディングを自動的に無効化し、再計算が必要であることを示すフラグを設定します。

ダーティフラグフィールド (後述) を使用しない場合、4D は無効化されたベクトルを単に `Null` に置き換えます。そのため、次に計算されるまで、そのベクトルは検索に使用されません。このオプションは、厳密な一貫性を重視するアプリケーションに適しています。現在のデータと一致しなくなったエンベディングに頼るよりも、結果を返さない方が望ましいためです。

あるいは、`<vectorName>_dirty` (例: "myVector_dirty") という名前のブール型フィールドをストラクチャーに追加することもできます。この場合、更新が必要になると、このフィールドが `True` に設定され、関連するベクトルは再計算されるまで保持されます。アプリケーションでは、このベクトルを一時的に使用し続けるか、`dirty = False` のフィルターを使用して除外するかを選択できます。このフラグは、保存が正常に完了すると自動的にクリアされます。
この方法により、サービスの継続性が向上すると同時に、再計算待ちのベクトルを正確に特定することができます。ビジネスロジックで完全な制御が必要な場合は、自動無効化を無効にして、このライフサイクルを自分で管理することもできます。

*注記: モデルの変更など、一部の変更では、ベクトルを直ちに置き換える必要があります。* 


### エンベディングの作成

**デザイン** メニューから **Embedding Studio...** を選択すると、Embedding Studio ウィンドウが表示されます。

左側のリストには、データストア内で定義されているすべての `4D.Vector` クラス属性が表示されます。データクラスごとに、ベクトル属性をいくつでも追加できます。

ダーティフラグ列のチェックマーク (✓) は、[`<vectorName>_dirty` ブール型フィールド](#dirty-flag-support)がそのベクトルフィールドに関連付けられていることを示します。  

**注記:** データベースストラクチャーを変更した場合は、4D Embedding Studio が最新の値を一覧表示するように、4D アプリケーションを再起動する必要があります。

#### 説明文の記述

エンベディングを作成または編集するには、このリストで設定する属性を選択し、右側の "説明文" エリアにエンベディングの定義を記述します。関連付けられたメニューを使用して文章を組み立て、`{attribute_name}` 構文でデータクラスの利用可能な属性への参照を追加します。

文章は、人間が説明するのと同じように、エンティティを説明するテキストを組み立てる必要があります。そうすることで、エンベディングは属性値だけでなく意味も捉えることができます。

例えば、名前やカテゴリーなど多くの属性を持つ `Product` データクラスの場合、次のように記述できます:
"The {name} product is a {category} from the {brand} brand. Description: {description}. Key features: {features}."

![menu](../assets/en/embedding-studio/studio-interface.png)


### モデルの選択

ベクトル属性を定義したら、エンベディングの生成に使用するモデルを選択します。モデルの一覧には、[プロジェクト設定](https://developer.4d.com/docs/settings/ai#model-aliases)で定義した**モデルエイリアス**が含まれます。

モデルの選択は、エンベディングの関連性と品質を左右するため重要です。また、データクラスのデータに対するクエリのたびに、比較が同じモデルを使用して行われるよう、このモデルを指定する必要があります。 

### 保存時に自動無効化

このオプションがチェックされている場合 (デフォルト)、エンベディングの定義に使用されている属性のうち少なくとも 1 つが変更され、エンティティが正常に保存されると、そのエンベディングは自動的に無効化されます。

ただし、[4D Embedding Studio API](#api-guide) を使用して、無効化を独自の方法で処理したい場合もあります。その場合は、このオプションのチェックを外して自動の仕組みを無効にします。

### エンベディングの計算

エンベディングは、AI モデルにリクエストを送信することで計算されます。モデルはベクトル化の結果を返し、その結果がデータクラスの `4D.Vector` 属性に保存されます。4D はこの操作を自動的に処理し、必要なベクトルのみを計算することで最適化します。各ベクトルは個別に処理されます。そのため、ある要素でエラーが発生しても、他の要素の再計算は中断されません。失敗した要素は、次回の実行時に自動的に再試行されます。再計算は非同期で実行され、ユーザーを妨げることはありません。
 
これらの計算は、**オンデマンド**で実行することも、4D Embedding Studio コンポーネントのスケジューラーを使用して**一定の間隔で**実行するようスケジュールすることもできます。

**注記:** [4D Embedding Studio API](#api-guide) を使用して、データクラスまたはエンティティごとにエンベディングの計算をカスタマイズすることもできます。

#### オンデマンド

エンベディングの計算を開始するには、4D Embedding Studio ウィンドウ下部のメニューから **今すぐ実行** を選択します。データストアに計算対象のエンベディングが存在しない場合、この項目は無効になります。開始後は、いつでも **実行をキャンセル** を選択できます。

#### スケジューラー

4D Embedding Studio コンポーネントのスケジューラーを設定して、アプリケーションのニーズに合わせて計算の頻度を調整できます。

**重要:** スケジューラーの実行には 4D ワーカープロセスが必要です。テスト目的で手動で開始することもできます (スケジューラーのダイアログボックスの **今すぐ開始** ボタン) が、アプリケーションを開くたびにワーカーが利用可能な状態にするには、設定が必要です。これには、次の二つの方法があります:
- [プロジェクト設定](https://developer.4d.com/docs/settings/security#options)で **コンポーネントの "On Host Database Event" メソッドを実行** オプションを選択します。
- または、スタートアップコードに次のコードを記述します:

```4d
  //at startup
cs.EmbeddingStudio.Scheduler.me.start()
```

スケジューラーでは、2 回の計算の間隔を設定できます。ニーズに合ったタブを選択し、**保存** をクリックします。
- **なし**: スケジューラーはオフになり、実行されません。
- **一定間隔**: 指定した時刻を起点として、計算の間隔を設定します。
- **1 日 1 回**: 毎日、指定した時刻に計算が行われます。


### エンベディングを使用したクエリの作成

データストアにエンベディングを定義したら、[AI ベースの機能を使用してデータクラスを検索](https://developer.4d.com/docs/API/DataClassClass#query-by-vector-similarity)できます。エンベディングの定義とクエリ文字列で、同じモデルを使用するようにしてください。

例えば、次のような場合を考えます:

• Products データクラスに "product_vector" という名前の `4D.Vector` 属性を定義しており、次の文章を使用している: "The {name} is in the {category} category. It has these {features} features and can be used for {usage}."  
• "can be used safely outside" (屋外で安全に使用できる) 製品を検索したい。

以下のように書くことができます:

```4d
// Retrieve the model alias from the embedding definition, configured in 4D Embedding Studio
var $settings:=cs.EmbeddingStudio.Settings.new()
var $definition:=$settings.find("Products"; "product_vector")

// Compute the vector of the query with the same model
var $result:=cs.EmbeddingStudio.StudioEmbedder.new().embed("products that can be used safely outside"; $definition)
var $vector:=$result.vector

  //search with default metric (cosine)
var $products:=ds.Products.query("product_vector > :1 order by product_vector desc"; {vector : $vector})

```

ダーティフィールドを使用している場合は、再計算待ちのベクトルを除外する条件を追加するだけです:

```4d
var $products:=ds.Products.query("product_vector > :1 and product_vector_dirty = false order by product_vector desc"; {vector : $vector})
```


## API ガイド {#api-guide}

### クイックスタート

**1. ベクトルを設定します** (`Settings/embeddings.json` 内):

```json
{
  "batchSize": 50,
  "definitions": [
    {
      "dataclassName": "Students",
      "vectorName": "student_vector_1",
      "modelAlias": "text-embedding",
      "phrase": "Student {firstName} {lastName}, enrolled in {program}",
      "autoInvalidate": true
    }
  ]
}
```

**2. パイプライン全体を実行します** (すべての定義、すべてのレコード):

```4d
var $p:=cs.EmbeddingStudio.Process.new()
var $r:=$p.process()

If ($r.success)
    ALERT("Updated "+String($r.entitiesUpdated)+" entities in "+String($r.duration)+" ms")
End if
```

**3. 保存時に単一のエンティティを処理します** (例: トリガーや REST フック内):

```4d
var $p:=cs.EmbeddingStudio.Process.new()
$p.processEntity($entity)
```



### クラスリファレンス

| クラス                                             | 説明                                                                      |
| ----------------------------------------------- | ----------------------------------------------------------------------- |
| [Process](Classes/Process.md)                   | メインのオーケストレーター — すべてのバッチ操作およびエンティティ操作のエントリーポイントです。                       |
| [Scheduler](Classes/Scheduler.md)               | 自動再計算スケジューラー — バックグラウンドタスク、強制実行/キャンセル、および実行時ステータスを管理します。                 |
| [StudioEmbedder](Classes/StudioEmbedder.md)     | 保存済みの定義を使用して、オンデマンドでレンダリングとエンベディングを行います (例: 検索クエリのベクトルの作成)。何も永続化されません。 |
| [Settings](Classes/Settings.md)                 | 設定ファイル `embeddings.json` を読み込み、保存します。                                  |
| [Definition](Classes/Definition.md)             | 1 つのベクトルフィールドを記述します: データクラス、フィールド名、モデルエイリアス、および文章テンプレート。                |
| [Embedder](Classes/Embedder.md)                 | リトライ/バックオフ処理を備えた、AIKit エンベディング API の薄いラッパーです。                          |
| [EmbedderResult](Classes/EmbedderResult.md)     | API レスポンスを正規化する型付きラッパー — ベクトル、使用量メトリクス、レート制限の状態。                        |
| [ProcessResult](Classes/ProcessResult.md)       | すべてのバッチ関数が返します — 統計情報とエラーの内訳。                                           |
| [ProcessError](Classes/ProcessError.md)         | `ProcessResult.errors` 内の型付きエントリー — スコープ、重大度、コード、参照、メッセージ、再試行可否。         |
| [ProcessErrorCode](Classes/ProcessErrorCode.md) | 機械可読なエラーコードと、そのデフォルトの重大度・再試行可否を集約したシングルトンのカタログです。                       |
| [Phrase](Classes/Phrase.md)                     | エンティティの属性からテキストを組み立てるために使用される、軽量な `{variable}` テンプレートエンジンです。            |



### 参照

ブログ記事: [Vectorize your data effortlessly with 4D Embedding Studio](https://blog.4d.com/vectorize-your-data-effortlessly-with-4d-vector-studio)
