# Day62 学習記録（2026-12-02）— 段階3の仕上げ（文書を段階3の形に直し、完了条件を新しいセッションで確かめる）

基幹システム開発計画の48日目。段階3（販売の完結）の13日目。

- **決めたこと:** 作業の前に本人に4件を聞いた。どれも推奨の案に決まった。
- **直したこと:**
  - `CLAUDE.md`・業務フロー・`docs/onboarding.md` を段階3の形にした。
  - 段階3の設計の強制の表の空欄を埋めた。
  - 業務ルール集に返品日の決まりを足した。
  - PR #34 の AI レビューの任意の Minor 5件を直した。
- **確かめたこと:** 会話の前提を持たない新しいセッション（`claude -p`）が、段階3の完了条件を対応表から辿った。1回目で全部分「満たす」と判定した。

**完了条件「段階3の完了条件を、新しいセッションで確かめた記録がある」は達成した。**
- AI レビューは7回とも「マージ可」（Critical・Important なし）。費用は計 $3.7920。
- CI は7回のうち、5回目が落ちた（今日触っていない E2E。下の「つまずき」）。直した後の6回目・7回目は成功した。

## 今日行った処理

### 1. 作業の前に、本人に4件を聞いた

| 問い | 決定 |
|---|---|
| 返品日の上限（返品日も売上日になる） | **日本時間の今日まで。** 見積日・入金日・出荷日と同じ。返品の操作はまだ無いので、業務ルール集に決定として書き、止めるのは作る時 |
| 新しいセッションの条件 | **Day48（段階2）と同じ。** sonnet、許可は読み取りと `dotnet test` だけ、対照実験はやり直させず記録で判断させる |
| onboarding の手で試す範囲 | **見積から入金までは試す。月次締めは見るだけ。** 月次締めは取り消せない |
| 持ち越しの直し | **PR #34 の Minor 5件だけ。** `Click()`・`Submit()` の約70か所は段階4へ |

### 2. 新しいセッションで段階3の完了条件を確かめた

- **判定:** 1回目で全部分「満たす」。費用は $0.63、時間は279秒。
- **流したテスト:** 新しいセッションが選んで流し、すべて合格した（Domain 337件、結合 140件、端から端まで 4件）。
- **段階2（Day48）との違い:**
  - 段階2は、1回目が「画面の対照実験は判断できない」で、2回目でやっと辿れた。
  - 段階3は、設計の最初に「完了の確かめ方」の対応表を置き、作った日に埋めてきた。だから1回で辿れた。
- **弱い所として3点が挙がった:**
  - 対照実験の根拠が、設計の表の自己申告だけ → 詳しい記録の在りか（PR の本文、日ごとの記録）を設計に書き足した。
  - 月次締めの画面は、口が出るかまでしか見ていない → 既に文書に書いてある。
  - API の全経路のテストは「拒まれない」までしか見ていない → 既に文書に書いてある。

### 3. 文書を段階3の形にした

| 文書 | 直したこと |
|---|---|
| `CLAUDE.md` | 「このプロジェクト」の節を段階3の完了の形にし、対応表への道と「次は段階4」を書いた。強制の表に返品日の行を足した（お願い。まだ止めていない）。E2E で、画面の中の移動は `WaitForPageAsync` で待つ、と書いた |
| 業務フロー | 月次締めのノードを足した。見積は提出済だけが受注になり、単価は見積日に有効な得意先別単価を引く。入金と月次締めの図を足した。誰が操作するかを段階2・3に広げた |
| onboarding | 役割ごとの見え方を段階3の画面まで広げた。「7. 見積から入金までを手で試す」を足した（新しい得意先を使う、受注は100万円未満、見積日は単価の初日以後。月次締めは押さない） |
| 業務ルール集 | 返品日は日本時間の今日まで（本人の決定） |
| 段階3の設計 | 強制の表の空欄（割当の合計が入金額・請求書の今回分を超えない）を埋めた。2026-11-20 の対照実験（Domain 4・5件、制約の結合 2件ずつが落ちる）と、2026-11-25 の上限を請求額にする誤り（Domain 3・結合 1件が落ちる）。新しいセッションの結果も書いた |

