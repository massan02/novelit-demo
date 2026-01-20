# Repository Guidelines

## プロジェクト概要
- Repo: novelit-demo（小説執筆アプリのデモ）
- 目的: スマホで「Gitっぽい試行錯誤」を可能にする（確定保存＝スナップショット、履歴、復元。ブランチ/マージは後）
- ターゲット: iOS（SwiftUI + SwiftData + Swift Testing）
- MVP: 作品一覧 → 本文編集 → 永続化 → 確定保存（スナップショット作成） → 履歴一覧 → プレビュー → 復元
- 非ゴール（現段階）: クラウド同期、差分/3-way merge、全文検索、リッチテキスト
- 上記MVPを満たすプロダクトを本リポジトリで作成予定

## プロジェクト構成
- `novelit-demo/`: アプリ本体（SwiftUIビュー、SwiftDataモデル、エントリポイント）
- `novelit-demo/Assets.xcassets`: アセットカタログ
- `novelit-demoTests/`: Swift Testingのユニットテスト
- `novelit-demoUITests/`: XCTestのUIテスト
- `novelit-demo.xcodeproj/`: Xcodeプロジェクト設定（Xcodeで管理）

## ビルド・テスト・開発コマンド
- `open novelit-demo.xcodeproj`: Xcodeで開いて実行/デバッグ
- `xcodebuild -scheme novelit-demo -destination 'platform=iOS Simulator,name=iPhone 15' build`: CLIビルド（宛先は適宜変更）
- `xcodebuild -scheme novelit-demo -destination 'platform=iOS Simulator,name=iPhone 15' test`: ユニット+UIテスト実行
- `xcodebuild -scheme novelit-demo -destination 'platform=iOS Simulator,name=iPhone 15' test -only-testing:novelit-demoUITests`: UIテストのみ実行

## コーディングスタイルと命名
- インデントは4スペース、Swift API Design Guidelinesに準拠
- 型名は`UpperCamelCase`、関数/変数は`lowerCamelCase`
- SwiftUIビューは`struct` + `View`準拠、`body`を定義
- ファイル名は主要型と一致（例: `ContentView.swift`, `Item.swift`）
- フォーマッタ/リンタは未導入のためXcode標準に従う

## テスト指針
- ユースケース/Repository中心にSwift Testingでユニットテストを作成
- UIテストはXCTestで最低1本のスモークテストを維持
- 命名: `@Test`は内容が伝わる名前、XCTestは`test...`

## コミット/PRガイド
- 既存履歴は短い英語の命令形（例: “Initial Commit”）。簡潔で要点のあるメッセージを推奨
- `main`は常にビルドが通る状態を維持し、小さな変更単位でコミット
- PRには概要、テスト結果（コマンドまたはXcode実行）、UI変更時のスクリーンショットを添付

## Xcode運用ルール
- AIが編集してよい: `.swift` / `.md` / 画像やJSON等のテキスト資産
- AIが編集しない: `.xcodeproj`（特に`project.pbxproj`）、署名/Capability/Build Settings関連
- 新規ファイル追加・ターゲット設定・Signing変更はXcode上で手動（AIは手順提案とパッチ作成まで）

## コミュニケーション
- 本リポジトリに関する回答・説明は日本語で行う
