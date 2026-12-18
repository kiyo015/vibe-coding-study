# Day74 学習記録（2026-12-18）— 買掛金の残高と月次締め、2週目の振り返り

基幹システム開発計画の60日目。段階4（購買と在庫）の11日目。

- **決めたこと:** 作業の前に本人に8件を聞き、AI レビューを受けてさらに1件を聞いた。9件とも推奨の案に決まった。
- **作ったこと:**
  - 買掛金の残高（仕入先×年月）を、売掛金と同じ月次締めで一緒に確定する。期末 ＝ 期首 ＋ 仕入 ＋ 消費税 − 支払。
  - その月の締め日の仕入先の請求書を照合していない仕入先があれば、月次締めを止める。
  - 締めた月の日付の検収・支払・仕入先の請求書の登録と照合し直しを、ユースケースと DB のトリガーで止める（照合し直しはユースケースだけ）。
  - 表1つのマイグレーション（既に締めた月に購買の取引があれば止める確かめの SQL つき）、API 1本、画面1つを足し、月次締めの一覧と詳細に買掛金を足した。
  - PR #47 の Minor 7件にも対応した。
- **確かめたこと:**
  - テストは1,130件が合格した（Day73 から21件増）。作る前の RED では17件が落ちた。
  - 完了条件のテスト（6月〜8月を締めて手計算の 952・415・0円になり、履歴から計算し直した値と一致する）が通った。
  - 対照実験は37通り流した。26通りを最初から検出した。通った10通りのうち8通りはテストを足して検出し、2通りは同値（誤りにならない）だった。置き換え先を誤った B8 は流し直して検出した。
- **レビューと CI:**
  - AI レビュー1回目で「マージ可」。Critical・Important は無かった。Minor 4件は、本人に聞いて Day75 に回すと決めた。
  - CI は1回目が成功した。決定の記録と数の直しの後も流した。
- **2週目（Day69〜74）の振り返り**を計画シートに書いた。

## 今日行った処理

### 1. 本人に9件を聞いた

sales-core の `docs/decisions/2026-12-18.md` に記録した。

| 論点 | 決定 |
|---|---|
| 締め方 | 売掛金と同じ月次締めで一緒に確定する。締める月の順・終わった月だけ・取消なしも同じ。画面の締めの操作は1つのまま |
| 消費税の月と照合待ち | 仕入は仕入日の月に税抜で、消費税は照合済の請求書の締め日の月に、支払は支払日の月に入れる。その月の締め日の請求書を照合していない仕入先があれば締めを止める（締め日以後の照合済の請求書があれば止めない） |
| 止める操作 | 締めた月の日付の検収（仕入日）・支払（支払日）・仕入先の請求書の登録と照合し直し（締め日）を止める。入荷と棚卸は数量だけなので止めない。DB のトリガーでも止める |
| 支払日の下限 | 置かない。締めた月の日付だけ止める（PR #47 の Minor 7） |
| 既に締めた月 | マイグレーションが確かめる。締めた月の日付の仕入・支払・照合済の請求書があれば、理由を出して止める |
| 0円以下の未照合 | 赤伝だけなどは締めを止めない（売掛金と同じ） |
| 残高の画面 | 売掛金と同じ形。参照は全員、締めは経理と管理者 |
| 今日の範囲 | Domain・DB・API・画面・PR #47 の Minor 7件・2週目の振り返りまで全部 |
| PR #48 の Minor 4件（AI レビューを受けて聞いた） | Day75 に回す。それまで照合し直しはユースケースだけで止める |

### 2. 表と仕組み

- **Domain `MonthlyClosing.Close`:**
  - 仕入・仕入先の請求書・支払も受け取り、仕入先ごとの `PayableBalance` を作る。全部0の行は作らない。
  - 照合待ちの検査 `EnsureMatched` を足した（売掛金の `EnsureBilled` と同じ形）。仕入先ごとに、締め日以前の未照合の仕入があり、締め日以後の照合済の請求書が無く、未照合の合計が0円を超えれば止める。理由は「仕入先の請求書を照合していない仕入先がある: S001(2030-06-30 締め)」。
  - `PurchaseRecord.IsMatched` と `SupplierInvoice.TaxAmount`（税率ごとの行を読み込んでいなければ例外）を足した。
