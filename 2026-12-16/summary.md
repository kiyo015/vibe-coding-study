# Day72 学習記録（2026-12-16）— 仕入先の請求書の受領と照合

基幹システム開発計画の58日目。段階4（購買と在庫）の9日目。

- **決めたこと:** 作業の前に本人に8件を聞き、作業の途中でさらに2件を聞いた。10件とも推奨の案に決まった。
- **作ったこと:**
  - 仕入先の請求書を経理が登録すると、その場で自社の仕入と照合する。税率ごとの税抜額と消費税が1円も違わなければ照合済になり、違えば不一致として差額を理由に出す。
  - 表2つと列1つのマイグレーション、API 5本、画面3つを作った。
  - PR #45 の Minor 4件にもすべて対応した。
- **確かめたこと:**
  - テストは1,066件が合格した（Day71 から45件増）。作る前の RED では、Domain 14件・結合 24件が落ちた。
  - 完了条件のテスト（一致する請求書だけが照合済みになり、一致しない時は差額が理由として出る）が通った。手で計算した表には、仕入ごとに丸めると消費税が1円ずれる数を選んだ。
  - 対照実験は43通り流した。最初の40通りのうち38通りを最初から検出し、通った2通りはテストを足して検出した。AI レビューの指摘を直した後の3通りも検出した。
- **レビュー:** AI レビューの1回目は「修正後マージ可」で、Important 1件（額の桁の検査が無い）を直した。2回目で「マージ可」。Minor 3件は Day73 に回す。

## 今日行った処理

### 1. 本人に10件を聞いた

sales-core の `docs/decisions/2026-12-16.md` に記録した。

| 論点 | 決定 |
|---|---|
| 照合の対象 | その仕入先の、締め日以前の未照合の仕入を全部（赤伝を含む）。仕入を選ばせない |
| 一致の基準 | 税率ごとの税抜額と消費税を入れる。1円も違わなければ一致。違えば差額を理由に出す |
| 一致しない時 | 不一致として残し差額を出す。支払えない。照合し直せる。訂正の請求書は、不一致を取り消して登録し直す |
| 照合した後の仕入の取消 | 止めない。赤伝は次の締めの請求書で照合する。照合済の請求書は変えない |
| 締め日 | 仕入先の締め日に合う日付だけ、今日まで。取消を除き、同じ仕入先・同じ締め日は1枚 |
| 不一致の請求書の操作 | 照合し直しと取消（取消は状態で表す。照合済は取り消せない） |
| 番号 | 仕入先の請求書番号は必須で、仕入先ごとに重ならない（取消を含む）。自社の番号 `SI-000001` |
| 今日の範囲 | API と画面まで。PR #45 の Minor 4件も今日 |
| 照合で数える赤伝の日付（途中で聞いた） | 元の仕入の仕入日で数える（入金の打ち消しと同じ）。赤伝の日付は変えない |
| 登録の画面の税率の行（途中で聞いた） | 10% と 8% の2行で、額は空で始める。額を入れた行だけ送る |

- **赤伝の日付は、テストの数を手で追って気づいた。**
  - 7/1 に 6/29 の仕入を取り消すと、赤伝の日付は 7/1 になる（Day70 の決定）。そのため 6/30 締めの照合に入らない。
  - 6/30 締めが不一致のまま仕入を直しても、照合し直すと元の仕入だけが残り、一致しない。
  - どちらの日付で数えるかを本人に聞き、入金と同じく元の仕入日で数えると決まった。
- **私が決めた既定は、PR の本文と業務ルール集に書いた:**
  - 不一致の差額は、読むたびに今の仕入と比べ直す。
  - 照合する仕入が無ければ不一致にする。
  - 締め日の順でない登録は止めない。
  - 無効にした仕入先の請求書も受ける。
  - 額は負も受ける。

### 2. 表の形を ER 図から変えた

- **ER 図では `supplier_invoice_matches`（照合の行に額を持つ表）だった。**
  - 実際には、照合した仕入に請求書を付ける列 `purchase_records.supplier_invoice_id` にした。販売の請求書と売上と同じ形。
  - 1つの仕入は1枚の請求書にしか入らず、額は仕入の明細から決まる。そのため照合の行に額を持つ意味が無い。
  - ER 図と設計書を、作った形に直した。
