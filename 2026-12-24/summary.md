# Day78 学習記録（2026-12-24）— 段階4の仕上げ

基幹システム開発計画の64日目。段階4（購買と在庫）の15日目。

- **決めたこと:** 作業の前に本人に4件を聞いた。4件とも推奨の案に決まった。
- **作ったこと:**
  - `CLAUDE.md`・業務フロー・初日の手順・設計を、段階4の形に直した。
  - 初日の手順を、書いてある順に通すテストを足した。
  - PR #51 の Minor 3件を直した。変更は文書とテストだけで、製品のコードは変えていない。
- **見つけて直したこと:**
  - 初日の手順が、2026-12-09 から「出荷の指示」で止まる内容のままだった。
  - 月次締めと重なる操作の一覧に、「仕入先の請求書の取消」が漏れていた。
- **確かめたこと:** 段階4の完了条件は、新しいセッションが1回目で全部「満たす」とした（今日の完了条件）。テストは1,187件が合格した（Day77 から3件増）。
- **レビューと CI:** AI レビューは「マージ可」。CI も成功。Minor 3件は Day79 に回す。

## 今日行った処理

### 1. 本人に4件を聞いた

sales-core の `docs/decisions/2026-12-24.md` に記録した（09:54）。

| 論点 | 決定 |
|---|---|
| 完了条件を新しいセッションで確かめる条件 | 段階3の時（2026-12-02）と同じ。前の段階と比べられる |
| 初日の手順で試す範囲 | 発注から支払まで。棚卸は最後に試し、月次締めは見るだけ |
| 初日の手順の購買の利用者 | 新しい人は購買も作り、4人にする。本人の開発用 DB は今のまま |
| PR #51 の Minor 3件 | 3件とも今日直す |

### 2. 文書を段階4の形に直した

| 文書 | 直した内容 |
|---|---|
| `docs/onboarding.md` | 発注から支払、見積から入金までを手で試す手順（1〜10）。購買の利用者と、役割ごとの見え方 |
| `CLAUDE.md` | 段階4で作ったもの、購買の役割、API の経路、テストの所要時間（約10分）、禁止事項2行 |
| `docs/domain/business-flow.md` | 購買の流れ、棚卸と在庫の動き、発注と仕入先の請求書の状態、買掛金の月次締め |
| `docs/domain/business-rules.md` | 在庫の表を履歴から作り直す操作は、まだ製品に無いこと |
| 段階4の設計 | Day65〜69 の対照実験の中身、新しいセッションの結果 |

- 初日の手順は、段階3の時に書いたもの。2026-12-09 に出荷へ在庫が要るようになり、在庫の無い DB では「出荷の指示」で止まっていた。
- 業務フローの図10個は、GitHub の画面で全部描かれることを見た。

### 3. 初日の手順をテストで通した

`OnboardingWalkthroughTests` が、手順の1〜9を役割と日付のとおりに通す。

- 見ていないもの:
  - 画面のボタン。ユースケースを直接呼ぶため。
  - 手順10の月次締め。手順でも押さない。
- 手順9（棚卸）は、テストと文書がずれている（下の「7.」の Minor 3）。

### 4. PR #51 の Minor 3件

| # | 指摘 | 対応 |
|---|---|---|
| 1 | デッドロックのテストが、検査の時間を1秒と決めている | DB の `deadlock_timeout` を読んで待つ |
| 2 | 残高の SQL のテストが、小文字の `sum(` で見分けている | 大文字と小文字を区別しない |
| 3 | 締めと重なる操作を足した時、テストの一覧への足し忘れが分からない | 一覧に無い操作が締めの表に書くと、操作と表の名前を出して落ちる（`ClosingWriters`） |

3 は、作ってすぐに「仕入先の請求書の取消」の漏れを見つけた。結合テストの全体では、ほかの漏れは無かった。次の2つは見つけられない。

- 結合テストが1つも無い操作。
- 変更の追跡を通らない書き込み（生の SQL、`ExecuteUpdate`）。

### 5. 対照実験

入れた誤り9種類を、すべて検出した。

| 誤り | 落ちたテストの数 |
|---|---|
| 初日の手順から発注〜検収を抜く | 1 |
| 検収の前に棚卸を確定する | 1 |
| 取り消した請求書の番号を使い直す | 1 |
| 一覧から「入金の登録」を消す | 6 |
| 呼び出し元の操作を見つけられない | 1 |
| 一覧の表から支払を消す | 1 |
| 締めが仕入先の請求書の表をロックしない | 3 |
| デッドロックの検査の時間を待たない | 1 |
| 残高を1つの SQL に戻す | 1 |

2番目は、狙いと違う理由で落ちた。棚卸日より前の検収が止まるのを見るつもりだったが、その前に「明細の無い棚卸は確定できない」で止まった。

### 6. 段階4の完了条件を新しいセッションで確かめた

会話の前提を持たない `claude -p`（sonnet）に、文書とテストからたどらせた。許可したのは、読み取りと指定した `dotnet test` だけ。

| | 段階3（Day62） | 段階4（今日） |
|---|---|---|
| 結果 | 1回目で「満たす」 | 1回目で「満たす」 |
| 費用 | $0.63 | $0.99 |
| 時間 | 279秒 | 455秒 |

| 完了条件 | 判定 |
|---|---|
| 発注から支払までが通る | 満たす |
| 在庫が足りない受注は出荷できない | 満たす |
| 在庫数が入出庫の履歴から再計算できる | 満たす |

新しいセッションが挙げた弱い所:

- 対照実験は記録を読んだだけで、数字は検証していない。
- 在庫の表を履歴から作り直す操作は、製品に無い。テストの中で計算して比べているだけ。
- 支払のテストの中身は読んでいない。
- API の権限の表は「拒まれない」ことだけを見ている。

### 7. 全体の確認、AI レビューと CI（PR #52）

| プロジェクト | Day77 | Day78 |
|---|---|---|
| Domain | 492 | 492 |
| Web | 48 | 48 |
| アーキテクチャ | 36 | 36 |
| 結合 | 577 | 580 |
| 端から端まで | 31 | 31 |
| 合計 | 1,184 | 1,187 |

- Release ビルドの警告は0。CI は成功。
- AI レビューは「マージ可」（$0.8569・74秒）。Critical・Important は無い。
- Minor 3件は Day79 に回す。コードと照らすと、3件とも今は問題を起こしていない。
  1. `ClosingWriters` は、共通の private 処理を通ると操作の名前を取り違える。名前が取れないと、黙って検査が外れる。
  2. 漏れの記録をテスト間で共有している。順に流れる前提が、コードに書いていない。
  3. 初日の手順9のテストは「出荷の確定が止まる」ことを見る。文書にその操作は無い。文書が書く「検収もできない」は、このテストでは見ていない。
- PR の本文に「書いてある順のまま通す」と書いていた。手順9だけ言い過ぎなので、マージの前に直した。

## 今日学んだこと

- **手順書は、製品が変わると黙って壊れる。** 初日の手順は15日間、途中で止まる内容だった。テストに通させると、次に壊れた時に分かる。
- **一覧を手で保つなら、漏れを見つける仕組みも要る。** 作った直後に、前の日に自分で書いた一覧の漏れが1件出た。
- **文書に「作り直す」と書いてあっても、その操作があるとは限らない。** 前提を持たない読み手が、製品に無いことを指摘した。
- **対照実験は、落ちた理由まで見る。** 件数だけなら、狙いと違う理由で落ちた1件に気付かなかった。

## つまずき

- **Day65 の対照実験の数が合わなかった**
  - 症状: 記録の内訳を足すと、合計の17と合わない。
  - 対策: 表の行から数え直した（誤り15種類のうち14を検出、1つは落ちないのが正しい、残り2つは Minor の直しの確認）。設計には数え直した方を書いた。

## 成果物

**sales-core**（タグ `day78`）
- [docs/decisions/2026-12-24.md](https://github.com/kiyo015/sales-core/blob/day78/docs/decisions/2026-12-24.md)（新規。本人の決定4件）
- [docs/onboarding.md](https://github.com/kiyo015/sales-core/blob/day78/docs/onboarding.md)（発注から支払、見積から入金までの手順）
- [docs/domain/business-flow.md](https://github.com/kiyo015/sales-core/blob/day78/docs/domain/business-flow.md)（購買と在庫の流れ）
- [docs/domain/business-rules.md](https://github.com/kiyo015/sales-core/blob/day78/docs/domain/business-rules.md)（作り直す操作がまだ無いこと）
- [docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md](https://github.com/kiyo015/sales-core/blob/day78/docs/specs/2026-12-04-stage4-purchasing-and-inventory-design.md)（対照実験、完了の確かめ方）
- [CLAUDE.md](https://github.com/kiyo015/sales-core/blob/day78/CLAUDE.md)（段階4の説明と禁止事項）
- [tests/SalesCore.Integration.Tests/OnboardingWalkthroughTests.cs](https://github.com/kiyo015/sales-core/blob/day78/tests/SalesCore.Integration.Tests/OnboardingWalkthroughTests.cs)（新規。初日の手順を通す）
- [tests/SalesCore.Integration.Tests/ClosingWriters.cs](https://github.com/kiyo015/sales-core/blob/day78/tests/SalesCore.Integration.Tests/ClosingWriters.cs)（新規。締めと重なる操作の一覧と、漏れの検出）
- [tests/SalesCore.Integration.Tests/MonthlyClosingConcurrencyTests.cs](https://github.com/kiyo015/sales-core/blob/day78/tests/SalesCore.Integration.Tests/MonthlyClosingConcurrencyTests.cs)、[MonthlyClosingTests.cs](https://github.com/kiyo015/sales-core/blob/day78/tests/SalesCore.Integration.Tests/MonthlyClosingTests.cs)（Minor 3件）
- [kiyo015/sales-core#52](https://github.com/kiyo015/sales-core/pull/52)（マージした PR）

**Study**（タグ `day78`）
- [2026-12-24/summary.md](https://github.com/kiyo015/vibe-coding-study/blob/day78/2026-12-24/summary.md)
- [2026-12-24/summary.html](https://github.com/kiyo015/vibe-coding-study/blob/day78/2026-12-24/summary.html)
- [study_plan_next_month.md](https://github.com/kiyo015/vibe-coding-study/blob/day78/study_plan_next_month.md)（Day78 の実測）

## 次回予告

**Day79 — 段階4の振り返りと段階5の展開。**
- 段階4を振り返る（予定と実際、効いたやり方、繰り返した失敗）。
- `templates/team-CLAUDE.md` に、購買と在庫の決まりを足す。
- 段階5（帳票と外部連携）を日単位に展開する。
- 完了条件: 段階5の計画が、日単位・完了条件つきで書けている。
- 持ち越し:
  - PR #52 の Minor 3件（上の「7.」のとおり）。
  - 在庫の表を履歴から作り直す操作を作るか、本人に決めてもらう。
  - 初日の手順を、画面で人が通すこと（まだ誰もしていない）。
