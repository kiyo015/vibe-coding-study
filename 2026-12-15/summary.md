# Day71 学習記録（2026-12-15）— 発注・入荷・検収の画面

基幹システム開発計画の57日目。段階4（購買と在庫）の8日目。

- **決めたこと:** 作業の前に本人に4件を聞いた。どれも推奨の案に決まった。開発用 DB に購買の利用者を置くかは、Day75 まで置かないと決まった。
- **作ったこと:**
  - 発注の一覧・登録・詳細の画面を作った。詳細の画面で、発注の取消・入荷・検収・仕入の取消ができる。
  - PR #44 の Minor 6件にすべて対応した。仕入明細の符号を DB の検査制約で止めるマイグレーションを1つ足し、開発用 DB にも当てた。
- **確かめたこと:**
  - テストは1,021件が合格した（Day70 から23件増）。作る前の RED では23件が落ちた。
  - 完了条件のテスト（購買が画面で発注 → 入荷 → 検収まででき、在庫の一覧に増えた数が出る）が通った。手で計算した表には、丸め方で額が変わる数を選んだ。
  - 対照実験は30通り流し、27通りを最初から検出した。通った3通りのうち1通りはテストを直して検出し、2通りは理由を確かめた。
- **レビュー:** AI レビューは1回目で「マージ可」だった（Critical・Important なし）。Minor 4件は Day72 に回した。

## 今日行った処理

### 1. 本人に4件を聞いた

sales-core の `docs/decisions/2026-12-15.md` に記録した。

| 論点 | 決定 |
|---|---|
| 発注の登録の画面の単価 | 仕入先・発注日・商品を選ぶと、欄に仕入単価を入れる。書き換えられる。仕入単価が無ければ空で、空のままでは送れない（受注の登録と同じ） |
| 入荷数の初期値 | 空。入れた行だけ入荷する。全部空なら理由を出して止める |
| 合格の数の初期値 | 空。全部の行に入れる（全部不合格なら 0）。入れていない行があれば理由を出して止める |
| 仕入の取消のボタン | 発注の詳細の画面に置く（購買・管理者）。取消の後は赤伝の番号と額も出す |

- 入荷と検収を発注の詳細の画面に置くこと、入荷日・検収日の初期値を今日にすることは、既存の画面（受注の詳細の出荷）の形に合わせた。私が決めた既定なので、PR の本文と設計書に書いた（Day70 の申し送り「私が決めた既定は、その場で聞くか文書を直す」）。
- 締めの前に、開発用 DB に購買の利用者を置くかを聞いた。**Day75（本物のブラウザ）まで置かない**と決まった。運用の話で業務ルールは変わらないので、決定の記録には足さず、計画シートの Day75 に書き移した。

### 2. 画面

- **発注の一覧** `/purchase-orders`: 番号・発注日・仕入先・倉庫・状態・金額。登録の入口は発注の登録の権限（購買・管理者）がある時だけ出す。メニューに「発注」を足した（参照は全員）。
- **発注の登録** `/purchase-orders/new`: 単価の欄は、受注・見積と共通の `LinePricing` で仕入単価を入れる。問い合わせは新しい `UnitCostForAsync`（登録と同じ決め方）。
- **発注の詳細** `/purchase-orders/{id}`:
  - 明細の表に、残りが正の行だけ「今回の入荷数」の欄を出す。入れた行だけを送り、成功したら欄を空に戻す。
  - 入荷ごとの表に、合格の数の欄・検収日・仕入の番号と額・赤伝の番号と額・仕入の取消のボタンを出す。
  - 仕入は新しい `ListPurchaseRecordsAsync`（赤伝を含む）で読む。
- **ボタンと欄の判定** は `PurchaseOrderActions` にまとめた。状態は Domain の決まり、役割は権限の表から引く。
- **入出庫の履歴** に、仕入と仕入の取消の番号を出すようにした（Day70 の申し送り）。
- **合格の数の入れ忘れ** の理由に商品コードを出すようにした（「P002 の合格の数を入れる(全部不合格なら 0)。」）。入荷明細の id では、画面でどの行か分からないため。

### 3. PR #44 の Minor 6件