- **表と列:**
  - `supplier_invoices`（番号・仕入先・仕入先の請求書番号・締め日・状態・請求額）
  - `supplier_invoice_tax_lines`（税率ごとの税抜額と消費税）
- **一意インデックス:**
  - 同じ仕入先・同じ請求書番号は1つ。
  - 同じ仕入先・同じ締め日は1つ。これは部分一意インデックスで、取り消したものは数えない。
  - 1枚に同じ税率は1行。
- マイグレーション `AddSupplierInvoices` の SQL を読んでから当てた。データを消す操作・型の変更・CASCADE は無い。テスト用 DB と開発用 DB に適用した。

### 3. 照合の仕組み

- **Domain `SupplierInvoice`:**
  - 登録で入力を確かめてから照合する。確かめる入力は、番号、締め日（仕入先の締め日か、今日までか）、税率の行（1行以上、同じ税率は1行）。
  - 集めた仕入は、Domain でもう一度確かめる（同じ仕入先か、締め日以前か、未照合か）。
  - 仕入を税率ごとに合計し、消費税を税率ごとに1回丸めて比べる（`TaxCalculator`）。どちらかにしか無い税率は 0 円として比べる。
- **赤伝は元の仕入日で数える。** `PurchaseRecord.CountedOn` を入金の `Receipt.CountedOn` と同じ形で作った。元の仕入を読み込んでいなければ、黙って赤伝の日付で数えずに例外にする。
- **ユースケース:**
  - 締め日以前の未照合の仕入を集める（条件は `(赤伝なら元の仕入日、でなければ仕入日) <= 締め日`）。
  - 番号・締め日の重なりは、先に確かめて理由に日付と番号を出す。同時の登録は、一意インデックスで後の方が 409 になる。
  - 同じ仕入を2枚の請求書が同時に照合した時は、仕入の版数で後の方が 409 になる。
- **API:** `/supplier-invoices` の登録・一覧・照会・照合し直し・取消。登録・照合し直し・取消は経理と管理者、参照は全員。
- **画面:**
  - 一覧・登録・詳細の3つを作った。メニューに「仕入先の請求書」を足した。
  - 登録の画面では、仕入先を選ぶと、今日以前で最も近い締め日が入る。
  - 詳細の画面は、不一致なら理由と税率ごとの差額の表を出す。照合し直せば一致する状態なら、そう知らせる。

### 4. PR #45 の Minor 4件

| # | 指摘 | 対応 |
|---|---|---|
| 1 | 入荷の元の仕入を `FirstOrDefault` で引いている | 「1つの入荷の元の仕入は1つ」を部分一意インデックス `IX_purchase_records_goods_receipt_id`（赤伝を除く）で守った |
| 2 | 欄の消えた行の値も入荷で送る | 欄を出している行（残りがある行）だけ送る |
| 3 | 手で入れた単価の入れ直しが文書にもテストにも無い | 業務ルール集に一文、テストを1本足した（動きは既にあった） |
| 4 | 検収済の入荷に誤った日付を送ると 400 | 状態の検査を日付の検査より先にして 409 |

### 5. 完了条件の手計算の表

| 仕入 | 仕入日 | ボルト（80円・10%） | お茶（33.33円・8%） | 仕入の額 |
|---|---|---|---|---|
| A | 6/28 | 10個 → 800 | 1個 → 33 | 833 |
| B | 6/29 | ― | 1個 → 累計2個で 66.66 → 67、67 − 33 = 34 | 34 |

6/30 締めの照合:

| 税率 | 税抜額 | 消費税（税率ごとに1回丸める） | 消費税（仕入ごとに丸める） |
|---|---|---|---|
| 10% | 800 | 80 | 80 |
| 8% | 67 | 67 × 8% = 5.36 → **5** | 33 × 8% = 2.64 → 3、34 × 8% = 2.72 → 3、合計 **6** |

