# Day66 学習記録（2026-12-08）— 在庫の履歴と棚卸

基幹システム開発計画の52日目。段階4（購買と在庫）の3日目。

- **決めたこと:** 作業の前に本人に4件聞いた。どれも推奨の案に決まった。
- **作ったこと:**
  - 在庫の履歴（入出庫）と在庫の表（履歴の写し）。実在庫を変える口は `Stock.Move` の1つだけ。
  - 棚卸（開始・数える・確定・中止）。確定すると、数えた数と帳簿の数の差を調整の入出庫にする。
  - PR #38 の Minor 5件を直した。
- **確かめたこと:**
  - テストは892件が合格した（Day65 から38件増）。
  - 対照実験は23通り流した。22通りを検出し、1通りは想定どおり通った。
  - CI は1回で成功した。AI レビューは1回で「マージ可」。

## 今日行った処理

### 1. 作業の前に、本人に4件を聞いた

記録は sales-core の `docs/decisions/2026-12-08.md`（手で書いた）。

| 質問 | 決定 | 中身 |
|---|---|---|
| 棚卸の間の入出庫 | 倉庫ごとに止める | 実施中の棚卸がある倉庫では、出荷の確定と入荷を拒む。止めるのは出荷（Day67）と入荷（Day70）の側 |
| 棚卸の範囲 | 倉庫の全商品 | 開始の時に、帳簿にある商品を並べる。全部数えないと確定できない。帳簿に無い商品は足せる |
| 棚卸の中止 | 中止できる | 状態だけ変える。調整の入出庫は作らない |
| 棚卸日 | 開始した日 | 入力しない。日本時間の今日 |

### 2. PR #38 の Minor 5件

| # | 指摘 | 直したこと |
|---|---|---|
| 1 | 「月次締め」の説明のコメントが、新しい2行の上にある | 「月次締め」の行の直前に戻した |
| 2 | 無効な仕入先・商品に仕入単価を登録できないことのテストが無い | DB で仕入先・商品を無効にしてから登録し、拒まれることを確かめる結合テストを足した |
| 3 | ER 図の `closing_day` が `smallint` | マイグレーションに合わせて `integer` に |
| 4 | `RoleTable` が「### 役割」の節の終わりで止まらない | 次の見出しまでの範囲で表を探す |
| 5 | `Suppliers.razor` で月の表記を二重に持つ | `TermsText` が `MonthText` を使う形に |

### 3. 在庫

- **在庫の履歴と在庫の表:**
  - `stock_movements` は商品×倉庫の入出庫の履歴。足すだけで、直さない。
  - `stocks` は履歴を足し上げた写し。実在庫を変えるのは `Stock.Move` だけ。
  - `Move` は、0の入出庫と、実在庫を負にする入出庫を拒む。理由は今は「棚卸の調整」の1つ（出荷・入荷は Day67・Day70 で足す）。
- **棚卸（`Stocktake`）:**
  - 開始: 倉庫の実在庫が0より大きい商品を、商品コードの順に並べる。帳簿の数はその時の実在庫。同じ倉庫に実施中の棚卸があれば拒む。
  - 数える: 0以上の数を入れる。帳簿に無い商品は行を足す（無効な商品は足せない）。
  - 確定: 全行を数えていること、帳簿の数が開始の時から変わっていないことを先に確かめる。差のある商品だけ調整の入出庫を作る。在庫の行が無い商品は行を作る。
  - 中止: 状態を「中止」にするだけ。
  - 実施中でない棚卸には、数える・確定・中止のどれもできない。
- **DB:**
  - 検査制約3つ（実在庫 ≥ 0、入出庫の数 ≠ 0、数えた数 ≥ 0）。Domain を通らない書き込みも止める。
  - 部分一意索引 `IX_stocktakes_warehouse_id`（状態が実施中の行だけ）。同時に2人が同じ倉庫で始めても、1つしか入らない。違反は 409。
  - 棚卸の明細を足す・直すと、棚卸の版数が上がる（`TouchRoots` を広げた）。同時の確定や、確定と数え直しの同時は 409。
