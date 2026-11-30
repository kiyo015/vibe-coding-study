# Day60 学習記録（2026-11-30）— 見積から月次締めまでを本物のブラウザで1本通す

基幹システム開発計画の46日目。段階3（販売の完結）の11日目で、3週目の初日。

- **決めたこと:** 作業の前に本人に4件を聞いた。どれも推奨の案に決まった。
- **作ったこと:**
  - 見積 → 受注 → 出荷 → 締め → 入金（一部・過入金）→ 繰越 → 月次締めを、本物のブラウザで1本通すテスト。
  - 画面のプロセスの時計を、テストの側で動かす仕組み。製品に時計を動かす入口は作らない。
  - 端から端までのテストの DB を、実行の始めに毎回作り直す仕組み。
  - PR #32 の Minor 2件。
  - dev-guard 1.4.1（手で書いた決定の記録を書き直さない）の配布。
- **確かめたこと:**
  - 金額は結合テストと同じ値になった（請求額 1,155・886・−1,098、残高 1,155・786・−1,098）。
  - 対照実験25通り。22通りは最初に落ち、3通りは最初は通った。3通りとも、どこが止めているかを実測した。

**完了条件「段階3の端から端までのテストが CI で通る」は達成した。**
- AI レビューは2回とも「マージ可」（Critical・Important なし）。費用は計 $1.2080。
- CI は2回とも成功した。

## 今日行った処理

### 1. 作業の前に、本人に4件を聞いた

| 問い | 決定 |
|---|---|
| E2E の DB（実行をまたいで残り、締めた月が次の実行を止める） | **毎回作り直す。** スキーマを消してマイグレーションを当て直す。DB 名が `salescore_e2e_test` でなければ止める。失敗した時のデータは次の実行まで残る |
| 時計（受注日は「サーバーの今日」、月次締めは終わった月だけ） | **テストの側で差し替える。** ASP.NET Core の標準の仕組み（hosting startup）を使う。製品のコードは、時計の登録を「既にあれば足さない」に変えるだけ |
| 今日の範囲 | **計画 ＋ PR #32 の Minor 1・2。** 9999年12月と二度押しの印のテスト（Minor 3・4）は足さない |
| フックの配布 | **今日配る。** 版を 1.4.1 にしてタグを打ち、sales-core の参照を今日の PR で変える。プラグインの入れ直しは本人 |

### 2. 1本の流れ（`SalesToClosingE2ETests`）

| 画面の時計 | 操作 |
|---|---|
| 2025-10-01 09:00 | 営業が見積（12箱 1,260円）→ 提出 → 受注 → 承認 → 10箱を出荷 |
| 10-31 23:59 | 経理が10月末で締める。**月次締めのボタンは押せない** |
| 11-01 00:30 | 経理が10月を月次締め（**UTC ではまだ 10/31**） |
| 11-30 10:00 | 一部の入金 500円、残りの2箱を出荷、11月末で締める（繰越 655） |
| 12-01 00:30 | 締めの後に 11/28 付けの100円、11月を月次締め。**締めた月の末日の入金は理由を出して止まる** |
| 12-31 10:00 | 過入金 2,000円、1箱を受注・出荷、12月末で締める（請求額は負、支払い不要） |
| 2026-01-01 00:30 | 12月を月次締め。一覧と請求先の推移を確かめる |

手で計算した値と、画面に出た値（同じ）:

| 月 | 前回 | 入金 | 繰越 | 今回売上 | 税 | 請求額 | 月次締めの残高 |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10月 | 0 | 0 | 0 | 1,050 | 105 | 1,155 | 1,155 |
| 11月 | 1,155 | 500 | 655 | 210 | 21 | 886 | 786 |
| 12月 | 886 | 2,100 | −1,214 | 105 | 11 | −1,098 | −1,098 |

- 11月は、請求額と残高が100円ずれる。11/28 付けの100円を、請求書は12月に数え、月次締めは入金日の11月に数えるため。
- 日付は 2025年10月〜2026年1月。ほかの E2E の取引は 2026年10月以後なので、全部の請求先を一度に締める月次締めに混ざらない。

### 3. 時計をテストの側で動かす（`ClockStartup`）