- **仕入ごとに丸めた請求書（8% が6円）は、1円違って不一致になる。** 理由は「2030-06-30 締めの仕入と合わない: 8% の消費税は請求書 6 円・仕入 5 円(差 1 円)。」。
- 不一致を取り消し、5円の請求書を登録し直すと照合済になる。請求額は 800 + 80 + 67 + 5 = **952円**。
- **照合済の後に B を 7/1 に取り消した場合:** 赤伝（お茶 −1個、−34円）は 7/31 締めに入る。8% の消費税は −34 × 8% = −2.72 → −3。7/31 締めの請求額は **−37円** で照合済になる。
- **未照合のうちに B を取り消した場合:** 赤伝は元の仕入日（6/29）で数えるので、6/30 締めに入る。B と打ち消し合い、8% は 33円・3円になる。

### 6. 対照実験（43通り）

誤りを1つずつ入れて流し、元に戻した。

| 群 | 内容 | 結果 |
|---|---|---|
| S（16） | Domain（消費税の差、税率の和、仕入なし、不一致で仕入を押さえる、仕入先・締め日・照合済の確かめ、赤伝の日付、締め日、今日、照合済の取消と照合し直し、同じ税率、差の符号、番号の長さ、請求額） | 15通り検出、S3 が通った |
| U（11） | ユースケース（赤伝の日付で集める、照合済・ほかの仕入先も集める、番号・締め日の先の確かめ、取り消した請求書を数える、差額を比べ直さない、権限2つ、円未満、締め日の初期値） | 10通り検出、U3 が通った |
| P（10） | 画面（額の空の行、8% の行、締め日の初期値、ボタンの役割と状態、入口、差の符号、表示名、見込みの表示、メニュー） | 10通り検出 |
| M（3） | PR #45 の Minor 2・3・4 を元に戻す | 3通り検出 |
| K（3） | AI レビューの後の桁の検査（行・請求額・負の額） | 3通り検出（組を直した後） |

通った2通りは、テストを足して検出した:
- **S3 仕入が無くても、差額が無ければ照合済にする**
  - 通った理由: 仕入が無い時のテストの請求書に額があった。差額で不一致になっていて、「仕入が無いから不一致」は確かめていなかった。
  - 対策: 額が0の請求書のテストを足した。
- **U3 ほかの仕入先の仕入も集める**
  - 通った理由: 結合テストに、ほかの仕入先の仕入が無かった。
  - 対策: S002 の仕入がある時に、S001 の請求書が自分の仕入だけで照合済になるテストを足した。

### 7. CI と AI レビュー（PR #46）

- **CI:**
  - 1回目は2つとも成功した。
  - 2回目（桁の直しの後）は、結合テストが終わらず20分の上限で打ち切られた。ほかの4つのテストの組は通り、結合テストの結果のファイルは残らなかった。どのテストで止まったかは分からない。
  - 手元で止まりを見つける設定（`--blame-hang`）を付けて流すと、507件が2分57秒で合格した。CI の失敗したジョブを流し直すと、3分2秒で成功した。1回だけの止まりとして Day73 に申し送る。
- **AI レビュー1回目「修正後マージ可」**（$1.1292、85秒）
  - Important 1件: 税抜額・消費税・請求額に桁の検査が無い。列は `numeric(15,0)` なので、16桁を入れると DB の桁あふれで理由の無い 500 になる。業務ルール集「1.」（DB の桁を超える入力は 400）に反する。
  - 対応: Domain で、各行の額と請求額を15桁までにした（入金の `MaxAmount` と同じ）。
  - 対照実験で、最初のテストの組（行も合計も16桁）では、行の検査を外しても請求額の検査が止めて通った。行だけが16桁で合計は15桁に収まる組（税抜 1,000兆円・消費税 −1円）に直して検出した。
- **AI レビュー2回目「マージ可」**（$1.1213、79秒）。Critical・Important なし。Minor 3件は Day73 に回す:
  1. `GoodsReceiptApiTests` で、新しいテストを2つ挟んだため、既存のコメントが別のテストの上に残っている。
  2. 登録で、番号・締め日の重なり（409）を、入力の検査（400）より先に確かめている。PR #45 の Minor 4 と同じ種類の順番の問題。
  3. 締め日の計算（`ClosingDateIn`・`LatestClosingDate`）が、得意先と仕入先に同じ形で2つある。

## 今日学んだこと

