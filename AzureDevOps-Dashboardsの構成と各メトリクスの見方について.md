[[_TOC_]]

# 0. 前提
各Workitem(PBIやTask、Bug 等)が作成されており、正確に運用されていること。

# 1. Dashboardの構成方法/Backlogへのタスク進捗率表示の構成方法
はじめに、`AzudeDevOps>Project>Dashboards`をクリックし、＋New dashboardsをクリックすることでダッシュボードの土台を構成し、右側のAdd Widgetより、それぞれのWidgetを選択し構成することでフレキシブルに自分の参照したい情報を表示することができる。

■構成前

![image.png](/.attachments/image-73c3e97d-1a30-46a7-a275-ed440226ab0c.png)

■構成後

![image.png](/.attachments/image-2aa8f098-f3db-4b9d-975e-fbbcd7ae7b8b.png)

## 1.1 Lead Time
`作業項目が登録されてからDoneになるまでの時間を計測`

①対象のWidgetをAdd

![image.png](/.attachments/image-cead0f6f-ef3b-48de-a869-602da41b8af7.png)

②設定変更

![image.png](/.attachments/image-827ac329-96ba-469d-9eb0-8f68f8c210fd.png)

- Title:任意の文字列
- Width/Height:当該Widgetを配置するサイズ
- Team:トラッキング対象のTeam
- Work items:Backlog
- Swimlane:All
- Field criteria:N/A
- Time period:Rolling period(days) 30

## 1.2 Cycle Time
`実際に作業が着手されてからDoneになる時間を計測`

①対象のWidgetをAdd

![image.png](/.attachments/image-5f136763-85ae-4d21-b8db-d9aa8c147e0f.png)

②設定変更

![image.png](/.attachments/image-15879ee0-aa08-4187-af07-a2b2582fd900.png)

- Title:任意の文字列
- Width/Height:当該Widgetを配置するサイズ
- Team:トラッキング対象のTeam
- Work items:Backlog
- Swimlane:All
- Field criteria:N/A
- Time period:Rolling period(days) 30

## 1.3 Cumulative Flow Diagram(CFD: 累積ワークフロー図)
`開発プロセスの流れの中でボトルネックや滞りが発生している場所を特定`

①対象のWidgetをAdd

![image.png](/.attachments/image-c6eb90e8-db15-4b36-9180-0ba2752dae4d.png)

②設定変更

![image.png](/.attachments/image-190127f8-f58a-42c7-b11c-0b8d303a3e7f.png)

- Title:任意の文字列
- Width/Height:当該Widgetを配置するサイズ
- Team:トラッキング対象のTeam
- Backlog:Backlog items
- Swimlane:All
- Column:
  - ☑Done
  - ☑Commited
  - ☑Approved
- Time period:Rolling period(days) 30

**※トラッキングできるStateはデフォルト(New、Approved、Commited、Done)のみ**

## 1.4 burndown
`残りの作業量と経過した時間の関係を表し、チームが 現在のスプリントの計画を完了するために順調に進んでいるかどうかの判断材料として利用`

①対象のWidgetをAdd

![image.png](/.attachments/image-dfe58bc2-b800-4b16-8413-dc90f2125f75.png)

②設定変更

![image.png](/.attachments/image-79d10cb4-42e3-46dc-a467-5fe0d679cda3.png)

- Title:Burndownを指定
- Width/Height:当該Widgetを配置するサイズを指定
- Teams:Teamを指定
- Work items:Backlog itemsを指定
- Field criteria:N/A
- Burndown on:Count of work items を指定
- Time period: Start dateを指定
- Plot burndown by:Iterationを指定
- Select iterations:トラック対象のIterationを指定
- Advanced features
  - ☑Show burndown
  - ☑Show total scope
  - ☑Show completed work
  - ☑Plot remaining work using work item type color

## 1.5 Velocity
`チームがそのSprintでどれだけの作業量をこなせたかを表す(Sprintで完了したPBIのEffortの合計値を表す)、今後取り組む予定のPBIの着手可能時期の予測などに利用する`

①対象のWidgetをAdd

![image.png](/.attachments/image-e976a870-a99f-4a77-9443-4f53126339ff.png)

②設定変更

![image.png](/.attachments/image-2e3945f1-38e0-4072-89d4-72401cc59e8e.png)