- **表 `payable_balances`:** 月次締めの子。列は売掛金の残高と同じ形（期首・仕入・消費税・支払・期末）。検査制約 `ck_payable_balances_closing`（期末 ＝ 期首 ＋ 仕入 ＋ 消費税 − 支払）、一意の索引（月次締め, 仕入先）。
- **マイグレーション `AddPayableBalances`:**
  - 最初に `DO` ブロックで、既に締めた月の日付の仕入・支払・照合済の請求書を数える。1件でもあれば件数つきで止める。開発用 DB では止まらなかった。
  - `reject_closed_month` のトリガーを仕入・支払・仕入先の請求書に足した（INSERT だけを見る）。
  - `supplier_invoices.due_date` の既定値を外した（Minor 3）。
  - SQL を `docs/migrations/2026-12-18-AddPayableBalances.sql` に書き出して読んだ。データを消す操作・CASCADE・型の変更は無い。テスト用 DB と開発用 DB に適用した。
- **ユースケース:**
  - 月次締めは、仕入・支払・仕入先の請求書の表もロックして読む。一番古い取引に仕入と支払を入れた。
  - 検収・支払・仕入先の請求書の登録と照合し直しで `MonthlyClosing.EnsureOpen` を呼ぶ。
  - 推移 `GetPayableHistoryAsync`（権限は購買の参照で全員。無い仕入先は 404）。
- **API:** `GET /payable-balances/{supplierCode}`。月次締めの応答に `Payables` と `PayableClosing`。
- **画面:**
  - メニューを「売掛金と買掛金の残高」に変えた（私の既定）。
  - 一覧に買掛金の期末の合計の列。月の詳細に買掛金の表と合計（行から推移へ）。推移の画面 `/payable-balances/{Code}` を足した。

### 3. PR #47 の Minor 7件

| # | 指摘 | 対応 |
|---|---|---|
| 1 | 同じ請求書が2回渡ると二重に充てる | Domain で止めた。テストを足した |
| 2 | 支払期限の SQL がセッションのタイムゾーンに依存 | UTC と UTC+14 で Domain と比べるテストを残した。最初から通ったので、適用済みのマイグレーションは書き換えていない |
| 3 | `due_date` の既定値が残る | 新しいマイグレーションで外した |
| 4 | API が不一致・取消の請求書にも未払を返す | 照合済でない請求書の未払は、API でも画面でも空にした |
| 5 | 「同じ締め日なら登録の順」が効かない | 理由をコメントに書いた |
| 6 | 設計書の支払の行が実装と食い違う | 請求書の側の検査制約にそろえた |
| 7 | 支払日に下限が無い | 本人の決定4のとおり（下限なし、締めた月だけ止める） |

### 4. 完了条件の数

Day72・73 の仕入先 S001（月末締め）の仕入と請求書・支払を、6月〜8月の3か月で締めた。

| 月 | 期首 | 仕入 | 消費税 | 支払 | 期末 |
|---|---:|---:|---:|---:|---:|
| 2030年6月 | 0 | 867 | 85 | 0 | 952 |
| 2030年7月 | 952 | −34（7/1 の赤伝） | −3（7/31 締め） | 500 | 415 |
| 2030年8月 | 415 | 0 | 0 | 415 | 0 |

- 履歴から計算し直した値: 全部の仕入 833 ＋ 照合済の請求書の税 82 − 全部の支払 915 ＝ 0。8月の期末と一致した。
- 7月の消費税 −3円は、赤伝だけの 7/31 締めの請求書（−37円 ＝ −34円 ＋ 税 −3円）。
- 6/30 締めの請求書を照合する前に6月を締めると、理由つきで止まる。
- 20日締めの仕入先 S003 では、締め日の後の仕入は次の月の締めで止める。

