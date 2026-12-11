# Day69 学習記録（2026-12-11）— 発注（Domain・永続化・API）、応答の言語の崩れでやり直し

基幹システム開発計画の55日目。段階4（購買と在庫）の6日目で、2週目の最初の日。

- **決めたこと:** 作業の前に本人に4件を聞いた。どれも推奨の案に決まった。
- **作ったこと:**
  - 発注の Domain・DB（マイグレーション `AddPurchaseOrders`）・API を作った。
  - PR #41 の Minor 5件に対応した。
- **やり直したこと:** 一度 PR #42 まで出したが、作業中の応答（途中経過と報告）が途中から英語になっていた。本人の指示で Day69 の開始直後（決定の記録のコミット）まで戻し、実装からやり直して PR #43 を出した。
- **確かめたこと:**
  - テストは965件が合格した（Day68 から42件増）。
  - 対照実験は30通り流し、25通りを検出した。
  - CI は1回目に棚卸の画面のテストで落ちた。テストの待ち方を直した。
  - AI レビューの1回目は「修正後マージ可」で、Important 2件を直した。2回目で「マージ可」になった。

## 今日行った処理

### 1. 作業の前に、本人に4件を聞いた

sales-core の `docs/decisions/2026-12-11.md` に記録した。やり直しでも、この記録はそのまま残した（本人の回答で、手で書いた記録は書き直さない）。

| 論点 | 決定 |
|---|---|
| 発注の承認 | 承認なし。購買が登録すると発注済 |
| 発注の取消 | 入荷が1件も無い時（発注済）だけ |
| 発注日 | 入力する。日本時間の今日まで。過去の日付ならその日に有効な仕入単価 |
| 入荷する倉庫と納期 | 倉庫は発注に1つ。納期は持たない |

### 2. やり直し（PR #42 を閉じて PR #43）

PR #42 を出した後、本人から「途中から英語になっているので Day69 実行前に戻してやり直し」と言われた。コード・文書・PR の本文は日本語だったが、チャットの途中経過と「Day69で行ったこと」の報告が英語になっていた。

戻す範囲は本人に3点を聞いて決めた（どれも推奨の案）。

| 論点 | 決定 | したこと |
|---|---|---|
| 決定の記録 | 残して実装からやり直す | 決定の記録のコミット（24a49e1）から作業のブランチを作り直した |
| 開発用 DB のマイグレーション | 戻す | `dotnet ef database update LinkShipmentsToStocks` で1つ前に戻し、2つの表とシーケンスを消した。やり直した後に当て直した |
| PR #42 とブランチ | 閉じてブランチを消す | 理由をコメントに書いて閉じ、GitHub のブランチを消した。手元のブランチは参照用に残し、本人に聞いてから消した |

やり直しでは、前回のコードをそのまま貼るのでなく、TDD の順をもう一度踏んだ。

1. Domain のテストを置き、中身の無い型（`NotImplementedException`）で流した。20件すべてが落ちた。前回の RED はコンパイルエラーで止まっただけで、テストが実行されて落ちるところは見ていなかった。
2. Domain を実装した（20件合格）。
3. 結合のテストと、コンパイルに要る足場（ER 図・EF の設定・DbSet・API の入出力・経路）を置き、中身の無いユースケースで流した。18件が落ちた。
4. ユースケース・権限・一意インデックスの理由を実装し、マイグレーションを作り直した。
5. PR #41 の Minor のテストを置き（Minor 1 は RED）、直した。

### 3. 発注の Domain・永続化・API

- **Domain（`PurchaseOrder`・`PurchaseOrderLine`）**
  - 状態は 発注済 → 一部入荷 → 入荷済、または取消。状態ごとにできる操作は次の表のとおりで、全8通りを `PurchaseOrderTests` で固定した。

    | 状態 | 取消 | 入荷 |
    |---|---|---|
    | 発注済 | できる | できる |
    | 一部入荷 | できない | できる |
    | 入荷済 | できない | できない |
    | 取消 | できない | できない |

  - 入荷の累計は発注の数量まで。1行でも超えれば、どの行も変えない（全行を確かめてから足す）。入荷の操作は Day70 で API から使う。
  - 発注日は日本時間の今日まで。明日の日付は拒む。
