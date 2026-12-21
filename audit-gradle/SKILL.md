---
name: audit-gradle
description: Gradle プロジェクト（Kotlin JVM / KMP）に OSV-Scanner で依存の脆弱性スキャンを行う `audit` タスクを導入する。dependency locking で gradle.lockfile を作り、ルート build.gradle.kts に audit を置き、osv-scanner.toml で除外の作法（理由 + 期限）を整備する。`./gradlew audit` が無い・脆弱性スキャンを入れたいときに使う
---

# audit-gradle

Gradle プロジェクトの**実際に解決された依存**を OSV データベースと突き合わせる
`./gradlew audit` を作るスキル。**宣言（`libs.versions.toml` / `build.gradle.kts`）ではなく
解決結果**を見るのが要点で、そのために dependency locking で `gradle.lockfile` をコミットする。
特定リポジトリに依存しない手順として書く（進捗・設計 md の扱いだけ各リポジトリの慣習に合わせる）。

## 前提の確認（ここで止める）

1. `osv-scanner --version` が打てるか。無ければ **`brew install osv-scanner`**（macOS）を案内して
   **承認を取ってから入れる**（他環境は <https://google.github.io/osv-scanner/installation/>）。
   PATH に `/opt/homebrew/bin` が無いシェルから `./gradlew` を叩くことがあるので、
   後述のタスク側でも絶対パスを見る
2. `git remote -v` を見る。remote があれば GitHub Dependabot / code scanning の方が楽な場合がある
   （無い・非公開運用なら本スキルが正しい）
3. **CI・pre-commit には繋がない**（ユーザー方針として手元実行のみのことが多い）。迷ったら聞く

## 手順

### 1. dependency locking を有効化

依存を持つ各モジュールの `build.gradle.kts` に入れる（ルート `subprojects {}` でも可）。

```kotlin
// 依存の脆弱性スキャン: 実際に解決された依存を `gradle.lockfile` へ書き出しておくと、
// osv-scanner の入力になるうえ再現ビルドにも効く。依存を上げたら `./gradlew build --write-locks` で更新する
dependencyLocking {
    lockMode = LockMode.STRICT
}
// ロック対象は「どの環境でも解決されるアプリ依存の classpath」に絞る（下記 落とし穴 を参照）。
val lockableConfigurations = setOf(
    "compileClasspath", "runtimeClasspath",
    "testCompileClasspath", "testRuntimeClasspath",
    "jvmCompileClasspath", "jvmRuntimeClasspath",
    "jvmTestCompileClasspath", "jvmTestRuntimeClasspath",
    "wasmJsCompileClasspath", "wasmJsRuntimeClasspath",
    "wasmJsTestCompileClasspath", "wasmJsTestRuntimeClasspath",
)
configurations.matching { it.name in lockableConfigurations }.configureEach {
    resolutionStrategy.activateDependencyLocking()
}
```

- **単一ターゲット（JVM のみ）なら `lockAllConfigurations()` でも良い**。ただし **KMP / Android などターゲットが複数あるなら対象を絞る**（下記 落とし穴）。絞るとロックされるのはアプリのコンパイル/ランタイム依存だけになるが、監査にはそれで足りる（Compose / coroutines / Skia / Ktor 等は jvm・wasm・JVM モジュール側に同じ版で載る）
- `dependencyLocking.lockConfigurations = ...` / `setLockConfigurations(...)` は **Gradle 9 の Kotlin DSL で未解決になることがある**。per-config の `resolutionStrategy.activateDependencyLocking()` を使う
- 対象を絞った場合、`kotlinBuildToolsApiClasspath` やコンパイラ／プラグイン系はロックされない（ターゲット別の klib も固定されない）。固定したいなら対象環境が揃ったマシンで `lockAllConfigurations()` を使うが、環境差で STRICT が割れるリスクを取ることを理解しておく

### 2. ロックファイルを生成してコミット

```bash
./gradlew build --write-locks
```