- Title:任意の文字列
- Size:当該Widgetを配置するサイズ
- Team:Team
- Work items:Backlog
- Velocitu:Sum of Effort
- Number of Iterations:6
- Advanced features:
  - ☑Display planed work for iterations
  - ☑Highlight work completed late

## 1.6 Build History
`Pipelinesの実行状況を可視化`

①対象のWidgetをAdd

![image.png](/.attachments/image-015ebe6b-9a68-47ba-b312-d9a647deaa2b.png)

②設定変更

![image.png](/.attachments/image-3435bab6-f8ba-4de1-bf30-1f261cd0e1d3.png)

- Title:パイプラインの名称
- Pipeline:トラック対象のパイプライン
- Branch:main

## 1.7 Pull Requests
`未消化分のPRを一括で確認`

①対象のWidgetをAdd

![image.png](/.attachments/image-4dd5f589-6e38-46a2-bd5f-beda0ca22925.png)

②設定変更

![image.png](/.attachments/image-b8da6235-ed57-44ec-b48f-f5615e3f582c.png)

- Title:任意の名称
- Width/Height:当該Widgetを配置するサイズ
- Team:Team
- Repository:トラック対象のリポジトリ
- Default View:Assigned to me

## 1.8 Query Results
`バグ一覧等を表示し状況を確認する、担当者ごとに属人化、スタックしているか把握する。`

①対象のWidgetをAdd

![image.png](/.attachments/image-40ca18f7-5a1a-49fb-a6c4-22499cd78d2d.png)

②設定変更

![image.png](/.attachments/image-0e53fe9e-1904-4ec4-8d0f-f3bf7f356e7a.png)

- Title:任意の名称
- Width/Height:当該Widgetを配置するサイズ
- Query:対象のクエリ(※)
- Selected columms:対象のフィールド

**※Boards>Queriesで予めShare Queryを作成する必要があります。**

## 1.9 Markdown
`リリースノートを表示`

①対象のWidgetをAdd

![image.png](/.attachments/image-46c84c10-6909-4c99-a1e9-3cc6af70060f.png)

②設定変更

![image.png](/.attachments/image-21019613-5e94-4865-b3d0-913fd36820f5.png)

- Width/Height:当該Widgetを配置するサイズ
- Select a markdown file
  - Repository:対象のRepos
  - Branch:main
  - Path:対象のMDファイル

## 1.10 Progress by Tasks
Boards>Backlogs の Column Optionsで、Add a rollup column より Progress by Tasksを追加する
![image.png](/.attachments/image-c13c05b3-1982-444d-b884-126dcd58bad1.png)

# 2. 各メトリクスの見方

SOMPO-Sandoxで構成したダッシュボードの各ウィジェットに表示されるメトリクスの見方を記載しています。

![image.png](/.attachments/image-2aa8f098-f3db-4b9d-975e-fbbcd7ae7b8b.png)

## 2.1 LeadTimeとCycle Time

![image.png](/.attachments/image-77b07eb5-d6f0-4f94-9e86-d63ee64cdf79.png)

この2つはDevOpsやアジャイルの文脈で開発の生産性を測る代表的な2つのメトリクスです。
**Lead Timeは作業項目が登録されてからDoneになるまでの時間**を、**Cycle Timeは実際に作業が着手されてからDoneになるまでの時間**を表します。

- 左上の**28 Days on average**という数字は、完了までに平均何日掛かったかを示しています。
- 灰色のゾーンは、リードタイム/サイクルタイムの過去30日間での平均値の変動を表しています
- 青のプロットは、個々のPBIが完了したポイントを表しており、点がラインより上にある場合は平均より長いリードタイムを意味し、下にある場合は平均より短いリードタイムを意味します。
- 大きいプロットは、複数のPBIが完了したことを示します。各プロットをhoverすると、そこで完了したPBIのタイトルが表示されます。

![image.png](/.attachments/image-92b777ab-f0ce-464a-89d6-1d9a6c80ca4b.png)


異常に長いリードタイムやサイクルタイムを観察することで、プロセスのどこに問題があるのか、どこがボトルネックになっているのかを迅速に識別できます。
これにより、早期に介入し、プロジェクトの遅延を防ぐことができます。
また、リードタイムとサイクルタイムのデータを基に、将来のプロジェクトやタスクの所要時間をより正確に予測することができるようになります。
これはリソース計画、スケジューリング、クライアントへの納期のコミュニケーションにおいて非常に有用なデータになります。

公式のドキュメントは以下

https://learn.microsoft.com/ja-jp/azure/devops/report/dashboards/cycle-time-and-lead-time?view=azure-devops