- **DB（マイグレーション `AddPurchaseOrders`）**
  - 表は `purchase_orders`（仕入先・倉庫・発注日・状態・番号）と `purchase_order_lines`（商品・数量・単価・入荷の累計）。
  - 番号は `PO-000001` の通し番号（シーケンス `purchase_order_number_seq`）。
  - 検査制約 `ck_purchase_order_lines_received`（0 ≤ 入荷の累計 ≤ 数量）。外部キーはすべて RESTRICT。
  - SQL（`docs/migrations/2026-12-11-AddPurchaseOrders.sql`）には DROP・CASCADE・データの INSERT が無いことを確かめた。開発用 DB に当てた。
- **API（`/purchase-orders`）**: 登録・一覧・照会・取消。単価は、明細で指定した値か、発注日に有効な仕入単価。どちらも無ければ 400。
- **権限**: 登録・取消は購買と管理者（`ManagePurchaseOrder`）。参照は全員。権限の表のテストで、発注の行を「操作がまだ無い行」から外し、ユースケースとの対応に移した。

### 4. PR #41 の Minor 5件

| # | 指摘 | 対応 |
|---|---|---|
| 1 | 棚卸の詳細で1行だけ「数える」を押すと、ほかの行に入れて送っていない数が消える | 送った行と、まだ欄の無い行だけ上書きする。テストを先に書き、「3」が null になって落ちるのを見てから直した |
| 2 | 同じ日の入出庫を記録の順に並べることを確かめるテストが無い | テストを足した。ただし検出は確率的（下の対照実験の M2） |
| 3 | 履歴の出荷の番号を相関サブクエリで引いている | 今の件数では直さず、上限と直し方を `ponytail:` のコメントに残した |
| 4 | 棚卸の詳細で、状態を表示の文字列「実施中」と比べている | `StocktakeView.IsInProgress` を足して、それで判定する |
| 5 | 棚卸の画面の操作の口を、経理と管理者で確かめていない | 経理（出ない）と管理者（出る）のテストを足した |

### 5. 対照実験（30通り）

コードにわざと誤りを入れて、テストが落ちるかを確かめた。数字は落ちたテストの件数。

| # | 入れた誤り | 結果 |
|---|---|---|
| D1 | 取消を一部入荷にも許す | Domain 1・結合 1 |
| D2 | 一部入荷では入荷を拒む | Domain 3 |
| D3 | 発注日の今日を拒む | Domain 14・結合 7 |
| D4 | 明日を許す | Domain 1・結合 1 |
| D5 | 明細なしを許す | Domain 1 |
| D6 | 全行を検査する前に反映する | Domain 1 |
| D7 | 1行入荷済で入荷済にする | Domain 1 |
| D8 | 残りちょうどの入荷を拒む | Domain 4 |
| D9 | 金額に数量を掛けない | Domain 1・結合 1 |
| D10 | 重複した明細を許す | Domain 1 |
| D11 | 入荷の状態の検査を外す | Domain 1 |
| D12 | ほかの発注の明細を許す | Domain 1 |
| U1 | 指定した単価を無視する | 結合 1 |
| U2 | 単価を今日の日付で引く | 結合 1 |
| U3 | 今日を UTC で決める | 結合 7 |
| U4 | 無効の仕入単価も読む | 通った（二重の守り） |
| U5 | ほかの仕入先の単価も読む | 通った（二重の守り） |
| U6 | 無効な仕入先も引く | 通った（想定どおり） |
| U7 | 一覧を古い順にする | 結合 1 |
| U8 | 取消を参照の権限で通す | 結合 2 |
| P1 | 経理に発注を許す | 結合 2 |
| P2 | 業務ルール集の表で、発注の行の購買を外す | 結合 2 |
| I1 | 明細の変更で発注の版数を上げない（`TouchRoots`） | 通った（今日の場面では効かない） |
| W1 | 数えると全行の欄を上書きする（Minor 1） | 結合 1 |
| W2 | 実施中を常に真にする（Minor 4） | 結合 2 |
| W3 | 棚卸を管理者に許さない（Minor 5） | 結合 2 |
| M2 | 同じ日の入出庫の順（`ThenBy`）を外す（Minor 2） | 通った（4回中2回だけ落ちる） |
| R1 | 省いた発注日を既定値にする（レビュー対応） | 結合 1 |
| R2 | 無効な倉庫も引く（レビュー対応） | 結合 1 |
| R3 | 無効な商品も引く（レビュー対応） | 結合 1 |

