# skills

OpenCode スキル集（`plan-docs-cleanup` / `progress-flow` / `duplicate-code-cleanup` など）。

各スキルは `<name>/SKILL.md` の形式で配置する。このリポジトリは
[intellij-plugin-terminalInEditer](https://github.com/gutugutu3030/intellij-plugin-terminalInEditer)
の `.opencode/skills` にサブモジュールとして組み込まれている。

## 更新手順

1. このリポジトリでスキルを追加・修正する
2. 本体リポジトリでサブモジュールのポインタを更新する
   ```
   git add .opencode/skills && git commit
   ```