- **操作:** 在庫の一覧と棚卸の参照は `ViewPurchasing`（全員）。棚卸の開始・数える・確定・中止は `Stocktake`（購買と管理者）。API と画面はまだ作っていない（画面は Day68）。
- **権限のテスト:** 「棚卸」の行を `RowsWithoutUseCases` から `UseCasesByRow` へ移した。

完了条件のテストは、日本時間の 2030-04-01 00:30 から始めて、次の流れを通す。

1. 4/1 に倉庫 W01 で P001 を10、P002 を2.5、倉庫 W02 で P001 を4と数えて確定する（最初の在庫が入る）。
2. 4/10 に W01 で棚卸を始めて中止する（在庫は変わらない）。
3. 4/15 に W01 で P001 を8、P002 を2.5と数えて確定する（P001 だけ −2 の調整）。
4. 在庫の表を、手で計算した値（W01 P001 8、W01 P002 2.5、W02 P001 4）と、履歴を足し上げた値の両方と比べる。

| 段階 | 結果 |
|---|---|
| RED | Domain のテスト22件中22件、結合14件中13件が失敗 |
| GREEN | 892件合格（Domain 394・Web 48・アーキテクチャ 23・結合 402・端から端まで 25）。Day65 の854件から38件増 |
| Release ビルド | 警告0 |

### 4. 対照実験（23通り）

わざと誤りを入れて、テストが落ちるかを見た。D は Domain、I は結合のテストの落ちた件数。

| # | 入れた誤り | 結果 |
|---|---|---|
| Y1 | 実在庫を負にする出庫を止めない | D1 で検出 |
| Y2 | 実在庫がちょうど0になる出庫を止める | D1 で検出 |
| Y3 | 0の入出庫を許す | D1 で検出 |
| Y4 | 実在庫0の商品も棚卸に並べる | D1 で検出 |
| Y5 | ほかの倉庫の在庫も棚卸に並べる | D2 で検出 |
| Y6 | 実施中の棚卸があっても始められる | D1・I1 で検出 |
| Y7 | 数えていない行があっても確定できる | D1 で検出 |
| Y8 | 開始の後に帳簿が変わっても確定できる | D1 で検出 |
| Y9 | 差が0でも調整の入出庫を作る | D1・I1 で検出 |
| Y10 | 確定しても状態を「確定」にしない | D4・I4 で検出 |
| Y11 | 中止しても状態を「中止」にしない | D5・I2 で検出 |
| Y12 | 実施中かどうかを確かめない | D6・I1 で検出 |
| Y13 | 無効な商品を足せる | I1 で検出 |
| Y14 | 負の数を数えられる | D1 で検出 |
| Y15 | 調整の入出庫の日付を棚卸日にしない | D1・I1 で検出 |
| Y16 | 棚卸日を UTC の日付で取る | I2 で検出 |
| Y17 | 明細を直しても棚卸の版数を上げない | I1 で検出 |
| Y18 | 実施中の棚卸の一意索引の 409 の対応を消す | I2 で検出 |
| Y19 | 営業に `Stocktake` を許す | I1 で検出 |
| Y20 | 役割の表で営業に棚卸を許す | I1 で検出（Day64 の C8 が今日から検出される） |
| Y21 | 開始の権限を参照に変える | I1 で検出 |
| Y22 | 確定で全倉庫の在庫を読む | **通った（想定どおり）**。Domain が棚卸の倉庫で絞る |
| Y23 | 確定で作った在庫の行を保存しない | I3 で検出 |

### 5. CI と AI レビュー（PR #39）

