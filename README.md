# NaruFileGate

**[English guide · v1.1](NaruFileGate.en.md) · [日本語版 設計書・作成手順書 第1.1版](NaruFileGate.md)**

## An encrypted vault for the AI agent era

NaruFileGate is a blueprint for building a local, encrypted file vault on Windows. How can a local AI suggest an edit to one file while you keep control of the vault key and decide what gets saved?

The guide includes sample prompts for coding assistants such as Codex and Claude Code, a phased build plan, and acceptance tests. This repository contains documentation only. It includes no executable or vault data.

### Start with synthetic data

1. Read [the English guide](NaruFileGate.en.md), especially the security requirements in Section 5 and the conditions for using real data in Section 10.
2. Share only the guide with your coding assistant. Use Section 11 as a starting point. Keep passwords and personal files out of the conversation.
3. Start with Phase 0 in Section 8. Check each phase against its completion criteria and the applicable tests in Section 9.

> A “stopped” indicator for a cloud AI agent does not establish network isolation or OS-level separation. Section 12 distinguishes the author's recorded results from checks still outstanding.

---

## AIエージェント時代の暗号化保管庫

動画「自律型AIは信頼できる相棒か？」応用編で紹介した、Windows向けの暗号化保管庫です。保管庫の鍵は自分で管理し、ローカルAIには選んだファイルの編集案だけを作らせます。変更を保存するかどうかは人が判断します。

このリポジトリでは、CodexやClaude Codeへの依頼例、段階ごとの作成手順、動作を確かめるテストを公開しています。実行ファイルや保管庫データは含みません。

### まずは架空のデータで試す

1. [日本語版の設計書](NaruFileGate.md)を開き、第5章のセキュリティ要件と第10章の実データ使用条件を確認します。
2. 第11章の文例を参考に、設計書だけを開発用AIに渡します。パスワードや個人ファイルは渡さないでください。
3. 第8章のフェーズ0から始め、各段階の完了条件と第9章の該当するテストを確認します。

> クラウドAIの停止表示だけでは、通信遮断やOSによる隔離を確認できません。第12章に作者の環境での検証結果と未検証の範囲を記載しています。