### 4. PR #34 の Minor 5件

1. **`AppearsAsync` が1秒待ってから「出ない」と決めていた。**
   - Blazor は、`OnInitializedAsync` の結果をまとめて1回で描く。読み込みの終わり（Ready）と口は、同じ描画で出る。
   - だから Ready を待った後は、待たずに数えればよい。
   - 後から出る形に変わったら、口が出るはずの役割（経理・管理者）で落ちて、前提が崩れたと知らせる。
2. **前提をテストの始めに確かめる。** 本当の今日が操作の日付より後であること。2026年10月以後を締めていないこと。
3. **用意したデータの作成者。** `"e2e-setup"` から、このテストの管理者の利用者の Id にした。
4. **`FixedClock` の共有。** `ShipmentPageTests`・`InvoicePageTests` で、クラスで共有せずテストごとに作る。
5. **待ち時間の定数。** 画面のテスト8クラスがそれぞれ持っていた `Wait` を、`PageInput.Wait` の1か所にした。

段階3の権限の E2E（3件）は **26秒 → 14秒** になった。

### 5. 対照実験

| 入れた誤り | 新しい形 | 古い形（1秒待つ） |
|---|---|---|
| 月次締めの欄を役割で隠さず、次に締める月の入口の検査も外す | 営業で検出 | 営業で検出 |
| 一覧を読んだ後に描き直し、300ms 待ってから次に締める月を読む（誤りではない） | 経理・管理者で落ちる（前提が崩れたと知らせる） | **通る** |
| 上の2つを両方 | 経理・管理者で落ちる | 営業で検出 |
| 2026年10月を締めてから流す | 前提の確認で、理由を示して落ちる（締めた月: 2026/10） | ― |
| `PageInput.Wait` を見えなくする | 画面のテスト8クラスすべてがビルドできない（CS0122） | ― |
| 入金の登録の後に画面を移さない（下の待ち方の確かめ） | `ToHaveURLAsync` が30秒で落ちる | ― |

- 2行目の意味: 古い形は、口が遅れて出ても1秒の中なら気づかない。新しい形は、待たずに数えるので気づく。
- `FixedClock` の共有と作成者の Id は、対照実験をしていない。今は時計を進めるテストが無く、作成者の列に外部キーも無い。

### 6. CI と AI レビュー（PR #35）

| 回 | CI | AI レビュー | 主な指摘と対応 |
|---|---|---|---|
| 1〜4回目 | 成功 | マージ可 $0.5296・$0.5090・$0.5189・$0.5587 | コメントと空行、onboarding の前提（新しい得意先、100万円未満、見積日は単価の初日以後）、業務フロー（見積の状態と単価の日付、マスタの点線）、強制の表に返品日の行 |
| 5回目 | **失敗** | マージ可 $0.5284 | 今日触っていない `SalesToClosingE2ETests` が時間切れ。待ち方を直した（下の「つまずき」） |
| 6回目 | 成功 | マージ可 $0.5708 | `WaitForPageAsync` を `CLAUDE.md` に、onboarding の「受注の」承認・取消、口が出ない時の文言に前提が崩れた可能性も出す |
| 7回目 | 成功 | マージ可 $0.5766 | 任意の Minor 2件。Day63 へ持ち越す |

### 確認

- テストは **787件**（Domain 337・アーキテクチャ 23・Web 47・結合 357・端から端まで 23）。数は変えていない。
- 待ち方を直した後、端から端まで（23件）を手元で3回続けて流し、3回とも合格した。
- Release ビルドの警告は0件。

## 今日学んだこと