- **テストの数を手で追うと、決まりの穴が見える。** 赤伝の日付は Day70 に「取り消した日」と決めていた。照合のテストで 7/1 の取消を追うと、6/30 締めの不一致が照合し直しても一致しない。決まりどうしの組み合わせの穴で、コードを書く前に見つかり、本人に聞けた。
- **二重の検査は、片方を外しても通る。** 3つの場面で同じことが起きた。
  - U3: ユースケースと Domain の両方が仕入先を確かめるので、ユースケースの検査を外しても Domain が止めた。
  - K1: 行の額と請求額の両方を確かめるので、合計も16桁になる組では、行の検査を外しても請求額の検査が止めた。
  - S3: 「仕入が無い」と「差額がある」の両方が不一致にするので、片方の理由を消しても、もう片方で不一致になった。
  - 教訓: 片方だけが働く入力（行だけが16桁、ほかの仕入先の仕入がある、額が0）を選ばないと、それぞれの検査を確かめたことにならない。
- **レコードの等しさは、中のリストを参照で比べる。** `SupplierInvoiceView` を `Assert.Equal` で比べると、同じ中身でも落ちた。C# の record は、リストの中身でなく参照を比べるため。`Assert.Equivalent(strict: true)` で中身を比べた。
- **ER 図の表の形は、作る日に変えてよい。** 照合の表に額を持つ形は、1つの仕入が1枚の請求書にしか入らないなら要らない。ER 図の冒頭の約束（マイグレーションが正）のとおり、作った形に直した。

## つまずき

- **`sed -i` でテストのファイルの改行が LF に変わった**
  - 原因: 名前の置き換えに `sed -i` を使った。計画シートの申し送りで禁じていた操作だった。
  - 対策: Python で CRLF に書き直し、`file` で確かめた。以降の編集はすべて `crlf.py` で行った。
- **照会の結果の比べで、同じ中身なのに落ちた**
  - 原因と対策は「今日学んだこと」の3つ目。
- **桁の検査の対照実験で、行の検査を外しても通った**
  - 原因と対策は「7.」のとおり。
- **2回目の CI で、結合テストが20分止まった**
  - 原因: 分からない。結果のファイルが残らず、手元と流し直しでは起きなかった。
  - 対策: 流し直して成功した。CI のテストに `--blame-hang` を付けて、次に止まった時にどのテストかを残すかを Day73 で考える。

## 気づき・発見

- **照合の日は、決める論点が多い。** 本人の決定は10件で、段階4で最も多い。照合は販売の締め請求と入金の両方の決まり（締め日、赤伝の数え方、取消を状態で表すこと）を組み合わせるので、既存の決まりで答えられる論点と、新しく聞く論点が混ざる。
- **AI レビューは、業務ルール集の古い決まりとの照合を見ている。** 桁の検査は 2026-11-17 の決まりで、今日の決定には出てこなかった。新しい入力の口を作る日は、業務ルール集「1.」の入力の決まり（桁・端数・省いた値）を1つずつ当てる必要がある。

## 成果物

