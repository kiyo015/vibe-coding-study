# Day65 学習記録（2026-12-07）— 仕入先と仕入単価

基幹システム開発計画の51日目。段階4（購買と在庫）の2日目。

- **決めたこと:** 作業の前に本人に4件聞いた。どれも推奨の案に決まった。
- **作ったこと:**
  - 仕入先と仕入単価のマスタ（Domain・DB・操作・画面2つ・メニュー）。
  - 支払条件と単価の期間の決まりを共通の部品にし、得意先と得意先別単価も同じ部品を使うようにした。
  - PR #37 の Minor 4件を直した。
- **確かめたこと:**
  - テストは854件が合格した（Day64 から63件増）。
  - 対照実験は17通り流した。14通りを検出し、1通りは想定どおり通り、1通りは別の柵で止まり、2通りは Minor の修正の確かめ。
  - CI は1回で成功した。AI レビューは1回で「マージ可」。

## 今日行った処理

### 1. 作業の前に、本人に4件を聞いた

記録は sales-core の `docs/decisions/2026-12-07.md`（手で書いた）。

| 質問 | 決定 | 中身 |
|---|---|---|
| 仕入単価の期間 | 得意先別単価と同じ | 改定は前の無期限の単価を前日で閉じる。特価は終わった翌日から前の単価を続ける。無効にした単価は重なりに数えない |
| 仕入先の締め日と支払条件 | 得意先と同じ形 | 締め日は5・10・15・20・25・月末。支払は当月〜3か月後の何日。省くと月末締め翌月末払い |
| 仕入先と仕入単価の API | 画面だけ | ほかのマスタと同じく API は作らない |
| 今日の範囲 | 計画と Minor 4件 | 計画どおりの作業と、PR #37 の Minor 4件 |

API を作らないので、完了条件の「API は 403 を返す」は「操作が拒まれる」と読み替えた。ユースケースの権限のテストと画面のテストで確かめる。

### 2. PR #37 の Minor 4件

| # | 指摘 | 直したこと |
|---|---|---|
| 1 | `CLAUDE.md` に「10の操作×3役割」が残る | 「×役割ごと（購買を含む4つ）」に |
| 2 | `RoleTable` が `\| 操作 \|` で始まる最初の行を表とみなす | 「### 役割」の見出しより後で探す |
| 3 | 購買の並びがファイルで違う | `E2EData` と E2E の `InlineData` を表の列の順（営業・経理・購買・管理者）に |
| 4 | まだ操作の無い行のセルをテストが見ないことが書かれていない | 業務ルール集の役割の表の下に一言足した |

### 3. 共通の部品

仕入先の決まりは得意先と同じ、仕入単価の決まりは得意先別単価と同じ。同じ決まりを2か所に書かないよう、先に部品へ移した。

- `PaymentTerms`: 締め日と支払条件の検査、支払期限の計算。メッセージの「支払」「回収」は呼ぶ側が渡す。
- `PricePeriods`: 単価の期間の重なり、改定で閉じる単価、特価の後に続ける単価。`IPricePeriod`（開始日・終了日・有効か）を持つものなら使える。

移した後、得意先と得意先別単価の既存のテストはそのまま通った。

### 4. 仕入先と仕入単価

- **Domain:**
  - `Supplier`: コード・名前・締め日・支払の月と日。支払期限を計算する。
  - `SupplierPrice`: 仕入先×商品の単価と期間。登録すると、閉じる単価と続ける単価を返す。
  - 発注の単価は「明細で入れた単価 → 発注日に有効な仕入単価」の順に決める。どちらも無ければ決まらない（標準の原価は持たない）。
- **DB:**
  - 検査制約 `ck_suppliers_payment`。当月払いなら支払日は締め日より後、など。
  - 部分排他制約 `ex_supplier_prices_no_overlap`。有効な単価だけの期間の重なりを止める。EF では書けないので、マイグレーションに手で足した。
  - 排他制約の違反は `OperationError` で 409 にした。
  - 当月払いの 0 が DB の既定値に化けないよう、支払の列に `ValueGeneratedNever` を付けた。
- **操作:** 一覧2つは参照（`ViewPurchasing`、全員）。仕入先の登録、仕入単価の登録・無効化は `ManageSupplier`（管理者）。
- **画面:** `/masters/suppliers`、`/masters/supplier-prices`。メニューに仕入先と仕入単価。管理者以外には登録の口が出ない。
- **権限のテスト:** 段階4の2行（参照、仕入先・仕入単価の登録）を `RowsWithoutUseCases` から `UseCasesByRow` へ移した。これで表のセルの誤りが検出される。

| 段階 | 結果 |
|---|---|
| RED | 中身の無い型で、Domain のテスト35件中29件が失敗 |
| GREEN | 854件合格（Domain 372・Web 48・アーキテクチャ 23・結合 386・端から端まで 25）。Day64 の791件から63件増 |
| Release ビルド | 警告0 |

### 5. 対照実験（17通り）

