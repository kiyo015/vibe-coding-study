# Day68 学習記録（2026-12-10）— 在庫と棚卸の画面、1週目の振り返り

基幹システム開発計画の54日目。段階4（購買と在庫）の5日目で、1週目の最後の日。

- **決めたこと:** 作業の前に本人に4件、締めの前に1件（監査ログの例外）を聞いた。どれも推奨の案に決まった。
- **作ったこと:**
  - 在庫の一覧、入出庫の履歴、棚卸の一覧と開始、棚卸の詳細の4画面。API は作っていない。
  - 受注の詳細に、指示のままの出荷があると取消ボタンの代わりに理由を出すようにした。
  - PR #40 の Minor 5件に対応した。
- **確かめたこと:**
  - テストは923件が合格した（Day67 から8件増。うち1件は AI レビューへの対応）。
  - 対照実験は22通り流した。18通りを検出し、2通りは想定どおり通り、2通りはテストが無くて通った。
  - AI レビューは1・2回目が「修正後マージ可」。Important 計3件を同じ PR で直し、3回目で「マージ可」になった。
  - 1週目（Day64〜68）を数字で振り返った。

## 今日行った処理

### 1. 作業の前に、本人に4件を聞いた

sales-core の `docs/decisions/2026-12-10.md` に記録した。

| 論点 | 決定 |
|---|---|
| 在庫の一覧に出す行 | 実在庫も引当済みも0の行は出さない。倉庫で絞れる |
| 入出庫の履歴の見せ方 | 在庫の一覧の、商品 × 倉庫の行から開く |
| 棚卸日の当日の出荷 | 棚卸の画面で、確定の前に注意書きを出す（止めはしない） |
| 指示のままの出荷がある受注の取消ボタン | 出さずに理由を書く（API の止めはそのまま） |

### 2. 在庫と棚卸の画面

- **ユースケース（`InventoryUseCases`）**
  - 在庫の一覧に、引当済みと使える数（実在庫 − 引当済み）を足した。倉庫で絞れ、0の行は出さない。
  - 入出庫の履歴を足した。日付の順に並べ、残高はその行までの合計。出荷は出荷の番号を、棚卸の調整はその棚卸を出す。
  - 棚卸の一覧を足した（新しい順）。
- **画面4つ**（`Pages/Inventory`）
  - 在庫の一覧。
  - 入出庫の履歴。
  - 棚卸の一覧と開始。
  - 棚卸の詳細（行ごとに数える、帳簿に無い商品を足す、確定、中止）。
  - 操作の口は購買と管理者に、実施中の時だけ出す。参照は全員。
  - 確定のボタンの前に「確定すると、棚卸日以前の出荷日では、倉庫 W01 の出荷を確定できない（出荷日を翌日からにする）。」と出す。
- **受注の詳細**: 取消のボタンを出す条件と理由を出す条件を、`SalesOrderActions` の同じ部品から作った。2つの条件がずれない。
- **テストの部品**: `PageInput` に `Press`（押す）と `SubmitForm`（送る）を足した。今日の画面のテストはこの2つだけで書いた。

完了条件のテストは、次の順に1本で通す。

1. 購買が棚卸を始める。
2. 帳簿に無い商品 P001 を10個足す。
3. 確定する。
4. 在庫の一覧に「W01 P001 ボルト 10 0 10」と出る。

### 3. PR #40 の Minor 5件

| # | 指摘 | 対応 |
|---|---|---|
| 1 | 受注の状態×操作の表で、承認済の取消が条件なしになっている | 指示のままの出荷があれば取り消せない、と表に注を足した |
| 2 | 移行で取消にした出荷を監査ログに残さないことが、業務ルール集に書かれていない | 業務ルール集に書いた。件数は数えていない（下の「つまずき」） |
| 3 | 古いテストのコメントが残っている | 消した |
| 4 | テスト名が、確かめている中身と合っていない | 「_理由付きで確定しない」に直した |
| 5 | 指示のままの出荷があっても、受注の取消ボタンが出る | 決定4のとおり、ボタンを出さずに理由を書いた |

### 4. 対照実験（22通り）

コードにわざと誤りを入れて、テストが落ちるかを確かめた。数字は落ちた結合のテストの件数。