## 2.2 Cumulative Flow Diagram (CFD: 累積ワークフロー図)
![image.png](/.attachments/image-9d5885fa-f9ec-4ab9-8f9f-30df6199190a.png)

- 縦軸（Y軸）： 累積された作業項目数
- 横軸（X軸）： 時間の経過（通常は日付）

各色分けされたゾーンは、ワークフローの各state（例：To Do, In Progress、Done）を表します。ゾーンの幅は、その段階にある作業項目の量を示します。幅が広いほど多くの項目がその状態にあります。

- このゾーンが均等に平行であればあるほど、作業項目は一定の時間を掛けて順調に次のstateに移っているため、作業フローは安定しています。
- 特定のStateのゾーンが突然広がっている場合は、その段階で作業が滞留していることを示し、ボトルネックが存在する可能性があります。

CFDをダッシュボードに構成することで、開発プロセスの流れの中でボトルネックや滞りが発生している場所を特定できます。
これにより、チームは問題に素早く対応し、プロセスを改善することができます。

公式のドキュメントは以下

https://learn.microsoft.com/ja-jp/azure/devops/report/dashboards/cumulative-flow?view=azure-devops#configure-built-in-cfd

## 2.3 Burndown
![image.png](/.attachments/image-6bd2c0b7-8050-48e4-9a1e-068336e9391e.png)

残りの作業量と経過した時間の関係を表し、チームが各スプリントでの計画を完了するために順調に進んでいるかどうかを判断できます。

- 縦軸（Y軸）：残りの作業量（例えば、ストーリーポイント、タスク数、または時間）
- 横軸（X軸）：時間の経過（通常、スプリントの日数またはマイルストーンまでの時間）
- オレンジのTotal Scopeは、スプリントの開始後に追加された作業項目の数もしくは各作業項目に見積もられたEffortの合計を表します
- グレーのIdeal Trendは、作業項目の数、スプリントの日数、および稼働日数に基づいて計算された理想的な進み具合です
- 青は現在のSprintで計画されたwork itemに対して見積もられた残作業のその日時点での合計値が表示されます。

上手く進んでいる場合、スプリントでの作業を見積もるプランニングを行うスプリント開始日にBurndownの青はMaxになって、そこからスプリントで作業が進んでいくので、最終日に向かって徐々にチャートが下降していって、最終日には青の帯がゼロになります。
逆に、最終日まであと2日しかないのに全然下降してなかったり、前日からの減りが少なすぎる場合はなんらかの理由で作業が計画通りに終わっていない為、再計画が必要ですし、スプリントの途中で急激に青が上昇していたら、当初の想定外のタイミングで作業量が増えていることになるため、計画時点での見積もり誤りか割り込み作業が入った事を疑った方がよいです。

公式のドキュメントは以下

https://learn.microsoft.com/ja-jp/azure/devops/report/dashboards/configure-burndown-burnup-widgets?view=azure-devops

## 2.4 Velocity
![image.png](/.attachments/image-88313077-18a7-443a-a8e5-f0c84f774266.png)

VelocityはSprintで完了したPBIのEffortの合計を表し、チームがそのSprintでどれだけの作業量をこなせたかを表します。

※PBIのEffortは各PBIのEffortフィールドで指定できます。これは対象のPBIを完了するのに必要な労力を表しています。
![image.png](/.attachments/image-1eb7f7ad-b547-4179-9c20-93e9425b13e5.png)

- 右上の13という数字は、各スプリントのVelocityの過去6スプリントでの平均値を表しています
- Planned (計画): 各スプリントの開始時に計画された作業の量を表します（水色のバー）。
- Completed (完了): 予定期間内に完了した作業の量を表します（緑色のバー）。
- Completed Late (遅れて完了): スプリント終了後に完了した作業の量を表します（薄い緑色のバー）。
- Incomplete (未完了): スプリントの終わりまでに完了しなかった作業の量を表します（青のバー）。

これもLead Time, Cycle Timeと同様に、チームが将来のスプリントでどの程度の作業を完了できるかを予測できます。これは、プランニングとリソースの割り当てに役立ち、リアルな期待値を設定するのに役立ちます。

さらにAzure DevOpsではAzure BoardsでforecastingというVelocityに基いてBacklogのPBIが実行できるSprintを予測してくれる機能があるので、この機能のinputとしても、現実を反映したVelocityをトラッキングできることはメリットになります。


