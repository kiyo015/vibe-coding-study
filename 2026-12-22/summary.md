# Day76 学習記録（2026-12-22）— 画面と API での権限の実効性テスト（段階4）

基幹システム開発計画の62日目。段階4（購買と在庫）の13日目。

- **決めたこと:** 作業の前に本人に3件を聞いた。3件とも推奨の案に決まった。
- **作ったこと:**
  - 段階4の18の操作を4つの役割で、本物のブラウザで確かめるテストを足した。
  - 「/」を含むコードを API で開くと 404 になる不具合を直した。
  - PR #49 の Minor 3件に対応した。
- **確かめたこと:**
  - テストは1,147件が合格した（Day75 から14件増）。
  - 対照実験は、入れた誤り8種類をすべて検出した。
- **レビューと CI:**
  - CI は1回目が失敗した。今日の変更と関係の無い、前からあるテストの競合が原因だった。再現してから直し、2回目で成功した。
  - AI レビューは2回とも「マージ可」。Critical・Important は無い。Minor は Day77 に回す。

## 今日行った処理

### 1. 本人に3件を聞いた

sales-core の `docs/decisions/2026-12-22.md` に記録した（11:59）。

| 論点 | 決定 |
|---|---|
| 画面の範囲 | 全18操作×4役割を、押した結果まで。参照の URL も4役割で開く |
| コードの記号 | API を画面と同じにする。`%2F` を「/」に戻して探す。コードに使える文字は変えない |
| 今日の範囲 | 権限・記号・PR #49 の Minor 3件 |

聞く前に、記号を含むコードを画面と API の両方で開いて調べた。画面は `/ # ? % + &` と空白のどれも開けた。API は「/」だけが 404 だった。

### 2. 段階4の画面の権限のテスト

`Stage4PermissionE2ETests` を足した。役割ごとに、操作の口（ボタンや欄）が出るかを見て、出ていれば押し、DB が変わったかを業務ルール集の役割の表と比べる。

| 役割 | できる操作 |
|---|---|
| 営業 | なし |
| 経理 | 仕入先の請求書の登録・照合し直し・取消、支払の登録・取消 |
| 購買 | 棚卸の5つ、発注の登録・取消、入荷、検収、仕入の取消 |
| 管理者 | 全部 |

- 18の操作のほかに、一覧から登録の画面への入口3つと、参照の URL も見る。
- 段階3のテストと同じ形なので、共通の部分を `ScreenPermissions` に移した。1つの操作が途中で止まっても、残りを確かめてから落ちる。
- 棚卸は倉庫ごとに1つしか実施できず、棚卸日以前の検収も止める。操作どうしがぶつからないように、別々の倉庫で行う。
- API の側は `ApiPermissionMatrixTests` が段階4の全経路を既に見ていた。足したものは無い。

### 3. 記号を含むコード

- **原因:** `/payable-balances/A%2F1` の `%2F` を、サーバーが「/」に戻さずに渡す。ほかの記号は戻る。
- **対応:** 残高の推移の2つの経路で「/」に戻す（`CodeInPath`）。
- **RED:** 8通りのコードのうち、「/」を含む2通りが落ちるのを見てから直した。
- **限界:** `%2F` という3文字を含むコードは、「/」に読み替わる。`A%2F1` を開くと `A/1` を探すので、`A/1` が登録されていればその残高が出る。画面も同じ。参照は全員に許しているので、権限の漏れにはならない。
- 入出庫の履歴と残高の推移を本物のブラウザで開くテスト（`CodeSymbolE2ETests`）と、月の詳細のリンクのエスケープを見るテストも足した。

### 4. PR #49 の Minor 3件

| # | 指摘 | 対応 |
|---|---|---|
| 1 | テストの順がメソッドの並びに頼っている | `[Order(n)]` の番号で決める |
| 2 | 段階3のテストが途中で落ちると、段階4も分かりにくく落ちる | 「段階3のテストが締め終わっていない。先にそちらの失敗を見る」と理由を出す |
| 3 | マイグレーションのコメントの位置 | `Up` の中に移した。適用済みなので SQL は変えていない |

### 5. 対照実験

権限の実験は、「できない」はずの45組（操作39・登録の入口6）で数えた。

| 外したもの | 口が出た | DB が変わった | 結合テスト |
|---|---|---|---|
| 画面の隠し方（17か所） | 41組 | 0組 | 流していない |
| 入口の検査（21か所） | 2組 | 2組 | 21のユースケースと10の API の経路で検出 |
| 両方 | 45組 | 39組（押す操作の全部） | 流していない |

