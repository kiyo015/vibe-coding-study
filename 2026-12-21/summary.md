# Day75 学習記録（2026-12-21）— 段階4の端から端までのテスト

基幹システム開発計画の61日目。段階4（購買と在庫）の12日目。

- **決めたこと:** 作業の前に本人に4件を聞いた。4件とも推奨の案に決まった。
- **作ったこと:**
  - 本物のブラウザで、受注から買掛金の残高までを1本通すテストを足した。流れは次のとおり。
    - 営業の受注110箱は、在庫が100箱しかないので出荷を指示できない。
    - 購買が発注し、2回の入荷・検収を経ると出荷できる。
    - 経理が照合と支払をし、3か月の月次締めで買掛金は 952 → 415 → 0円になる。
  - 締めた月の仕入先の請求書が「照合済」に変わる UPDATE を、DB のトリガーで止めた（PR #48 の Minor 4）。
  - PR #48 の残りの Minor 3件（業務ルール集の参照、古いコメント、`Close` の引数を必須に）にも対応した。
- **確かめたこと:**
  - テストは1,133件が合格した（Day74 から3件増）。トリガーのテストは、マイグレーションの前に失敗するのを見た。
  - 対照実験12通りは、全部を最初から検出した。
- **レビューと CI:**
  - CI は1回目が成功した。
  - AI レビューは1回目で「マージ可」。Critical・Important は無い。Minor 3件は Day76 に回す。

## 今日行った処理

### 1. 本人に4件を聞いた

sales-core の `docs/decisions/2026-12-21.md` に記録した（10:15）。

| 論点 | 決定 |
|---|---|
| 購買の利用者 | 開発用 DB には置かない。購買の画面は管理者で触る。必要なら Day79 の振り返りで考える |
| 照合し直し（PR #48 の Minor 4） | 仕入先の請求書が「照合済」に変わる UPDATE を、締め日が締めた月なら DB のトリガーで止める。支払で払った額が変わる UPDATE は止めない |
| E2E の範囲 | 結合テスト（Day74）と同じ3か月の数を、2026年1月〜3月の日付で通す |
| 今日の範囲 | PR #48 の Minor 4件と、段階4の端から端までのテスト |

### 2. 端から端までのテスト（段階4）

`SalesToClosingE2ETests` に1本足した。実行ごとに自分で仕入先・商品・利用者を作る。

| 日付 | 操作 | 画面で確かめたこと |
|---|---|---|
| 1/5 | 営業が110箱を受注し、出荷を指示する | 指示できず「倉庫 W.. の在庫が足りない: P..A は指示 110、使える数 100(実在庫 100、引当済み 0)」 |
| 1/5 | 購買が発注する（ボルト10箱・お茶5本） | 単価に仕入単価 80.00・33.33 が入る。発注済 |
| 1/28・1/29 | 入荷・検収（ボルト10とお茶1、次の日にお茶1） | 仕入 833円と34円（累計差分） |
| 1/29 | 出荷する（110箱） | 出荷済 |
| 1/31 | 経理が請求を締め、仕入先の請求書 INV-0131（10%: 800/80、8%: 67/5）を照合する | 売上の請求 12,705円、照合済 952円 |
| 2/1 0:30 | 1月を締める | 買掛金 0・867・85・0・952、売掛金 0・11,550・1,155・0・12,705 |
| 2/1 | 仕入を取り消す | 赤伝 −34円 |
| 3/10 | 2/28 締めの請求書 INV-0228（8%: −34/−3）を照合し、2/28 付けで500円を払い、2月を締める | 照合済 −37円。買掛金 952・−34・−3・500・415 |
| 4/1 | 415円を払い、3月を締める | 買掛金 415・0・0・415・0。仕入先の推移の画面に3行 |

- 数と金額は、結合テスト `PayableClosingTests`（2030年6月〜8月）と同じ。
- **テストの順:**
  - 月次締めは DB に1つで、締めた月の日付は入れられない。
  - Day60 のテストが2025年12月まで締めるので、段階4のテストはその後に流す必要がある。
  - 同じクラスに置き、書いた順に流す `DeclarationOrderer`（xUnit の `ITestCaseOrderer`）を足した。
  - 段階4のテストは単独で流しても通る。

### 3. PR #48 の Minor 4件

| # | 指摘 | 対応 |
|---|---|---|
| 1 | 業務ルール集「4. 請求」の月次締めが、売上・入金だけで書かれている | 「5. 購買」の「買掛金と月次締め」への参照を足した |
| 2 | `firstTransactionDate` の説明が古い | 「売上・入金・仕入・支払の一番古い日付」に直した |
| 3 | `Close` の購買の引数を省ける | 必須にし、`?? []` を外した。Domain のテストは `[], [], []` を渡す |
| 4 | 締めた月の請求書の照合し直しに DB の止めが効かない | マイグレーション `GuardMatchingInClosedMonths` でトリガーを足した |