| # | 入れた誤り | 結果 |
|---|---|---|
| W1 | 一覧で0の行も出す | 1 |
| W2 | 0の判定で引当済みを見ない | 通った（想定どおり） |
| W3 | 倉庫で絞らない | 2 |
| W4 | 使える数を実在庫のままにする | 1 |
| W5 | 引当済みを0で出す | 1 |
| W6 | 履歴にほかの倉庫も混ぜる | 2 |
| W7 | 履歴を新しい順にする | 1 |
| W8 | 残高を累計しない | 1 |
| W9 | 出荷の番号を出さない | 1 |
| W10 | 棚卸の一覧を古い順にする | 1 |
| W11 | 履歴の参照を棚卸の権限にする | 3 |
| W12 | 受注の取消で指示を見ない | 1 |
| W13 | 取消の理由を出さない | 1 |
| W14 | 取消済み以外を指示のままに数える | 通った（想定どおり） |
| W15 | 棚卸日の注意書きを出さない | 1 |
| W16 | 実施中でなくても操作の口を出す | 2 |
| W17 | 詳細で営業にも操作の口を出す | 1 |
| W18 | 一覧で営業にも開始の欄を出す | 1 |
| W19 | 開始の後に詳細へ移らない | 1 |
| W20 | 足す商品の選択肢に、明細の商品も出す | 通った（テストが無い） |
| W21 | 開始の倉庫の選択肢に、無効な倉庫も出す | 通った（テストが無い） |
| W22 | 数えた数を保存せず、表示だけ変える | 1 |

- **想定どおり通った2通り**
  - W2: 検査制約が「引当済み ≤ 実在庫」を守るので、実在庫が0なら引当済みも0になる。
  - W14: 確定した出荷がある受注は一部出荷以降なので、もともと取り消せない。
- **テストが無くて通った2通り（W20・W21）**: 画面の選択肢だけの誤りで、選んでも Domain とユースケースが止める。テストは足さず、設計書の「まだ通らない経路」に書いた。

### 5. CI と AI レビュー（PR #41）

AI レビューの1回目は「修正後マージ可」（$0.6817、79秒）だった。Important 2件を同じ PR で直した。

| 指摘 | 直し方 |
|---|---|
| 履歴のリンクに、倉庫と商品のコードをそのまま入れている。業務ルール集はコードに `/ # ? %` を禁じていないので、そうしたコードでは別のページや別のコードの履歴が開く | `Uri.EscapeDataString` でエスケープした。記号を含むコード（倉庫 `W/3`、商品 `P#1?%`）で、本物の `Router` でリンクを辿るテストを足した。直す前は失敗、直した後は合格 |
| 業務ルール集「7.」で、監査ログの例外を「マイグレーションで直した行」と一般化している。本人の決定が無いまま、監査の対象を狭めていた | 例外を「2026-12-09 の移行で取消にした出荷」の1件に限った。件数の数え方も、状態で絞る形に直した |

AI レビューの2回目も「修正後マージ可」（$0.6741、74秒）だった。Important は1件で、監査ログの例外に本人の決定の記録が無いこと。

- 2026-12-09 の決定の記録を見たが、監査ログの話は無かった。
- 本人に聞き、「この1件だけ例外にする」と決まった（推奨の案）。今後マイグレーションで取引データを直す時は、監査ログに残すかをその都度聞く。
- `docs/decisions/2026-12-10.md` に書き足し、業務ルール集と設計書の根拠を「2026-12-10 本人の決定」にした。

3回目は「マージ可」（$0.6182、48秒）。Critical・Important は0件。CI は3回とも成功した。

Minor は Day69 に回した（段階4で試すこと3）。

- 1行だけ「数える」を押すと、ほかの行に入れて送っていない数が消える。
- 同じ日の入出庫を記録の順に並べることを確かめるテストが無い。
- 履歴の出荷の番号を相関サブクエリで引いている。
- 棚卸の詳細で、状態を表示の文字列「実施中」と比べている。
- 棚卸の画面で操作の口の出方を確かめているのは購買と営業だけ（経理と管理者が無い）。

### 6. 1週目（Day64〜68）の振り返り

| | Day64 | Day65 | Day66 | Day67 | Day68 |
|---|---|---|---|---|---|
| テスト（件） | 791 | 854 | 892 | 915 | 923 |
| 本人の決定 | 3 | 4 | 4 | 4 | 5 |
| 対照実験（検出 / 通り） | 12 / 13 | 14 / 17 | 22 / 23 | 20 / 22 | 18 / 22 |
| AI レビュー | マージ可 | マージ可 | マージ可 | マージ可 | 3回目でマージ可 |