### 5. 対照実験（37通り）

誤りを1つずつ入れて流し、元に戻した。

| 群 | 内容 | 最初の結果 |
|---|---|---|
| B（13） | Domain の締め（月で絞らない3つ、期首、全部0の行、不一致の税、照合待ち、締め日以後の請求書、ほかの仕入先、0円以下、赤伝の日付、照合済の見方、税の足し方） | 8通り検出、4通り通った、B8 は置き換え先が2か所で流せず |
| U（18） | ユースケースと DB（ロック、前の月の未照合、赤伝の元、税率の行、一番古い取引、一覧・詳細、推移の絞り・404・権限、止める操作4つ、Minor 4、一意の索引、確かめの SQL 2つ） | 15通り検出、3通り通った |
| Y（1） | 同じ請求書の2度渡し（Minor 1） | 検出 |
| P（5） | 画面（推移へのリンク、合計の期末、一覧の期末、推移の支払、請求書の一覧の未払） | 5通り検出 |

- **通った B1・B3・B6（Domain が月で選ばない）:** ユースケースも月で絞って読むので、結合テストでは差が出ない二重の守り。Domain に、ほかの月の仕入・支払と不一致の請求書を渡すテストを足して検出した。
- **通った B5・B9・U2・U8（テストの穴）:** 全部0の行、ほかの仕入先の請求書、前の月より前の未照合の仕入、推移の仕入先の絞り。Domain のテストと、20日締めの仕入先 S003 の結合テストを足して検出した。
- **通った U17（確かめの SQL が仕入を見ない）:** テストの締めた月に照合済の請求書もあり、その件数で先に止まっていた。止めた理由の文に「仕入 N件」が出ることを確かめて検出した。
- **B8:** 置き換え先を1か所に絞って流し直し、検出した。
- **B11・B12（同値）:** 赤伝を取り消した日で数える・照合済を未照合と見る。正の仕入は締め日以前の条件も満たし、照合済の仕入には締め日以後の照合済の請求書が必ずあるので、結果が変わらない。

### 6. CI と AI レビュー（PR #48）

- **CI:** 1回目は2つとも成功した。決定の記録と数の直しの後にも流した。
- **AI レビュー1回目「マージ可」**（$1.1597、104秒）。Critical・Important なし。
- **Minor 4件は、本人に聞いて Day75 に回す:**
  1. 業務ルール集「4. 請求」の月次締めの段が、最初に締める月を売上・入金だけで、ロックを売上・入金・請求書だけで書いている。「5.」への参照を足す。
  2. `firstTransactionDate` の説明のコメントが古い（仕入・支払が入っていない）。
  3. `Close` の購買の引数を省けるようにしている（`= null`）。必須にする。
  4. 締めた月の仕入先の請求書を照合し直す時に、DB の止めが効かない（照合し直しは INSERT でないのでトリガーが見ない）。決定3「DB のトリガーでも止める」より弱く、「ユースケースだけ」は私が決めた既定。月次締めの表を共有ロックして読み直す案がある。
- 数え直しで、PR 本文と設計書の対照実験の数を38通りから37通りに直した（26 ＋ 10 ＋ B8）。

## 今日学んだこと

- **二重の守りは、内側の層のテストでしか片方を確かめられない。** Domain が月で選び、ユースケースも月で絞って読む。結合テストでは片方を外しても結果が同じで、B1・B3・B6 が通った。Domain に絞っていない入力を直接渡すテストで初めて見える。Day72 の申し送り「二重の検査は片方だけが働く入力で確かめる」の具体例になった。
- **締め日に依存する決まりは、月末締めでない仕入先で確かめる。** 月末締めの仕入先だけでは、締め日と月末が同じで、「締め日の後の仕入は次の月」の経路が通らない。20日締めの S003 を足して U2 を検出した。
- **INSERT だけを見るトリガーは、行を書き換える操作を止めない。** 照合し直しは請求書の行の UPDATE なので、締めた月の止めはユースケースだけになる。AI レビューの Minor 4 が見つけた。決定3より弱い既定を私が置いていた。
- **確かめの SQL のテストは、止まる理由が1つの入力で書く。** 照合済の請求書もある月で仕入の検査を外しても、請求書の件数で先に止まり、U17 が通った。
- **適用済みのマイグレーションの値は、書き換えずにリフレクションで読める。** Minor 2 で、`AddPayments` の private の SQL を読み、UTC と UTC+14 で流してから比べた。最初から通り、直す必要は無かった。