- **完了の確かめ方は、最初に表を作って作った日に埋めると、文脈を切っても辿れる。** 段階2は後から書いたので、新しいセッションが1回目で辿れなかった。段階3は1回で「満たす」になった。
- **「待つ」は、遅い変化を見逃す仕掛けでもある。** 1秒待つと、1秒以内に後から出る口に気づけない。描かれ方（まとめて1回で描く）を知っていれば、待たずに数えて、前提が崩れたら落とせる。
- **Playwright の `WaitForURLAsync` は、URL が合った後に読み込みの終わり（load）も待つ。** Blazor の画面の中の移動（`NavigateTo`）では新しい文書を読み込まないので、移り終えた画面のまま待ち続けることがある。URL だけを見るなら `Expect(page).ToHaveURLAsync`。
- **前提はコメントに書くより、テストの始めに確かめる方が強い。** 「2026年10月を締めない」は、破られると理由を示して落ちるようになった。
- **製品が正しいかは、テストの結果でなく証拠で確かめる。** CI の失敗は、画面のログと失敗時の写真で「登録も移動も済んでいる」と分かり、テストの待ち方の問題だと切り分けられた。

## つまずき

- **5回目の CI で、今日触っていない `SalesToClosingE2ETests` が落ちた**
  - 症状: 入金を登録した後の `WaitForURLAsync` が30秒で時間切れ。「waiting for navigation until "load"」。
  - 製品は正しかった: 画面のログと失敗時の写真で、入金の登録も詳細画面への移動も済んでいた。前受 1,214 も期待どおり。
  - 原因: `WaitForURLAsync` は、URL が合った後に load も待つ。Blazor の画面の中の移動では load が来ないことがある。
  - 対策: 11か所（`E2EScreens` 2、`SalesFlowE2ETests` 4、`SalesToClosingE2ETests` 5）を `E2EScreens.WaitForPageAsync`（URL だけを見る）にした。`CLAUDE.md` に書いた。
- **`PageInput.Wait` を `TimeSpan.Zero` にする対照実験で、テストが600秒を超えて止まらなかった**
  - 対策: 止めて元に戻し、「`Wait` を見えなくするとビルドできない」で、1か所にまとめたことを確かめた。
- **月次締めの対照実験の1回目は、隠し方だけを外したので、入口が 403 を返して欄が出なかった**
  - 対策: 入口の検査も一緒に外して、やり直した。

## 気づき・発見

- **新しいセッションの費用は、段階2より下がった（2回 → 1回、$0.63）。** 対応表を先に作る効き目が、費用でも見えた。
- **AI レビューが7回になった。** どれもマージ可で、直したのは任意の Minor。どこで止めるかを決めずに回すと、回数が増える。7回目で止め、残りは Day63 に持ち越した。
- **onboarding の「7.」は、手で通していない。** 開発用の利用者のパスワードは本人だけが知る。同じ流れは `SalesToClosingE2ETests` が毎回通している。

## 成果物

