# sovity EDC CE hands-on

sovity EDC CE 16.8.1で、ProviderからConsumerへJSONを1件交換するローカルデモです。公開・カタログ取得・契約・転送はsovity UIで操作し、受信内容は同梱サーバーの画面で確認します。

詳細についてはNTT DATA TECH内該当記事をご覧ください。

## 参考元と本リポジトリの実装範囲

本リポジトリは、sovity EDC CE v16.8.1 の公式ローカルデモをベースに、データ交換の流れを体験するためのハンズオン環境として再構成したものです。sovityの公式リポジトリではありません。

### 参考元

- [sovity/edc-ce（v16.8.1）](https://github.com/sovity/edc-ce/tree/v16.8.1)
- [公式ローカルデモ（local-demo-ce）](https://github.com/sovity/edc-ce/tree/v16.8.1/docs/deployment-guide/goals/local-demo-ce)

### 既存ソフトウェア・設定の利用範囲

EDC ConnectorおよびEDC UIには、sovityが提供するコンテナイメージ（v16.8.1）を使用しています。これらのソフトウェア自体への改変は行っていません。また、CaddyおよびPostgreSQLのコンテナイメージを利用しています。

| ファイル | 参考元・利用方法 |
| --- | --- |
| `compose.yaml` | [公式Docker Compose設定](https://github.com/sovity/edc-ce/blob/v16.8.1/docs/deployment-guide/goals/local-demo-ce/docker-compose.yaml)を改変 |
| `caddyfiles/Caddyfile.cp-with-integrated-dp` | [公式Caddy設定](https://github.com/sovity/edc-ce/blob/v16.8.1/docs/deployment-guide/goals/local-demo-ce/caddyfiles/Caddyfile.cp-with-integrated-dp)を変更せず利用 |

### 本リポジトリでの主な変更・追加内容

- Docker Compose構成の変更（`compose.yaml`）
  - ホスト側の公開ポートをlocalhostに限定
  - デバッグ用・DB接続用ポートの公開およびリモートデバッグ設定を削除
  - コンテナイメージのダイジェストを固定し、ログ出力設定を変更
  - データ提供・受信サーバーを追加
- ハンズオン用の追加実装
  - `provider-data-server/`：サンプルJSONの提供と、データ内容・SHA-256ハッシュ値の確認画面
  - `consumer-data-server/`：受信データの保存と、データ内容・SHA-256ハッシュ値の確認画面
  - `run/check-data-servers.sh`：データサーバー間の直接HTTP通信による動作確認スクリプト（EDC経由の転送確認とは別）

本環境はローカルでの学習を目的としており、本番環境向けの構成ではありません。

### ライセンス

sovity EDC CEは、別途指定されている部分を除き、Elastic License 2.0（ELv2）で提供されています。一部のライブラリにはApache License 2.0が適用されます。

sovity由来の設定ファイルには元のライセンスが適用されます。関連するライセンスおよび著作権表示は [`licenses/`](licenses/) を参照してください。

本リポジトリの独自実装（`provider-data-server/`、`consumer-data-server/`、`run/check-data-servers.sh`）は [MIT License](licenses/MIT-LICENSE) の下で提供します。sovity由来の設定ファイルや第三者のソフトウェアにはMIT Licenseを適用せず、それぞれの元のライセンスを維持します。
