# Day73 学習記録（2026-12-17）— 支払と買掛金（支払の登録・取消）

基幹システム開発計画の59日目。段階4（購買と在庫）の10日目。

- **決めたこと:** 作業の前に本人に8件を聞き、AI レビューを受けてさらに1件を聞いた。9件とも推奨の案に決まった。
- **作ったこと:**
  - 経理が仕入先・支払日・支払額を入れて支払を登録すると、照合済の請求書にだけ自動で充てる。負の請求書（赤伝だけの締め）を先に全額差し引き、次に締め日の古い順に充てる。取消は赤黒。
  - 表2つと列2つのマイグレーション（既存の請求書の支払期限を SQL で入れる）、API 4本、画面3つを作った。
  - PR #46 の Minor 3件と、CI のテストの止まりの検出（`--blame-hang`）も入れた。
- **確かめたこと:**
  - テストは1,109件が合格した（Day72 から43件増）。作る前の RED では、結合 40件・Web 4件が落ちた。
  - 完了条件のテスト（経理が画面で支払を登録・取消でき、照合済でない請求書には充てられない）が通った。
  - 対照実験は41通り流した。40通りを最初から検出し、通った1通り（U5）はテストを足して検出した。
- **レビューと CI:**
  - AI レビューの1回目は「修正後マージ可」。Important 1件（未払の合計が0円以下の仕入先を清算できない）を本人に聞き、「次の請求書まで残す」と決めて記録した。
  - 2回目と3回目は「マージ可」。Minor は重なりをまとめて7件で、Day74 に回す。
  - 2回目の CI で、Day71 からあった発注の詳細の画面の不具合（読み直しの途中の描画で落ちる）が1回出た。直して3回目の CI で確かめた。

## 今日行った処理

### 1. 本人に9件を聞いた

sales-core の `docs/decisions/2026-12-17.md` に記録した。

| 論点 | 決定 |
|---|---|
| 支払の充て方 | 照合済の請求書に、締め日の古い順で自動に充てる。一部だけの支払もできる（入金と同じ） |
| 支払額の上限 | 照合済で未払の額の合計まで。超えれば拒む（前払は持たない） |
| 負の請求書 | 締め日に関わらず先に全額差し引く（1,000円と −37円なら 963円で両方が払い終わる） |
| 支払日と取消 | 入金と同じ。支払日は今日まで。取消は赤黒で1回だけ、打ち消しの日付は取り消した日。経理と管理者。支払の方法は記録しない |
| 請求書の状態 | 「支払済」を足さない。未払の額で表す（販売の請求書と同じ） |
| 支払期限 | 請求書の登録の時に仕入先の支払条件から決めて持ち、画面に出すだけ。既存の請求書はマイグレーションで入れる |
| 締め日の順 | 締め日の順でない登録を止めない（仕入先が請求書を送らない月もある） |
| 今日の範囲 | API・画面・PR #46 の Minor 3件・CI の `--blame-hang` |
| 未払の合計が0円以下の仕入先（AI レビューを受けて聞いた） | 清算の仕組みは作らず、次の請求書まで残す。次の請求書が照合されると、負の請求書が先に差し引かれて消える（販売側の「返品で次に回した売上」と同じ） |

### 2. 表と仕組み

- **表と列:**
  - `payments`（番号 `PY-000001`・仕入先・支払日・支払額・取消の印・打ち消し元）と `payment_allocations`（どの請求書にいくら充てたか）。
  - `supplier_invoices.paid_amount`（支払った額）と `due_date`（支払期限）。
  - 検査制約 `ck_supplier_invoices_paid`: 支払った額は照合済の請求書だけで、請求額と同じ符号・請求額まで。`ck_payments_amount` も足した。
  - 同じ支払の取消は1度だけ（一意インデックス `IX_payments_reverses_id`）。