| # | 指摘 | 対応 |
|---|---|---|
| 1 | 入荷の一覧が入荷ごとに読み直す N+1 | 1回の問い合わせで読む形に直した。仕入の一覧も同じ形 |
| 2 | `GoodsReceiptTests` の `_ = nut;` | 分解をやめて消した |
| 3 | 仕入明細の符号を確かめる検査制約が無い | `ck_purchase_record_lines_sign`（数は0でなく、金額は0か数と同じ符号）。マイグレーション `AddSignCheckToPurchaseRecordLines`。テスト用 DB と開発用 DB に適用（開発用 DB に違反する行は無かった） |
| 4 | 全部不合格の商品の税率も引いている | 合格の数がある商品だけ引く |
| 5 | 棚卸中に明日の検収日を送ると 409 | `GoodsReceipt.EnsureCanInspectOn` を棚卸の検査より先に呼び、日付の 400 を先に返す（出荷の確定と同じ順） |
| 6 | 開発用 DB に直す前の仕入があるかもしれない | 業務ルール集「5.」に一言（明細の金額は書き換えない、その後は累計差分） |

- 3 は、制約を足す前に結合テストを書いて RED（3通りとも落ちる）を見てから足した。
- 6 は、DB の中身は見ていない。接続文字列を見ないため。

### 4. 完了条件の手計算の表

Day70 の反省から、**丸め方が違えば額も変わる数**を選んだ。

| 検収 | ボルト（80円） | お茶（33.33円） | 仕入の額 |
|---|---|---|---|
| 1回目 | 入荷6・合格5 → 400 | 入荷2・合格1 → 33.33 → 33 | 433 |
| 2回目 | ― | 入荷1・合格1 → 累計2個で 66.66 → 67、67 − 33 = 34 | 34 |

- 検収ごとに丸めると、お茶の2回目は 33円になる。累計差分（業務ルール集「1.」）なら 34円。テストは画面の表示で 34 を確かめた。
- 在庫: ボルト 2 + 5 = 7、お茶 0 + 1 + 1 = 2。在庫の一覧の画面でこの数が出た。
- 発注: ボルト 入荷5・残り5（不合格の1は残りに戻る）、お茶 入荷2・残り1 で「一部入荷」。

### 5. 対照実験（30通り）

誤りを1つずつ入れて流し、元に戻した。

| 群 | 内容 | 結果 |
|---|---|---|
| U（10） | ユースケース（単価の問い合わせ、仕入の一覧、合格の数の理由、Minor 4・5、入荷の一覧、履歴の番号） | 9通り検出、U2 が通った |
| A（7） | ボタンと欄の判定（状態と役割） | 5通り検出、A2・A6 が通った |
| D（7） | 詳細の画面の入力（空に戻す、空を0で送る、日付の初期値、残り0の行、赤伝の行） | 7通り検出 |
| N（4） | 登録の画面（空の単価、発注日、入れ直し、入口の役割） | 4通り検出 |
| T・V（2） | 表示名、メニューの権限 | 2通り検出 |

通った3通り:
- **A2 入荷の欄を役割で絞らない** → 営業・経理のテストの発注が「入荷済」だった。状態だけで欄が消えていて、役割で絞っているかを確かめられていなかった。テストの発注を「一部入荷」に直すと検出した（2件）。
- **U2 単価の問い合わせで無効な仕入先も引く** → 仕入先を無効にする操作がまだ無い。想定どおり（Day69 と同じ）。
- **A6 赤伝にも仕入の取消のボタンを出す** → 画面に赤伝のボタンを置く場所が無く、効かない。守りはユースケースの入口にある。

### 6. CI と AI レビュー（PR #45）

- CI は1回目で2つとも成功した。
- AI レビュー1回目で「マージ可」（$0.8077、62秒）。Critical・Important なし。
- Minor 4件は、本人の判断で4件まとめて Day72 に回した:
  1. 入荷の元の仕入を引く処理が `FirstOrDefault` で並び順も無い。元の仕入が2件できる不整合を黙って隠す。
  2. 入荷で送る明細を「値が入っているか」で選んでいる。欄が消えた行の値も送られる（409 で止まるので帳簿は壊れない）。
  3. 手で入れた単価を、仕入先・発注日の変更で入れ直す動きが業務ルール集にもテストにも無い。仕入単価の無い商品では空になる。
  4. 検収済の入荷に過去・未来の日付で検収を送ると、「検収済」の 409 でなく日付の 400 が返る（害なし）。

## 今日学んだこと