- 合計は、本人の決定20件、対照実験97通り（86通り検出）。テストは 787 → 923件になった。
- **段階4で試すことの結果**

  | 試すこと | 結果 |
  |---|---|
  | 1. 画面のテストは `PageInput` だけで書く | 守れていなかった（Day65・67 と今日の最初の版）。部品が無いと `Click()` を直接呼んでしまう。部品を足してからは守れた |
  | 2. 在庫の数は、手で計算した表と、履歴からの計算し直しの両方と比べる | 効いた。ただし同時の指示は `GatedSessions` でなく、古い在庫を読んだ2つ目のセッションで確かめた |
  | 3. 「マージ可」の後の Minor は翌日へ | 5日とも守れた |

- **つまずきの型:** `sed -i` で CRLF が LF になった（3回）、マイグレーションを開発用 DB に当て忘れた（Day65）、ガードが heredoc の中の文字に反応した、grep でビルドのエラーを隠して古い dll のテストを流した。

## 今日学んだこと

- **ルールを「書き足す」つもりで、ルールを「広げる」ことがある。** PR #40 の Minor は「移行で取消にした出荷は監査ログに残さない」と書くことだった。それを「7.」に「マイグレーションで直した行は残さない」と一般則で書いた。今後のどのマイグレーションも監査しない、という本人の決めていない業務ルールになっていた。業務ルール集に書くのは、決まった範囲だけ。範囲を狭めて直しても、根拠が「AI レビュー」のままでは業務ルールにならない。根拠は本人の決定の記録。
- **URL のパスに入れる値は、業務ルールの入力の決まりと突き合わせる。** コードの決まりは「20文字・前後に空白なし」だけで、`/` も `#` も通る。ふだんのテストデータ（W01・P001）では気付けない。リンクを作るところで `Uri.EscapeDataString` を通し、本物の `Router` でリンクを辿るテストで確かめた。
- **「想定どおり通る」対照実験と「テストが無くて通る」対照実験は別物。** W2・W14 は、別の守り（検査制約・受注の状態）が先に止めるので通る。W20・W21 は、守りが Domain にあって画面の誤りが外から見えないので通る。前者は守りの地図になり、後者は「まだ通らない経路」になる。
- **決めた試みは、部品が無いと守れない。** 「画面のテストで `Click()` を直接呼ばない」は、代わりの部品が無かった3日間は守れなかった。`Press`・`SubmitForm` を足した日から守れた。

## つまずき

- **AI レビューが「修正後マージ可」を出した**
  - 症状: 1回目のレビューで Important 2件（リンクのエスケープ、監査ログの例外の一般化）。
  - 対策: 同じ PR で直した。リンクは失敗するテストを先に書いてから直した。
  - 2回目は、1回目の直しで書いた監査ログの例外に本人の決定の記録が無いと指摘された。AI レビューの指摘を根拠に業務ルールを書いていた。本人に聞いて記録した。
- **`sed -i` が CRLF を LF にした（今日は2回）**
  - 症状: 置き換えたファイルの改行が LF になった。
  - 対策: CRLF に戻し、触ったファイルがすべて CRLF であることを `git ls-files --eol` で確かめた。置き換えは CRLF を保つスクリプトで行う。
- **ビルドのエラーを grep で隠し、古い dll でテストを流した**
  - 症状: テストの結果が、直したコードと合わなかった。
  - 対策: ビルドの出力の末尾を見てから流す。
- **移行で取消にした出荷の件数を数えていない**
  - 原因: 開発用 DB の接続文字列は user-secrets にあり、見ない。
  - 対策: 本人が SQL を流す（下の「次回予告」）。

## 気づき・発見

- **AI レビューが初めて「修正後マージ可」を出し、1本で3回（段階4で決めた上限）かかった。** 業務ルールの書き方まで見ていて、「決定の記録に無い一般化」を指摘した。決定の記録と業務ルール集を突き合わせる見方は、レビューの基準（team-reviewer）が効いている。
- **bUnit でも本物の `Router` を描画できる。** ページを直接描画するとルーティングが飛ばされ、リンクの誤りに気付けない。`NavigateTo` してから `Router` を描画すれば、エスケープしたパスがコードに戻るところまで確かめられる。本物のサーバーでの確かめは Day76。

## 成果物

