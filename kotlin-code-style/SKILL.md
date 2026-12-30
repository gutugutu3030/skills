---
name: kotlin-code-style
description: Kotlin コードのコメント（日本語 KDoc）と設計の規則。クラス・関数・プロパティに意図と役割を書く日本語 KDoc を付け、クラスに属さない関数は拡張関数・拡張プロパティにし、try/catch の代わりに runCatching（fold / orElseGet）を使う。Kotlin コードを書く・変更・リファクタリング・レビューするときに行うこと
---

# kotlin-code-style

Kotlin のコード記述・設計の規則。**コメントは実装の繰り返しではなく意図を書く**ことと、
**Kotlin の言語機能（拡張・Result）を明示的に使う設計**に焦点を当てる。
特定リポジトリに依存しない規則として記述するが、プロジェクトの AGENTS.md 等に
固有の規則がある場合はそちらを優先する。

## 1. 日本語の KDoc を付ける

- Kotlin の**クラス・関数・プロパティには日本語の KDoc** を付ける（`//` 行コメントではなく `/** */`）。
- KDoc は**実装の繰り返しではなく、意図と役割**を書く。
  - 悪い例（実装の言い換えで情報量ゼロ）:

    ```kotlin
    /** 名前を取得する関数 */
    fun displayName(): String
    ```

  - 良い例（契約・役割・注意点を書いている）:

    ```kotlin
    /** ツールウィンドウに表示するセッション名。未設定のセッションは空文字を返す */
    fun displayName(): String
    ```
- **必要に応じて `@param` / `@return` / `@receiver` を必ず書く**。
  引数・戻り値の単位や境界、NULL・空の扱いなど、呼び出し側が推測できない条件を明記する。
  拡張関数・拡張プロパティには `@receiver` を付ける。

  ```kotlin
  /**
   * 1 行分のレンダリング高さ（ピクセル）を返す。
   *
   * @receiver フォントメトリクスの取得済み的なエディタ
   * @return 行頭・行末の余白を含めた 1 行の高さ
   */
  val Editor.fontLineHeight: Int
  ```
- 副作用・スレッド前提・例外の挙動など「読むと事故る」情報は KDoc に書く。
  実装を追わないと分からない状態にしない。

## 2. クラスに属さない関数は拡張関数・拡張プロパティにする

- 新しい関数を定義するときは、まず**意味合い（どの型の振る舞いか）**を考える。
  既存型の導出・変換なのにクラスに属さない場合は、**その型の拡張関数・拡張プロパティ**として定義する。
  ユーティリティクラスの static 的な関数や、引数として型を受けるトップレベル関数にしない。
- 拡張関数と拡張プロパティの使い分けは「**引数が必要か + 副作用があるか**」で決める。
  - 引数が必要、または副作用がある → **拡張関数**
  - どちらも不要（レシーバーから読み取りだけで導ける値） → **拡張プロパティ**
- 拡張プロパティに重い計算・I/O・ネットワークを置かない（プロパティ見た目で関数呼び出しと
  変わらないコストにしない）。

  ```kotlin
  // 拡張プロパティ: 引数なし・副作用なしの導出値
  val VirtualFile.isMarkdown: Boolean
      get() = extension == "md"

  // 拡張関数: 引数が必要
  fun VirtualFile.relativePathTo(base: VirtualFile): String = ...
  ```

## 3. try/catch ではなく runCatching を使う

- 例外による分岐は `try` / `catch` で書かず、**`runCatching`** で `Result` に包んで扱う。
  分岐は **`fold`**、既定値へのフォールバックは **`orElseGet`（`getOrElse`）**で行う。
- 失敗ブランチを明示的に書くことで「握りつぶし」を防ぐ。
  `runCatching { ... }` だけで終わらせない、`getOrNull()` で黙って null にしない。

  ```kotlin
  // 悪い例
  val config = try {
      loadConfig()
  } catch (e: IOException) {
      Config.DEFAULT
  }

  // 良い例
  val config = runCatching(::loadConfig)
      .fold(
          onSuccess = { it },
          onFailure = { e ->
              logger.warn(e) { "設定の読み込みに失敗。既定値を使用" }
              Config.DEFAULT
          },
      )
  ```

## 適用タイミング

- Kotlin の**新規実装・変更・リファクタリング・レビュー**のすべてに適用する。
- 変更したファイルの既存コードが上記と違うスタイルでも、**触る行は本スキルに従う**
  （ファイル全体の無関係な書き換えはしない）。

## 修正前のセルフレビュー

- [ ] クラス・関数・プロパティに日本語 KDoc が付いているか（実装の言い換えになっていないか）
- [ ] `@param` / `@return` / `@receiver` が欠けていないか
- [ ] クラスに属さない関数を拡張関数・拡張プロパティにしたか（引数なし・副作用なしはプロパティ）
- [ ] `try` / `catch` を使わず `runCatching` + `fold` / `orElseGet` にしたか