- **状態で消えるボタンは、役割で絞っているかを隠す。** A2 は「入荷の欄を役割で絞らない」誤りだった。営業・経理のテストの発注が入荷済だったので、状態だけで欄が消え、役割の検査を外しても合格した。役割のテストは、状態の上ではボタンが出る場面（一部入荷）で流さないと証拠にならない。
- **手で計算した表は、丸め方で額が変わる数を選べば、それだけで累計差分を確かめられる。** 33.33円の2個目で 34円になる。Day70 は表で見分けられず、AI レビューで見つかった。今日は表そのものが誤りを見分ける形になった。
- **画面のテストで2つの問い合わせが重なると、テストの1本の DB 接続で衝突する。** 単価のテストが全体の時だけ1回落ちた。商品を先に選ぶと単価の問い合わせが走り、その最中に仕入先を選ぶと、もう1つの問い合わせが同じ接続で始まる。製品では要求ごとに接続が分かれるので起きない。テストの手順を「仕入先 → 商品」にして、問い合わせが1つずつ終わる順にした。
- **DB の小数は桁を持ったまま画面に出る。** 仕入単価 `numeric(15,2)` の 80 は、欄に "80.00" で入る。80 と 80.00 は decimal として等しいので、手で "80" を入れ直したのか、問い合わせが入れ直したのかが値では区別できない。テストは、いったん空になるのを待ってから入れる形にした。
- **既存の形に合わせて決めた既定も、書いておけば後で食い違わない。** 入荷・検収の置き場所と日付の初期値は私が決めたが、PR の本文と設計書に書いた。AI レビューの指摘には、「決めていない既定」は無かった。ただ、手で入れた単価が消える動き（Minor 3）は書き漏れた。「受注と同じ」と決めた中身のうち、利用者に見える動きを1つずつ文書に写す必要がある。

## つまずき

- **単価の欄が "80" でなく "80.00" だった**
  - 原因: DB の `numeric(15,2)` の値が桁を持ったまま画面に出る。
  - 対策: テストの期待を "80.00" に直した。
- **Release ビルドで EF1002 の警告がエラーになった**
  - 原因: 検査制約のテストで、`ExecuteSqlRawAsync` に文字列の補間を渡していた（SQL インジェクションの警告）。
  - 対策: 3通りを switch で分け、`ExecuteSqlAsync` に FormattableString を渡す形にした。
- **単価を省く理論テストで、入れ直した単価が上書きされた**
  - 原因: 仕入先・発注日を変えた後の単価の問い合わせが終わる前に "80" を入れると、問い合わせの結果（80.00）で上書きされることがある。
  - 対策: 仕入先・発注日を省く場合だけ、単価がいったん空になるのを待ってから入れ直す。
- **全体で流すと、単価のテストが1回落ちた**
  - 原因と対策は「今日学んだこと」の3つ目。直した後は単独で3回、全体で2回合格した。
- **全体で流すと、描画の方式のテストと権限の E2E テストが5件落ちた**
  - 原因: 画面の一覧とメニューの項目の期待に、今日の画面と「発注」が入っていなかった。
  - 対策: 期待に足した。

## 気づき・発見

- **画面の日は、Domain と API の日より決めることが少ない。** 本人の決定は4件だった（Day70 は9件）。業務の決まりはほぼ Day69・70 で決まっていて、画面では「初期値」と「ボタンを置くか」だけが残った。
- **画面のテストは、問い合わせの重なりと再描画の待ち方で揺れる。** 今日の揺れ（単価の上書き、接続の衝突）は、どちらも製品の誤りでなくテストの手順の順番だった。待ち方を `WaitForAssertion` にそろえ、問い合わせが1つずつ終わる順に操作するのが効いた。対照実験で誤りを入れた時は、待ちの上限（10秒）まで待ってから落ちるので、検出した実験ほど時間がかかる。

## 成果物

