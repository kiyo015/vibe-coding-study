# Day70 学習記録（2026-12-14）— 入荷・検収と仕入の計上

基幹システム開発計画の56日目。段階4（購買と在庫）の7日目。

- **決めたこと:** 本人に9件を聞いた。作業の前に4件、設計の途中で2件ずつ2回、AI レビューの指摘から1件。どれも推奨の案に決まった。
- **作ったこと:**
  - 入荷・検収と仕入の Domain・DB（マイグレーション2つ）・API を作った。仕入日は検収日で、取消は赤黒。
  - PR #43 の Minor 5件に対応した（直したのは3件）。
- **確かめたこと:**
  - テストは998件が合格した（Day69 から33件増）。
  - 対照実験は42通り流し、38通りを最初から検出した。通った2通りは、テストを足して検出した。
  - 完了条件のテスト（分割入荷と検収で、仕入の額と在庫の数が手で計算した表と一致する）が通った。
- **レビューで直したこと:** AI レビューの1回目は Critical 1件だった。仕入の額を明細ごとに丸めていて、業務ルール集の「累計差分」に反していた。手で計算した表と対照実験40通りでは見つからなかった。2回目は Important 1件だった。発注の状態が戻ることを、私が本人に聞かずに決めていた。本人に聞いて決定に加えた。3回目で「マージ可」になった。

## 今日行った処理

### 1. 本人に9件を聞いた

sales-core の `docs/decisions/2026-12-14.md` に記録した。

| 論点 | 決定 |
|---|---|
| 仕入日 | 検収日。入荷した日には、仕入も在庫も動かない |
| 検収で不合格の数 | 発注の残りに戻す。同じ発注で入荷し直せる |
| 仕入の消費税を丸める単位 | 仕入先の請求書ごと・税率ごと。仕入は税抜で持ち、明細に税率を写す。丸めるのは Day72 |
| 仕入の取消の役割 | 購買と管理者。役割の表に「仕入の取消」の行を足した |
| 棚卸中の止め | 検収だけ止める。入荷は受け付ける |
| 仕入の取消と発注 | 取り消した数を発注の残りに戻す |
| 入荷日と検収日 | どちらも入力し、日本時間の今日まで |
| 赤伝の日付 | 取り消した日（日本時間の今日） |
| 入荷の累計が0に戻った発注の状態 | 累計から決め直す。発注済に戻り、取り消せる。状態が戻るのは購買の発注だけの例外（AI レビューの2回目の後に聞いた） |

- 5〜8件目は、最初の4件の答えから出てきた。9件目は、AI レビューの2回目の Important から聞いた（下の「5.」）。
- 2026-12-08 の決定は「棚卸中は出荷の確定と入荷を止める」だった。仕入日が検収日になり、在庫が動くのは検収の時になったので、止める操作を聞き直した。

### 2. 入荷・検収と仕入

- **流れ**: 発注 → 入荷（`GR-000001`。在庫も仕入も動かない）→ 検収（合格の数を入れる）→ 仕入（`PU-000001`）と入庫。
- **検収**:
  - 入荷の全行に合格の数を1度ずつ入れる。合格の数は0から入荷数まで、小数3桁まで。
  - 1行でも誤りがあれば、どの行も変えない。
  - 不合格の数は発注の残りに戻す。全部不合格なら仕入は立たない。
  - 累計が全部戻った発注は「発注済」に戻り、取り消せる。はじめは「残りに戻す」の決定から私が決めた既定だった。レビューの指摘で本人に聞き、決定になった。
- **仕入**:
  - 単価は発注明細の単価、税率は検収日の税率を写す。
  - 額は累計差分（下の「5.」で直した）。
  - 仕入の数だけ、検収日に発注の倉庫へ入庫する（入出庫の理由「仕入」）。在庫の行が無い商品は作る。
- **取消（赤黒）**:
  - 赤伝は取り消した日の日付で、数も金額も負。入庫を打ち消す出庫を作る（理由「仕入の取消」）。
  - 取り消した数は発注の残りに戻す。
  - 赤伝と、取り消し済みの仕入は取り消せない。実在庫が足りなければ取り消せない。
