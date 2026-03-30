# Material 3 Expressive Launcher

Kotlin Jetpack Composeと最新の **Material 3 Expressive (M3E)** APIを使用して構築された、モダンで表現力豊かなAndroidランチャーアプリです。

## 特徴

- **Material 3 Expressive UI**: 最新のM3Eコンポーネントと設計原則を採用。
- **表現力豊かなモーション**: `MotionScheme.expressive()` を使用した、スプリングベースの自然で生き生きとしたアニメーション。
- **Material You (動的カラー)**: Android 12以降のデバイスで、壁紙に基づいたパーソナライズされた配色をサポート。
- **モダンなアーキテクチャ**: MVVM、Clean Architecture、Kotlin Coroutines/Flowを使用した堅牢な設計。
- **アダプティブレイアウト**: 様々な画面サイズに対応可能な柔軟なUI構造。

## 技術スタック

- **言語**: Kotlin
- **UIフレームワーク**: Jetpack Compose
- **デザインシステム**: Material Design 3 (Expressive)
- **非同期処理**: Coroutines, Flow
- **依存関係管理**: Gradle Kotlin DSL

## 実装の詳細

### 1. Expressive Motion
`ExpressiveTheme.kt` において、`MotionScheme.expressive()` を提供し、アプリ全体のインタラクションに一貫した「表現力」を与えています。

### 2. カスタムコンポーネント
`ExpressiveAppIcon.kt` では、ユーザーのタッチ操作に反応してスケールが変化する、M3Eらしいインタラクティブなアイコンを実装しています。

### 3. アプリ管理
`AppRepository.kt` を通じて、デバイスにインストールされているアプリを効率的に取得し、アルファベット順にソートして表示します。

## ライセンス
MIT License
