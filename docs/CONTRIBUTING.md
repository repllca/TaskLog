# 🤝 CONTRIBUTING GUIDE (開発参加への手引き)

[cite_start]プロジェクトへ興味を持っていただきありがとうございます！ [cite: 51]
[cite_start]本プロジェクトでは、コードの品質向上とスムーズな共同開発のため、以下のルールを設けています [cite: 52, 53]。

---

## 1. 開発の進め方（ブランチ戦略）
[cite_start]当プロジェクトでは、シンプルなブランチ運用を行っています 。

1. [cite_start]`main` ブランチから、実装する機能に応じた機能ブランチを切って作業を開始してください 。
   - [cite_start]命名規則: `feature/機能名`（例: `feature/camera-impl`） 
2. [cite_start]実装が完了したら、`main` ブランチに対して Pull Request (PR) を作成してください 。
3. [cite_start]レビューおよび動作確認が完了後、`main` へマージされます 。

---

## 2. コミットメッセージのルール
[cite_start]コミットログの視認性を保つため、**Conventional Commits** に準拠したプレフィックスを必ずつけてください 。

- [cite_start]`feat:` 新機能の追加 
- [cite_start]`fix:` バグの修正 
- [cite_start]`docs:` ドキュメント（仕様書やREADMEなど）の修正 [cite: 39]
- [cite_start]`style:` コードの動作に影響しない見た目の修正（インデントなど） [cite: 78]
- `refactor:` リファクタリング（機能追加やバグ修正を伴わないコード整理）

[cite_start]*例: `feat: Flutterの一覧画面にタスク削除ボタンを追加`* [cite: 41, 44]

---

## 3. Pull Request の作成方法
[cite_start]PRを作成する際は、自動挿入されるテンプレートの項目（概要、関連Issue、テスト結果など）を必ず埋めてください [cite: 52, 53]。
[cite_start]また、UIに変更がある場合は必ずFigmaの画面設計と相違がないか確認し、確認内容をPRに記載してください [cite: 53, 55, 108]。

---

## 4. コード品質とリンター
[cite_start]Flutter（Dart）のコードに関しては、プロジェクト全体のコード規約を自動統一するため、`analysis_options.yaml` の静的解析（Linter）ルールを厳格化しています [cite: 53]。
[cite_start]コミット前に必ず以下のコマンドを実行し、警告（Warning）やエラーが出ていないことを確認してください [cite: 51, 53]。

```bash
flutter analyze