- **マイグレーション `AddPayments`:**
  - SQL を `docs/migrations/2026-12-17-AddPayments.sql` に書き出して読んだ。データを消す操作・CASCADE・型の変更は無い。
  - 既存の請求書の支払期限は、仕入先の支払条件から SQL で入れた。Domain の `DueDateFor` と全組み合わせで一致することを、一時のテストで確かめてから消した。
  - テスト用 DB と開発用 DB に適用した。
- **Domain `Payment`:**
  - 登録で、額（1円以上・15桁まで）と支払日（今日まで）を確かめる。渡された請求書が、ほかの仕入先・照合済でないなら拒む（ユースケースの検索を誤った時の二重の守り）。
  - 未払がある請求書を、負が先・締め日・登録の順に並べる。支払額が未払の合計を超えれば、どの請求書も変えずに拒む。
  - 負の請求書を全額差し引き、残りを正の請求書に古い順で充てる。
  - 取消は、元の割当を符号を反転して打ち消す支払を立て、請求書を未払に戻す。元の支払は取消の印だけ立てる。
- **API:** `/payments` の登録（201）・一覧・詳細・取消（打ち消しを 201）。登録・取消は経理と管理者、参照は全員。
- **画面:**
  - 一覧・登録・詳細の3つを作った。メニューに「支払」を足した。
  - 登録の画面では、仕入先を選ぶと照合済で未払の請求書を充てる順に出す（締め日・支払期限・未払）。無ければ「照合済で未払の請求書はありません」と出す。
  - 詳細の画面に取消のボタン（経理・管理者だけ。確かめてから取り消す）。取り消すと打ち消しの支払の詳細に移る。
  - 仕入先の請求書の一覧と詳細に、支払期限と未払（照合済だけ）を出した。

### 3. PR #46 の Minor 3件

| # | 指摘 | 対応 |
|---|---|---|
| 1 | `GoodsReceiptApiTests` で、既存のコメントが別のテストの上に残っている | コメントを元のテストの上に戻した |
| 2 | 仕入先の請求書の登録で、重なり（409）を入力の検査（400）より先に確かめている | 入力の検査を先にした。テストを足した |
| 3 | 締め日の計算が得意先と仕入先に同じ形で2つある | `PaymentTerms` にまとめ、得意先と仕入先から呼ぶ。`LatestClosingDate` の Domain のテストも足した |

### 4. 完了条件の数

Day72 の請求書（952円・−37円）に、7/31 締めの 440円（ボルト5個）を足した。

| 請求書 | 締め日 | 請求額 | 支払期限（月末締め翌月末払い） |
|---|---|---|---|
| 6/30 締め | 2030-06-30 | 952円 | 2030-07-31 |
| 7/31 締め（赤伝だけ） | 2030-07-31 | −37円 | 2030-08-31 |
| 7/31 締め（ボルト5個） | 2030-07-31 | 440円 | 2030-08-31 |

- 952円と −37円の時: 915円の支払で両方が払い終わる。916円は 409（未払の合計は 915円）。
- 952円と 440円の時: 1,000円の支払は 6/30 締めに 952円、7/31 締めに 48円を充てる。7/31 締めの未払は 392円。
- 952円と −37円に 500円を払うと、−37円を全額差し引き、6/30 締めに 537円を充てる。8/20 に取り消すと、8/20 付けの −500円の打ち消しの支払が立ち（割当は −37円の請求書に +37円、6/30 締めに −537円）、請求書は元の未払（952円と −37円）に戻る。打ち消しの支払は取り消せない。
- 不一致の請求書は登録の画面に出ず、未払の合計にも入らない。

### 5. 対照実験（41通り）

誤りを1つずつ入れて流し、元に戻した。