**sales-core**（タグ `day71`）
- [docs/decisions/2026-12-15.md](https://github.com/kiyo015/sales-core/blob/day71/docs/decisions/2026-12-15.md)（新規。本人の決定4件）
- [src/SalesCore.Web/Components/Pages/Purchasing/PurchaseOrders.razor](https://github.com/kiyo015/sales-core/blob/day71/src/SalesCore.Web/Components/Pages/Purchasing/PurchaseOrders.razor)（新規。発注の一覧）
- [src/SalesCore.Web/Components/Pages/Purchasing/NewPurchaseOrder.razor](https://github.com/kiyo015/sales-core/blob/day71/src/SalesCore.Web/Components/Pages/Purchasing/NewPurchaseOrder.razor)（新規。発注の登録）
- [src/SalesCore.Web/Components/Pages/Purchasing/PurchaseOrderDetail.razor](https://github.com/kiyo015/sales-core/blob/day71/src/SalesCore.Web/Components/Pages/Purchasing/PurchaseOrderDetail.razor)（新規。取消・入荷・検収・仕入の取消）
- [src/SalesCore.Web/Components/Pages/Purchasing/PurchasingStatusText.cs](https://github.com/kiyo015/sales-core/blob/day71/src/SalesCore.Web/Components/Pages/Purchasing/PurchasingStatusText.cs)（新規。状態の表示名）
- [src/SalesCore.Web/Components/Layout/NavMenu.razor](https://github.com/kiyo015/sales-core/blob/day71/src/SalesCore.Web/Components/Layout/NavMenu.razor)（メニューに「発注」）
- [src/SalesCore.Web/Components/Pages/Inventory/StockHistory.razor](https://github.com/kiyo015/sales-core/blob/day71/src/SalesCore.Web/Components/Pages/Inventory/StockHistory.razor)（履歴に仕入の番号）
- [src/SalesCore.Application/PurchaseOrderActions.cs](https://github.com/kiyo015/sales-core/blob/day71/src/SalesCore.Application/PurchaseOrderActions.cs)（新規。ボタンと欄の判定）
- [src/SalesCore.Application/PurchaseOrderUseCases.cs](https://github.com/kiyo015/sales-core/blob/day71/src/SalesCore.Application/PurchaseOrderUseCases.cs)（単価の問い合わせ、仕入の一覧、N+1、Minor 4・5）
- [src/SalesCore.Application/InventoryUseCases.cs](https://github.com/kiyo015/sales-core/blob/day71/src/SalesCore.Application/InventoryUseCases.cs)（履歴の仕入の番号）
- [src/SalesCore.Domain/GoodsReceipt.cs](https://github.com/kiyo015/sales-core/blob/day71/src/SalesCore.Domain/GoodsReceipt.cs)（`EnsureCanInspectOn`）
- [src/SalesCore.Infrastructure/Persistence/Migrations/20261215015235_AddSignCheckToPurchaseRecordLines.cs](https://github.com/kiyo015/sales-core/blob/day71/src/SalesCore.Infrastructure/Persistence/Migrations/20261215015235_AddSignCheckToPurchaseRecordLines.cs)（新規）
- [docs/migrations/2026-12-15-AddSignCheckToPurchaseRecordLines.sql](https://github.com/kiyo015/sales-core/blob/day71/docs/migrations/2026-12-15-AddSignCheckToPurchaseRecordLines.sql)（新規）
- [tests/SalesCore.Integration.Tests/PurchasingPageTests.cs](https://github.com/kiyo015/sales-core/blob/day71/tests/SalesCore.Integration.Tests/PurchasingPageTests.cs)（新規。完了条件の手計算の表、18件）
- [tests/SalesCore.Integration.Tests/GoodsReceiptApiTests.cs](https://github.com/kiyo015/sales-core/blob/day71/tests/SalesCore.Integration.Tests/GoodsReceiptApiTests.cs)（Minor 3・4・5）
- [docs/domain/business-rules.md](https://github.com/kiyo015/sales-core/blob/day71/docs/domain/business-rules.md)（「5.」の画面の決定と Minor 6）
- [docs/domain/er-diagram.md](https://github.com/kiyo015/sales-core/blob/day71/docs/domain/er-diagram.md)
- [docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md](https://github.com/kiyo015/sales-core/blob/day71/docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md)（決定4件、完了の確かめ方、まだ通らない経路）
- [kiyo015/sales-core#45](https://github.com/kiyo015/sales-core/pull/45)（マージした PR）

**Study**（タグ `day71`）
- [2026-12-15/summary.md](https://github.com/kiyo015/vibe-coding-study/blob/day71/2026-12-15/summary.md)
- [2026-12-15/summary.html](https://github.com/kiyo015/vibe-coding-study/blob/day71/2026-12-15/summary.html)
- [study_plan_next_month.md](https://github.com/kiyo015/vibe-coding-study/blob/day71/study_plan_next_month.md)（Day71 の実測）

## 次回予告

**Day72 — 仕入先の請求書の受領と照合。**
- 仕入先の請求書を登録し、その締めの期間の仕入と照合する。一致しないものは支払えない。
- 完了条件: 一致する請求書だけが照合済みになり、一致しない時は差額が理由として出る。
- 作業の前に聞くこと: 照合で一致とみなす基準（1円の差、税の丸めの違い）、一致しない時に誰が何をするか、照合した後の仕入の取消を止めるか。仕入の消費税を請求書ごと・税率ごとに丸める（2026-12-14 の決定）のもこの日。
- 持ち越し:
  - PR #45 の Minor 4件。3（手で入れた単価が消える）は、業務ルール集に一文とテストを1本足す。
  - 開発用 DB に購買の利用者を置くかは、Day75 で相談する（2026-12-15 本人の決定）。