トリガーの中身は次のとおり。

```sql
CREATE TRIGGER tr_supplier_invoices_matched_closed_month
BEFORE UPDATE OF status ON supplier_invoices FOR EACH ROW
WHEN (NEW.status = 'Matched' AND OLD.status <> 'Matched')
EXECUTE FUNCTION reject_closed_month('closing_date');
```

- 既存の `reject_closed_month` を使うので、理由の文と制約名 `ck_closed_month` は INSERT の側と同じになる。
- SQL を `docs/migrations/2026-12-21-GuardMatchingInClosedMonths.sql` に書き出して読んだ。データを消す操作・CASCADE・型の変更・データの INSERT は無い。
- テスト用 DB と開発用 DB に適用した。開発用 DB では、適用前にこれだけが未適用であることを確かめた。
- 結合テストを2件足した。
  - 締めた月の請求書を `UPDATE ... SET status = 'Matched'` すると、DB が `ck_closed_month` で止める。マイグレーションの前に失敗するのを見た。
  - 締めた月の不一致の請求書は取り消せる。対照実験の前に、このテストが無いと「状態の UPDATE を全部止めるトリガー」に気付けないと分かって足した。

### 4. 対照実験（12通り）

誤りを1つずつ入れて流し、元のファイルに戻した。12通りとも最初から検出した。

| 群 | 誤り | 落ちたテスト |
|---|---|---|
| 結合（2） | T1 トリガーが無い | 照合済に変わる UPDATE を止める |
| | T2 トリガーが状態の UPDATE を全部止める | 不一致の請求書は取り消せる |
| E2E（10） | E1 在庫が足りなくても出荷を指示できる、E2 発注に仕入単価を入れない、E3 検収で入庫しない、E4 赤伝を元の仕入日にする、E5 仕入の取消のボタンを出さない、E6 請求書の画面が 8% の行を送らない、E7 支払の画面が支払日を今日にする、E8 月の詳細の買掛金の税を出さない、E9 推移の期末に期首を出す | 段階4のテスト |
| | E10 段階4のテストを先に流す | 段階3のテスト（月次締めの月が合わない） |

- E2E の誤り9通りは、同じ1本のテストが落ちた。止まった位置は失敗までの秒数（13〜57秒）でしか見ていない。
- 実験の後にビルドし直してから全テストを流した。

### 5. 確かめたこと

- テスト: 1,133件すべて合格（Domain 492・Web 48・アーキテクチャ 23・結合 544・端から端まで 26）。
- Release ビルド（`-warnaserror`）: 警告0。
- 段階4の設計書の完了の確かめ方の表に、Day75 の行（テストと対照実験12通り）と経路を書いた。Day74 の「照合し直しの DB の止めはユースケースだけ」に取り消し線を引いた。

### 6. CI と AI レビュー（PR #49）

- **CI:** 1回目で2つとも成功。
- **AI レビュー1回目「マージ可」**（$0.6277、47秒）。Critical・Important なし。手計算（34円・−34円・−3円・952 → 415 → 0円）が業務ルール集と合っていることもレビューが確かめた。
- **Minor 3件は Day76 に回す（いつもの既定）:**
  1. `DeclarationOrderer` はメソッドの並び（`MetadataToken`）が書いた順になることに頼っている。コンパイラの振る舞いで、言語の約束ではない。`[Order(n)]` のような属性にすると壊れにくい。
  2. 段階3のテストが途中で落ちると、段階4のテストも締める月が合わずに落ちる。段階4の最初の締めで「段階3のテストが締め終わっていない」と出すと読みやすい。
  3. マイグレーションのクラスのコメントが、`//` と `/// <inheritdoc />` の間に挟まっている。

## 今日学んだこと

- **端から端までのテストには、RED が無い。** 画面も API も作ってあるので、最初から通る。代わりに、誤りを入れて落ちることで確かめた。誤り9通りが同じ1本のテストで落ち、どこで止まったかは秒数でしか分からない。長い1本のテストは「落ちる」ことは確かめやすいが、「どこが壊れたか」は読みにくい。
- **止める仕組みのテストは、止める側と止めない側を対で書く。** 「照合済に変わる UPDATE を止める」だけでは、状態の UPDATE を全部止めるトリガーでも通る。取消（不一致 → 取消）が通るテストを足して、止めすぎも検出できた（T2）。
- **DB を共有する E2E は、テストの順も仕様になる。** 月次締めは1つで、締めた月は戻らない。2本のテストが別の年の月を締めても、順を逆にすると段階3のテストが落ちる（E10）。順を決める仕組みを足し、逆の順で落ちることも実験で確かめた。
- **トリガーの `WHEN` で、止める変化だけを選べる。** `BEFORE UPDATE OF status` と `NEW.status = 'Matched' AND OLD.status <> 'Matched'` で、照合し直しだけを止め、払った額の UPDATE と取消は通す。決定2の線引きを、そのまま SQL に書けた。