公式ドキュメントは以下

https://learn.microsoft.com/ja-jp/azure/devops/report/dashboards/team-velocity?view=azure-devops&tabs=in-context

※ForecastでのVelocityの使い方については今後リリース予定なのでその際に追記

## 2.5 Build History 
![image.png](/.attachments/image-b2cb5ab3-1702-4303-8ac0-85a73f9f0ceb.png)

パイプラインの実行履歴を表します。
- バーの高さは実行時間を表します
- 緑のバーは成功した実行履歴を表します
- 赤のバーは失敗した実行履歴を表します
- 左下の✔ Yesterdayは最新の実行日を示しています
- バーにカーソルを合わせると、ビルドの完了にかかった時間がわかります。 バーを選択して、その特定のビルドの概要を開くことができます。 

公式ドキュメントは下記です。

https://learn.microsoft.com/ja-jp/azure/devops/report/dashboards/widget-catalog?view=azure-devops#build-history-widget

## 2.6 Pull Requests
![image.png](/.attachments/image-dbecd16d-08e8-4368-8393-2e6a16923288.png)

チームによって要求されたアクティブなプルリクエスト（PR）、またはログインしたユーザーに割り当てまたは要求されたアクティブな PR を表示します。 

- 表示されているPRを選択すると、対象のPRに遷移します
- 下のView Summaryを選択すると、PR一覧画面に遷移します
- 左上のドロップダウンでトラックするリポジトリを変更できます

## 2.7 Query Results

共有クエリの結果を一覧表示します。以下は、SOMPO-Sandboxで構成している共有クエリの結果一覧です。

### 2.7.1 バグ一覧
未完了のバグを一覧で表示しています。

![image.png](/.attachments/image-e033e036-d81b-44c7-afc4-aadfccc9c68c.png)

### 2.7.2 課題一覧
未完了のIssueを一覧で表示しています。

![image.png](/.attachments/image-e855a8e9-60a8-43b7-8014-81d55a2f0796.png)

### 2.7.3 アサイン状況一覧
未完了のPBIとその配下のTaskを一覧で表示しています。stateで各作業のステータスを、Assigned Toにはそのタスクの担当者が表示されます。

![image.png](/.attachments/image-bad8ba18-584d-4ad8-9df9-f48dae2883f6.png)

いずれも、ハイライト箇所の矢印のマークを押下することによって拡大表示ができます

![image.png](/.attachments/image-48e3848f-5fb3-464a-83d9-af0bb61f4dac.png)

![image.png](/.attachments/image-eade59e6-38bc-4d7b-a678-65c8c826eb77.png)

また、右下のView Queryを押下すると、基になっている共有クエリの画面に移動し、ここでクエリの条件を変更することができます。

![image.png](/.attachments/image-f2ec991c-c41f-4d73-8900-d9c180186064.png)

![image.png](/.attachments/image-4561f5c7-0c85-4ecb-8099-b68eb14f2e33.png)


## 2.8 Markdown
Markdownエディタを挿入することができます。SOMPO-Sandboxで構成しているクエリは、SOMPO-SandboxのリポジトリでWikiに公開する用のフォルダとして作成されているAzDO_WikiMaster内のReleasNote.mdファイルを指定しており、リリースノートの内容が確認できるようになっています。

![image.png](/.attachments/image-3a6591e4-5228-47cd-a504-fadded2e5e51.png)

![image.png](/.attachments/image-b039de17-cc6d-46b6-ba97-5c9b0d893435.png)

三点リーダーからView source fileを選択すると、参照元のmarkdowngファイルに移動します。

![image.png](/.attachments/image-e8ee8300-4792-4ab5-9265-4a1533b2c171.png)

![image.png](/.attachments/image-12a533de-010f-457f-9d5e-19810e48312e.png)

このように、特定のリポジトリ内のmarkdownファイルをダッシュボードのMarkdownウィジェットで構成することにより、対象のファイルに更新が入るたびにダッシュボードで指定されたmarkdownファイルの最新の内容が常に表示されるようになります。

## 2.9 Progress by Tasks
各PBIの配下に作成されたタスクの進行状況を表します。

![image.png](/.attachments/image-de0b3dff-76aa-4a53-98aa-3a24223c0c92.png)
- 青のバーが配下に作成されたTaskが完了している量を表します
- 横のパーセンテージは作成されたタスクに対する完了率を表します（Doneになったタスクが完了として追跡されます）