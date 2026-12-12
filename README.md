# SQL Query Patterns Study

<p>
  <img alt="PostgreSQL 18.6" src="https://img.shields.io/badge/PostgreSQL-18.6-4169E1?logo=postgresql&logoColor=ffffff">
  <img alt="Docker Compose" src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=ffffff">
</p>

PostgreSQL で使う SQL の問い合わせパターンを、完成済みの教材を読み、実行し、結果を比較しながら学ぶためのリポジトリ。
顧客、注文、売上と返金、カテゴリ階層を題材に、条件付き集約、存在判定、CTE、ウィンドウ関数を扱う。

---

## 学習範囲

全 4 区分・24 SQL ファイル・58 問を扱う。

| 区分 | 学習内容                                               | SQL ファイル数 | 問い合わせ数 |
| ---- | ------------------------------------------------------ | -------------: | -----------: |
| 01   | [CASE・条件付き集約・FILTER](sql/01-case-aggregation/) |             12 |           28 |
| 02   | [EXISTS / NOT EXISTS](sql/02-exists/)                  |              4 |           14 |
| 03   | [CTE・再帰 CTE](sql/03-cte-recursion/)                 |              3 |            5 |
| 04   | [ウィンドウ関数](sql/04-window-functions/)             |              5 |           11 |

---

## 使用技術・ツール

| 技術・ツール    | このリポジトリでの役割                                            |
| --------------- | ----------------------------------------------------------------- |
| PostgreSQL 18.6 | 教材 SQL を実行する DB。                                          |
| Docker Compose  | 専用の DB サービスと、データを保持するボリュームを用意する。      |
| Bash            | `scripts/study.sh` から起動、データ準備、教材の実行と照合を行う。 |
| `psql`          | DB コンテナ内で教材 SQL を実行する。                              |

---

## セットアップ

### 環境変数の準備

リポジトリのルートに `.env` がない場合は、[`.env.example`](.env.example) を `.env` にコピーする。
`SQL_PATTERNS_DB_PASSWORD` に、学習用 DB のパスワードを設定する。

### DB の起動

次のコマンドで、Compose の専用 DB サービスを起動する。

```bash
bash scripts/study.sh start
```

### 教材データの準備

対象の表を初めて準備するときや、固定データに戻すときに、必要な再構築コマンドを実行する。
各コマンドは、学習用 DB の対象表を固定データで置き換える。

| コマンド                                    | 準備するデータ                                     | 利用する教材                                              |
| ------------------------------------------- | -------------------------------------------------- | --------------------------------------------------------- |
| `bash scripts/study.sh reset-data`          | `study.customers` と `study.orders`                | 第 1 区分 01                                              |
| `bash scripts/study.sh reset-practice-data` | `practice` の顧客・注文・売上返金・カテゴリの 4 表 | 第 1 区分 10～12 や、第 2～4 区分で共用データを参照する例 |

---

## リポジトリ構成

```text
sql-query-patterns-study/
├─ README.md
├─ compose.yaml
├─ .env.example
├─ sql/
│  ├─ 01-case-aggregation/
│  ├─ 02-exists/
│  ├─ 03-cte-recursion/
│  └─ 04-window-functions/
├─ data/
│  ├─ reset.sql
│  └─ practice.sql
├─ scripts/
│  └─ study.sh
└─ docs/
   └─ learning-guide.md
```

教材 SQL は `sql/` に区分ごとに置く。
`data/` に固定データの準備用 SQL、`scripts/` に実行補助を置く。

---

## ドキュメント

- [学習ガイド](docs/learning-guide.md)