- **棚卸**:
  - 実施中の棚卸がある倉庫では、検収と仕入の取消を止める。
  - 棚卸日以前の日付の検収も止める。
  - 棚卸の読み込みを `SalesOrderUseCases.StocktakesAsync` にまとめ、出荷の確定と共通にした。
- **DB**:
  - マイグレーション `AddGoodsReceiptsAndPurchaseRecords` で4つの表を作った。
  - 検査制約 `ck_goods_receipt_lines_quantity` で、合格の数を0から入荷数までにした。
  - 赤伝が指す元の仕入は一意。
  - SQL を読んで確かめてから、開発用 DB に当てた。
- **API**: 入荷・入荷の一覧・入荷の照会・検収・仕入の照会・仕入の取消の6本。権限は `ReceiveGoods`・`CancelPurchase`（購買と管理者）。

### 3. PR #43 の Minor 5件

| # | 指摘 | 対応 |
|---|---|---|
| 1 | 業務ルール集「9.」に、一部入荷の発注で残りを入荷しない時の扱いが無い | 足した |
| 2 | 入荷のユースケースで明細の商品を読み込んでいない。超過の時に 409 でなく 500 になる | 読み込み、超過の 409（商品コード付き）を結合テストで確かめた |
| 3 | 発注の一覧で、番号を別の問い合わせで読み直している | 1回の射影で読む |
| 4 | 購買の Domain が、販売の型（`SalesOrderLine`）の検査を呼んでいる | 今のまま。購買の明細も同じ決まりなので、呼び先は1つでよい |
| 5 | 同じ日の入出庫の順のテストは確率的にしか検出しない | 記録だけ |

### 4. 対照実験（42通り）

コードにわざと誤りを入れて、テストが落ちるかを確かめた。数字は落ちたテストの件数。G・O は Domain、U はユースケース、P は権限、I は同時の操作、W は表記、C はレビュー対応。

| # | 入れた誤り | 結果 |
|---|---|---|
| G1 | 検収済の入荷をもう一度検収できる | Domain 1 |
| G2 | 検収日に入荷日の前日を許す | Domain 1 |
| G3 | 検収日に明日を許す | Domain 1・結合 1 |
| G4 | 検収日の今日を拒む | Domain 9・結合 4 |
| G5 | 全行に入れなくてよい | Domain 1 |
| G6 | 同じ行を2度許す | Domain 1 |
| G7 | ほかの入荷の行を許す | Domain 1 |
| G8 | 入荷数を超える合格を許す | Domain 2 |
| G9 | 負の合格を許す | Domain 1 |
| G10 | 小数4桁を許す | Domain 1 |
| G11 | 合格の数を確かめない | Domain 4 |
| G12 | 不合格を残りに戻さない | Domain 3・結合 3 |
| G13 | 合格0の明細も仕入に入れる | Domain 1・結合 1 |
| G14 | 全部不合格でも仕入を立てる | Domain 1・結合 1 |
| G15 | 金額を入荷数で計算する | 結合 2 |
| G16 | 仕入日を入荷日にする | 結合 1 |
| G17 | 赤伝を元の仕入日にする | Domain 1・結合 1 |
| G18 | 取消で発注に戻さない | Domain 3・結合 1 |
| G19 | 取り消し済みの印を付けない | Domain 2・結合 1 |
| G20 | 赤伝の取消を許す | Domain 1・結合 1 |
| G21 | ほかの倉庫の在庫の行を使う | Domain 1 |
| G22 | 赤伝の理由も「仕入」にする | Domain 1・結合 1 |
| O1 | 入荷日に発注日の前日を許す | Domain 1 |
| O2 | 入荷日に明日を許す | Domain 1・結合 1 |
| O3 | 全部戻っても発注済にしない | Domain 2・結合 2 |
| U1 | 棚卸中も検収できる | 結合 1 |
| U2 | 取消の棚卸の検査を外す | 結合 1 |
| U3 | 検収の今日を UTC で決める | 結合 4 |
| U4 | 入荷の今日を UTC で決める | 結合 11 |
| U5 | 税率を今日の日付で引く | 通った → テストを足して結合 1 |
| U6 | 新しい在庫の行を保存しない | 結合 3 |
| U7 | 入荷で商品を読まない（Minor 2） | 結合 1 |
| U8 | 省いた合格の数を0にする | 結合 1 |
| U9 | 省いた検収日を今日にする | 結合 1 |
| U10 | 入荷の仕入に赤伝も数える | 通った → テストを足して結合 1 |
| P1 | 経理に入荷を許す | 結合 2 |
| P2 | 取消を参照の権限で通す | 結合 2 |
| P3 | 業務ルール集の表で、仕入の取消に経理を足す | 結合 2 |
| I1 | 明細の変更で発注の版数を上げない（`TouchRoots`） | 結合 1 |
| W1 | 「仕入の取消」の表記を外す | 結合 1 |
| C1 | 金額を明細ごとに丸める（レビュー対応） | Domain 1・結合 3 |
| C2 | 赤伝を元の仕入の負にする（レビュー対応） | Domain 1・結合 3 |

