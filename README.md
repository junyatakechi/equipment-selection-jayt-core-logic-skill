# equipment-selection-jayt-core-logic-skill

仕事で使う機材を選ぶときの、jayt の判断を持つロジックスキル。
どの候補を薦めるか、何を一緒に買うか、どこで買うかを答える。

## 必要なもの

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) か [Codex](https://developers.openai.com/codex)

## インストール

プロジェクトのフォルダで、Claude Code では `.claude/skills/` に、Codex では `.agents/skills/` にクローンする。

```bash
git clone https://github.com/AnotherBall-Labs/equipment-selection-jayt-core-logic-skill.git .claude/skills/equipment-selection-jayt-core-logic-skill
```

## セットアップ

なし。

## 使い方

主に、アプリケーションスキルから呼ばれる。
直接聞くときも、`/equipment-selection-jayt-core-logic-skill` で名前を指名する。指名しないと、このスキルは読み込まれない。Codex では、例の `/` を `$` に替えて指名する。

- 「/equipment-selection-jayt-core-logic-skill この3つのマウスから選んで」
- 「/equipment-selection-jayt-core-logic-skill このノートPCと一緒に買うものは？」
- 「/equipment-selection-jayt-core-logic-skill このモニターはどこで買う？」
