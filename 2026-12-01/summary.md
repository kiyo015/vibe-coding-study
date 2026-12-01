# Day61 学習記録（2026-12-01）— 段階3の操作の権限を、API の全経路と画面の操作で確かめる

基幹システム開発計画の47日目。段階3（販売の完結）の12日目。

- **決めたこと:** 作業の前に本人に4件を聞いた。どれも推奨の案に決まった。
- **作ったこと:**
  - API の全経路を、3つの役割・役割なし・未ログインで呼ぶテスト。
  - 段階3の画面の10操作を、3つの役割で「出るか」「押したら DB が変わるか」まで確かめるテスト。
  - 出荷日を日本時間の今日までにする検査。
  - 利用者を作る処理を、起動の時以外に呼べないようにする構造のテスト。
- **確かめたこと:**
  - 対照実験66件と、AI レビューの後の追加2件。すべて事前の見込みどおり。
  - 画面の隠し方だけ・入口の検査だけ・両方、の3通りを分けて外した。

**完了条件「段階3の操作の権限の実効性テストが、API と画面の両方で対照実験付きで合格している」は達成した。**
- AI レビューは3回とも「マージ可」（Critical・Important なし）。費用は計 $2.5255。
- CI は3回のうち、1回目が落ちた（今日触っていない画面のテスト。下の「つまずき」）。2回目と3回目は成功した。

## 今日行った処理

### 1. 作業の前に、本人に4件を聞いた

| 問い | 決定 |
|---|---|
| 今日より先の出荷日を許すか（まだ来ていない日の売上が立つ） | **止める。** 見積日・入金日と同じく日本時間の今日まで。前もって確定しておくことはできなくなる |
| 権限の検査の無い、利用者の作成の入口をどう狭めるか | **private ＋ 構造テスト。** `CreateUserAsync` は private。`EnsureUserAsync` は、画面の起動の処理（`Program`）以外から呼ぶとテストが落ちる |
| 画面の権限のテストの範囲 | **全操作×3役割、結果まで。** 出るかに加え、押して DB が変わったかを見る。月次締めだけは出るかまで |
| API の権限のテストの範囲 | **全経路×3役割。** 経路はプログラムから列挙し、対応の書き忘れで落とす |

2件目は、Day38 からの持ち越し「`internal` にする」を変えた。`internal` にしても、起動の時に呼ぶ画面のアセンブリに見せれば、画面の部品からも呼べるままになる。

### 2. API の全経路（`ApiPermissionMatrixTests`）

- 本物のログインで受け取ったトークンで、営業・経理・管理者・役割の無い利用者・未ログインの5通りで、すべての経路を呼ぶ。
- 期待は業務ルール集の役割の表をそのまま読む（`RoleTable`。`PermissionTests` と共用）。
- 「通る」は 401・403・500 以外。無い id で呼ぶので、何も変わらない。
- 経路をプログラムから列挙して、表の行との対応と比べる。経路を足して書き忘れると落ちる。
- 承認待ちの受注の承認は、経路が同じで表の行が違うので、別のテストにした（管理者だけが通る）。

### 3. 段階3の画面（`Stage3PermissionE2ETests`）

| 操作 | 営業 | 経理 | 管理者 |
|---|---|---|---|
| 見積の登録・明細を直す・提出・失注・受注化 | できる | できない | できる |
| 入金の登録・取消 | できない | できる | できる |
| 月次締め（出るかまで） | できない | できる | できる |
| 得意先別単価の登録・無効化 | できない | できない | できる |

- 操作ごとに別の見積・入金・単価を用意し、前の操作の結果に頼らない。
- 参照の画面は、どの役割でも URL を直接開けることを見る。
- 期待は表から書き写す。製品の `Permissions` から作ると、表の誤りを見逃す。

### 4. 出荷日は日本時間の今日まで

- `SalesOrderUseCases.ConfirmShipmentAsync` で、保存の前に止める。API は 400、画面は理由を出す。
- テストの時刻は日本時間 11/10 0:30（UTC ではまだ 11/9）。翌日は止まり、今日なら通る。
- 1本の流れ（`SalesToClosingE2ETests`）は、出荷の前に時計を 10/10 に進めてログインし直す（PR #33 の Minor 1）。

### 5. 利用者の作成（`UserCreationTests`）