- CI は1回で成功した（2件）。
- AI レビューは1回で「マージ可」（$0.7497・67秒）。Critical と Important は0件。
- Minor は3件。「段階4で試すこと」の3に従い、この PR には push せず Day67 に回した。
  1. 無効な倉庫で棚卸を始められないことが、業務ルール集に書かれていない。
  2. 確定で、実在庫0のまま残っている在庫の行を使い回す分岐のテストが無い。誤って新しい行を作っても、どのテストも落ちない。
  3. `Stocktake.StatusText` の既定が「中止」。状態を足した時に表示を誤る。

## 今日学んだこと

- **写しを持つなら、変える口を1つにする。** 在庫の表は履歴の写しなので、どこかで写しだけを直すと履歴とずれる。実在庫を変えるのを `Stock.Move` だけにし、`Move` が必ず履歴の行を返す形にした。完了条件のテストは、写しを履歴から計算し直した値と比べて、ずれていないことを確かめる。
- **棚卸の「帳簿の数」は開始の時の写真。** 数えている間に帳簿が動くと、差が意味を失う。決定1で入出庫を止めるのに加えて、確定の前に「開始の時の数と今の数が同じか」を確かめた（Y8）。止める側（出荷・入荷）がまだ無い今日でも、誤った調整は入らない。
- **同時の操作は、どこで止まるかを1つずつ決める。** 同時の開始は DB の部分一意索引で、同時の確定や確定と数え直しは棚卸の版数で止める。明細だけを直した時にも版数が上がらないと、数え直しと確定がすれ違う（Y17）。
- **Day64 の穴が、行を移した日に塞がった。** Day64 の C8（まだ操作の無い行のセルは誤っても検出されない）は、今日「棚卸」の行を `UseCasesByRow` に移したことで、Y20 として検出されるようになった。

## つまずき

- **最初のテストの実行が、健康診断と重なった**
  - 症状: 9時過ぎの最初の実行が、ファイルのロック（CS2012）で失敗した。
  - 原因: 予定された健康診断が同じ時刻にビルドとテストを流していた。
  - 対策: 健康診断のタスクが終わるのを `Get-ScheduledTask` の状態で待ってから、やり直した。待つ処理を最初は Git Bash の `iconv` で書いたが、入っていなかったので PowerShell で書き直した。
- **開発用 DB に Day65 のマイグレーションが当たっていなかった**
  - 症状: 健康診断で「未適用のマイグレーション」。
  - 原因: Day65 で、マイグレーションの手順の5（開発用 DB に当てる）を抜かしていた。
  - 対策: 未適用が Day65 と Day66 の分だけであることを確かめてから、`dotnet ef database update` で当てた。
- **DB の表の一覧を固定したテストが落ちた**
  - 症状: `MigrationTests` が失敗した。
  - 対策: 4つの表（`stock_movements`・`stocks`・`stocktake_lines`・`stocktakes`）を一覧に足した。
- **新しく作ったファイルの改行が LF だった**
  - 対策: リポジトリのほかのファイルに合わせて CRLF に直した。

## 気づき・発見

- **PR #39 も、CI 1回・AI レビュー1回で終わった。** 「マージ可」の後は翌日に回す、の試みは4本続けて効いている。
- **AI レビューの Minor 2 は、対照実験で狙っていなかった分岐。** 「在庫の行が無ければ作る」の「ある時」は、実在庫0の行が残る場合にしか通らない。Y23（作った行を保存しない）は流したが、「あるのに作る」誤りは流していない。
- **健康診断は、作業の抜けも見つける。** 前日の手順の抜けを、翌朝の健康診断が拾った。マイグレーションを作った日は、当てるまでを済ませる。

## 成果物