- **二重の守りで通った2通り（U4・U5）**: Domain の `SupplierPrice.UnitCostFor` も、無効の単価とほかの仕入先の単価を除いている。片方を外しても、もう片方が止める。
- **想定どおり通った U6**: 仕入先を無効にする操作がまだ無い。
- **今日の場面では効かない I1**: 取消と入荷が同時でも、入荷が状態（発注済 → 一部入荷）を変えるので、発注の版数はどのみち上がる。明細だけが変わる場面（状態の変わらない2回目の入荷どうしの同時）は Day70 で確かめる。
- **確率的にしか検出しない M2**: 同じ日の行の並びは DB の実行計画しだいで、`ThenBy` を外しても落ちたのは4回中2回。正しい実装で落ちることは無い。確実に確かめるには SQL の `ORDER BY` を見るしかなく、今はしない。テストのコメントと設計書に書いた。

### 6. CI と AI レビュー（PR #43）

- **CI の1回目: 棚卸の画面のテストが落ちた。**
  - 落ちたのは、今日足した「購買と管理者には_始める_数える_確定_中止の口が出る」（購買の場合）。詳細の画面の `.status` が10秒待っても出なかった。
  - 原因: テストは「始める」の欄が出たことだけを待ってから、詳細の画面を開いていた。欄は権限だけで先に出るので、一覧の読み込みがまだ終わっていないことがある。テストのセッションはテストのトランザクションに入るために1本の DB 接続を分け合っており、一覧と詳細の読み込みが重なると詳細が読めない。本番は操作ごとに接続が別なので起きない。
  - 直し方: 一覧の行が読み終わるのを待ってから詳細を開く（既存の「営業と経理」のテストと同じ）。手元で10回流して10回合格した。
  - 重なりをわざと起こして再現することはできなかった。原因は、失敗の内容と既存のテストの書き方から推したもの。PR #42 の対照実験で2回出た「管理者の場合の10秒待ち」も、これが原因と考えている。
- **AI レビューの1回目は「修正後マージ可」（$0.7283、52秒）。** Important 2件を同じ PR で直した。

  | 指摘 | 直し方 |
  |---|---|
  | 発注日を省くと 0001-01-01 で登録できる。単価を明細で入れると、仕入単価の検査でも止まらない。設計書の「省いた入力」の観点に反する | `OrderedOn` を `DateOnly?` にし、省いたら「発注日を入れる」の 400 で拒む（入金日・見積日と同じ）。テストを先に書き、201 Created で保存されるのを見てから直した |
  | 無効な倉庫・無効な商品で拒むテストが無い。無効を除く条件を外しても、どのテストも落ちない | テストを2件足した。R2・R3 で、外すと落ちることを確かめた |

- **2回目は「マージ可」（$0.7315、48秒）。** Critical・Important は0件。CI は2回目に2つとも成功した。
- Minor は Day70 に回した（段階4で試すこと3）。2回のレビューで重なるものをまとめると5件。
  - 業務ルール集「9. この文書で決めていないこと」に、一部入荷の残りの扱いを足す。
  - 入荷のユースケースで明細の商品も読み込む。読み忘れると、超過の時に 409 でなく 500 になる。
  - 発注の一覧で、番号を別の問い合わせで読み直している。
  - 購買の Domain が、数量・単価の検査に販売の型（`SalesOrderLine`）を呼んでいる。
  - 同じ日の入出庫の順のテストは確率的にしか検出しない（記録として残すだけで足りる、という指摘）。

## 今日学んだこと

- **応答の言語は、文脈が切れる場面で崩れる。** 崩れたのは、会話の要約を挟んだ後、バックグラウンドの完了の通知の後、「途中経過を一言で」と促された時だった。ファイルは日本語のままでも、応答が英語になっただけで1日分のやり直しになった。記憶（メモリ）に「途中経過・報告も必ず日本語」と残した。それでもやり直しの後に1回、短い応答が英語になった。
- **やり直しは、前回より良くする機会になる。** 前回の Domain の RED はコンパイルエラーで止まっただけだった。中身の無い型を置けば、テストが実行されて落ちるところまで見られる。同じ実装に戻るとしても、TDD の順を踏み直す意味がある。
- **テストの中だけで起きる競合がある。** テストのセッションが1本の接続を分け合うのは、書いたデータをテストの終わりに取り消すため。そのせいで、画面の2つの読み込みが重なるとテストだけが落ちる。待つ条件は「画面に何かが出た」でなく「読み込みが終わった」にする。権限だけで出る欄は、読み込みの終わりの合図にならない。
- **対照実験で「落ちる」は確率的なことがある。** `ThenBy` を外した M2 は、手で1回試した時は落ちたが、実験の台本では落ちなかった。1回落ちただけで「検出できる」とは言えない。DB の行の並びのように実行計画しだいのものは、何回か流して確かめる。
- **作り直したマイグレーションの ID が、テスト用 DB とぶつかる。** 開発用 DB は戻したが、テスト用 DB（`_test`）には前回の ID が当たったままだった。接続文字列を見ずに戻す手が無いので、新しく作ったマイグレーションが前回と ID 以外一致することを確かめてから、前回の ID のファイルを使った。

