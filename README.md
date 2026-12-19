# Luggage Tracker demo — ホテル手荷物預かり管理（学習用試作・アーカイブ）

ホテルのフロントで預かる手荷物を、タグ番号ごとに「預かり」と「引き渡し」で記録する Web アプリの試作です。
2023年9月〜12月に、JSP / Servlet / JDBC を学びながら個人で作りました。

> **このリポジトリは保守を終了し、アーカイブしています。**
> 学習用の試作で、実際の業務には導入していません。開発は2023年12月で止まっています。
> 最新の状態では、画面から預かり登録も引き渡しもできません（[既知の問題](#既知の問題)）。
> 一覧と引き渡しが画面から動くのは、2023年11月11日のコミット「add location to database, need test」までです。

公開にあたり、2026年12月に履歴を書き換え、試験データの担当者ID・名前、データベースのパスワード、コミットのメールアドレスを架空の値・仮の値に置き換え、コンパイル済みの `.class` を削除しました。コードの内容は当時のままです。

## 機能

| 機能 | 内容 | 最新の状態 |
|---|---|---|
| 一覧表示 | 預かり中・引き渡し済みの荷物を一覧で表示 | 不具合（登録済みの荷物も空欄の入力行になる） |
| 50件ごとの一覧 | 開始タグ番号から50番分を並べ、未登録の番号は入力行にする | 同上 |
| 預かり登録 | タグ番号・個数・保管場所・預かり日時・担当者IDを登録 | 画面からはエラー（500） |
| 引き渡し記録 | 担当者IDを入力して引き渡し日時を記録 | 画面からは操作できない |
| 編集・削除・ログイン | — | 未実装 |

## 構成

```
ブラウザー ──GET ?command=LIST / ADD / PICKUP ...──> LuggageControllerServlet
                                                     │
                     listall.jsp ほか <──forward──────┤
                                                     └─> LuggageDbUtil ──JNDI DataSource──> MySQL / MariaDB
```

- `LuggageControllerServlet`：`command` パラメーターで処理を振り分けるコントローラー
- `LuggageDbUtil`：Tomcat のコネクションプール（`WebContent/META-INF/context.xml`）から接続を取り、JDBC で読み書き
- `listall.jsp`：一覧・登録・引き渡しの画面
- `sql_script/luggage_table_making.sql`：`guest_luggage`（荷物）、`stuff`（担当者）、`location`（保管場所）のテーブル定義と試験データ

使用技術：Java 17 / Jakarta Servlet 6・JSP（Tomcat 10.1）/ JSTL 2.0 / JDBC（MySQL Connector/J）/ Eclipse

## 自分で作った部分と、既存のものを使った部分

| 区分 | 内容 |
|---|---|
| 自分で設計・実装 | 業務の整理と画面の流れ、テーブル設計、預かり登録・引き渡し記録・50件ごとの一覧の処理、`listall.jsp` |
| 教材を参考にした部分 | Servlet → DbUtil → JSP の構成と、コネクションプールの接続の扱い方は、JSP / Servlet 入門教材のサンプルが下敷きです（コメントに名残の `students` があります） |
| 既存のライブラリ | JSTL、MySQL Connector/J（`WebContent/WEB-INF/lib/`、Maven Central の配布物と同一）、Material Design Lite の CSS（`WebContent/css/`、同梱のみで画面からは未使用） |
| 学習初期の確認用 | `TestServlet.java`、`helloworld.jsp`、`initlist.jsp`、`list.jsp`、登録されておらず働かない `MyServletContextListener.java`、どこからも使われていない `Stuff.java` |

## 動かし方

Maven などのビルド設定はありません。2026年12月に OpenJDK 17、Tomcat 10.1、MariaDB で確認した手順です。

```sh
# 1. データベース（ローカルの MySQL 互換サーバー、127.0.0.1:3306）
mysql -uroot -p -e "CREATE DATABASE luggage_tracker;"
mysql -uroot -p luggage_tracker < sql_script/luggage_table_making.sql
mysql -uroot -p -e "CREATE USER 'luggage'@'127.0.0.1' IDENTIFIED BY 'change_me_app';
                    GRANT ALL ON luggage_tracker.* TO 'luggage'@'127.0.0.1';"

# 2. ビルドと配置
TOMCAT=/path/to/apache-tomcat-10.1.x
APP=$TOMCAT/webapps/luggage_tracker_demo
mkdir -p $APP/WEB-INF/classes && cp -r WebContent/. $APP/
javac -encoding UTF-8 -d $APP/WEB-INF/classes \
      -cp "$TOMCAT/lib/*:WebContent/WEB-INF/lib/*" src/com/hansixue/tracker/luggage/*.java
$TOMCAT/bin/catalina.sh run
```

- ユーザー名 `luggage` とパスワード `change_me_app` は `context.xml` に書かれた仮の値です。手元で使う場合も、ほかで使っているパスワードにはしないでください。
- 接続元が `127.0.0.1` 以外（`localhost` や `::1`）と判定される環境では、ユーザーのホスト部をそれに合わせてください。`context.xml` を変えずにデータベースの場所を切り替えるには、`$TOMCAT/conf/Catalina/localhost/luggage_tracker_demo.xml` に `context.xml` をコピーして URL を書き換えます。
- `docker-init.sh`（MariaDB のコンテナーを起動、root のパスワードは仮の値 `change_me_root`）は今回確認していません。
- `sql_script/luggage_data_gen.sql` は古い試験データで、上のスクリプトのデータと ID が重なるため、そのままでは投入できません。
- 確認用 URL：`http://localhost:8080/luggage_tracker_demo/`（開始タグ番号の入力）、`.../LuggageControllerServlet?command=LIST50&startNumber=800001`、`.../TestServlet`（接続確認）

## 既知の問題

2026年12月の再確認で分かったことです。コードは当時のまま残しています。

- **一覧**：2023年11月22日のコミットで `Luggage` に保管場所を追加した際、データベースから読む側が別のコンストラクターを呼ぶようになり、値が一つずつずれました。登録済みの荷物も未登録と判定されます。
- **保管場所**：画面は `A1` などの文字を送りますが、サーバーは数値として読むため、画面からの登録はエラーになります。数値を送っても保管場所は保存されません。
- **二重の引き渡し**：引き渡し済みかどうかを読み込んでいないため、何度でも記録でき、前の記録が上書きされます。
- **存在しない担当者ID**：登録は画面上は成功しても行が保存されず（例外はログに出るだけ）、引き渡しは担当者が空のまま記録されます。
- **日時**：一覧では預かり日時の時刻が落ちます。
- **`web.xml`**：存在しない `IndexRedirectServlet` を `/` に割り当てているため、CSS などの静的ファイルがエラーになります。
- **その他**：ログインなし、更新系の操作も GET、自動テストなし。`WEB-INF/lib/` に MySQL Connector/J が2つの版（8.0.19、8.1.0）入っています。
