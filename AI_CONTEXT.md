# AI_CONTEXT.md — 開発引き継ぎ資料

> 作成日：2026-12-23。Claudeの作業環境にある最新版（`sw.js` のキャッシュ名 `cb-v16`）のコードを読んで作成した。
> **GitHubリポジトリ本体は未確認。** 着手前に、リポジトリの内容がこの資料と一致するか確認すること。

## 1. 目的と概要
高校時代の同級生や先生をカードにして遊ぶ、身内向けのカードゲーム「自作カードゲーム」。相手プレイヤーのHPを0にしたら勝ち。
スマホのホーム画面に追加して使うWebアプリ（PWA）で、GitHub Pagesでの公開を想定している。

## 2. 使用技術
- HTML / CSS / 素のJavaScript。CSSとJSはすべて `index.html` 内にある。
- フレームワーク、外部ライブラリ、ビルド工程、`package.json` はない。
- Firebase Authentication（メール/パスワード）と Realtime Database を **REST API** で直接呼ぶ（Firebase SDKは使っていない）。

## 3. ファイル構成（すべてリポジトリ直下）
| ファイル | 役割 |
|---|---|
| `index.html` | アプリ本体。順にCSS、翻訳用script、ゲーム本体のscript、Service Worker登録 |
| `sw.js` | オフライン用キャッシュ。同一オリジンのGETのみ、ネットワーク優先 |
| `manifest.json` | PWA設定 |
| `icon.png` | アプリアイコン（512×512） |
| `database.rules.json` | Realtime Databaseのルール（Firebaseコンソールに手で貼って公開する） |
| `README.md` / `AI_CONTEXT.md` / `CHANGELOG.md` / `TASKS.md` | 文書 |

以前の版にあった `game.js` は `index.html` に統合済み。リポジトリに残っていれば不要。

## 4. 実装されている機能
- ログイン/新規登録、アイコン（トリミング）、名前変更、ダーク/ライト、日本語・英語・イタリア語
- オフライン対戦（1台を交互に使う）、オンライン対戦（部屋、席2つ、観戦）
- 部屋：作成、招待コードで参加、名簿、部屋主、削除（部屋主のみ）、対戦の解散
- カード：キャラ/アイテム/トラップの作成・編集・削除、写真のトリミング、承認投票
- デッキ：プレイヤーごとの枚数指定、名前を付けて保存・呼び出し
- ルールとイベントの編集・初期化、JSONの書き出し/読み込み
- 追加したカード一覧、保存デッキ一覧、評価（星とひとこと）、利用規約
- 演出、ロード表示、カードの解説オーバーレイ、再読み込み後の画面復元

## 5. 動作の仕組み

### 状態
| 変数 | 内容 | 保存先 |
|---|---|---|
| `D` | ルール`rules`、カード`cards`、イベント`events`、デッキ`decks`、ほか | `localStorage.cb` |
| `U` | ログイン中のユーザー（トークンを含む） | `localStorage.cbu` |
| `G` | 進行中の対戦 | オンラインはDB、オフラインは再読み込み時だけ `sessionStorage.cbg` |

言語は `localStorage.cbl`、テーマは `cbt`、表示中の画面は `sessionStorage.cbs`。

部屋に入ると `D` のカード/ルール/イベント/デッキは部屋のものに置き換わり、元の内容は `D.local` に退避する。`exitRoom()` で戻す。

### 画面
各画面の関数が `view(html, 戻り先)` を呼んで `#app` を書き換える。末尾で主な画面関数を包み、画面名を記録して `restore()` で復元する。

### 対戦の流れ
- `start()` → `begin()`（コスト回復、ドロー、状態異常、番の始めの効果）→ 操作 → `end()`
- コスト上限は自分のnターン目にn（最大 `maxCost`）。
- 主な関数：`play`（出す）、`attack`/`heal`（技）、`special`（専用技）、`useItem`、`trap`、`effect`（特殊効果）、`aura`（常時効果）、`hurt`（ダメージ計算）、`clean`（墓地へ移す、置き土産）、`over`（勝敗）、`board`（描画）
- 弱点はダメージ×`weak`倍（切り上げ）、耐性は半分。山札がない状態で引くとHPが2減る。
- 技の科目数が `many` 以上のキャラは、場に出すとHPが `penalty` 減る。

### カードのデータ
- キャラ：`id,name,kind,gender,vibe,club,stream,role,hp,cost,moves[{name,sub,pow,cost}],weak[],fx{when,who,what,value,filter,name,text},sp{kind,name,cost,value,arg,text},haste,desc,photo`
- アイテム/トラップ：`id,name,type('item'|'trap'),cost,eff,value,arg,trig,grave,desc,photo`
- 部屋のカードはほかに `rev`（版）と `pending`（未承認）を持つ。作成者は `by`。
- `norm()` が古い形式の補正と数値化を行う。

