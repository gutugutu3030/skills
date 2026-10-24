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
    lockAllConfigurations()
}
```

- **KMP（Kotlin Multiplatform）でも割れない**ことを実測済み。`kotlinBuildToolsApiClasspath` や
  `kotlinCompilerPluginClasspath*` までロックに入り、コンパイラ／プラグインの依存まで固定される
- 新しい config 追加で STRICT の照合に弾かれるようになったら、`lockAllConfigurations()` をやめて
  対象を絞る（`compileClasspath` / `runtimeClasspath` / KMP の jvm 系）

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
                    "依存を上げるか `osv-scanner.toml` に理由と期限（`ignoreUntil`）付きで除外を書く。" +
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
# 除外は理由と期限を必須にする。`ignoreUntil` を過ぎると再び報告されるので除外リストが腐らない
#
# [[IgnoredVulns]]
# id = "GHSA-xxxx-xxxx-xxxx"
# reason = "このサーバは ~ を使わない（呼ぶ箇所が無い）"
# ignoreUntil = 2027-01-31T00:00:00Z
#
# [[PackageIgnorances]]
# [PackageIgnorances.package]
# eco = "Maven"
# name = "io.ktor:ktor-server-cio"
# reason = "理由を書く"
# ignoreUntil = 2027-01-31T00:00:00Z
```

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

## 完了条件

- [ ] `gradle.lockfile` がコミットされ、`./gradlew clean build` が緑
- [ ] `./gradlew audit` が**package 数を出して**完走する（`tasks --group verification` に出る）
- [ ] 偽 lockfile の負荷確認で**必ず検出**でき、片付けた（`git status` に仮ファイルが残っていない）
- [ ] `osv-scanner.toml` がある（除外は 0 件でも可）
- [ ] ユーザーに実際の出力を見せ「回せる」と確認できた
