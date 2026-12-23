# Day77 学習記録（2026-12-23）— 画面のテストの操作をまとめる、月次締めと重なる操作を確かめる

基幹システム開発計画の63日目。段階4（購買と在庫）の14日目。

- **決めたこと:** 作業の前に本人に2件、AI レビューの後に1件を聞いた。3件とも推奨の案に決まった。
- **作ったこと:**
  - 月次締めと、締めの間に書く操作を、別々の接続で本当に重ねるテストを足した。4つの操作で起きていたデッドロックを無くした。
  - 画面のテストの直接の `Click()`・`Submit()` 75か所を、共通の部品に置き換えた。
  - 支払と入金の登録の画面でも、役割を検査するようにした。
- **見つけて直した不具合:**
  - 書く側がデッドロックで止まると、409 でなくサーバーの誤りになっていた（以前からあった）。
  - 締めた月の一覧の残高が、締めと重なると 0円になった（今日の最初の版で入れた。main には入っていない）。
- **確かめたこと:** テストは1,184件が合格した（Day76 から37件増）。端から端までの31件は、続けて3回流して3回とも成功した（完了条件）。
- **レビューと CI:** AI レビューは2回とも「マージ可」。CI も2回とも成功。残った Minor 3件は Day78 に回す。

## 今日行った処理

### 1. 本人に3件を聞いた

sales-core の `docs/decisions/2026-12-23.md` に記録した。

| 時刻 | 論点 | 決定 |
|---|---|---|
| 10:53 | 月次締めと重なる操作のデッドロック | 締めがロックする表の順を、書く側に合わせる。照合し直しだけは逆順が残るので、409 で受ける |
| 10:53 | 支払と入金の登録の画面の役割の検査 | 画面にも足す。使える人と見え方は変わらない |
| 16:10 | AI レビューの Minor をどこまで今日直すか | Minor 1〜3 を今日直す。Minor 4 は Day78 へ |

聞く前に、結合テストが流す SQL を記録して、どの操作がどの順で表に書くかを調べた。

### 2. 月次締めと重なる操作

締めは6つの表をロックしてから読む。書く側が逆の順で書くと、互いに待ち合って止まる。

| 操作 | 直す前 | 直した後 |
|---|---|---|
| 入金の登録、入金の取消、請求の締め、仕入先の請求書の登録 | デッドロック | 待つだけ |
| 出荷の確定、検収、仕入の取消、支払の登録、支払の取消 | 待つだけ | 待つだけ |
| 仕入先の請求書の照合し直し | 待つだけ | デッドロック。止まった方が 409 になり、やり直せば通る |

- **待った後:** 締めた月の日付なら 409、翌月の日付なら通る。
- **テストの作り:** 今までの結合テストは1つの接続を分け合うので、待ち合いを起こせない。`MonthlyClosingConcurrencyTests` は別々の接続を使い、データを確定する。共有の表に残さないように、使い捨てのスキーマ（`ConcurrencySchema`）で流す。
- **書く側が止まった時:** EF がエラーをもう1段包むので、409 の判定に当たらず、サーバーの誤りになっていた。包みの一番内側を見る形に直した。

### 3. 締めの長さ

検収と支払は、締めの長さとほぼ同じだけ待たされる。手元の機械で測った。

| 請求先と仕入先の数 | 直す前 | 直した後 |
|---|---|---|
| 1社ずつ | 約0.05秒 | 約0.05秒 |
| 100社ずつ | 約1.1秒 | 約0.5秒 |

- **原因:** 売掛金と買掛金の残高を1つの SQL で読み、100×100 で1万行になっていた。
- **対応:** 締めと月の詳細は、2つの SQL に分けて読む（`AsSplitQuery`）。一覧は、合計を DB で出す1つの SQL にした。
- 100社ずつの最初の1回は、直す前が約2秒、直した後が約1.5秒だった。取引がもっと多い月は測っていない。

### 4. 画面のテスト

- **置き換え:** 直接の呼び出し75か所を `Press`（32か所）と `SubmitForm`（43か所）にした。
- **止める仕組み:** 直接呼ぶと落ちるテスト `PageTestOperationTests` を足した。ソースを1行ずつ文字で調べるので、間接的な呼び方の全部は止められない。
- **待ち不足の点検:** 問い合わせを表の種類ごとに遅らせて、画面のテスト185件を8通り流した。