- **U5（税率を今日で引く）**:
  - テストの税率はどの日も同じなので、検収日で引いても今日で引いても同じ値になった。
  - 標準の税率を 7/1 から 12% に改定し、6/30 の検収は 10%、7/1 の検収は 12% になるテストを足した。
- **U10（入荷の仕入に赤伝も数える）**:
  - 仕入を取り消した後に入荷を照会すると、仕入が2件（元と赤伝）見つかって 500 になる穴だった。
  - 取消の後に入荷を読み直す確認を足した。
- **I1（Day69 の申し送り）**: 一部入荷の発注に別の明細を同時に入荷するテストで、`TouchRoots` を外すと落ちることを確かめた。Day69 の場面では効かなかったが、今日の場面では効いた。
- C1・C2 は、レビューで直した後に足した2通り。

### 5. CI と AI レビュー（PR #44）

- **AI レビューの1回目は「修正後マージ可」（$0.9970、63秒）。Critical 1件。**
  - 指摘: 仕入の額を検収ごとに「単価 × 合格の数」で丸めている。業務ルール集「1.」は「分割入荷と仕入の返品も同じ規則（累計差分）」と決めている。33.33円 × 1個を3回検収すると、33円 × 3 ＝ 99円になり、一括の 100円と合わない。
  - 指摘は正しかった。業務ルール集「1.」にも、設計書にも、計画シートの Day70 の節（「分割入荷（発注明細の数量で累計差分）」）にも書いてあった。そのうえ私は業務ルール集「5.」に「明細ごとに四捨五入」と書き、文書の中に矛盾を作っていた。
- **直し方**:
  1. 1個ずつ3回検収するテストを Domain に足し、33・33・33 で落ちることを確かめた（RED）。
  2. 発注の明細に仕入の累計 `purchased_quantity` を持つ。仕入の累計は「合格の数 − 取り消した仕入の数」。
  3. 仕入の額を「動いた後の累計 × 単価」を丸めた額 −「動く前の累計 × 単価」を丸めた額にした。売上の分納と同じ形。結果は 33・34・33 で、一括の 100円と合う。
  4. 赤伝も累計差分にした。業務ルール集は、返品でも「全部返品しても売上が1円残る」のを防ぐため累計差分にしている。赤伝は元の仕入と1円違うことがある。たとえば3回のうち真ん中を取り消すと、元は 34円で赤伝は −33円（67 − 100）。全部取り消せば、仕入の合計は 0 に戻る。
  5. マイグレーション `AddPurchasedQuantityToPurchaseOrderLines` を足した。今ある仕入から累計を計算して入れる SQL も入れた。開発用 DB に当てた。
  6. API でも1個ずつ2回検収して取り消すテストを足した（33・34・−34）。累計が DB に保存され、次の検収と取消で使われることを確かめる。