## つまずき

- **`sed -i` でテストのファイルが LF に変わった**
  - 原因: `PayableClosingTests.cs` の置き換えに `sed -i` を使った。置き換えも当たっていなかった。
  - 対策: スクリプトを直し、`crlf.py` で書き直した。申し送りで使わないと書いていたのに、また使った（Day72 に続く）。
- **適用済みのマイグレーションを書き換えかけた**
  - 原因: テストから読むため、`AddPayments` の SQL の定数を public にした。
  - 対策: `git checkout` で戻し、テストはリフレクションで private の定数を読む形にした。
- **EF1002 の警告でビルドが止まった**
  - 原因: 文字列の補間で `ExecuteSqlRawAsync` を呼んだ。
  - 対策: `ExecuteSqlAsync($"SELECT set_config('TimeZone', {timeZone}, true)")` にした（値はパラメーターになる）。
- **対照実験の数を数え違えた**
  - 原因: 群ごとに足さず、途中の数から38通りと書いた。
  - 対策: 結果のファイルを数え直して37通りに直した（PR 本文と設計書）。

## 気づき・発見

- **最初の対照実験の検出は26/37で、2週目で一番低かった。** 通った10通りのうち3通りは二重の守り、2通りは同値、5通りがテストの穴。月で選ぶ層が2つある機能は、層ごとのテストが要る。
- **AI レビューに指摘される既定は、今日も「私が決めた弱い既定」だった。** 決定3を照合し直しにまで当てはめずに置いた。2週目では Day70（状態が戻る既定）、Day73（0円以下の出口が未決）に続いて3回目。

## 成果物