- **`--write-locks` 単独では実質何もロックされない**。走るのが `help` 相当で依存が解決されないため、
  出てくるのは `settings-gradle.lockfile`（バージョンカタログ・`empty=...` だけ）で満足してしまう。
  **必ず `build` と同じ起動で回す**
- 生成される `shared/gradle.lockfile` / `server/gradle.lockfile` のような**各モジュールのロックをコミットする**
  （これがスキャンの入力であり、再現ビルドの担保でもある）
- `.gitignore` を確認する。osv-scanner は `.gitignore` を尊重するので、**build 成果物・node_modules が
  漏れていると実体を拾って誤爆する**

### 3. ルート `build.gradle.kts` に `audit` タスクを置く

以下がそのまま動く形（Gradle 9 / 設定キャッシュ有効で実測）。**タスクアクションから見る参照は
全部 `tasks.registering { }` ブロック内のローカル変数**に置くこと（次項の落とし穴）。

```kotlin
// 依存の脆弱性スキャン。`gradle.lockfile`（解決結果）とフロントの lockfile を OSV データベースと突き合わせる。
// 脆弱性が出れば非 0 終了でビルドを落とす。除外は `osv-scanner.toml` に**理由 + 期限**で書く
val audit by tasks.registering(Exec::class) {
    group = "verification"
    description = "依存の脆弱性を OSV-Scanner で洗う（gradle.lockfile + 各 lockfile）"

    val scanRoot = layout.projectDirectory.asFile
    val scannerConfig = File(scanRoot, "osv-scanner.toml")
    val lockfiles = listOf(
        File(scanRoot, "shared/gradle.lockfile"),
        File(scanRoot, "server/gradle.lockfile"),
    )
    // osv-scanner の候補: PATH → Homebrew → ~/.local/bin の順。PATH は設定時に読む（設定キャッシュが
    // 環境変数の追跡をできるようにするため）。実行ファイルの有無は実行時に判定する
    // —— 未インストールでも `./gradlew build` は止めてはいけない
    val scannerCandidates = (providers.environmentVariable("PATH").getOrElse("") + File.pathSeparator
        + "/opt/homebrew/bin" + File.pathSeparator
        + "/usr/local/bin" + File.pathSeparator
        + System.getProperty("user.home") + "/.local/bin")
        .split(File.pathSeparator)
        .filter { it.isNotBlank() }
        .map { File(it, "osv-scanner") }

    // 「コマンドが見つからない」を Gradle 本来のメッセージで終わらせない。
    // 次に打つコマンドまで日本語で出す
    doFirst {
        val scanner = scannerCandidates.firstOrNull { it.canExecute() }?.absolutePath
            ?: throw GradleException(
                "osv-scanner が見つかりません。`brew install osv-scanner` で入れてください。" +
                    "（PATH 以外も /opt/homebrew/bin・/usr/local/bin・~/.local/bin まで見ます）",
            )
        val missing = lockfiles.filterNot { it.isFile }.joinToString(" / ") { it.path }
        if (missing.isNotEmpty()) {
            throw GradleException(
                "ロックファイルがありません: $missing。`./gradlew build --write-locks` で生成してコミットしてください。" +
                    "（ビルドなしの `--write-locks` だと、解決されない依存はロックファイルに書かれません）",
            )
        }
        executable = scanner
        args = listOf("scan", "source", "--recursive", "--config", scannerConfig.path, scanRoot.path)
        // 終了コードは下の doLast で日本語の案内に変換する
        isIgnoreExitValue = true
    }

    doLast {
        if (executionResult.get().exitValue != 0) {
            throw GradleException(
                "脆弱性が見つかりました（上の表を参照）。1 件ずつ**このアプリの使い方で到達するか**を確認して、" +
                    "依存を上げるか `osv-scanner.toml` に理由と期限（`effectiveUntil`）付きで除外を書く。" +
                    "依存を上げたら `./gradlew build --write-locks` を忘れないでください",
            )
        }
    }
}
```