- **AI レビューの2回目も「修正後マージ可」（$1.0505、66秒）。Critical は0件、Important 1件。**
  - 指摘: 入荷の累計が0に戻った発注が発注済に戻り、取り消せる。これは 2026-12-11 の決定（取消は入荷が1件も無い時だけ）とも、業務ルール集の「状態は逆戻りもしない」とも食い違う。今日の決定は「数を残りに戻す」までで、状態を戻すことは本人に聞いていない。
  - 指摘は正しかった。Day70 の報告では「私が決めた点」として書いたが、決定の記録には無かった。
  - 本人に聞き、「累計から決め直す」（今の実装のまま）に決まった。全部不合格で仕入先が再納品しない発注を閉じられるため。
  - 決定の記録に9件目として足した。取消の条件を「入荷の累計が0の時」と言い直し、状態が戻るのは購買の発注だけの例外と、業務ルール集・設計書・Domain の注記に書いた。
  - Minor 6件のうち5件は、その場で直した。
    - ER 図の仕入明細の金額の注記、Domain テストの名前（どちらも「明細ごとに四捨五入」のままだった）
    - 同時の取消の注記（版数より一意インデックスが先に止める）
    - 赤伝の仕入先を元の仕入から取る
    - PR の本文に2つ目のマイグレーションを書く
- **3回目は「マージ可」（$1.1043、82秒）。** Critical・Important は0件。CI は3回とも2つとも成功した。スカッシュマージした（f114c79）。
- 翌日に回した Minor（段階4で試すこと3）:
  - 1回目から: 入荷の一覧の N+1 のコメント、テストの `_ = nut;`、仕入明細の符号の検査制約
  - 2回目・3回目から: 全部不合格の行の商品の税率も引いている（任意）。棚卸の検査が検収日の検査より先に走り、棚卸中に明日の検収日を送ると 400 でなく 409 になる。開発用 DB の、直す前に立てた仕入は累計差分でない（あれば一言残す）

## 今日学んだこと

- **決まりは文書に書いてあっても、意識から抜けると実装で落ちる。** 朝の質問は「仕入日」「消費税の丸め」など、まだ決まっていないことに向けた。明細の金額の決まり（累計差分）は 2026-09-30 から決まっていたので、質問にも、実装の時に読み返す範囲にも入らなかった。そのうえ業務ルール集「5.」に自分で逆のことを書いた。決まっていることこそ、作る前に業務ルール集の該当の節を読み返す。
- **手で計算した表が、誤りを見分けられないことがある。** 完了条件の表は、お茶を5個と1個に分けて検収した。この数では、明細ごとに丸めても（167 + 33）累計差分でも（167 + 33）同じ 200円になる。表は「丸め方が違えば額も変わる数」を選ばないと、証拠にならない。業務ルール集の例（33.33円 × 1個を3回）が、まさにその数だった。
- **対照実験は、自分が意識した決まりの中でしか誤りを作れない。** 40通りの誤りは私が思いついたもので、「金額を明細ごとに丸める」は入っていなかった。正しい形だと思い込んでいたから。AI レビューは業務ルール集・設計書と実装を突き合わせるので、意識の外の決まりを拾えた。
- **1つの誤りが2つの検査制約に同時に反すると、DB はどちらか一方の名前しか返さない。** 入荷の累計を −1 にすると、「入荷の累計 ≥ 0」と「仕入の累計 ≤ 入荷の累計」の両方に反し、新しい方の名前が返った。制約を「0 ≤ 仕入の累計」「仕入の累計 ≤ 入荷の累計 ≤ 数量」に分け直した。守る範囲は同じで、1つの誤りが当たるのは1つの制約だけになる。
- **私が決めた既定は、文書に決定として残っていなければ、あとで食い違いになる。** 「発注済に戻り取り消せる」は報告に書いただけで、決定の記録にも業務ルール集の取消の箇条にも反映していなかった。既定を決めたら、その場で本人に聞くか、少なくとも食い違う文書の箇所を直す。
- **同じ取消を同時に2回しても、止めるのは版数より一意インデックスが先だった。** 赤伝が指す元の仕入は一意なので、後の保存は `DbUpdateConcurrencyException` でなく、一意インデックスの `DbUpdateException` で止まる。テストは、制約の名前を確かめる形にした。

## つまずき