- コンパイル済みのコード（IL）を調べ、`EnsureUserAsync`・`EnsureRolesAsync` を呼ぶ型を列挙する。
- 画面は `Program` だけ、API と Application の中は0。
- **漏れ:** `Program` の中なら、起動の時以外（エンドポイントのラムダ）から呼んでも落ちない。リフレクションも見ない。文書にそう書いた。

### 6. E2E の時計の戻し忘れ（PR #33 の Minor 3）

- データを用意する `E2EData.SeedAsync` の始めに、必ず本当の時刻に戻す。
- 「戻し忘れを見つける」のではなく、「戻し忘れても次に残らない」形にした。どの順で動いても同じになる。

### 7. RED

- 先の出荷日は、実装の前は API が 200 を返し、画面に理由が出なかった（2件失敗）。
- `PermissionTests` は、`CreateUserAsync` を例外から外すと、private にする前は落ちた。
- **権限のテスト3つ（`UserCreationTests`・`ApiPermissionMatrixTests`・`Stage3PermissionE2ETests`）は最初から通った。** 守りが既にあったため。落ちることは対照実験で確かめた。

### 8. 対照実験（66件 ＋ 追加2件）

| 対象 | 件数 | 結果 |
|---|---:|---|
| F 先の出荷日（検査を外す・今日も拒む・UTC の日付・保存の後に検査）と、1本の流れの時計 | 5 | 5件とも検出 |
| U 利用者の作成（公開に戻す・画面の部品・非同期のラムダ・API から呼ぶ・調べ方を壊す2通り） | 6 | 6件とも検出 |
| A API（検査を外す・別の操作で検査・コードの表を広げる／狭める・経路を足す／消す・業務ルール集の表だけ変える・未ログインを止めない・別のユースケースを呼ぶ など） | 11 | 11件とも検出 |
| W 画面（操作ごとに、隠し方だけ・入口だけ・両方を外す など） | 33 | 25件を検出。**入口だけの8件は画面では落ちない** |
| Wi 上の8件を結合テストで | 8 | 8件とも検出 |
| C 時計の戻し（始めだけ・終わりだけ・両方を外す） | 3 | 片方ずつは通り、両方で4件落ちる |
| 追加: Application の中から呼ぶ・HTTP メソッドの無い経路を足す | 2 | 2件とも検出 |

外し方ごとの画面の結果:

| 外したもの | 画面に出る | DB が変わる |
|---|---|---|
| 画面の隠し方だけ | 出る | 変わらない（入口が止める） |
| 入口の検査だけ | 出ない（画面が止める） | 変わらない |
| 両方 | 出る | **変わる** |

### 9. CI と AI レビュー（PR #34）

| 回 | CI | AI レビュー | 主な指摘と対応 |
|---|---|---|---|
| 1回目 | 失敗（1件） | マージ可 $0.8403 | Minor 5件。Application の中からの呼び出し、HTTP メソッドの無い経路、10月を締めない前提の明記、利用者名の作り方を直した。1秒の待ちは直さない |
| 2回目 | 成功 | マージ可 $0.8823 | Minor 4件。利用者の作成の強制に「漏れあり」と書いた。1秒の待ち、作成者 `e2e-setup`、前提の Assert は直さない |
| 3回目 | 成功 | マージ可 $0.8029 | Minor 4件。返品日の上限を「決めていないこと」に書くのは Day62 へ。残る3件（1秒の待ち、`FixedClock` の共有、待ち時間の定数）は任意 |

### 確認

- テストは 776件 → **787件**（Domain 337・Web 47・アーキテクチャ 23・結合 357・端から端まで 23）。+11。
- 端から端までのテストは、続けて2回流して2回とも成功した。
- Release ビルドの警告は0件。

## 今日学んだこと

- **守りが2段ある時は、1段ずつと両方の3通りを外して、初めてどちらが効いているか分かる。** 「出る」と「変わる」を分けて測ると、隠し忘れ（出るが変わらない）と本当の穴（出て変わる）を区別できる。
- **1つの種類のテストでは、入口の検査を外しても気づけない。** 画面のテストは隠し方が先に止める。入口の8件は結合テストだけが落とした。API の経路が無い得意先別単価の2操作は、`PermissionTests` だけが落とす。
- **`internal` は、呼ぶ側のアセンブリに見せた時点で範囲の制限にならない。** 「どの型から呼ばれるか」は、コンパイル済みのコードを調べるテストで止められる。
- **検出より、残らない形の方が簡単なことがある。** 時計の戻し忘れは、見つけるテストを作るより、始めに戻す1行の方が短く、順番にも頼らない。
- **直した不具合は、同じ形の複製を全部探して直す。** 描き直しとの競合は PR #27 で直したのに、複製の4ファイルに古い形が残っていて、今日の CI で落ちた。