わざと誤りを入れて、テストが落ちるかを見た。D は Domain、I は結合、W は Web のテストの落ちた件数。

| # | 入れた誤り | 結果 |
|---|---|---|
| X1 | 当月払いの支払日の検査を外す | D5・I3 で検出（得意先のテストも落ちる） |
| X2 | 支払期限に月を足さない | D11・I2 で検出 |
| X3 | 改定で前の単価を閉じない | D4・I4 で検出 |
| X4 | 特価の後に前の単価を続けない | D4・I1 で検出 |
| X5 | 無効な単価を重なりに数える | D1 だけ。**結合は別の柵で通る**（ユースケースが有効な単価だけを読む） |
| X6 | 期間の終了日を含めない | D6・I2 で検出 |
| X7 | 購買に `ManageSupplier` を許す | I2 で検出 |
| X8 | `ViewPurchasing` の行を消す | I4・W3 で検出 |
| X9 | `ManageSupplier` の行を消す | **通った（想定どおり）**。表に無い操作は管理者だけ、という既定と同じ結果になる |
| X10 | 登録の操作の権限を参照に変える | I1 で検出 |
| X11 | 役割に関係なく登録の口を出す | I3 で検出 |
| X12 | 画面が支払の月を送らない | I2 で検出 |
| X13 | 排他制約の 409 の対応を消す | I2 で検出 |
| X14 | 仕入先コードの重複の対応を消す | I1 で検出（`OperationErrorTests`） |
| X15 | 表で購買に仕入先の登録を許す | I1 で検出 |
| X16a | 「役割」の節より前に偽の表を置く（今の探し方） | 通る。偽の表を読まない |
| X16b | 同じ偽の表で、元の探し方（ファイルの先頭から） | I4 で検出。Minor 2 の修正が効いている |

### 6. CI と AI レビュー（PR #38）

- CI は1回で成功した（2件）。
- AI レビューは1回で「マージ可」（$0.7934・54秒）。Critical と Important は0件。
- Minor は5件。「段階4で試すこと」の3に従い、この PR には push せず Day66 に回した。
  1. `PermissionTests` の「月次締め」の説明のコメントが、新しい2行の上に来ている。
  2. 無効な仕入先・商品に仕入単価を登録できないことのテストが無い。
  3. ER 図の `closing_day` が `smallint`、マイグレーションは `integer`。
  4. `RoleTable` が「### 役割」の節の終わりで探すのを止めていない。
  5. `Suppliers.razor` で月の表記を二重に持っている。

## 今日学んだこと

- **同じ決まりを写す前に、部品へ移す。** 仕入先は得意先の、仕入単価は得意先別単価の写し。コピーで作ると、改定や特価の決まりを直す日に2か所を直すことになる。先に部品へ移し、既存のテストが通ることを確かめてから仕入側を作った。X1 で、検査を1か所外すと得意先のテストも落ちたのは、部品が本当に共有されている証拠。
- **既定の値がある決まりは、行を消しても検出できない。** X9 では、権限の表から `ManageSupplier` の行を消しても全部通った。表に無い操作は管理者だけ、という既定が、消した行と同じ結果を出すため。安全側の既定は、誤りを隠す既定でもある。
- **柵が2つあると、片方を外しても通る。** X5 は Domain だけ落ち、結合は通った。ユースケースが有効な単価だけを読むので、Domain の誤りが表に出ない。片方の柵だけを確かめるテストも要る。
- **AI レビューの Minor 2 は、対照実験で見つけられなかった穴。** `IsActive` の条件を外す実験を流していなかった。無効化の操作がまだ無いので現実には起きないが、作る日に気付けない。

## つまずき

- **全体を流すと、一覧を固定したテストが9件落ちた**
  - 症状: Web 4・端から端まで 4・結合 1 が失敗した。
  - 原因: メニューの並び、プリレンダーしない画面の一覧、DB の表の一覧を固定したテストがあった。
  - 対策: 仕入先と仕入単価を足して直した。
- **画面のテストで、1つのテストの中で2つの画面を開けなかった**
  - 症状: 「New services/implementations cannot be registered … after the first services has been retrieved」。
  - 原因: bUnit は、画面を描いた後にサービスを足させない。
  - 対策: 最初に画面を開く時だけ、利用者やユースケースを置く形にした。
- **DB から2つの値の組を直接読めなかった**
  - 症状: 「Could not read a PostgreSQL record」。
  - 原因: Npgsql は、値の組（ValueTuple）を行から読めない。
  - 対策: 行を読んでから値を比べる形に変えた。
- **対照実験の道具が、複数行の書き換えに失敗した**
  - 症状: X10 で、書き換える文字列が見つからなかった。
  - 原因: ファイルの改行が CRLF で、道具に渡した文字列は LF だった。
  - 対策: 道具が改行を合わせるように直し、X10 をやり直した。