- 製品の変更は `AddSalesCore` の1行だけ。`AddSingleton(TimeProvider.System)` を `TryAddSingleton` にした。
- 画面を起動する時の環境変数（`DOTNET_STARTUP_HOOKS` と `ASPNETCORE_HOSTINGSTARTUPASSEMBLIES`）で、テストの dll を画面のプロセスに読み込ませる。先に動く時計を登録し、時計を動かす入口 `/e2e/clock` を足す。
- dll は発行先に写してから読み込む。残った画面のプロセスが次のビルドを止めないようにするため。
- ログインの期限も同じ時計で切れるので、時計を動かすたびに新しいブラウザの文脈でログインし直す。

### 4. DB を毎回作り直す（`WebAppFixture`）

- 前の画面のプロセスを止めてから、スキーマ `public` を消して作り直し、マイグレーションを当てる。
- 消す SQL は、**実際につながった DB の名前**（`current_database()`）を渡して作る。`salescore_e2e_test` と完全に一致しなければ例外。
- 拒む名前6通り（結合テストの DB、大文字違い、後ろに文字が付いた名前、空文字など）と、通す1通りのテスト（`ResetDatabaseTests`）。

### 5. PR #32 の Minor 2件

- **年月にならない数は 404:** `/monthly-closings/2026/13` など5通りの API のテスト。
- **一覧と「次に締める月」を分けて読む:** 次に締める月が失敗しても一覧は出す。一覧が失敗したら続けない（後の成功で理由を消さない）。

### 6. フックの配布（dev-guard 1.4.1）

- Study `ec0c8a2`、タグ `dev-guard-v1.4.1`。sales-core の `.claude/settings.json` の参照を PR #33 で変えた。
- 会話を要約する前のフックは、手で書いた `docs/decisions/2026-11-30.md` を書き直さずに知らせた。決定4件は残った。

### 7. RED

- 1本の流れは、時計の入口が無い状態で落ちた。
- DB を作り直さない状態では、2回目の実行が落ちた（締めた月の出荷が止まる）。
- 読み込みの分離は、前の順では一覧が出ずに落ちた。
- **年月にならない数と、一覧を読めない時のテストは、最初から通った。** 製品の側に検査が既にあったため。対照実験（M1〜M4 と M5）で落ちることを確かめた。

### 8. 対照実験（25通り）

| 入れた誤り | 落ちたテスト |
|---|---|
| K1 製品の時計の登録を優先させる | 1本の流れ |
| K2 時計を本当の時刻に戻さない | 後に動く `UserRevocationE2ETests` |
| K3 DB を作り直さない | 1本の流れ |
| K4・K5・K6 どの DB でも作り直す・名前の始まりだけ見る・大文字小文字を区別しない | `ResetDatabaseTests` 6件・1件・1件 |
| B1 受注日を本当の今日に | 1本の流れ |
| B2 繰越を請求額に入れない | 1本の流れ |
| B3・B4 残高に消費税を入れない・期首を0に | 1本の流れ |
| **B5 残高に前の月の入金も入れる** | **1本の流れは通った** → 下の表 |
| B6・B7 終わったかを UTC で決める・末日の当日に終わった扱い | 1本の流れ |
| B8 締めた月の入金をユースケースで止めない（トリガーは残る） | 1本の流れ |
| **B9 締めた時に前受を充てない** | **最初は通った** → 下の表 |
| B10 前回請求額と繰越額を取り違える | 1本の流れ |
| **B11 月次締めの判断の今日を本当の今日に** | **1本の流れは通った** → 下の表 |
| B12 支払い不要の文言を出さない | 1本の流れ |
| M1〜M4 年月の範囲を見ない・月の上限13・年の下限0・年の上限なし | 結合 5件・1件・1件・1件 |
| M5・M6 一覧を読めなくても続ける・次に締める月を読めなくても欄を出す | 結合 1件ずつ |
| M7 営業でも次に締める月を問い合わせる | 結合 1件 |

最初に通った3通り:

| 誤り | 通った理由 | どう確かめたか |
|---|---|---|
| B9 | **テストの穴。** 12月の請求書の消込と未回収を見ていなかった | 2行（116・0）を足して検出 |
| B5 | **柵が別にある。** ユースケースがその月の入金だけを読む | Domain のテスト3件が落ちる。両方を外すと1本の流れも落ちる |
| B11 | **過去の日付では同じ結果になる。** 2025年は本当の今日から見ても終わった月 | 結合テスト10件が落ちる |

### 9. CI と AI レビュー（PR #33）