## つまずき

- **CI で、今日触っていない `CustomerPricePageTests` が落ちた**
  - 症状: `UnknownEventHandlerIdException`（探した要素の操作の口が無い）。
  - 原因（見立て）: 要素を探してから値を入れるまでの間に、画面が描き直された。
  - 確かめ方: 同じテストを CPU に負荷をかけて400回動かしても再現しない。描き直し続ける間に300回入れる一時テストでは、古い形は同じ例外が1回、`InvokeAsync` の中で探して入れる形は0回。
  - 対策: 6ファイルに複製されていた `Type` を `PageInput.Type` 1つにまとめた。`CLAUDE.md` にも書いた。
- **朝の健康診断が NG 1件だった**
  - 症状: 10:00 の定時の診断で、sales-core のテストが2件失敗。
  - 原因: 書いた直後の RED のテストを、診断が拾った。不具合ではない。同じ時にビルドもファイルのロックで落ちた。
  - 対策: 締めで流し直す。定時の診断の時間帯に RED の作業を重ねない。
- **月次締めの欄を、出る前に「出ない」と判定した**
  - 症状: 画面のテストが、月次締めの時だけ不安定だった。
  - 原因: 表が出た後に、締めの欄が出る。
  - 対策: 1秒まで待ってから「出ない」とする。遅い CI で1秒より後に出ると見逃す（入口の検査は結合テストが見る）。

## 気づき・発見

- **返品日の上限は決めていない。** 返品日も売上日になる。返品の操作を作る時に、出荷日と同じ決定が要る（AI レビュー3回目）。
- **段階3の設計の強制の表に、空欄が1つ残っている。** 「割当の合計が入金額・請求額を超えない」の確かめた日。Day62 で埋める。

## 成果物