- 画面の隠し方だけを外した時に口が出なかった4組は、請求書と支払の登録の画面。仕入先を読む問い合わせを入口が拒む。
- 入口の検査だけを外した時の2組は、支払の登録（営業・購買）。この画面は自分では役割を検査せず、入口だけで守っている。入金の登録の画面も同じ作り。今は正しく拒まれるので、変えていない。

ほかの5種類も検出した。

| 誤り | 落ちたテスト |
|---|---|
| コードの役割の表で、棚卸を営業にも許す | 画面の権限、`PermissionTests` |
| 在庫の一覧と月の詳細のリンクをエスケープしない | `CodeSymbolE2ETests`、`MonthlyClosingPageTests` |
| API の仕入先コードを戻さない | 記号のテストのうち「/」を含む2通り |
| 端から端までのテストの順を逆にする | 段階3のテスト |
| 段階3のテストを途中で落とす | 段階4のテストが、足した理由を出して落ちた |

### 6. 確かめたこと

- テスト: 1,147件すべて合格（Domain 492・Web 48・アーキテクチャ 23・結合 553・端から端まで 31）。
- Release ビルド（`-warnaserror`）: 警告0。

### 7. CI の失敗と AI レビュー（PR #50）

**CI の1回目は失敗。** 結合テスト `CustomerPricePageTests.画面を開いた後のほかの人の登録は_知らせに出ない` が「A command is already in progress」で落ちた。

- **原因:** 得意先別単価の画面は、単価 → 得意先 → 商品の順に読む。単価の行は、残りを読んでいる途中でも画面に出ることがある。テストは行が出た時点で DB を使い、同じ接続で問い合わせが重なった。
- **再現:** 得意先か商品の問い合わせだけを待たせると、同じエラーで落ちた。このクラスの9件のうち4件に同じ競合があった。
- **対応:** 画面を開く共通の場所で、最後に読む商品まで待つ。待たせた状態でも9件が通った。製品のコードは変えていない。
- 2026-11-25 の CI でも同じ競合が出ていて、その時、このクラスでは1つのテストだけを直していた。

**CI の2回目は成功。**

**AI レビュー**は2回とも「マージ可」（1回目 $0.7660・49秒、2回目 $0.8407・81秒）。Minor は Day77 に回す。

1. 業務ルール集の「`%2F` を含むコードは開けない」が実際より弱い。別のコードが開くことを書き足し、テストでも固定する（2回とも指摘）。
2. `Stage4PermissionE2ETests` の参照の URL で、コードをエスケープしていない。
3. `OrderAttribute` の番号の読み方と置き場所（任意）。

## 今日学んだこと

- **画面のテストだけでは、入口の検査が無いことに気付けない。** 入口の21か所を全部外しても、画面のテストで落ちたのは支払の登録の2組だけだった。画面が先に止めるため。入口は、ユースケースと API のテストで見る。
- **片方ずつ外すと、どこが1段だけで守られているかが見える。** 支払の登録の画面が入口だけで守られていることは、普通に動かしても分からない。実験の結果の「2組」から分かった。
- **たまに落ちるテストは、落ちる順番を作ると再現できる。** 全部の問い合わせを一律に待たせても、CI で落ちたテストは落ちなかった。最初の問い合わせはすぐ終え、次だけを待たせると、同じエラーになった。
- **競合を1つのテストだけで直すと、同じクラスの中に残る。** 11月に直した隣のテストに、同じ競合が4件残っていた。共通の場所で直せば、後から足すテストにも効く。

## つまずき

- **新しい画面のテストが、購買と管理者で時間切れになった**
  - 原因: 棚卸に商品を足すボタンは、数量の欄を出るまで押せない。テストは欄に入れたまま押そうとしていた。
  - 対策: 欄を出てから押す。人が欄に入れてすぐ押す場面は、別に「数える」のボタンで試し、1回で入ることを見た。
- **対照実験の1回がビルドで止まった**
  - 原因: 食い違いを全件出すために足した C# の文字列に、改行がそのまま入った。
  - 対策: 区切りを別の文字に変えて流し直した。
- **`%2F` のコードの説明が不正確だった**
  - 症状: 業務ルール集に「開けない」と書いた。実際は別のコードが開くことがある。
  - 対策: Day77 で直す。決定の記録の質問文には、正しく書いてある。

## 気づき・発見

- `SupplierPageTests` の2件も、仕入先の問い合わせを待たせると落ちる。画面が空の一覧を読み終えたかどうかが、画面から分からない。Day77 の画面のテストの整理で一緒に見る。
- ほかの画面のテストは、この待たせ方ではまだ調べていない。

## 成果物