- **テスト用 DB に、直す前のマイグレーションが当たったままだった**
  - 症状: 検査制約を分け直した後も、テストが古い制約の名前で落ちた。
  - 原因: マイグレーションを作った直後にテストを流したので、テスト用 DB（`_test`）には直す前の版が当たっていた。fixture は、当たっているマイグレーションをもう一度は流さない。
  - 対策: 使い捨てのテストを置き、fixture の接続から `IMigrator` で1つ前まで戻して当て直した（DB の名前が `_test` で終わることを確かめてから）。接続文字列は見ていない。終わったらテストのファイルを消した。Day69 は「ID 以外一致」を確かめて前回のファイルを使う形で避けたが、今日はファイルの中身を変えたので、その手は使えなかった。
- **`TaxRate` は構造体なので `??` が使えず、コンパイルエラーになった**
  - 対策: `TryGetValue` にした。
- **対照実験の台本を `&` 付きで始め、完了の通知がすぐに来た**
  - 対策: 結果のファイルを見張る Monitor で追った。Monitor が30分で切れたので、終わった時だけ知らせる待ちに置き直した。42通りの実験に約1時間かかった。

## 気づき・発見

- **計画シートには最初から答えが書いてあった。** Day70 の節は「分割入荷（発注明細の数量で累計差分）」と書いていた。朝に読んだのは申し送りと完了条件で、作る中身の行は読み流していた。
- **「1円」の決まりは、販売で一度決めたら購買にも効く。** 業務ルール集「1.」は販売の時に決めたが、「分割入荷と仕入の返品も同じ規則」と購買まで書いてあった。段階4は「購買は販売の形を写す」方針なので、販売の決まりのうち購買にも書いてあるものを、作る前に洗い出すべきだった。

## 成果物