| 群 | 内容 | 結果 |
|---|---|---|
| Y（18） | Domain（新しい順、負を差し引かない、上限、上限に負を数えない、照合済でない・ほかの仕入先、0円・16桁、明日、一部でも全額、打ち消しの取消、2度の取消、打ち消しの日付、未払に戻す、取消の印、支払期限、未払、Minor 3） | 18通り検出 |
| U（12） | ユースケース（照合済でないも集める、円未満、権限2つ、充てる順の一覧の負、一覧に照合済でない、取消の戻り値、元の支払の番号、打ち消しへのつながり、請求書の未払、Minor 2、一意インデックスの理由） | 11通り検出、U5 が通った |
| P（10） | 画面（入口、取消のボタンの役割、打ち消しのボタン、未払の表示、支払日の初期値、状態の表示、取消の後の移動、照合済でない請求書の未払、支払期限、取消済の表示） | 10通り検出 |
| N（1） | メニューを支払の権限で出す | 検出 |

- **U5 充てる順の一覧で、負の請求書を先にしない**
  - 通った理由: 登録の画面に出す一覧の順を確かめるテストに、負の請求書が無かった。Domain の充て方は負が先なので、支払の結果は変わらない。画面に出す順だけが Domain と食い違う。
  - 対策: 負の請求書のある結合テストで、ユースケースの一覧が `[(7/31 締め, −37), (6/30 締め, 952)]` の順になることを確かめた。

### 6. CI と AI レビュー（PR #47）

- **CI:**
  - 1回目は2つとも成功した。`--blame-hang` 付きでも結合テストは止まらなかった。
  - 2回目（決定の記録だけの変更）は、`PurchasingPageTests` の1件が `KeyNotFoundException` で落ちた。
    - 原因: 発注の詳細の画面が、発注を先に画面の値へ入れてから、入荷と仕入を `await` で読んでいた。その間に描画が走ると、まだ入荷数の欄の値が無い明細を描いて落ちる。入荷が通った後の `receiving.Clear()` も同じ形だった。Day71 からあった不具合。
    - 対策: 読み終えて欄の値を用意してから画面の値をまとめて入れ替え、入荷の後は値を消さずに空に戻した。同じ書き方の棚卸と受注の画面は、待たずに続けて入れるので起きない。手元で `PurchasingPageTests` 20件を5回流し、5回とも合格した。
  - 3回目（画面の不具合の直し）は2つとも成功した。
- **AI レビュー1回目「修正後マージ可」**（$1.0861、74秒）
  - Important 1件: 照合済の未払の合計が0円以下の仕入先（−37円と37円など）は、支払を登録できず、両方の請求書が未払のまま残る。業務ルール集に決まりも未決も書いていない。
  - 対応: 本人に聞き、「次の請求書まで残す」と決めた。決定の記録・業務ルール集・Domain のテストのコメントに書いた。動きは既存のテストで確かめていたので、コードは変えていない。
- **AI レビュー2回目「マージ可」**（$1.0686、64秒）、**3回目「マージ可」**（$1.0791、65秒）。Critical・Important なし。
- **Minor は3回分で重なりをまとめて7件。Day74 に回す:**
  1. `Payment.Register` に同じ請求書が2回渡ると二重に充てる。Id の重なりも Domain で止める（1回目）。
  2. 既存の請求書の支払期限を入れる SQL が、セッションのタイムゾーンに依存する。確かめたテストも残していない（1・2・3回目）。
  3. `due_date` の列の既定値（`-infinity`）が残る。埋めた後に既定値を外す（1・3回目）。
  4. API が不一致・取消の請求書にも未払の額を返す（2回目）。
  5. 「同じ締め日なら登録の順」は、照合済が同じ締め日に1枚なので効く場面が無い。コメントを添える（2回目）。
  6. 段階4の設計書の「決まり」の表の支払の行が、「割当の合計を DB の検査制約で止める」のまま。実装は請求書の側だけ（3回目）。
  7. 支払日に下限が無く、締め日より前の日付でも払える。Day74 の月次締めで本人に聞く（3回目）。

## 今日学んだこと

