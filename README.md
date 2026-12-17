# Day2 幹事ゲーム（伝説の一夜）

時間管理ワークショップ Day2 で使う、日越併記のチーム入力サイトです。4チームが飲み会の幹事になり、計画、点検、相談、当夜、ふりかえりの6ターンを進めます。点数はつけません。

公開URL：https://l-bleubleu.github.io/day2-kanji-game/

## 画面

- `#howto`：あそびかた（最初に開く画面）
- `#all`：全体（プロジェクターに映す画面）
- `#NABE` `#YAKI` `#LAU` `#BIA`：各チームのページ
- `#host`：講師の画面

URLに `?demo=1` を付けると練習モードになります。入力はそのブラウザだけに保存され、Firebaseの設定がなくても全画面を試せます。

## Firebaseの設定（講師が1回だけ行う）

1. Firebaseコンソールでプロジェクトを作成する。
2. 「ウェブアプリを追加」で表示される firebaseConfig の値を、index.html の `FIREBASE_CONFIG` に貼る。
3. Authentication で「匿名」と「Google」のログインを有効にする。
4. Authentication の承認済みドメインに `l-bleubleu.github.io` を追加する。
5. Firestore Database を作成し、ルールに `firestore.rules` の中身を貼って公開する。
6. サイトを `#host` で開き、Googleでログインして「講師として登録する」を押す。最初に登録した1人だけが講師になります。
7. 講師画面の「5. データ」に、配布用の `day2_cards_hidden.json` の中身を貼って登録する。

`day2_cards_hidden.json`（トラブルカードと隠し情報）はこのリポジトリに入れないでください。

## 構成

- index.html 1ファイル（React 18、Ant Design 5、htm を CDN から読みこみ）
- 挿絵：img-*.webp
- データ：Cloud Firestore（game、teams、posts、replies、scores、host、config）