| 画面 | 読み込みの途中で操作していたテスト |
|---|---|
| 仕入先（Day76 に分かっていた） | 2件 |
| 発注の登録 | 7件 |
| 棚卸 | 1件 |

発注の画面は、仕入先 → 倉庫 → 商品の順に読む。テストは最初の仕入先が出た時点で入れ始めていた。最後に読む商品を待つ形に直した。10件とも、遅らせても通る。

### 5. PR #50 の Minor 3件

| # | 指摘 | 対応 |
|---|---|---|
| 1 | 「`%2F` を含むコードは開けない」が不正確 | `A%2F1` を開くと `A/1` が出ると書き直し、テストで固定した |
| 2 | 参照の URL をエスケープしていない | `Uri.EscapeDataString` を通した |
| 3 | `OrderAttribute` の番号の読み方と置き場所 | `TestOrder.cs` に移し、コメントを足した |

### 6. 対照実験

入れた誤り12種類を、すべて検出した。

| 誤り | 落ちたテスト |
|---|---|
| ロックの順を元に戻す | 4つの操作と照合し直し |
| 書く側の表をロックしない | 重ねるテストの全件（この時は16件） |
| 仕入を仕入先の請求書より先にロック | 仕入先の請求書の登録、照合し直し |
| 入金を請求書より先にロック | 入金の登録・取消、請求の締め |
| 売上を最初に、仕入先の請求書を支払より先に | 請求の締め、支払の登録・取消 |
| デッドロックを 409 にしない | 照合し直し |
| 締めた月の日付を止めるトリガーが何もしない | 締めの間に書く入金・検収・支払 |
| 支払と入金の画面の検査を外す | 足した画面のテスト |
| API が `%2F` を「/」に戻さない | 記号のテスト3件 |
| 残高を1つの SQL に戻す | `MonthlyClosingTests` |
| 2段に包まれたデッドロックを見ない | 照合し直しの側が止まる場面、`OperationErrorTests` |
| 入金の画面の検査を「参照」と取り違える | 営業と購買の2件 |

逆に、支払と入金の登録の入口の検査だけを外しても、画面のテストは落ちなかった。画面の検査だけで拒めている。

### 7. CI と AI レビュー（PR #51）

- **1回目:** マージ可（$1.0263・116秒）。Minor 4件。1〜3 を直した。
  - Minor 1 は「照合し直しの側が止まる場面を確かめていない」。テストを足すと、409 にならない不具合が出た。
  - Minor 2 は「表示が一時的にずれる程度」という指摘だった。試すと、締めてある月が全部 0円になった。
- **2回目:** マージ可（$0.9977・85秒）。Minor 3件は Day78 に回す。
  1. 照合し直しが止まる場面のテストが、PostgreSQL の `deadlock_timeout` が1秒である前提に頼っている。
  2. 残高の SQL のテストが、小文字の `sum(` で見分けている。
  3. 締めと重なる操作を足した時、テストの一覧への足し忘れが分からない（1回目の Minor 4）。
- **CI:** 2回とも成功。

## 今日学んだこと

- **「止まった方は 409」は、どちらが止まるかの両方を起こして初めて言える。** 締めの側だけを確かめて、両方が 409 だと思っていた。書く側は 409 になっていなかった。
- **速くするために SQL を分けると、間に隙間ができる。** 1つの SQL なら同じ時点の値がそろう。分けると、間にほかの人の確定が入る。
- **待ち時間を測ると、別の問題が見つかる。** デッドロックだけを見ていたら、1万行の読み取りには気付かなかった。
- **一覧の先頭が出ても、読み込みは終わっていない。** テストは、最後に読むものを待つ。
- **「マージ可」の Minor でも、試すと重いことがある。** 直すかどうかを決める前に、一度起こしてみる。

## つまずき

- **結合テストの全体の1回目で1件落ちた**
  - 原因: 残高を別の SQL で読むようにしたので、締めた月が無いと残高の SQL が流れない。「読めない場面」を作るテストの前提が崩れた。
  - 対策: 一度はテストの側を直した。その後、一覧を1つの SQL に戻したので、テストも元に戻した。
- **足したテストに穴があった**
  - 症状: 「残高は別々の SQL で読む」のテストが、一覧の SQL にしか当たっていなかった。
  - 対策: 締めと月の詳細にも当たる条件に直し、分割を外すと落ちることを確かめた。
- **待ち時間の計測が長すぎた**
  - 原因: 300社ずつのデータ作りが7分たっても終わらなかった。
  - 対策: 止めて100社ずつにした。最初の計測は、1文ずつ送るテスト用の設定が混ざって長めに出たので、製品と同じ設定で測り直した。

