# Day2 幹事ゲーム（伝説の一夜）v2.0

時間管理ワークショップ Day2 で使う、日越併記の投票ゲームです。受講者は自分のチームを選び、質問ごとにボタンを1つ押すだけです。チームでいちばん多かった答えで物語が進みます。点数はつけません。

公開URL：https://l-bleubleu.github.io/day2-kanji-game/

## 画面

- `#play`：受講者が投票する画面（最初に開く画面）
- `#screen`：Teamsで画面共有する大きい画面。講師としてログインすると、下に操作ボタンが出る
- `#howto`：あそびかた
- `#host`：講師ログイン、当日の進行表、シミュレーション結果のサンプル（22人が参加した想定。登録ずみの講師と練習モードだけに表示し、データベースには書きこまない）

URLに `?demo=1` を付けると練習モードになります。そのブラウザの中だけで動き、Firebaseの設定がなくても試せます。別のタブで `#screen` と `#play` を開くと、本番と同じ流れを確かめられます。

## 進行

講師が押すのは「次へ」だけです。投票は時間（60、90、120秒から選ぶ）が来ると自動で締まり、結果が出ます。ラウンドは R0（ウォームアップ）から R6（明日使う道具）までの7つです。

## Firebaseの設定（講師が1回だけ行う）

1. Firebaseコンソールでプロジェクトを作成する。
2. 「ウェブアプリを追加」で表示される firebaseConfig の値を、index.html の `FIREBASE_CONFIG` に入れる。
3. Authentication で「匿名」と「Google」のログインを有効にする。
4. Authentication の承認済みドメインに `l-bleubleu.github.io` を追加する。
5. Firestore Database を作成し、ルールに `firestore.rules` の中身を入れて公開する。
6. サイトを `#host` で開き、Googleでログインして「講師として登録する」を押す。最初に登録した1人だけが講師になります。

## 構成

- index.html 1ファイル（React 18、Ant Design 5、htm を CDN から読みこみ）
- 挿絵：img-g-*.webp、img-h-*.webp、img-shop-*.webp
- あそびかたの画面の見本：img-s-*.webp（練習モードの画面。日越、日本語、ベトナム語の3種類。画面の文言を変えたら撮りなおす）
- データ：Cloud Firestore（game、votes、config）