| 回 | 判定 | 費用 | 主な指摘と対応 |
|---|---|---|---|
| 1回目 | マージ可 | $0.6242 | Minor 4件。変数名（`loaded` → `nextLoaded`）、日時の読み取り（`ParseExact`・`InvariantCulture`）、片付けの順（文脈を先に閉じる）を直した。`FailQuery("LIMIT")` は、崩れればテストが落ちて気づけるので直さない |
| 2回目 | マージ可 | $0.5838 | Minor 3件。時計（10/1）より先の日付（10/10）で出荷を確定している、`FailQuery("LIMIT")`（任意）、時計の戻し忘れの検出がテストの順に頼る（任意）。Day61 以降へ |

### 確認

- テストは 761件 → **776件**（Domain 337・Web 47・アーキテクチャ 20・結合 352・端から端まで 20）。+15。
- 端から端までのテストは、続けて2回流して2回とも成功した。
- Release ビルドの警告は0件。

## 今日学んだこと

- **時計は、製品に入口を作らずに外から差し替えられる。** hosting startup なら、環境変数で読み込ませた時だけテストの時計になる。製品の変更は「既にあれば足さない」の1行で済む。
- **消す処理の柵は、設定ではなく実際のつながり先を見る。** 接続文字列の DB 名は替え忘れる。`current_database()` を渡して完全一致で比べれば、替え忘れても開発用の DB は消えない。
- **端から端までのテストは、全部の誤りを落とす場所ではない。** B5 と B11 は通ったが、Domain と結合のテストが落とす。通った時は「どの層が落とすか」を実測で名指しする。一方で B9 は本当の穴で、見る値を2つ足すだけで落ちた。3つを分けずに「通った」と一括りにすると、穴を見落とすか、要らないテストを足す。
- **最初から通るテストは、対照実験で落とすまで何も確かめていない。** 製品に検査が既にある時は RED にならない。誤りを入れて落ちることを見て、初めてテストになる。
- **3週目に試すこと3つのうち、2つを今日使った。** DB に残る操作の扱いを作業の前に決めた。操作の後は移った URL や出た文言を待ってから次へ進めた。

## つまずき

- **請求書の金額の確かめ方が弱かった**
  - 症状: 「含む」の比べ方（`ToContainTextAsync`）では、6つの金額の並びが違っても通りうる。
  - 対策: 先頭の6行を、上から順に完全一致で比べた（`ToHaveTextAsync`）。
- **12月の請求書で、前受を充てたかを見ていなかった**
  - 症状: 対照実験 B9 が通った。
  - 対策: 消込 116 と未回収 0 を確かめる行を足した。

## 気づき・発見

- **先の日付の出荷を、今は止めていない（AI レビュー2回目）。** 出荷日が今日より先でも確定でき、売上日も先になる。業務ルール集では決めていない。許すかどうかは本人に聞く。止めるなら、今日のテストの出荷の時計も進める。
- **時計の戻し忘れに気づけるかは、テストの順に頼っている。** 今は後に動く `UserRevocationE2ETests` が落ちる。

## 本人が行う操作

PR #33 のマージ後、sales-core のフォルダで次を順に実行すると、フックが 1.4.1 になる。終わったら `.claude/settings.local.json` は `{}` に戻してよい。

```
claude plugin marketplace add "kiyo015/vibe-coding-study#dev-guard-v1.4.1" --scope local
claude plugin update dev-guard@vibe-study --scope project
```

## 成果物

