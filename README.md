# skills

OpenCode スキル集（`plan-docs-cleanup` / `progress-flow` / `ponytail` など）。

`ponytail` は [ponytail](https://github.com/DietrichGebert/ponytail) の full
モードを日本語で切り出したもの。`/ponytail` で読み込むと、以降の投稿でも
怠惰なシニア開発者モードが持続する。

各スキルは `<name>/SKILL.md` の形式で配置する。このリポジトリは
[intellij-plugin-terminalInEditer](https://github.com/gutugutu3030/intellij-plugin-terminalInEditer)
の `.opencode/skills` にサブモジュールとして組み込まれている。

## 更新手順

1. このリポジトリでスキルを追加・修正する
2. 本体リポジトリでサブモジュールのポインタを更新する
   ```
   git add .opencode/skills && git commit
   ```