`lockfiles` の一覧は**そのリポジトリのモジュール構成に合わせて**書き換える（1 モジュールなら 1 行）。

### 4. `osv-scanner.toml` をルートに置く

除外テンプレ（**コメントのみ＝除外 0 件**）を置き、運用の作法をファイルに残す。

```toml
# OSV-Scanner 設定。呼び出しは `./gradlew audit`
# 除外は理由と期限を必須にする。`effectiveUntil` を過ぎると再び報告されるので除外リストが腐らない
#
# [[IgnoredVulns]]
# id = "GHSA-xxxx-xxxx-xxxx"
# reason = "このサーバは ~ を使わない（呼ぶ箇所が無い）"
# effectiveUntil = 2027-01-31T00:00:00Z
#
# [[PackageIgnorances]]
# [PackageIgnorances.package]
# eco = "Maven"
# name = "io.ktor:ktor-server-cio"
# reason = "理由を書く"
# effectiveUntil = 2027-01-31T00:00:00Z
```

- **期限キーは `effectiveUntil`**（旧名 `ignoreUntil` は osv-scanner 2.7.1 が deprecated として warning を出す）。
  「キーが読めていて期限が効く」裏取りは、**期限を過去にした仮設定**（リポジトリ外の temp に置いた copies）で
  `--config` を差し替けて再実行し、**除外されていた件がきっちり再検出されるか**を見ると確実
  ―― 永久除外に化けているのに後で気づく事故を防げる

### 5. 検証（ここを飛ばさない）

1. `./gradlew audit` → **`Scanned ... found N packages` が出て `No issues found`**（または一覧）。
   **`N` が 0 や極小なら配線が壊れている**（モジュールのロックを拾えていない／`--recursive` がない）
2. **検出経路の負荷確認を必ず 1 回やる**（「0 件」を「安全」と読まないため）。
   ルートに仮の `gradle.lockfile` を置いて再実行し、**必ず出てから削除する**:
   ```bash
   printf '%s\n' '# 負荷確認用（削除する）' 'org.apache.logging.log4j:log4j-core:2.14.1=runtimeClasspath' > gradle.lockfile
   ./gradlew audit        # GHSA-jfh8-c2jp-5v3q（CVSS 10.0）と日本語案内が出るはず
   rm gradle.lockfile
   ```
3. 日本語案内の 3 経路を確認（任意だが安い）: ロックファイルを一時的に退避 → 案内、
   実行ファイル名を偽名に一時変更 → 案内、脆弱性あり → 案内
4. `./gradlew clean build` が緑（ロックが入っても既存ビルドが壊れないこと）

### 6. 記録

リポジトリに進捗・設計 md の慣習があれば追う（例: `doc/PROGRESS.md` のタスク表にタスク行、
`doc/DESIGN.md` のビルド手順に `./gradlew audit` と `--write-locks`、知見 md に落とし穴）。
無ければ**コミットメッセージに残す**だけでよい。

**エージェントが読む規約 md（`agents.md` / `AGENTS.md` 等）にも規約として 1 行残す**。特に
「依存を上げたら必ず同じ起動で `./gradlew build --write-locks` して `gradle.lockfile` を同コミット」
「ロック対象は環境非依存の classpath に絞る」は tribal knowledge にすると忘れる。STRICT が機械的な
最終防波堤にはなるが、CI・hook が無いと暗黙ルールとして踏まれ続ける。強制したいなら CI に
`./gradlew build --write-locks && git diff --exit-code`（lockfile 更新漏れを PR で検出）を足す。

## 落とし穴（実測由来）

- **`--recursive` が必須**。ロックファイルがルートに無い構成だと `No package sources found` で
  **終了コード 0**（＝検出 0 と見分けがつかない）。タスクに固定する
- **設定キャッシュ**: `Exec` タスクの `doFirst` / `doLast` から**スクリプト最上位の `val`** を読むと
  `Build_gradle.getX()` 呼びになる → `cannot serialize Gradle script object references` で設定キャッシュに載らず、
  実行時は `Build_gradle` が null で **NPE**。参照は全部 `tasks.registering { }` の中に入れる