**sales-core**（タグ `day74`）
- [docs/decisions/2026-12-18.md](https://github.com/kiyo015/sales-core/blob/day74/docs/decisions/2026-12-18.md)（新規。本人の決定9件）
- [src/SalesCore.Domain/MonthlyClosing.cs](https://github.com/kiyo015/sales-core/blob/day74/src/SalesCore.Domain/MonthlyClosing.cs)（買掛金の残高と照合待ちの検査）
- [src/SalesCore.Domain/SupplierInvoice.cs](https://github.com/kiyo015/sales-core/blob/day74/src/SalesCore.Domain/SupplierInvoice.cs)（`TaxAmount`）
- [src/SalesCore.Domain/Payment.cs](https://github.com/kiyo015/sales-core/blob/day74/src/SalesCore.Domain/Payment.cs)（Minor 1・5）
- [src/SalesCore.Application/MonthlyClosingUseCases.cs](https://github.com/kiyo015/sales-core/blob/day74/src/SalesCore.Application/MonthlyClosingUseCases.cs)（ロック、購買の読み込み、推移）
- [src/SalesCore.Application/MonthlyClosingContracts.cs](https://github.com/kiyo015/sales-core/blob/day74/src/SalesCore.Application/MonthlyClosingContracts.cs)
- [src/SalesCore.Application/SupplierInvoiceUseCases.cs](https://github.com/kiyo015/sales-core/blob/day74/src/SalesCore.Application/SupplierInvoiceUseCases.cs)（締めた月を止める、Minor 4）
- [src/SalesCore.Application/PaymentUseCases.cs](https://github.com/kiyo015/sales-core/blob/day74/src/SalesCore.Application/PaymentUseCases.cs)（締めた月を止める）
- [src/SalesCore.Application/PurchaseOrderUseCases.cs](https://github.com/kiyo015/sales-core/blob/day74/src/SalesCore.Application/PurchaseOrderUseCases.cs)（締めた月の検収を止める）
- [src/SalesCore.Api/Program.cs](https://github.com/kiyo015/sales-core/blob/day74/src/SalesCore.Api/Program.cs)（`/payable-balances/{supplierCode}`）
- [src/SalesCore.Infrastructure/Persistence/Migrations/20261218015207_AddPayableBalances.cs](https://github.com/kiyo015/sales-core/blob/day74/src/SalesCore.Infrastructure/Persistence/Migrations/20261218015207_AddPayableBalances.cs)（新規。確かめの SQL とトリガー）
- [docs/migrations/2026-12-18-AddPayableBalances.sql](https://github.com/kiyo015/sales-core/blob/day74/docs/migrations/2026-12-18-AddPayableBalances.sql)（新規）
- [src/SalesCore.Web/Components/Pages/MonthlyClosings/MonthlyClosingDetail.razor](https://github.com/kiyo015/sales-core/blob/day74/src/SalesCore.Web/Components/Pages/MonthlyClosings/MonthlyClosingDetail.razor)（買掛金の表）
- [src/SalesCore.Web/Components/Pages/MonthlyClosings/MonthlyClosingList.razor](https://github.com/kiyo015/sales-core/blob/day74/src/SalesCore.Web/Components/Pages/MonthlyClosings/MonthlyClosingList.razor)（買掛金の期末）
- [src/SalesCore.Web/Components/Pages/MonthlyClosings/PayableHistory.razor](https://github.com/kiyo015/sales-core/blob/day74/src/SalesCore.Web/Components/Pages/MonthlyClosings/PayableHistory.razor)（新規。仕入先の推移）
- [tests/SalesCore.Integration.Tests/PayableClosingTests.cs](https://github.com/kiyo015/sales-core/blob/day74/tests/SalesCore.Integration.Tests/PayableClosingTests.cs)（新規。完了条件）
- [tests/SalesCore.Domain.Tests/PayableClosingTests.cs](https://github.com/kiyo015/sales-core/blob/day74/tests/SalesCore.Domain.Tests/PayableClosingTests.cs)（新規。二重の守りの片方）
- [tests/SalesCore.Integration.Tests/MigrationTests.cs](https://github.com/kiyo015/sales-core/blob/day74/tests/SalesCore.Integration.Tests/MigrationTests.cs)（支払期限の SQL のタイムゾーン。Minor 2）
- [docs/domain/business-rules.md](https://github.com/kiyo015/sales-core/blob/day74/docs/domain/business-rules.md)（「5.」の「買掛金と月次締め」）
- [docs/domain/er-diagram.md](https://github.com/kiyo015/sales-core/blob/day74/docs/domain/er-diagram.md)（`payable_balances`）
- [docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md](https://github.com/kiyo015/sales-core/blob/day74/docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md)（決定、完了の確かめ方、経路）
- [kiyo015/sales-core#48](https://github.com/kiyo015/sales-core/pull/48)（マージした PR）

**Study**（タグ `day74`）
- [2026-12-18/summary.md](https://github.com/kiyo015/vibe-coding-study/blob/day74/2026-12-18/summary.md)
- [2026-12-18/summary.html](https://github.com/kiyo015/vibe-coding-study/blob/day74/2026-12-18/summary.html)
- [study_plan_next_month.md](https://github.com/kiyo015/vibe-coding-study/blob/day74/study_plan_next_month.md)（Day74 の実測、2週目の振り返り）

## 次回予告

**Day75 — 端から端までのテスト（段階4）。**
- Playwright で、営業の受注 → 在庫が足りず出荷できない → 購買の発注 → 入荷・検収 → 出荷 → 経理の照合 → 支払 → 買掛金の残高を1本通す。
- 完了条件: 段階4の端から端までのテストが CI で通る。
- 作業の前に相談すること: 開発用 DB に購買の利用者を置くか。
- 持ち越し:
  - PR #48 の Minor 4件（上の「6.」のとおり。4 は照合し直しを DB の側でも止める）。