**sales-core**（タグ `day61`）
- [tests/SalesCore.Integration.Tests/ApiPermissionMatrixTests.cs](https://github.com/kiyo015/sales-core/blob/day61/tests/SalesCore.Integration.Tests/ApiPermissionMatrixTests.cs)（新規）
- [tests/SalesCore.E2E.Tests/Stage3PermissionE2ETests.cs](https://github.com/kiyo015/sales-core/blob/day61/tests/SalesCore.E2E.Tests/Stage3PermissionE2ETests.cs)（新規）
- [tests/SalesCore.Architecture.Tests/UserCreationTests.cs](https://github.com/kiyo015/sales-core/blob/day61/tests/SalesCore.Architecture.Tests/UserCreationTests.cs)（新規）
- [tests/SalesCore.Architecture.Tests/AssemblyMetadata.cs](https://github.com/kiyo015/sales-core/blob/day61/tests/SalesCore.Architecture.Tests/AssemblyMetadata.cs)
- [tests/SalesCore.Integration.Tests/RoleTable.cs](https://github.com/kiyo015/sales-core/blob/day61/tests/SalesCore.Integration.Tests/RoleTable.cs)（新規。`PermissionTests` から切り出し）
- [tests/SalesCore.Integration.Tests/PageInput.cs](https://github.com/kiyo015/sales-core/blob/day61/tests/SalesCore.Integration.Tests/PageInput.cs)（新規）
- [tests/SalesCore.Integration.Tests/PermissionTests.cs](https://github.com/kiyo015/sales-core/blob/day61/tests/SalesCore.Integration.Tests/PermissionTests.cs)
- [tests/SalesCore.Integration.Tests/SalesOrderApiTests.cs](https://github.com/kiyo015/sales-core/blob/day61/tests/SalesCore.Integration.Tests/SalesOrderApiTests.cs)
- [tests/SalesCore.Integration.Tests/ShipmentPageTests.cs](https://github.com/kiyo015/sales-core/blob/day61/tests/SalesCore.Integration.Tests/ShipmentPageTests.cs)
- [tests/SalesCore.E2E.Tests/SalesToClosingE2ETests.cs](https://github.com/kiyo015/sales-core/blob/day61/tests/SalesCore.E2E.Tests/SalesToClosingE2ETests.cs)
- [tests/SalesCore.E2E.Tests/E2EData.cs](https://github.com/kiyo015/sales-core/blob/day61/tests/SalesCore.E2E.Tests/E2EData.cs)
- [src/SalesCore.Application/SalesOrderUseCases.cs](https://github.com/kiyo015/sales-core/blob/day61/src/SalesCore.Application/SalesOrderUseCases.cs)
- [src/SalesCore.Application/AccountUseCases.cs](https://github.com/kiyo015/sales-core/blob/day61/src/SalesCore.Application/AccountUseCases.cs)
- [CLAUDE.md](https://github.com/kiyo015/sales-core/blob/day61/CLAUDE.md)
- [docs/domain/business-rules.md](https://github.com/kiyo015/sales-core/blob/day61/docs/domain/business-rules.md)
- [docs/specs/2026-11-13-stage3-sales-completion-design.md](https://github.com/kiyo015/sales-core/blob/day61/docs/specs/2026-11-13-stage3-sales-completion-design.md)
- [docs/specs/2026-10-22-stage2-screens-and-permissions-design.md](https://github.com/kiyo015/sales-core/blob/day61/docs/specs/2026-10-22-stage2-screens-and-permissions-design.md)
- [docs/onboarding.md](https://github.com/kiyo015/sales-core/blob/day61/docs/onboarding.md)
- [docs/decisions/2026-12-01.md](https://github.com/kiyo015/sales-core/blob/day61/docs/decisions/2026-12-01.md)（新規。本人の決定4件）
- [kiyo015/sales-core#34](https://github.com/kiyo015/sales-core/pull/34)（ほかの変更は、コンストラクタの引数と `Type` の置き換え）

**Study**（タグ `day61`）
- [2026-12-01/summary.md](https://github.com/kiyo015/vibe-coding-study/blob/day61/2026-12-01/summary.md)
- [2026-12-01/summary.html](https://github.com/kiyo015/vibe-coding-study/blob/day61/2026-12-01/summary.html)
- [study_plan_next_month.md](https://github.com/kiyo015/vibe-coding-study/blob/day61/study_plan_next_month.md)

## 次回予告

**Day62 — 段階3の仕上げ。** `CLAUDE.md`・業務フロー・`docs/onboarding.md` を段階3の形に直す。段階3の完了条件を、新しいセッション（文脈を切った状態）で、対応表から辿れるか確かめる。

- **Day62 で埋めること:**
  1. 段階3の設計の強制の表の空欄（割当の合計が入金額・請求額を超えない）。
  2. 業務ルール集「9. この文書で決めていないこと」に、返品日の上限を足す（AI レビュー3回目）。
- **持ち越し（PR #34 の AI レビューの Minor。任意）:**
  1. 画面のテストの `AppearsAsync` が1秒で「出ない」と決める。月次締めの欄の読み込みの終わりを示す要素を待つ形にする。
  2. E2E で用意したデータの作成者が `e2e-setup`、10月を締めない前提の Assert、`ShipmentPageTests` の `FixedClock` の共有、`PageInput` の待ち時間の定数。
- **持ち越し:** 画面のテストの `Click()`・`Submit()` 約70か所も、描き直しと競合する余地が理屈の上では残る。
- **本人が行う操作:** sales-core のプラグインを dev-guard 1.4.1 に入れ直す（済んでいれば不要）。手順は [Day60 の記録](https://github.com/kiyo015/vibe-coding-study/blob/day60/2026-11-30/summary.md)。
- **確かめていないこと:** 書く側と月次締めの順番が逆の時のデッドロックを実際に起こすテスト、締めと入金の登録・取消が同時の時の 409。`ApiAuthenticationTests` の一時的な失敗（見張る。今日の CI 3回では出ていない）。
- **これまでの持ち越し:**
  - PR #27 の Minor 4件、PR #16 の残り、PR #19 の Minor 3件。PR #33 の `FailQuery("LIMIT")` は直さないと決めた。
  - 一覧のページ分け、Swagger の Bearer の定義、`Routes.razor` の「権限がありません」のテスト。
  - 入金の画面の型の流用、請求書の一覧がエンティティを丸ごと読む。
  - 出荷・返品の数量の桁、DB の接続の時間切れ（見張る）。
  - ガードの実効性テストで、認証切れを「判定できず」と区別するか。