**sales-core**（タグ `day66`）
- [docs/decisions/2026-12-08.md](https://github.com/kiyo015/sales-core/blob/day66/docs/decisions/2026-12-08.md)（新規。本人の決定4件）
- [src/SalesCore.Domain/Stock.cs](https://github.com/kiyo015/sales-core/blob/day66/src/SalesCore.Domain/Stock.cs)（新規）
- [src/SalesCore.Domain/Stocktake.cs](https://github.com/kiyo015/sales-core/blob/day66/src/SalesCore.Domain/Stocktake.cs)（新規）
- [src/SalesCore.Application/InventoryUseCases.cs](https://github.com/kiyo015/sales-core/blob/day66/src/SalesCore.Application/InventoryUseCases.cs)（新規）
- [src/SalesCore.Application/InventoryContracts.cs](https://github.com/kiyo015/sales-core/blob/day66/src/SalesCore.Application/InventoryContracts.cs)（新規）
- [src/SalesCore.Infrastructure/Persistence/Migrations/20261208001458_AddStocksAndStocktakes.cs](https://github.com/kiyo015/sales-core/blob/day66/src/SalesCore.Infrastructure/Persistence/Migrations/20261208001458_AddStocksAndStocktakes.cs)（新規）
- [docs/migrations/2026-12-08-AddStocksAndStocktakes.sql](https://github.com/kiyo015/sales-core/blob/day66/docs/migrations/2026-12-08-AddStocksAndStocktakes.sql)（新規）
- [src/SalesCore.Infrastructure/Persistence/SalesCoreDbContext.cs](https://github.com/kiyo015/sales-core/blob/day66/src/SalesCore.Infrastructure/Persistence/SalesCoreDbContext.cs)（棚卸の明細を直すと版数を上げる）
- [tests/SalesCore.Domain.Tests/InventoryTests.cs](https://github.com/kiyo015/sales-core/blob/day66/tests/SalesCore.Domain.Tests/InventoryTests.cs)（新規）
- [tests/SalesCore.Integration.Tests/InventoryTests.cs](https://github.com/kiyo015/sales-core/blob/day66/tests/SalesCore.Integration.Tests/InventoryTests.cs)（新規）
- [tests/SalesCore.Integration.Tests/PermissionTests.cs](https://github.com/kiyo015/sales-core/blob/day66/tests/SalesCore.Integration.Tests/PermissionTests.cs)（「棚卸」の行）
- [docs/domain/business-rules.md](https://github.com/kiyo015/sales-core/blob/day66/docs/domain/business-rules.md)（「6. 在庫」）
- [docs/domain/er-diagram.md](https://github.com/kiyo015/sales-core/blob/day66/docs/domain/er-diagram.md)
- [docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md](https://github.com/kiyo015/sales-core/blob/day66/docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md)
- [kiyo015/sales-core#39](https://github.com/kiyo015/sales-core/pull/39)

**Study**（タグ `day66`）
- [2026-12-08/summary.md](https://github.com/kiyo015/vibe-coding-study/blob/day66/2026-12-08/summary.md)
- [2026-12-08/summary.html](https://github.com/kiyo015/vibe-coding-study/blob/day66/2026-12-08/summary.html)
- [study_plan_next_month.md](https://github.com/kiyo015/vibe-coding-study/blob/day66/study_plan_next_month.md)

## 次回予告

**Day67 — 出荷と在庫の連動。**
- 作業の前に聞く: 段階3までに出荷を指示したまま確定していない数を、引当として数えるか。足りない時に画面に何を出すか。
- 出荷の指示で引当（使える数が足りなければ 409）、確定で出庫、指示の取消で引当を戻す。同時の指示で使える数を超えないことを確かめる。
- 決定1の続き: 棚卸を実施中の倉庫からは出荷できなくする。棚卸の開始と出荷の確定が同時に来た時を確かめる。
- 完了条件: 在庫が足りない受注は API でも画面でも出荷を指示できず、同時の指示でも使える数を超えない。

- **持ち越し:**
  - PR #39 の AI レビューの Minor 3件。
  - 本人の操作: 開発用の購買の利用者（パスワードは user-secrets。Day71 までに相談）。dev-guard 1.4.1 への入れ直し（済んでいれば不要）。
  - `ApiAuthenticationTests` の一時的な失敗（見張る）。
  - これまでの持ち越し（PR #27・#16・#19 の残り、一覧のページ分けなど）。