**sales-core**（タグ `day68`）
- [docs/decisions/2026-12-10.md](https://github.com/kiyo015/sales-core/blob/day68/docs/decisions/2026-12-10.md)（新規。本人の決定4件）
- [src/SalesCore.Application/InventoryUseCases.cs](https://github.com/kiyo015/sales-core/blob/day68/src/SalesCore.Application/InventoryUseCases.cs)（在庫の一覧・入出庫の履歴・棚卸の一覧）
- [src/SalesCore.Application/InventoryContracts.cs](https://github.com/kiyo015/sales-core/blob/day68/src/SalesCore.Application/InventoryContracts.cs)
- [src/SalesCore.Application/SalesOrderActions.cs](https://github.com/kiyo015/sales-core/blob/day68/src/SalesCore.Application/SalesOrderActions.cs)（取消のボタンと理由）
- [src/SalesCore.Web/Components/Pages/Inventory/Stocks.razor](https://github.com/kiyo015/sales-core/blob/day68/src/SalesCore.Web/Components/Pages/Inventory/Stocks.razor)（新規）
- [src/SalesCore.Web/Components/Pages/Inventory/StockHistory.razor](https://github.com/kiyo015/sales-core/blob/day68/src/SalesCore.Web/Components/Pages/Inventory/StockHistory.razor)（新規）
- [src/SalesCore.Web/Components/Pages/Inventory/StocktakeList.razor](https://github.com/kiyo015/sales-core/blob/day68/src/SalesCore.Web/Components/Pages/Inventory/StocktakeList.razor)（新規）
- [src/SalesCore.Web/Components/Pages/Inventory/StocktakeDetail.razor](https://github.com/kiyo015/sales-core/blob/day68/src/SalesCore.Web/Components/Pages/Inventory/StocktakeDetail.razor)（新規）
- [src/SalesCore.Web/Components/Pages/Orders/SalesOrderDetail.razor](https://github.com/kiyo015/sales-core/blob/day68/src/SalesCore.Web/Components/Pages/Orders/SalesOrderDetail.razor)
- [tests/SalesCore.Integration.Tests/InventoryPageTests.cs](https://github.com/kiyo015/sales-core/blob/day68/tests/SalesCore.Integration.Tests/InventoryPageTests.cs)（新規。完了条件のテストを含む6件）
- [tests/SalesCore.Integration.Tests/ShipmentStockTests.cs](https://github.com/kiyo015/sales-core/blob/day68/tests/SalesCore.Integration.Tests/ShipmentStockTests.cs)
- [tests/SalesCore.Integration.Tests/ShipmentPageTests.cs](https://github.com/kiyo015/sales-core/blob/day68/tests/SalesCore.Integration.Tests/ShipmentPageTests.cs)
- [tests/SalesCore.Integration.Tests/PageInput.cs](https://github.com/kiyo015/sales-core/blob/day68/tests/SalesCore.Integration.Tests/PageInput.cs)（`Press`・`SubmitForm`）
- [docs/domain/business-rules.md](https://github.com/kiyo015/sales-core/blob/day68/docs/domain/business-rules.md)（「3.」「6.」「7.」）
- [docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md](https://github.com/kiyo015/sales-core/blob/day68/docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md)（決定4件、完了の確かめ方、まだ通らない経路）
- [kiyo015/sales-core#41](https://github.com/kiyo015/sales-core/pull/41)

**Study**（タグ `day68`）
- [2026-12-10/summary.md](https://github.com/kiyo015/vibe-coding-study/blob/day68/2026-12-10/summary.md)
- [2026-12-10/summary.html](https://github.com/kiyo015/vibe-coding-study/blob/day68/2026-12-10/summary.html)
- [study_plan_next_month.md](https://github.com/kiyo015/vibe-coding-study/blob/day68/study_plan_next_month.md)（Day68 の実測と1週目の振り返り）

## 次回予告

**Day69 — 発注（Domain・永続化・API）。** 2週目の最初の日。
- 発注と発注明細、状態（発注済・一部入荷・入荷済・取消）×操作の表、番号は DB のシーケンス。
- 発注の単価は仕入単価を写す。
- 完了条件: 購買が API で発注を登録・取消でき、状態×操作の全組み合わせのテストが通る。

- **持ち越し:**
  - PR #41 の AI レビューの Minor 5件（行ごとの数の上書き、同じ日の順のテスト、相関サブクエリ、状態を表示の文字列で比べる、経理と管理者の画面のテスト）。
  - 本人の操作: 移行で取消にした出荷を数えるなら、開発用 DB で `SELECT count(*) FROM shipments WHERE status = 'Cancelled' AND updated_by = 'migration';` を流す。開発用の購買の利用者（Day71 までに相談）。dev-guard 1.4.1 への入れ直し（済んでいれば不要）。
  - 記号を含むコードの履歴を本物のサーバーで開く経路（Day76）。Day65・67 の画面のテストの置き換え（Day77）。
  - `ck_stocks_on_hand` を新しいマイグレーションで消すか（段階4の振り返りで）。
  - `ApiAuthenticationTests` の一時的な失敗（見張る）。
  - これまでの持ち越し（PR #27・#16・#19 の残り、一覧のページ分けなど）。
