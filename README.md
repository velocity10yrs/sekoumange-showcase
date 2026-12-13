
# 施工管理プラットフォーム（SekouManage）

建設現場における業務管理（資材在庫・気象情報・進捗可視化）の効率化を目的として、設計・実装からクラウド（Alibaba Cloud ECS）への本番デプロイ、運用手順書の作成まで一貫して個人開発したWebアプリケーションです。

## 1. システム構成・使用技術（Tech Stack）

* **インフラ・クラウド環境**: Alibaba Cloud ECS (Ubuntu), Nginx (リバースプロキシ), SSH鍵認証, セキュリティグループ制御
* **バックエンド**: Java, Spring Boot, MyBatis, JWT認証, RESTful API
* **フロントエンド**: React, JavaScript (ES6+), Axios, Ant Design, ECharts, AntV L7 (地図可視化)
* **データベース**: MySQL

## 2. 主な機能（Features）

* **認証・セキュリティ管理**: JWTトークンを用いたログイン認証およびルート保護（Interceptor / AuthRoute）
* **現場データ可視化ダッシュボード**: EChartsを用いた売上・コスト・進捗率のグラフ分析
* **気象・エリア情報マップ**: AntV L7を活用したGIS地図ベースの現場気象ステータス表示
* **勤怠・資材管理**: タイムカード打刻履歴の可視化および建材価格・在庫データの検索・管理

<p align="center">
*<img src="./preview_pics/frontend_structure.png" alt="フロントエンド構造" width="45%">*
*<img src="./preview_pics/backend_structure.png" alt="バックエンド構造" width="45%">*
</p>
<p align="center">
*<img src="./preview_pics/page_0.png" alt="ログイン機能" width="30%"><img src="./preview_pics/page_00.png" alt="ログイン機能" width="30%">*
*<img src="./preview_pics/page_1.png" alt="システム画面" width="30%">*
</p>
<p align="center">
*<img src="./preview_pics/page_2.png" alt="GISデータ可視化機能" width="45%">*
*<img src="./preview_pics/page_3.png" alt="CRUD機能" width="45%">*
</p>

## 3. インフラ構築および障害対応（トラブルシューティング）の実績

本プロジェクトのクラウド本番環境構築において、以下のインフラ設計および実戦的な障害切り分けを経験しました。

1. **セキュアなクラウドサーバー初期構築**
   * Ubuntuインスタンスの選定後、パスワード認証を無効化し**SSHキーペア（.pem）によるリモート接続**を確立。
   * セキュリティグループ（ファイアウォール）にて必要な通信ポートのみを最小権限で開放。
2. **リバースプロキシおよびOS環境差異による障害の切り分け（405 / 500エラー対応）**
   * **事象1（405エラー）**: デプロイ直後、API通信が失敗。Webサーバー設定を調査し、Nginxのポートフォワーディング設定（バックエンド3031番ポートへのルーティング）を修正して解消。
   * **事象2（500エラー）**: 続いてJDBC接続エラーが発生。アプリログの追跡とDB上での直接SQL検証を行い、**開発環境（macOS）と本番環境（Linux/Ubuntu）におけるDB名・テーブル名の大文字／小文字区別（ケースセンシティブ）の仕様差異**が根本原因と特定し修正。
   * **再発防止策**: 構築手順からエラー切り分けコマンド、環境差異チェックリストまでをまとめた『デプロイ・運用手順書』を作成しドキュメント化。

## 4. 継続的なアルゴリズム勉強（Algorithm & Data Structure）

* **LeetCode 継続学習**: アルゴリズムとデータ構造、SQLの論理的思考力を鍛えるため、**1315問以上を解答・1024日以上連続学習**を継続（[LeetCode Profile](https://leetcode.cn/u/duh_whowho/)）。