## つまずき

- **応答が英語になり、Day69 をやり直した**
  - 症状: 要約の後の途中経過と、Day69 の報告が英語になった。
  - 対策: 本人に戻す範囲を聞いて、実装からやり直した。記憶に残した。
- **作り直したマイグレーションで、結合テストが38件すべて 1ms で落ちた**
  - 原因: テスト用 DB に前回のマイグレーションの表が残っていた（`42P07: リレーション "purchase_order_number_seq" はすでに存在します`）。
  - 対策: 前回のファイルと ID 以外が一致することを確かめて、前回の ID のファイルを使った。
- **`git show` で取り出したファイルの改行が LF になった**
  - 原因: `git show` は改行を作業ツリーの形に直さない。
  - 対策: `git checkout <ブランチ> -- <パス>` で取り直した（CRLF になる）。
- **対照実験の後に `--no-build` で流すと、最後の誤りが入った dll のまま落ちた（PR #42 の作業中）**
  - 対策: 実験の台本の最後でビルドし直すようにした。やり直しでは起きなかった。
- **CI で、今日足した画面のテストが落ちた**
  - 原因と対策: 上の「6.」。

## 気づき・発見

- **AI レビューが「省いた入力」を見つけた。** 段階4の設計書に「省いた入力: 数・日付・コードを省いた時に、黙って既定値（0・0001-01-01）にならないこと」と書いてあり、毎日の「まだ通らない経路」にも入れる約束だった。今日の書き出しでは単価と仕入先・倉庫は省いたが、発注日を省くことは抜けていた。レビューの基準が設計書を読んで突き合わせている。
- **二重の守りは、対照実験では「通る」と出る。** U4・U5 は、ユースケースと Domain の両方で除いているので、片方を外しても落ちない。守りが弱いのでなく強い印。ただし、どちらが本当の守りかはテストだけでは分からない。

## 成果物