**sales-core**（タグ `day70`）
- [docs/decisions/2026-12-14.md](https://github.com/kiyo015/sales-core/blob/day70/docs/decisions/2026-12-14.md)（新規。本人の決定9件）
- [src/SalesCore.Domain/GoodsReceipt.cs](https://github.com/kiyo015/sales-core/blob/day70/src/SalesCore.Domain/GoodsReceipt.cs)（新規。入荷・検収・仕入・赤伝）
- [src/SalesCore.Domain/PurchaseOrder.cs](https://github.com/kiyo015/sales-core/blob/day70/src/SalesCore.Domain/PurchaseOrder.cs)（入荷日、残りに戻す、仕入の累計と累計差分）
- [src/SalesCore.Domain/Stock.cs](https://github.com/kiyo015/sales-core/blob/day70/src/SalesCore.Domain/Stock.cs)（入出庫の理由「仕入」「仕入の取消」）
- [src/SalesCore.Application/PurchaseOrderUseCases.cs](https://github.com/kiyo015/sales-core/blob/day70/src/SalesCore.Application/PurchaseOrderUseCases.cs)（入荷・検収・仕入の照会と取消）
- [src/SalesCore.Application/PurchaseOrderContracts.cs](https://github.com/kiyo015/sales-core/blob/day70/src/SalesCore.Application/PurchaseOrderContracts.cs)
- [src/SalesCore.Application/SalesOrderUseCases.cs](https://github.com/kiyo015/sales-core/blob/day70/src/SalesCore.Application/SalesOrderUseCases.cs)（棚卸の読み込みを共通に）
- [src/SalesCore.Application/Permissions.cs](https://github.com/kiyo015/sales-core/blob/day70/src/SalesCore.Application/Permissions.cs)（`ReceiveGoods`・`CancelPurchase`）
- [src/SalesCore.Api/Program.cs](https://github.com/kiyo015/sales-core/blob/day70/src/SalesCore.Api/Program.cs)（6本の経路）
- [src/SalesCore.Infrastructure/Persistence/Configurations.cs](https://github.com/kiyo015/sales-core/blob/day70/src/SalesCore.Infrastructure/Persistence/Configurations.cs)
- [src/SalesCore.Infrastructure/Persistence/Migrations/20261214012539_AddGoodsReceiptsAndPurchaseRecords.cs](https://github.com/kiyo015/sales-core/blob/day70/src/SalesCore.Infrastructure/Persistence/Migrations/20261214012539_AddGoodsReceiptsAndPurchaseRecords.cs)（新規）
- [src/SalesCore.Infrastructure/Persistence/Migrations/20261214071802_AddPurchasedQuantityToPurchaseOrderLines.cs](https://github.com/kiyo015/sales-core/blob/day70/src/SalesCore.Infrastructure/Persistence/Migrations/20261214071802_AddPurchasedQuantityToPurchaseOrderLines.cs)（新規。レビュー対応）
- [docs/migrations/2026-12-14-AddGoodsReceiptsAndPurchaseRecords.sql](https://github.com/kiyo015/sales-core/blob/day70/docs/migrations/2026-12-14-AddGoodsReceiptsAndPurchaseRecords.sql)（新規）
- [docs/migrations/2026-12-14-AddPurchasedQuantityToPurchaseOrderLines.sql](https://github.com/kiyo015/sales-core/blob/day70/docs/migrations/2026-12-14-AddPurchasedQuantityToPurchaseOrderLines.sql)（新規）
- [tests/SalesCore.Domain.Tests/GoodsReceiptTests.cs](https://github.com/kiyo015/sales-core/blob/day70/tests/SalesCore.Domain.Tests/GoodsReceiptTests.cs)（新規。18件）
- [tests/SalesCore.Integration.Tests/GoodsReceiptApiTests.cs](https://github.com/kiyo015/sales-core/blob/day70/tests/SalesCore.Integration.Tests/GoodsReceiptApiTests.cs)（新規。完了条件の手計算の表）
- [tests/SalesCore.Integration.Tests/PurchaseOrderApiTests.cs](https://github.com/kiyo015/sales-core/blob/day70/tests/SalesCore.Integration.Tests/PurchaseOrderApiTests.cs)（入荷の API、仕入の累計の検査制約）
- [tests/SalesCore.Integration.Tests/PermissionTests.cs](https://github.com/kiyo015/sales-core/blob/day70/tests/SalesCore.Integration.Tests/PermissionTests.cs)
- [tests/SalesCore.Integration.Tests/ApiPermissionMatrixTests.cs](https://github.com/kiyo015/sales-core/blob/day70/tests/SalesCore.Integration.Tests/ApiPermissionMatrixTests.cs)
- [docs/domain/business-rules.md](https://github.com/kiyo015/sales-core/blob/day70/docs/domain/business-rules.md)（「入荷・検収と仕入」、役割の表、「6.」の棚卸、「9.」）
- [docs/domain/er-diagram.md](https://github.com/kiyo015/sales-core/blob/day70/docs/domain/er-diagram.md)
- [docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md](https://github.com/kiyo015/sales-core/blob/day70/docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md)（決定9件、完了の確かめ方）
- [kiyo015/sales-core#44](https://github.com/kiyo015/sales-core/pull/44)（マージした PR）

**Study**（タグ `day70`）
- [2026-12-14/summary.md](https://github.com/kiyo015/vibe-coding-study/blob/day70/2026-12-14/summary.md)
- [2026-12-14/summary.html](https://github.com/kiyo015/vibe-coding-study/blob/day70/2026-12-14/summary.html)
- [study_plan_next_month.md](https://github.com/kiyo015/vibe-coding-study/blob/day70/study_plan_next_month.md)（Day70 の実測）

## 次回予告

**Day71 — 発注・入荷・検収の画面。**
- 発注の一覧・登録・詳細と、入荷・検収の画面（購買）。
- 完了条件: 購買が画面で発注 → 入荷 → 検収まででき、在庫の一覧に増えた数が出る。
- 持ち越し:
  - PR #44 の Minor 6件（N+1 のコメント、`_ = nut;`、符号の検査制約、全部不合格の行の税率、検収のエラーの順、開発用 DB の直す前の仕入）。
  - 入出庫の履歴に仕入の番号を出す（今は理由「仕入」だけ）。
  - 作る前に、業務ルール集の該当の節（とくに「1. 金額と数量」）を読み返し、購買にも効く販売の決まりを洗い出す。
  - 開発用 DB に購買の利用者を置くなら、パスワードを user-secrets に入れる（本人の操作。Day71 で相談）。