- **Release ビルドで警告が1件出た**
  - 症状: CS1998（await の無い async のメソッド）。
  - 対策: そのテストを同期のメソッドにした。警告0。

## 気づき・発見

- **PR #38 も、CI 1回・AI レビュー1回で終わった。** 「マージ可」の後は翌日に回す、の試みは3本続けて効いている。
- **計画の「API は 403」は、決定で意味が変わった。** 計画を書いた時点では API を作る前提だった。決定を先に聞くと、完了条件の文言も一緒に読み直す必要がある。
- **Day64 の C8（まだ操作の無い行は検査されない）が、今日の2行で解消した。** 行を `UseCasesByRow` に移した後は、X15 でセルの誤りが検出された。

## 成果物

**sales-core**（タグ `day65`）
- [docs/decisions/2026-12-07.md](https://github.com/kiyo015/sales-core/blob/day65/docs/decisions/2026-12-07.md)（新規。本人の決定4件）
- [src/SalesCore.Domain/PaymentTerms.cs](https://github.com/kiyo015/sales-core/blob/day65/src/SalesCore.Domain/PaymentTerms.cs)（新規）
- [src/SalesCore.Domain/PricePeriods.cs](https://github.com/kiyo015/sales-core/blob/day65/src/SalesCore.Domain/PricePeriods.cs)（新規）
- [src/SalesCore.Domain/Supplier.cs](https://github.com/kiyo015/sales-core/blob/day65/src/SalesCore.Domain/Supplier.cs)（新規）
- [src/SalesCore.Domain/SupplierPrice.cs](https://github.com/kiyo015/sales-core/blob/day65/src/SalesCore.Domain/SupplierPrice.cs)（新規）
- [src/SalesCore.Infrastructure/Persistence/Migrations/20261207015343_AddSuppliers.cs](https://github.com/kiyo015/sales-core/blob/day65/src/SalesCore.Infrastructure/Persistence/Migrations/20261207015343_AddSuppliers.cs)（新規）
- [src/SalesCore.Application/MasterUseCases.cs](https://github.com/kiyo015/sales-core/blob/day65/src/SalesCore.Application/MasterUseCases.cs)
- [src/SalesCore.Web/Components/Pages/Masters/Suppliers.razor](https://github.com/kiyo015/sales-core/blob/day65/src/SalesCore.Web/Components/Pages/Masters/Suppliers.razor)（新規）
- [src/SalesCore.Web/Components/Pages/Masters/SupplierPrices.razor](https://github.com/kiyo015/sales-core/blob/day65/src/SalesCore.Web/Components/Pages/Masters/SupplierPrices.razor)（新規）
- [tests/SalesCore.Domain.Tests/SupplierTests.cs](https://github.com/kiyo015/sales-core/blob/day65/tests/SalesCore.Domain.Tests/SupplierTests.cs)（新規）
- [tests/SalesCore.Integration.Tests/SupplierTests.cs](https://github.com/kiyo015/sales-core/blob/day65/tests/SalesCore.Integration.Tests/SupplierTests.cs)（新規）
- [tests/SalesCore.Integration.Tests/SupplierPageTests.cs](https://github.com/kiyo015/sales-core/blob/day65/tests/SalesCore.Integration.Tests/SupplierPageTests.cs)（新規）
- [docs/domain/business-rules.md](https://github.com/kiyo015/sales-core/blob/day65/docs/domain/business-rules.md)（「5. 購買」、マスタの登録、役割の表の注記）
- [kiyo015/sales-core#38](https://github.com/kiyo015/sales-core/pull/38)

**Study**（タグ `day65`）
- [2026-12-07/summary.md](https://github.com/kiyo015/vibe-coding-study/blob/day65/2026-12-07/summary.md)
- [2026-12-07/summary.html](https://github.com/kiyo015/vibe-coding-study/blob/day65/2026-12-07/summary.html)
- [study_plan_next_month.md](https://github.com/kiyo015/vibe-coding-study/blob/day65/study_plan_next_month.md)

## 次回予告

**Day66 — 在庫の履歴と棚卸（Domain と永続化）。**
- 作業の前に聞く: 棚卸の間の入出庫を止めるか。
- 入出庫の履歴、在庫の表（履歴の写し）、棚卸。棚卸を確定すると、数えた数と帳簿の数の差を調整の入出庫にする。
- 完了条件: 棚卸で在庫が入り、在庫の表が履歴から計算し直した値と一致するテストが通る。実在庫を負にする入出庫が止まる。

- **持ち越し:**
  - PR #38 の AI レビューの Minor 5件。
  - 棚卸の行を `UseCasesByRow` に移す（Day64 の C8 が効くことを確かめる）。
  - 本人の操作: 開発用の購買の利用者（パスワードは user-secrets。Day71 までに相談）。dev-guard 1.4.1 への入れ直し（済んでいれば不要）。
  - `ApiAuthenticationTests` の一時的な失敗（見張る）。
  - これまでの持ち越し（PR #27・#16・#19 の残り、一覧のページ分けなど）。
