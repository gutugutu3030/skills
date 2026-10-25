---
name: audit-fix
description: `./gradlew audit`（OSV-Scanner）で依存の脆弱性を調べ、検出件を番号付き一覧表にまとめてユーザーに提示する。ユーザーが選んだライブラリだけを libs.versions.toml / build.gradle.kts / package.json でアップデートし、`--write-locks` で再スキャンして着地させる。直さない件は osv-scanner.toml に理由 + 期限で除外する
---

# audit-fix

`audit-gradle` スキルで導入した **`./gradlew audit` を実行して直すものを決める**スキル。
**調査（フェーズ 1）と修正（フェーズ 2）を明確に分離する**のが核心で、
SBOM 起点の脆弱性報告は到達不能コードの誤検知が大半（2026 年の実証研究で 92%）という事実を
前提にしている。**「出た件を全部直して止まる」運用にすると必ず破綻する**ため、
1 件ずつ「このプロジェクトの使い方で到達するか」を見てから、ユーザーに取捨選択させる。

## 前提

- `./gradlew audit` が存在すること。無ければ **`audit-gradle` スキルを先に実行する**（このスキルは導入やらない）
- `osv-scanner` が PATH もしくは `/opt/homebrew/bin` にあること
  （タスク側が日本語で案内する。案内が出たらインストールの話）

## フェーズ 1: 調査と提示（**修正しない**）

1. 実行して出力を拾う
   ```bash
   ./gradlew audit --console=plain 2>&1 | tail -60
   ```
   - `No issues found` なら**ここで終了**（報告のみ。何もしない）
   - `found N packages` が極小なら**配線の壊れ**（ロックを拾えていない）。`audit-gradle` の
     「検証」に戻って直す
2. 表を出た順ではなく**パッケージ単位でグループ化**して、番号付き一覧表にする

   | 番号 | package | 現 version | OSV（CVSS） | 到達性（grep で見た事実） | 候補 version |
   |---|---|---|---|---|---|
   | 1 | `io.ktor:ktor-server-cio` | 3.6.0 | GHSA-…（7.5）/ GHSA-…（5.3） | 到達あり（`Application.kt` で `embeddedServer(CIO)`） | 3.6.4 |

   - **到達性は必ず grep で根拠を出す**（import・呼び出し・設定キー・リクエスト経路）。
     到達なし（使っていない API / 使っていないモジュール）は**アップデートより除外が正しい**
   - **候補 version** は、その package の全件の `FIXED VERSION` を満たす**最小**を第一候補にし、
     併せて「レジストリの最新安定版」も書く。**major が飛ぶ場合は必ず明記**して同列に選ぶ
     （Ktor / Jackson / Exposed の major はコード変更を伴う）
3. **ユーザーに聞く**（`question` ツールで複数選択可）。選択肢は最低 3 種類
   - 「番号 X をアップデート」
   - 「番号 Y は除外（理由 + 期限）」
   - 「何もしない（今回は見送り）」
   **承認前にファイルを書き換えない**

## フェーズ 2: 修正（**承認した番号のみ**）

4. **バージョンの置き場所は 1 箇所だけ**触る
   - `gradle/libs.versions.toml` があるリポジトリは**そこを書き換える**（`build.gradle.kts` を直さない）
   - カタログが無い場合は `build.gradle.kts` の `implementation("...:1.2.3")` を書く
   - **npm 系の件**（`bun.lock` / `package-lock.json`）は `package.json` を編集して
     `bun install`（または `npm install` / `pnpm add` / `yarn upgrade`）で lock を更新する。
     Gradle のロックには触らない
   - **検出が推移依存（カタログ未宣言）のケース**が大半。`FIXED VERSION` へ上げるにも宣言先が無いので、
     (a) 親 package を引き上げる、または (b) 制約で版を固定する。Gradle では
     `dependencies { constraints { testImplementation("group:artifact:<fixed>") } }`。親の major を
     動かしたくないときは (b)。version は `libs.versions.toml` に入れて SSOT を保ち、`constraints` から
     `libs.versions.<x>.get()` で参照する。**どの config に出るか**（`testRuntimeClasspath` だけ＝本番不入り 等）
     を lockfile で確認してから、直すべきか除外すべきか判断する
5. **必ず `--write-locks` を同じ起動で回す**（STRICT なので忘れるとビルドがズレで落ちる）
   ```bash
   ./gradlew build --write-locks
   ```
   - `--write-locks` **単独**だと解決されず何も書かれない（`audit-gradle` の落とし穴と同じ）
   - 生成された `gradle.lockfile` の差分を見る。**意図していない昇格／降格が混ざっていないか**を確認する
     （ロックは解決結果なので、ここで別 package が動くことがある）
6. **テストまで含めて緑を確認**（`build` にテストが載っていればそれで足りる。無ければ明示的に実行する）
   - 壊れたら**勝手にロールバックも放置もしない**。壊れた内容と 2 択（戻す / 先に直す）をユーザーに聞く
7. 再スキャン
   ```bash
   ./gradlew audit
   ```
   - 消えた件・残った件を一覧で報告する。**残った件がフェーズ 1 の「除外」指定どおりか**も確認する
8. **除外を書く**（ユーザーが「除外」を選んだ件）
   ```toml
   [[IgnoredVulns]]
   id = "GHSA-xxxx-xxxx-xxxx"
   reason = "gzip 解压をしない（呼ぶ箇所が無い）。更新先は major のため別タスクで判断"
   ignoreUntil = 2027-01-31T00:00:00Z
   ```
   - **`ignoreUntil` は必須**（省くと永久除外）。既定は**90 日先**、ユーザーが指定したら従う
   - **期限を過ぎると再報告される**のが目的（除外リストが腐らない）。osv-scanner は
     `... have been filtered out because: <reason>` を出すので、効いているか一目で分かる
9. **コミットはユーザーに確認してから**（依存の昇格は挙動を変えるので、実機確認が要るリポジトリでは特に）
   - 進捗 md / 知見 md の慣習があれば追う（上げた版本、除外した件と期限、壊れて直したものは原因）

## やってはいけないこと

- 一覧を出さずにアップデートしない（ユーザーが取捨選択できない）
- **到達性を確認せずに「高危な件から全部」更新しない**（major 昇格を踏んで事故る）
- `--write-locks` を抜いて「ビルドが落ちた、ロックが壊れている」と誤診しない
- `audit` を `check` に繋がない（ネットワーク必須なのでオフラインのビルドが死ぬ）
- 除外を理由なし・期限なしで書かない。**「出ないようにする」だけの除外は禁止**
- 壊れたテストを `@Disabled` / `skip` で黙って通さない

## 完了条件

- [ ] 検出件を番号付き一覧表（到達性の根拠 + 候補 version 付き）で提示した
- [ ] ユーザーが選んだ package だけをアップデートし、`./gradlew build --write-locks` の差分を確認した
- [ ] `./gradlew audit` を再実行し、**残った件はすべて「除外（理由 + 期限）」または「見送り」のどちらか**で着地した
- [ ] テストが緑（壊れた場合は原因と 2 択をユーザーに提示した）
- [ ] コミット内容を見てユーザーが OK と言った