**sales-core**（タグ `day69`）
- [docs/decisions/2026-12-11.md](https://github.com/kiyo015/sales-core/blob/day69/docs/decisions/2026-12-11.md)（新規。本人の決定4件）
- [src/SalesCore.Domain/PurchaseOrder.cs](https://github.com/kiyo015/sales-core/blob/day69/src/SalesCore.Domain/PurchaseOrder.cs)（新規。発注と発注明細、状態×操作）
- [src/SalesCore.Application/PurchaseOrderUseCases.cs](https://github.com/kiyo015/sales-core/blob/day69/src/SalesCore.Application/PurchaseOrderUseCases.cs)（新規。登録・一覧・照会・取消）
- [src/SalesCore.Application/PurchaseOrderContracts.cs](https://github.com/kiyo015/sales-core/blob/day69/src/SalesCore.Application/PurchaseOrderContracts.cs)（新規）
- [src/SalesCore.Application/Permissions.cs](https://github.com/kiyo015/sales-core/blob/day69/src/SalesCore.Application/Permissions.cs)（`ManagePurchaseOrder`）
- [src/SalesCore.Application/OperationError.cs](https://github.com/kiyo015/sales-core/blob/day69/src/SalesCore.Application/OperationError.cs)（発注番号）
- [src/SalesCore.Api/Program.cs](https://github.com/kiyo015/sales-core/blob/day69/src/SalesCore.Api/Program.cs)（`/purchase-orders`）
- [src/SalesCore.Infrastructure/Persistence/Configurations.cs](https://github.com/kiyo015/sales-core/blob/day69/src/SalesCore.Infrastructure/Persistence/Configurations.cs)
- [src/SalesCore.Infrastructure/Persistence/Migrations/20261211020605_AddPurchaseOrders.cs](https://github.com/kiyo015/sales-core/blob/day69/src/SalesCore.Infrastructure/Persistence/Migrations/20261211020605_AddPurchaseOrders.cs)（新規）
- [docs/migrations/2026-12-11-AddPurchaseOrders.sql](https://github.com/kiyo015/sales-core/blob/day69/docs/migrations/2026-12-11-AddPurchaseOrders.sql)（新規）
- [src/SalesCore.Web/Components/Pages/Inventory/StocktakeDetail.razor](https://github.com/kiyo015/sales-core/blob/day69/src/SalesCore.Web/Components/Pages/Inventory/StocktakeDetail.razor)（Minor 1・4）
- [src/SalesCore.Application/InventoryUseCases.cs](https://github.com/kiyo015/sales-core/blob/day69/src/SalesCore.Application/InventoryUseCases.cs)（Minor 3・4）
- [tests/SalesCore.Domain.Tests/PurchaseOrderTests.cs](https://github.com/kiyo015/sales-core/blob/day69/tests/SalesCore.Domain.Tests/PurchaseOrderTests.cs)（新規。20件）
- [tests/SalesCore.Integration.Tests/PurchaseOrderApiTests.cs](https://github.com/kiyo015/sales-core/blob/day69/tests/SalesCore.Integration.Tests/PurchaseOrderApiTests.cs)（新規）
- [tests/SalesCore.Integration.Tests/PermissionTests.cs](https://github.com/kiyo015/sales-core/blob/day69/tests/SalesCore.Integration.Tests/PermissionTests.cs)
- [tests/SalesCore.Integration.Tests/ApiPermissionMatrixTests.cs](https://github.com/kiyo015/sales-core/blob/day69/tests/SalesCore.Integration.Tests/ApiPermissionMatrixTests.cs)
- [tests/SalesCore.Integration.Tests/InventoryPageTests.cs](https://github.com/kiyo015/sales-core/blob/day69/tests/SalesCore.Integration.Tests/InventoryPageTests.cs)（Minor 1・5、CI で落ちた待ち方の直し）
- [tests/SalesCore.Integration.Tests/ShipmentStockTests.cs](https://github.com/kiyo015/sales-core/blob/day69/tests/SalesCore.Integration.Tests/ShipmentStockTests.cs)（Minor 2）
- [docs/domain/business-rules.md](https://github.com/kiyo015/sales-core/blob/day69/docs/domain/business-rules.md)（「5. 購買」と「役割」の注記）
- [docs/domain/er-diagram.md](https://github.com/kiyo015/sales-core/blob/day69/docs/domain/er-diagram.md)（「3. 購買」）
- [docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md](https://github.com/kiyo015/sales-core/blob/day69/docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md)（決定4件、完了の確かめ方、まだ通らない経路）
- [kiyo015/sales-core#43](https://github.com/kiyo015/sales-core/pull/43)（マージした PR）、[kiyo015/sales-core#42](https://github.com/kiyo015/sales-core/pull/42)（閉じた PR）

**Study**（タグ `day69`）
- [2026-12-11/summary.md](https://github.com/kiyo015/vibe-coding-study/blob/day69/2026-12-11/summary.md)
- [2026-12-11/summary.html](https://github.com/kiyo015/vibe-coding-study/blob/day69/2026-12-11/summary.html)
- [study_plan_next_month.md](https://github.com/kiyo015/vibe-coding-study/blob/day69/study_plan_next_month.md)（Day69 の実測）

## 次回予告

**Day70 — 入荷・検収と仕入の計上。**
- 分割入荷（発注明細の数量で累計の差分）。検収で合格した数だけ仕入を計上して入庫する。
- 仕入の取消は赤黒。入庫も打ち消す。
- 完了条件: 分割入荷と検収で、仕入の額と在庫の数が、手で計算した表と一致する。
- 持ち越し:
  - PR #43 の Minor 5件。とくに、入荷のユースケースで明細の商品を読み込み、超過の 409 を結合テストで確かめる。
  - 状態の変わらない入荷どうしの同時で、`TouchRoots`（明細の変更で発注の版数を上げる）が効くことを確かめる。
  - 実施中の棚卸がある倉庫への入荷を止める（2026-12-08 本人の決定）。