### オンライン同期
- 手番側の操作後、`push()` が `G` 全体をJSON文字列で `live/game` に書く（写真は除き、受け取り側で `id` から復元）。
- 受信は `live` に対する `EventSource`。通知が来たら `pull()` で読み直す。
- 部屋のカードは画面を開き直すか再読み込みボタンで反映。ルールは部屋主が「部屋に保存」した時だけ共有。
- 承認：`data/votes/{カードid}/{uid}` に `{rev,v}`。必要数は `ceil(部屋の人数×rate%)`（最低1）。`sync()` が達成を判定する。

### 翻訳
日本語が原文。翻訳用scriptの `L`（完全一致の辞書 `日|英|伊`）と `P`（正規表現）を使い、`MutationObserver` が表示中の文字を置き換える。
`SCRIPT`/`STYLE`/`TEXTAREA` は対象外（過去にプログラム本体が書き換わる不具合があったため、除外を外さない）。

## 6. データベースと外部API
接続先のURLとWeb APIキーは `index.html` の `KEY` / `DB` 定数にある（ここには転記しない）。
- `identitytoolkit.googleapis.com`：登録/ログイン
- `securetoken.googleapis.com`：トークン更新
- Realtime Database REST：
  - `users/{uid}/` … `name, icon, rooms, made, decks`
  - `rooms/{24桁の16進}/members/{uid}`
  - `rooms/{id}/data/` … `name, owner, created, conf, cards, icons, votes`
  - `rooms/{id}/live/` … `seats/{0,1}, game`
  - `reviews/{uid}`

## 7. 実行環境
- 環境変数はない。
- ローカル確認はHTTPサーバー経由（例：`python3 -m http.server`）。
- 公開先のドメインは、Firebase Authenticationの「承認済みドメイン」に登録する運用。
- 実際の公開URL、Firebase側の現在の設定は未確認。

## 8. 現在確認されている不具合・制約
### コードを読んで見つけたもの（未修正、実機では再現確認していない）
1. `del()` が廃止済みの `D.share` を参照しているため、部屋で削除しても「全員のカードから削除されます」と出ない。
2. トラップの効果は常に「攻撃した/出した相手のカード」が対象になる。回復や攻撃アップのトラップは相手を強化してしまう。
3. `D.saved` / `D.made` は端末単位で保存しているため、同じ端末で別アカウントを使うと保存デッキが混ざる。
4. `manifest.json` の色（緑）が、現在の黒い背景と合っていない。

### 設計上の制約
- 観戦者や部屋の参加者は、通信内容から全情報を読める。身内の信頼が前提。
- ルール上、部屋の参加者なら観戦者でも `live` とカードを書き換えられる。部屋主の制限が効くのは `conf` と部屋の削除など一部。
- 招待コードを知る人は誰でも参加できる。
- `reviews` はログインした人全員が読める。
- 写真は縮小して `localStorage` とDBに文字列で保存するため、枚数が多いと保存に失敗する可能性がある。
- パスワード再設定機能はない。
- 自動テストはリポジトリにない。

### 未確認
実際のFirebaseと複数端末での対戦・承認・解散・削除、iPhone/Android実機での表示、イタリア語の自然さ。
Claudeが行ったのはテスト用ブラウザと模擬通信での部分的な確認のみ。

## 9. 開発時のルール
- 実名、顔写真、書き出したJSON、招待コード、パスワードをコミットしない。AIにも写真などの個人情報を渡さない。
- カードの内輪ネタや強めの言い回しは、必要に応じて持ち主が自分で編集する。
- ゲーム内部の値（`'攻撃'`、`'運動部'` など）は日本語のまま扱う。翻訳は表示だけで行う。
- 画面の文言を足したら `L`（必要なら `P`）に英語とイタリア語を足す。
- 利用者やDB由来の文字列をHTMLに入れるときは `esc()` を通す。
- 配布ファイルを変えたら `sw.js` のキャッシュ名の番号を上げる。
- `database.rules.json` を変えたら、Firebaseへの貼り直しが必要だと持ち主に伝える。
- 既存の保存データ（`localStorage`、DB）が読めなくなる変更はしない。
- 作業後は `CHANGELOG.md` と `TASKS.md`（必要ならこの資料）を更新する。

## 10. 今後の方針
身内で遊びながらルールと使い勝手を調整する。具体的な予定は `TASKS.md`。それ以外の方針は未定。