## 成果物

**sales-core**（タグ `day77`）
- [docs/decisions/2026-12-23.md](https://github.com/kiyo015/sales-core/blob/day77/docs/decisions/2026-12-23.md)（新規。本人の決定3件）
- [src/SalesCore.Application/MonthlyClosingUseCases.cs](https://github.com/kiyo015/sales-core/blob/day77/src/SalesCore.Application/MonthlyClosingUseCases.cs)（ロックの順、残高の読み方）
- [src/SalesCore.Application/OperationError.cs](https://github.com/kiyo015/sales-core/blob/day77/src/SalesCore.Application/OperationError.cs)（包まれたデッドロックも 409 に）
- [src/SalesCore.Web/Components/Pages/Purchasing/NewPayment.razor](https://github.com/kiyo015/sales-core/blob/day77/src/SalesCore.Web/Components/Pages/Purchasing/NewPayment.razor)、[Receipts/NewReceipt.razor](https://github.com/kiyo015/sales-core/blob/day77/src/SalesCore.Web/Components/Pages/Receipts/NewReceipt.razor)（役割の検査）
- [tests/SalesCore.Integration.Tests/MonthlyClosingConcurrencyTests.cs](https://github.com/kiyo015/sales-core/blob/day77/tests/SalesCore.Integration.Tests/MonthlyClosingConcurrencyTests.cs)（新規。本当に重ねるテスト）
- [tests/SalesCore.Integration.Tests/ConcurrencySchema.cs](https://github.com/kiyo015/sales-core/blob/day77/tests/SalesCore.Integration.Tests/ConcurrencySchema.cs)（新規。使い捨てのスキーマ）
- [tests/SalesCore.Architecture.Tests/PageTestOperationTests.cs](https://github.com/kiyo015/sales-core/blob/day77/tests/SalesCore.Architecture.Tests/PageTestOperationTests.cs)（新規。直接の呼び出しを止める）
- [tests/SalesCore.Integration.Tests/PageInput.cs](https://github.com/kiyo015/sales-core/blob/day77/tests/SalesCore.Integration.Tests/PageInput.cs)（画面のテストの共通の部品）
- [tests/SalesCore.Integration.Tests/PurchasingPageTests.cs](https://github.com/kiyo015/sales-core/blob/day77/tests/SalesCore.Integration.Tests/PurchasingPageTests.cs)、[InventoryPageTests.cs](https://github.com/kiyo015/sales-core/blob/day77/tests/SalesCore.Integration.Tests/InventoryPageTests.cs)、[SupplierPageTests.cs](https://github.com/kiyo015/sales-core/blob/day77/tests/SalesCore.Integration.Tests/SupplierPageTests.cs)（読み終わりを待つ）
- [tests/SalesCore.E2E.Tests/TestOrder.cs](https://github.com/kiyo015/sales-core/blob/day77/tests/SalesCore.E2E.Tests/TestOrder.cs)（テストの順の部品を移した）
- [docs/domain/business-rules.md](https://github.com/kiyo015/sales-core/blob/day77/docs/domain/business-rules.md)（締めと重なった時の動き、`%2F`）
- [docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md](https://github.com/kiyo015/sales-core/blob/day77/docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md)（経路、決定）
- [CLAUDE.md](https://github.com/kiyo015/sales-core/blob/day77/CLAUDE.md)（テストの説明）
- [kiyo015/sales-core#51](https://github.com/kiyo015/sales-core/pull/51)（マージした PR）

**Study**（タグ `day77`）
- [2026-12-23/summary.md](https://github.com/kiyo015/vibe-coding-study/blob/day77/2026-12-23/summary.md)
- [2026-12-23/summary.html](https://github.com/kiyo015/vibe-coding-study/blob/day77/2026-12-23/summary.html)
- [study_plan_next_month.md](https://github.com/kiyo015/vibe-coding-study/blob/day77/study_plan_next_month.md)（Day77 の実測）

## 次回予告

**Day78 — 段階4の仕上げ。**
- `CLAUDE.md`・業務フロー・`docs/onboarding.md` を段階4の形に直す。
- 段階4の完了条件を、新しいセッションで確かめる。
- 完了条件: 段階4の完了条件を、新しいセッションで確かめた記録がある。
- 持ち越し: PR #51 の Minor 3件（上の「7.」のとおり）。