- **`providers.executable("osv-scanner")` は使わない**。PATH に Homebrew が無い環境で absent になり、
  案内の前に「起動できません」系で分かりにくい。絶対パス候補を自分で見る
- **`isIgnoreExitValue = true` + `executionResult.get().exitValue`**。放置すると
  "finished with non-zero exit value 1" だけになり「脆弱性が出た」と「osv-scanner が壊れた」が同じ顔になる
- **STRICT の照合は「解決されたとき」にしか起きない**。UP-TO-DATE 続きのビルドが緑でもロックは検証されていない
  （見るなら `clean build` / `--rerun-tasks`）
- **`audit` を `check` にぶら下げない**。osv-scanner はネットワーク必須で、オフラインの `./gradlew build` を止める
- **OSV / GHSA 中心**なので NVD にしか無い CVE は取りこぼしうる。監査で NVD が要るときだけ
  OWASP Dependency-Check を**都度実行**する（常設は 2026 実測で 31/41・FP 22・11 分 40 秒と不利）
- **`lockAllConfigurations()` は複数ターゲット（KMP / Android）で地雷**。iOS・Android・Kotlin/Native の
  ターゲット別 config（例 `iosArm64CompileKlibraries`）まで STRICT 化される。それらは該当ターゲットを
  有効化できる環境（Xcode / SDK がある所）でないとロック状態が作れず、無い環境で `./gradlew <任意タスク>` が
  軒並み「**locked but does not have lock state**」で落ちる。しかもデフォルト（ターゲット on）の解決で踏むので、
  「ロックを作った自分以外の全マシン・全コマンドが壊れる」形で顕在化する。**ロックはアプリの
  compile/runtime classpath に `resolutionStrategy.activateDependencyLocking()` で絞る**こと。代償として
  ターゲット固有 variant（`...-iosarm64` 等）はロックにもスキャンにも載らないが、共通ライブラリは
  jvm・wasm 側に同じ版で載るので実質の検出漏れは無い
- **`dependencyLocking { lockConfigurations = ... }` / `setLockConfigurations(...)` は Gradle 9 の
  Kotlin DSL で未解決（`Unresolved reference`）になる**。プロジェクト一斉指定に固執せず、
  `dependencyLocking { lockMode = STRICT }` ＋ per-config `activateDependencyLocking()` で効かせる
- **知見はエージェント規約 md に落とす**。上記の「必ず `--write-locks`」「ロック対象を絞る」を
  `agents.md` / `AGENTS.md` に規約として残さないと、次の人が同じ地雷を再度踏む。STRICT は
  「忘れたら落ちる」程度の暗黙強制で、CI・hook が無いと説明なしには復旧できない
- **実行時に独自解決するツール（spotless が走らせる ktlint など）の依存は `resolutionStrategy.force` で
  上げられない**（実測 2026-12-20）。ktlint が引く logback を存在しない `9.9.9` に force しても
  `spotlessKotlin` は logback 1.3.16 を解決して緑だった（`--debug` の解決実体で確認）。ミラー用に置いてある
  resolvable 設定**だけ**を上げると、**監査は緑で実体は脆弱な版のまま**なので、それは監査を嘘にする行為。
  上げる先（上流リリース）が無いときは**理由 + 期限の除外で回す**のが正解で、上流が新版を出したら上げて
  除外を消す。ミラーと実体の版が今ズレていないことも時々確認する

## 完了条件

- [ ] `gradle.lockfile` がコミットされ、`./gradlew clean build` が緑
- [ ] `./gradlew audit` が**package 数を出して**完走する（`tasks --group verification` に出る）
- [ ] 偽 lockfile の負荷確認で**必ず検出**でき、片付けた（`git status` に仮ファイルが残っていない）
- [ ] `osv-scanner.toml` がある（除外は 0 件でも可）
- [ ] ユーザーに実際の出力を見せ「回せる」と確認できた
