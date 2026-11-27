# claude-devflow/template

Claude駆動開発フローのアプリ用テンプレート。仕組みは [claude-devflow/workflow](https://github.com/claude-devflow/workflow) を参照。

## 中身

| ファイル | 役割 |
| --- | --- |
| `.github/workflows/claude.yml` | 呼び出し用ファイル。共通ワークフローを呼ぶだけ |
| `.github/workflows/ci.yml` | CIの枠。名前は `CI` のままにする |
| `.github/devflow.yml` | 設定（デフォルトブランチ、モデル、上限など） |
| `.github/ISSUE_TEMPLATE/`、`.github/pull_request_template.md` | Issue・PRのテンプレート |
| `CLAUDE.md` | プロジェクト固有のルールの枠 |

## 新しいアプリの作り方

1. このテンプレートからリポジトリを作る（`gh repo create <名前> --private --template claude-devflow/template --clone`）
2. `setup.sh` でシークレットを登録する

   ```bash
   curl -fsSL https://raw.githubusercontent.com/claude-devflow/workflow/main/setup.sh | bash -s -- install <owner>/<repo>
   ```

3. 最初のIssueで要件を書き、技術スタック・CI・`CLAUDE.md` をClaudeに作らせる
4. 土台ができたら、1 Issue＝1機能くらいの単位で回す