## つまずき

- **発注の単価の期待値が合わなかった**
  - 症状: `#unit-cost-0` を "80" と期待したが、画面は "80.00" だった。
  - 原因: 仕入単価を小数2桁の形で入れている（Day71 の画面の仕様）。
  - 対策: 期待値を "80.00" に直した。
- **対照実験のスクリプトが構文エラーで止まった**
  - 原因: T2 の行で引用符の組み合わせを間違えた。
  - 対策: その行だけ書き直して流し直した。
- **状態を enum で比べようとした**
  - 原因: `SupplierInvoiceView.Status` は文字列だった。
  - 対策: "Unmatched" と文字列で比べた。

## 気づき・発見

- **今日は、私が一人で決めた既定を AI レビューに止められなかった。** 作業の前に、照合し直しの止め方とテストの範囲を本人に聞いた。2週目の振り返りの「既定を置いた時点で本人に聞く」が効いた。
- **Minor 4件を直すと、Minor 3件が出た。** 3件とも今日足したテストの順の仕組みとコメントに関するもので、業務の決まりの指摘ではない。

## 成果物

**sales-core**（タグ `day75`）
- [docs/decisions/2026-12-21.md](https://github.com/kiyo015/sales-core/blob/day75/docs/decisions/2026-12-21.md)（新規。本人の決定4件）
- [tests/SalesCore.E2E.Tests/SalesToClosingE2ETests.cs](https://github.com/kiyo015/sales-core/blob/day75/tests/SalesCore.E2E.Tests/SalesToClosingE2ETests.cs)（段階4の端から端までのテスト、`DeclarationOrderer`）
- [src/SalesCore.Infrastructure/Persistence/Migrations/20261221011924_GuardMatchingInClosedMonths.cs](https://github.com/kiyo015/sales-core/blob/day75/src/SalesCore.Infrastructure/Persistence/Migrations/20261221011924_GuardMatchingInClosedMonths.cs)（新規。照合済に変わる UPDATE のトリガー）
- [docs/migrations/2026-12-21-GuardMatchingInClosedMonths.sql](https://github.com/kiyo015/sales-core/blob/day75/docs/migrations/2026-12-21-GuardMatchingInClosedMonths.sql)（新規）
- [tests/SalesCore.Integration.Tests/PayableClosingTests.cs](https://github.com/kiyo015/sales-core/blob/day75/tests/SalesCore.Integration.Tests/PayableClosingTests.cs)（止める側と止めない側の2件）
- [src/SalesCore.Domain/MonthlyClosing.cs](https://github.com/kiyo015/sales-core/blob/day75/src/SalesCore.Domain/MonthlyClosing.cs)（Minor 2・3）
- [tests/SalesCore.Domain.Tests/MonthlyClosingTests.cs](https://github.com/kiyo015/sales-core/blob/day75/tests/SalesCore.Domain.Tests/MonthlyClosingTests.cs)（必須の引数）
- [docs/domain/business-rules.md](https://github.com/kiyo015/sales-core/blob/day75/docs/domain/business-rules.md)（「4.」から「5.」への参照、照合済に変わる UPDATE）
- [docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md](https://github.com/kiyo015/sales-core/blob/day75/docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md)（完了の確かめ方、経路、決定）
- [kiyo015/sales-core#49](https://github.com/kiyo015/sales-core/pull/49)（マージした PR）

**Study**（タグ `day75`）
- [2026-12-21/summary.md](https://github.com/kiyo015/vibe-coding-study/blob/day75/2026-12-21/summary.md)
- [2026-12-21/summary.html](https://github.com/kiyo015/vibe-coding-study/blob/day75/2026-12-21/summary.html)
- [study_plan_next_month.md](https://github.com/kiyo015/vibe-coding-study/blob/day75/study_plan_next_month.md)（Day75 の実測）

## 次回予告

**Day76 — 画面と API での権限の実効性テスト（段階4）。**
- 段階4で足した操作を4つの役割それぞれで確かめる（口が出るか、押したら結果が変わるか）。API の全経路も4つの役割で。
- 対照実験: 入口の検査と画面の隠し方を、片方ずつと両方で外す。
- 完了条件: 段階4の操作の権限の実効性テストが、API と画面の両方で対照実験付きで合格している。
- 持ち越し:
  - PR #49 の Minor 3件（上の「6.」のとおり）。
  - 記号を含むコードの履歴を本物のサーバーで開く経路。