- **画面に出す順と、Domain の充てる順は別のコードになる。** 充て方は Domain に置いたが、登録の画面に出す「この順に充てます」の一覧はユースケースの検索で並べていた。片方だけ直すと、画面の説明と実際の割当が食い違う。U5 で分かった。
- **上限で拒む決まりは、0円以下の時の出口を別に決める必要がある。** 「前払は持たない」「支払額は1円以上」「上限は未払の合計」を組み合わせると、合計が0円以下の仕入先は何もできない。決まりどうしの組み合わせの穴で、AI レビューが見つけた。販売側では同じ形を 2026-11-25 に決めていた。
- **Blazor は、読み込みの `await` の間にも描画する。** 画面の値を1つずつ入れると、途中の半端な状態が描かれる。読み終えてからまとめて入れ替えると、どの瞬間も揃った状態になる。テストではたまにしか起きず、CI で1回だけ出た。
- **CI の止まりの検出は、止まらない限り何も残さない。** `--blame-hang` を付けた CI では、どの実行でも止まらず、「Sequence file will not be generated」と出るだけだった。次に止まった時のための備え。

## つまずき

- **`Payments.razor` でビルドが通らなかった（CS0542）**
  - 原因: `@inject PaymentUseCases Payments` が、画面のクラス名 `Payments` と同じ名前になった。
  - 対策: 注入の名前を `UseCases` にした。
- **業務ルール集の置き換えで、照合が0件になった**
  - 原因: `crlf.py` の `edit` は、改行を LF に揃えてから探す。探す文字列を `\r\n` で書いていた。決定の記録への追記は先に済んでいた。
  - 対策: 残りの2ファイルを `\n` で書き直して置き換えた。追記はやり直していない。
- **2回目の CI で、関係の無い画面のテストが落ちた**
  - 原因と対策は「6.」のとおり。

## 気づき・発見

- **AI レビューの Important は、3日続けて「決まりの組み合わせ」だった。** Day70 は仕入の額の差分、Day72 は額の桁（古い決まりとの照合）、今日は0円以下の出口。手計算の表を1本通すだけでは見えず、境界の組み合わせを並べると見える。
- **コメントだけの変更でも CI は落ちうる。** 2回目の変更は文書とテストのコメントだけで、落ちたのは別の日の画面のテストだった。たまにしか起きない不具合は、関係の無い PR で表に出る。

## 成果物