**sales-core**（タグ `day60`）
- [tests/SalesCore.E2E.Tests/SalesToClosingE2ETests.cs](https://github.com/kiyo015/sales-core/blob/day60/tests/SalesCore.E2E.Tests/SalesToClosingE2ETests.cs)（新規）
- [tests/SalesCore.E2E.Tests/ClockStartup.cs](https://github.com/kiyo015/sales-core/blob/day60/tests/SalesCore.E2E.Tests/ClockStartup.cs)（新規）
- [tests/SalesCore.E2E.Tests/ResetDatabaseTests.cs](https://github.com/kiyo015/sales-core/blob/day60/tests/SalesCore.E2E.Tests/ResetDatabaseTests.cs)（新規）
- [tests/SalesCore.E2E.Tests/WebAppFixture.cs](https://github.com/kiyo015/sales-core/blob/day60/tests/SalesCore.E2E.Tests/WebAppFixture.cs)
- [tests/SalesCore.E2E.Tests/E2EScreens.cs](https://github.com/kiyo015/sales-core/blob/day60/tests/SalesCore.E2E.Tests/E2EScreens.cs)
- [tests/SalesCore.E2E.Tests/E2EData.cs](https://github.com/kiyo015/sales-core/blob/day60/tests/SalesCore.E2E.Tests/E2EData.cs)
- [tests/SalesCore.E2E.Tests/SalesFlowE2ETests.cs](https://github.com/kiyo015/sales-core/blob/day60/tests/SalesCore.E2E.Tests/SalesFlowE2ETests.cs)
- [tests/SalesCore.Integration.Tests/MonthlyClosingApiTests.cs](https://github.com/kiyo015/sales-core/blob/day60/tests/SalesCore.Integration.Tests/MonthlyClosingApiTests.cs)
- [tests/SalesCore.Integration.Tests/MonthlyClosingPageTests.cs](https://github.com/kiyo015/sales-core/blob/day60/tests/SalesCore.Integration.Tests/MonthlyClosingPageTests.cs)
- [src/SalesCore.Application/SalesCoreServices.cs](https://github.com/kiyo015/sales-core/blob/day60/src/SalesCore.Application/SalesCoreServices.cs)
- [src/SalesCore.Web/Components/Pages/MonthlyClosings/MonthlyClosingList.razor](https://github.com/kiyo015/sales-core/blob/day60/src/SalesCore.Web/Components/Pages/MonthlyClosings/MonthlyClosingList.razor)
- [CLAUDE.md](https://github.com/kiyo015/sales-core/blob/day60/CLAUDE.md)
- [docs/specs/2026-11-13-stage3-sales-completion-design.md](https://github.com/kiyo015/sales-core/blob/day60/docs/specs/2026-11-13-stage3-sales-completion-design.md)
- [docs/onboarding.md](https://github.com/kiyo015/sales-core/blob/day60/docs/onboarding.md)
- [docs/decisions/2026-11-30.md](https://github.com/kiyo015/sales-core/blob/day60/docs/decisions/2026-11-30.md)（新規。本人の決定4件）
- [.claude/settings.json](https://github.com/kiyo015/sales-core/blob/day60/.claude/settings.json)（dev-guard の参照を 1.4.1 に）
- [kiyo015/sales-core#33](https://github.com/kiyo015/sales-core/pull/33)

**Study**（タグ `day60`）
- [2026-11-30/summary.md](https://github.com/kiyo015/vibe-coding-study/blob/day60/2026-11-30/summary.md)
- [2026-11-30/summary.html](https://github.com/kiyo015/vibe-coding-study/blob/day60/2026-11-30/summary.html)
- [plugins/dev-guard/.claude-plugin/plugin.json](https://github.com/kiyo015/vibe-coding-study/blob/day60/plugins/dev-guard/.claude-plugin/plugin.json)（1.4.1）
- [study_plan_next_month.md](https://github.com/kiyo015/vibe-coding-study/blob/day60/study_plan_next_month.md)

## 次回予告

**Day61 — 画面での権限の実効性テスト（段階3）。** 段階3で足した操作を、3つの役割それぞれで Playwright で確かめる（メニュー・ボタン・URL の直接入力）。期待は役割の表から写す。入口の検査と画面の隠し方の両方を外すと通ることを、対照実験で見る。

- **作業の前に本人に聞く:** 今日より先の日付の出荷を許すか。止めるなら、1本の流れの出荷の時計も進める。
- **Day61 の持ち越し:** `AccountUseCases.CreateUserAsync`・`EnsureUserAsync` を `internal` に（端から端までのテストが使う）。
- **持ち越し（PR #33 の AI レビュー2回目の Minor）:**
  1. 1本の流れの出荷を、時計を進めてから確定する（10/1 の時計で 10/10 の出荷）。
  2. `FailQuery("LIMIT")`（任意。直さないと決めた）。
  3. 時計の戻し忘れを、テストの順に頼らずに見つける（任意）。
- **確かめていないこと:** 書く側と月次締めの順番が逆の時のデッドロックを実際に起こすテスト、締めと入金の登録・取消が同時の時の 409。`ApiAuthenticationTests` の一時的な失敗（見張る。今日の CI 2回では出ていない）。
- **これまでの持ち越し:**
  - PR #27 の Minor 4件、PR #16 の残り、PR #19 の Minor 3件。
  - 一覧のページ分け、Swagger の Bearer の定義、`Routes.razor` の「権限がありません」のテスト。
  - 入金の画面の型の流用、請求書の一覧がエンティティを丸ごと読む。
  - 出荷・返品の数量の桁、DB の接続の時間切れ（見張る）。
  - ガードの実効性テストで、認証切れを「判定できず」と区別するか。