**sales-core**（タグ `day76`）
- [docs/decisions/2026-12-22.md](https://github.com/kiyo015/sales-core/blob/day76/docs/decisions/2026-12-22.md)（新規。本人の決定3件）
- [tests/SalesCore.E2E.Tests/Stage4PermissionE2ETests.cs](https://github.com/kiyo015/sales-core/blob/day76/tests/SalesCore.E2E.Tests/Stage4PermissionE2ETests.cs)（新規。段階4の画面の権限）
- [tests/SalesCore.E2E.Tests/ScreenPermissions.cs](https://github.com/kiyo015/sales-core/blob/day76/tests/SalesCore.E2E.Tests/ScreenPermissions.cs)（新規。段階3と段階4の共通の部品）
- [tests/SalesCore.E2E.Tests/Stage3PermissionE2ETests.cs](https://github.com/kiyo015/sales-core/blob/day76/tests/SalesCore.E2E.Tests/Stage3PermissionE2ETests.cs)（共通の部品を使う形に）
- [tests/SalesCore.E2E.Tests/CodeSymbolE2ETests.cs](https://github.com/kiyo015/sales-core/blob/day76/tests/SalesCore.E2E.Tests/CodeSymbolE2ETests.cs)（新規。記号を含むコード）
- [tests/SalesCore.E2E.Tests/SalesToClosingE2ETests.cs](https://github.com/kiyo015/sales-core/blob/day76/tests/SalesCore.E2E.Tests/SalesToClosingE2ETests.cs)（`[Order(n)]`、落ちた理由）
- [src/SalesCore.Api/Program.cs](https://github.com/kiyo015/sales-core/blob/day76/src/SalesCore.Api/Program.cs)（`CodeInPath`）
- [src/SalesCore.Infrastructure/Persistence/Migrations/20261221011924_GuardMatchingInClosedMonths.cs](https://github.com/kiyo015/sales-core/blob/day76/src/SalesCore.Infrastructure/Persistence/Migrations/20261221011924_GuardMatchingInClosedMonths.cs)（コメントの位置だけ）
- [tests/SalesCore.Integration.Tests/MonthlyClosingApiTests.cs](https://github.com/kiyo015/sales-core/blob/day76/tests/SalesCore.Integration.Tests/MonthlyClosingApiTests.cs)（記号8通り）
- [tests/SalesCore.Integration.Tests/MonthlyClosingPageTests.cs](https://github.com/kiyo015/sales-core/blob/day76/tests/SalesCore.Integration.Tests/MonthlyClosingPageTests.cs)（リンクのエスケープ）
- [tests/SalesCore.Integration.Tests/CustomerPricePageTests.cs](https://github.com/kiyo015/sales-core/blob/day76/tests/SalesCore.Integration.Tests/CustomerPricePageTests.cs)（CI で落ちた競合）
- [docs/domain/business-rules.md](https://github.com/kiyo015/sales-core/blob/day76/docs/domain/business-rules.md)（コードの記号、画面の権限のテスト）
- [docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md](https://github.com/kiyo015/sales-core/blob/day76/docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md)（完了の確かめ方、経路、決定）
- [CLAUDE.md](https://github.com/kiyo015/sales-core/blob/day76/CLAUDE.md)、[docs/onboarding.md](https://github.com/kiyo015/sales-core/blob/day76/docs/onboarding.md)（テストの説明）
- [kiyo015/sales-core#50](https://github.com/kiyo015/sales-core/pull/50)（マージした PR）

**Study**（タグ `day76`）
- [2026-12-22/summary.md](https://github.com/kiyo015/vibe-coding-study/blob/day76/2026-12-22/summary.md)
- [2026-12-22/summary.html](https://github.com/kiyo015/vibe-coding-study/blob/day76/2026-12-22/summary.html)
- [study_plan_next_month.md](https://github.com/kiyo015/vibe-coding-study/blob/day76/study_plan_next_month.md)（Day76 の実測）

## 次回予告

**Day77 — 画面のテストの操作をまとめる、確かめていないこと。**
- 画面のテストの `Click()`・`Submit()` 約70か所を共通の部品に置き換える。直接の呼び出しをテストで止められるかも確かめる。
- 締めと検収・支払が重なった時のデッドロックと 409 を、実際に起こして確かめる。
- 完了条件: 直接の呼び出しが残っておらず、端から端までを続けて3回流して3回とも成功する。
- 持ち越し:
  - PR #50 の Minor（上の「7.」のとおり）。
  - 読み込みの途中で進む画面のテスト。`SupplierPageTests` の2件と、まだ調べていない画面。