**sales-core**（タグ `day73`）
- [docs/decisions/2026-12-17.md](https://github.com/kiyo015/sales-core/blob/day73/docs/decisions/2026-12-17.md)（新規。本人の決定9件）
- [src/SalesCore.Domain/Payment.cs](https://github.com/kiyo015/sales-core/blob/day73/src/SalesCore.Domain/Payment.cs)（新規。登録・充て方・取消）
- [src/SalesCore.Domain/SupplierInvoice.cs](https://github.com/kiyo015/sales-core/blob/day73/src/SalesCore.Domain/SupplierInvoice.cs)（支払期限・支払った額・未払）
- [src/SalesCore.Domain/PaymentTerms.cs](https://github.com/kiyo015/sales-core/blob/day73/src/SalesCore.Domain/PaymentTerms.cs)（締め日の計算をまとめた。Minor 3）
- [src/SalesCore.Application/PaymentUseCases.cs](https://github.com/kiyo015/sales-core/blob/day73/src/SalesCore.Application/PaymentUseCases.cs)（新規）
- [src/SalesCore.Application/PaymentContracts.cs](https://github.com/kiyo015/sales-core/blob/day73/src/SalesCore.Application/PaymentContracts.cs)（新規）
- [src/SalesCore.Application/SupplierInvoiceUseCases.cs](https://github.com/kiyo015/sales-core/blob/day73/src/SalesCore.Application/SupplierInvoiceUseCases.cs)（Minor 2、支払期限と未払）
- [src/SalesCore.Api/Program.cs](https://github.com/kiyo015/sales-core/blob/day73/src/SalesCore.Api/Program.cs)（`/payments`）
- [src/SalesCore.Web/Components/Pages/Purchasing/Payments.razor](https://github.com/kiyo015/sales-core/blob/day73/src/SalesCore.Web/Components/Pages/Purchasing/Payments.razor)（新規。一覧）
- [src/SalesCore.Web/Components/Pages/Purchasing/NewPayment.razor](https://github.com/kiyo015/sales-core/blob/day73/src/SalesCore.Web/Components/Pages/Purchasing/NewPayment.razor)（新規。登録）
- [src/SalesCore.Web/Components/Pages/Purchasing/PaymentDetail.razor](https://github.com/kiyo015/sales-core/blob/day73/src/SalesCore.Web/Components/Pages/Purchasing/PaymentDetail.razor)（新規。詳細と取消）
- [src/SalesCore.Web/Components/Pages/Purchasing/PurchaseOrderDetail.razor](https://github.com/kiyo015/sales-core/blob/day73/src/SalesCore.Web/Components/Pages/Purchasing/PurchaseOrderDetail.razor)（読み直しの途中の描画で落ちる不具合）
- [src/SalesCore.Infrastructure/Persistence/Migrations/20261217020659_AddPayments.cs](https://github.com/kiyo015/sales-core/blob/day73/src/SalesCore.Infrastructure/Persistence/Migrations/20261217020659_AddPayments.cs)（新規。既存の請求書の支払期限を入れる SQL）
- [docs/migrations/2026-12-17-AddPayments.sql](https://github.com/kiyo015/sales-core/blob/day73/docs/migrations/2026-12-17-AddPayments.sql)（新規）
- [tests/SalesCore.Domain.Tests/PaymentTests.cs](https://github.com/kiyo015/sales-core/blob/day73/tests/SalesCore.Domain.Tests/PaymentTests.cs)（新規）
- [tests/SalesCore.Integration.Tests/PaymentApiTests.cs](https://github.com/kiyo015/sales-core/blob/day73/tests/SalesCore.Integration.Tests/PaymentApiTests.cs)（新規）
- [tests/SalesCore.Integration.Tests/PaymentPageTests.cs](https://github.com/kiyo015/sales-core/blob/day73/tests/SalesCore.Integration.Tests/PaymentPageTests.cs)（新規。完了条件）
- [.github/workflows/ci.yml](https://github.com/kiyo015/sales-core/blob/day73/.github/workflows/ci.yml)（`--blame-hang`）
- [docs/domain/business-rules.md](https://github.com/kiyo015/sales-core/blob/day73/docs/domain/business-rules.md)（「5.」の「支払」）
- [docs/domain/er-diagram.md](https://github.com/kiyo015/sales-core/blob/day73/docs/domain/er-diagram.md)（支払の表）
- [docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md](https://github.com/kiyo015/sales-core/blob/day73/docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md)（決定、完了の確かめ方）
- [kiyo015/sales-core#47](https://github.com/kiyo015/sales-core/pull/47)（マージした PR）

**Study**（タグ `day73`）
- [2026-12-17/summary.md](https://github.com/kiyo015/vibe-coding-study/blob/day73/2026-12-17/summary.md)
- [2026-12-17/summary.html](https://github.com/kiyo015/vibe-coding-study/blob/day73/2026-12-17/summary.html)
- [study_plan_next_month.md](https://github.com/kiyo015/vibe-coding-study/blob/day73/study_plan_next_month.md)（Day73 の実測）

## 次回予告

**Day74 — 買掛金の残高と月次締め、2週目の振り返り。**
- 仕入先ごと・月ごとの買掛金の残高を出し、履歴から計算し直した値と一致させる。
- 完了条件: 仕入先ごとの買掛金の残高が出て、履歴からの再計算と一致する。2週目の振り返りがある。
- 作業の前に聞くこと:
  - 買掛金も月次締めで確定するか。締めた月の日付の仕入・支払・入出庫を止めるか。
  - 支払日の下限（締め日より前の日付で払えてよいか。PR #47 の Minor 7）。
- 持ち越し:
  - PR #47 の Minor 7件（上の「6.」のとおり）。
  - 開発用 DB に購買の利用者を置くかは、Day75 で相談する。