**sales-core**（タグ `day72`）
- [docs/decisions/2026-12-16.md](https://github.com/kiyo015/sales-core/blob/day72/docs/decisions/2026-12-16.md)（新規。本人の決定10件）
- [src/SalesCore.Domain/SupplierInvoice.cs](https://github.com/kiyo015/sales-core/blob/day72/src/SalesCore.Domain/SupplierInvoice.cs)（新規。登録・比べる・照合し直し・取消・理由）
- [src/SalesCore.Domain/GoodsReceipt.cs](https://github.com/kiyo015/sales-core/blob/day72/src/SalesCore.Domain/GoodsReceipt.cs)（`CountedOn`、Minor 4）
- [src/SalesCore.Domain/Supplier.cs](https://github.com/kiyo015/sales-core/blob/day72/src/SalesCore.Domain/Supplier.cs)（締め日）
- [src/SalesCore.Application/SupplierInvoiceUseCases.cs](https://github.com/kiyo015/sales-core/blob/day72/src/SalesCore.Application/SupplierInvoiceUseCases.cs)（新規）
- [src/SalesCore.Application/SupplierInvoiceContracts.cs](https://github.com/kiyo015/sales-core/blob/day72/src/SalesCore.Application/SupplierInvoiceContracts.cs)（新規）
- [src/SalesCore.Api/Program.cs](https://github.com/kiyo015/sales-core/blob/day72/src/SalesCore.Api/Program.cs)（`/supplier-invoices`）
- [src/SalesCore.Web/Components/Pages/Purchasing/SupplierInvoices.razor](https://github.com/kiyo015/sales-core/blob/day72/src/SalesCore.Web/Components/Pages/Purchasing/SupplierInvoices.razor)（新規。一覧）
- [src/SalesCore.Web/Components/Pages/Purchasing/NewSupplierInvoice.razor](https://github.com/kiyo015/sales-core/blob/day72/src/SalesCore.Web/Components/Pages/Purchasing/NewSupplierInvoice.razor)（新規。登録）
- [src/SalesCore.Web/Components/Pages/Purchasing/SupplierInvoiceDetail.razor](https://github.com/kiyo015/sales-core/blob/day72/src/SalesCore.Web/Components/Pages/Purchasing/SupplierInvoiceDetail.razor)（新規。詳細）
- [src/SalesCore.Web/Components/Pages/Purchasing/PurchaseOrderDetail.razor](https://github.com/kiyo015/sales-core/blob/day72/src/SalesCore.Web/Components/Pages/Purchasing/PurchaseOrderDetail.razor)（Minor 2）
- [src/SalesCore.Infrastructure/Persistence/Migrations/20261216063140_AddSupplierInvoices.cs](https://github.com/kiyo015/sales-core/blob/day72/src/SalesCore.Infrastructure/Persistence/Migrations/20261216063140_AddSupplierInvoices.cs)（新規）
- [docs/migrations/2026-12-16-AddSupplierInvoices.sql](https://github.com/kiyo015/sales-core/blob/day72/docs/migrations/2026-12-16-AddSupplierInvoices.sql)（新規）
- [tests/SalesCore.Domain.Tests/SupplierInvoiceTests.cs](https://github.com/kiyo015/sales-core/blob/day72/tests/SalesCore.Domain.Tests/SupplierInvoiceTests.cs)（新規）
- [tests/SalesCore.Integration.Tests/SupplierInvoiceApiTests.cs](https://github.com/kiyo015/sales-core/blob/day72/tests/SalesCore.Integration.Tests/SupplierInvoiceApiTests.cs)（新規。完了条件の手計算の表）
- [tests/SalesCore.Integration.Tests/SupplierInvoicePageTests.cs](https://github.com/kiyo015/sales-core/blob/day72/tests/SalesCore.Integration.Tests/SupplierInvoicePageTests.cs)（新規）
- [docs/domain/business-rules.md](https://github.com/kiyo015/sales-core/blob/day72/docs/domain/business-rules.md)（「5.」の「仕入先の請求書の照合」、Minor の文）
- [docs/domain/er-diagram.md](https://github.com/kiyo015/sales-core/blob/day72/docs/domain/er-diagram.md)（照合の表の形）
- [docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md](https://github.com/kiyo015/sales-core/blob/day72/docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md)（決定10件、完了の確かめ方、まだ通らない経路）
- [kiyo015/sales-core#46](https://github.com/kiyo015/sales-core/pull/46)（マージした PR）

**Study**（タグ `day72`）
- [2026-12-16/summary.md](https://github.com/kiyo015/vibe-coding-study/blob/day72/2026-12-16/summary.md)
- [2026-12-16/summary.html](https://github.com/kiyo015/vibe-coding-study/blob/day72/2026-12-16/summary.html)
- [study_plan_next_month.md](https://github.com/kiyo015/vibe-coding-study/blob/day72/study_plan_next_month.md)（Day72 の実測）

## 次回予告

**Day73 — 支払と買掛金。**
- 支払を照合済の請求書に充てる。取消は赤黒。API と画面を作る。
- 完了条件: 経理が画面で支払を登録・取消でき、照合済でない請求書には充てられない。
- 作業の前に聞くこと:
  - 支払の充て方（古い請求書から自動か）と、支払の取消。
  - 締め日の順でない登録を止めるか（AI レビューの Minor 3。今は止めない既定）。
- 持ち越し:
  - PR #46 の Minor 3件（コメントの位置、409 と 400 の順番、締め日の計算の重なり）。
  - 開発用 DB に購買の利用者を置くかは、Day75 で相談する。