**sales-core**（タグ `day62`）
- [docs/decisions/2026-12-02.md](https://github.com/kiyo015/sales-core/blob/day62/docs/decisions/2026-12-02.md)（新規。本人の決定4件）
- [CLAUDE.md](https://github.com/kiyo015/sales-core/blob/day62/CLAUDE.md)
- [docs/domain/business-flow.md](https://github.com/kiyo015/sales-core/blob/day62/docs/domain/business-flow.md)
- [docs/domain/business-rules.md](https://github.com/kiyo015/sales-core/blob/day62/docs/domain/business-rules.md)
- [docs/onboarding.md](https://github.com/kiyo015/sales-core/blob/day62/docs/onboarding.md)
- [docs/specs/2026-11-13-stage3-sales-completion-design.md](https://github.com/kiyo015/sales-core/blob/day62/docs/specs/2026-11-13-stage3-sales-completion-design.md)
- [tests/SalesCore.E2E.Tests/Stage3PermissionE2ETests.cs](https://github.com/kiyo015/sales-core/blob/day62/tests/SalesCore.E2E.Tests/Stage3PermissionE2ETests.cs)
- [tests/SalesCore.E2E.Tests/E2EScreens.cs](https://github.com/kiyo015/sales-core/blob/day62/tests/SalesCore.E2E.Tests/E2EScreens.cs)
- [tests/SalesCore.E2E.Tests/SalesToClosingE2ETests.cs](https://github.com/kiyo015/sales-core/blob/day62/tests/SalesCore.E2E.Tests/SalesToClosingE2ETests.cs)
- [tests/SalesCore.E2E.Tests/SalesFlowE2ETests.cs](https://github.com/kiyo015/sales-core/blob/day62/tests/SalesCore.E2E.Tests/SalesFlowE2ETests.cs)
- [tests/SalesCore.Integration.Tests/PageInput.cs](https://github.com/kiyo015/sales-core/blob/day62/tests/SalesCore.Integration.Tests/PageInput.cs)
- [tests/SalesCore.Integration.Tests/ShipmentPageTests.cs](https://github.com/kiyo015/sales-core/blob/day62/tests/SalesCore.Integration.Tests/ShipmentPageTests.cs)
- [tests/SalesCore.Integration.Tests/InvoicePageTests.cs](https://github.com/kiyo015/sales-core/blob/day62/tests/SalesCore.Integration.Tests/InvoicePageTests.cs)
- [kiyo015/sales-core#35](https://github.com/kiyo015/sales-core/pull/35)（ほかの画面のテスト6クラスは `Wait` の削除だけ）

**Study**（タグ `day62`）
- [2026-12-02/summary.md](https://github.com/kiyo015/vibe-coding-study/blob/day62/2026-12-02/summary.md)
- [2026-12-02/summary.html](https://github.com/kiyo015/vibe-coding-study/blob/day62/2026-12-02/summary.html)
- [study_plan_next_month.md](https://github.com/kiyo015/vibe-coding-study/blob/day62/study_plan_next_month.md)

## 次回予告

**Day63 — 段階3の振り返りと段階4の展開。**
- 段階3の振り返り: 予定と実際、効いたやり方、繰り返した失敗、「段階3で試すこと」の結果。
- `templates/team-CLAUDE.md` に、入金・消込・月次締めの決まりを足す。
- 段階4（購買と在庫）を日単位に展開する。

- **持ち越し（PR #35 の AI レビュー7回目の Minor。任意）:**
  1. 役割を1つに絞って流すと、「待たずに数える」前提の確かめ（経理・管理者で落ちる）が効かない。コメントに書くか、管理者の口を別に確かめる。
  2. onboarding の手順3の「前の締め日」を、「今日以前で最も近い締め日（手順4で締める日）以前」と書く。
- **持ち越し:** AI レビュー5回目の Minor（業務フローの図に、請求書の無い入金の場合が無い。直さないと決めた）。画面のテストの `Click()`・`Submit()` 約70か所は段階4へ（本人の決定）。
- **本人が行う操作:** sales-core のプラグインを dev-guard 1.4.1 に入れ直す（済んでいれば不要）。
- **確かめていないこと:** 書く側と月次締めの順番が逆の時のデッドロックを実際に起こすテスト、締めと入金の登録・取消が同時の時の 409。`ApiAuthenticationTests` の一時的な失敗（見張る。今日の CI 7回では出ていない）。
- **これまでの持ち越し:**
  - PR #27 の Minor 4件、PR #16 の残り、PR #19 の Minor 3件。
  - 一覧のページ分け、Swagger の Bearer の定義、`Routes.razor` の「権限がありません」のテスト。
  - 入金の画面の型の流用、請求書の一覧がエンティティを丸ごと読む。
  - 出荷・返品の数量の桁、DB の接続の時間切れ（見張る）。
  - ガードの実効性テストで、認証切れを「判定できず」と区別するか。
