# VocabularyApp

## 概要
英単語を登録し、クイズ形式で学習できるコンソールアプリです。  
PostgreSQL に保存した単語の追加・削除・更新に対応しており、CSV ファイルを使ったインポート／エクスポート機能も備えています。

---

## 主な機能
- 単語の登録（英語・日本語）
- クイズ機能（ランダム出題・正誤判定・スコア表示）
- 単語の削除・更新
- CSV ファイルへのエクスポート
- CSV ファイルからのインポート
- PostgreSQL データベースとの連携

---

## 使用技術
- 言語: **Java (JDK 17 など)**
- DB: **PostgreSQL**
- 接続: **JDBC (PostgreSQL Driver)**
- 開発環境: **VSCode**

---

## プロジェクト構成（主要クラス）
- `VocabularyApp.java` : アプリのメイン。メニュー表示や各機能の呼び出しを担当
- `Word.java` : 英単語と日本語訳を保持するクラス
- `WordManager.java` : 単語の追加・削除・更新・検索を行う
- `DBManager.java` : PostgreSQL との接続管理
- `FileHandler.java` : CSV のインポート／エクスポート機能
- `Quiz.java` : クイズ出題や正誤判定を行う

---

## 実行方法
PostgreSQL に `vocabulary_db` データベースを作成し、以下のテーブルを作成してください。

```sql
CREATE TABLE words (
    id SERIAL PRIMARY KEY,
    english VARCHAR(255) NOT NULL,
    japanese VARCHAR(255) NOT NULL
);

```
その後、Java アプリをコンパイル・実行し、メニューから各機能を操作できます。

## 工夫した点
- JDBC を利用して DB 接続の初期化・クローズを適切に管理
- 例外処理や入力バリデーションを実装し、ユーザー操作に強いアプリを意識
- ファイル操作（CSV）と DB 操作をどちらも実装し、柔軟なデータ管理を可能に
- オブジェクト指向設計を意識したクラス分割

---

## 今後のアイデア
- 学習履歴や正答率の記録
- Web アプリ化（Spring Boot + フロントエンド）
- 単語のレベル分けや出題頻度の調整

---
