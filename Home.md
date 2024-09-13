# 今後の予定

- [X] チーム名
- [X] テーマ決め
- [X] 欲しい機能を決める
- [X] 技術スタックを決める
- [X] 役割分担
- [ ] 開発
- [ ] プレゼン準備

## <2024-09-09 Mon>

- [X] チーム名決める
- [X] テーマ決める

## <2024-09-10 Tue>

- [X] 役割分担
- [X] 技術スタックを決める
- [X] フロントエンド（デザイン）のすり合わせ

## <2024-09-11 Wed>

- 開発
- [X] 中間発表会の準備
- 中間発表会 11:00
  - なにを作るかの発表

## <2024-09-12 Thu>

- 開発

## <2024-09-13 Fri>

- 開発

## <2024-09-14 Sat>

- 開発
- [ ] 発表会の準備

## <2024-09-15 Sun>

- コードスリープ 11:00
- 発表会 13:00

# 機能

## おすすめメニュー提案

- 値段
- カロリー
- 栄養バランス
  - 赤・黄・緑
  - データとして取れないのでなしで
- 季節のおすすめ (期間限定)
  - 今はないので実装が難しい
  - とりあえずなしで
- 評価
  - 信頼していいの??
- 食べる量（お腹のすき具合）
  - 大中小
- ファストレーン
  - カレーとか
  - メニューページにないから実装が難しそう
- デザートの有無

## 記録機能

ログイン機能がいる

- 栄養
- 値段
- 食べた日付
- 統計
- 履歴からのメニュー提案
  - 一週間過ぎるとリセット
  - 例) 月曜日にカレーを食べるとその一週間はカレーをおすすめしない

# 言語・フレームワーク

- Python
- HTML/CSS
- Flask
- SQLite

# 役割分担

- Shuto39
  - スクレイピングしてデータに格納する
  - ログイン機能
- TM
  - フロント全般
- taku
  - おすすめメニューの選択アルゴリズム
- まおまお
  - その日食べたメニューの表示ページ
  - いろいろ全般

## やることリスト

- [X] 生協のページをスクレイピングしてデータベースとして保存
  - 頻繁に変わるものでもないはず
- [ ] データを読み込んで条件にあわせてメニューを選ぶ
- [ ] おすすめメニューの表示
- [ ] ログインしたユーザー別に、記録する機能

# 環境構築

- Python
  - venvで仮想環境作成
  - 比較的新しいバージョンのPythonなら標準に組み込まれていて使えます
- お好みのエディタをインストールする

## venvを使う方法

`venv`という仮想環境名で仮想環境を作る

```bash
python3 -m venv venv
```

仮想環境を使えるように読み込む

```bash
. venv/bin/activate # macOS, Linux
```

`requirements.txt`に書かれているパッケージをインストールする。

```bash
pip install -r requirements.txt
```

`flask run`で実行する。

```bash
flask run
```

終わったら仮想環境から抜ける。

```bash
deactivate
```

## Condaを使う方法

TMさん向け

`myenv`という仮想環境名で仮想環境を作る

```bash
conda create -n myenv
```

仮想環境を使えるように読み込む

```bash
conda activate myenv
```

`requirements.txt`に書かれているパッケージをインストールする。

```bash
pip install -r requirements.txt
```

`flask run`で実行する。

```bash
flask run
```

終わったら仮想環境から抜ける。

```bash
conda deactivate
```

# コーディングルール

## ブランチ名

- 機能に沿ったブランチの名前にする

例えば…

- 新しいレイアウトにする -> `new-layout`
- メニューをおすすめする機能 -> `recommend-menu`
- ケバブケースを使う
    - kebab-case

## ファイル名

- なにをしているのか分かるファイル名にする
	- だめな例: `file1.py`, `file2.py`
	- いい例: `layout.html`, `recommend.py`
- スネークケースを使う
	- snake_case

## Pythonでの変数名、関数名、クラス名

- 変数名、関数名はスネークケースを使う
    - snake_case
- クラス名はパスカルケースを使う
    - PascalCase

```py
class ExampleClass(self):
    def __init__(self):
        self.example_var = 1

    def add_two_value(self, a, b):
        return a + b
```

# DBスキーマ

foodsテーブルは[ご飯](https://west2-univ.jp/sp/detail.php?t=650337&c=814702)を例にしている。

```mermaid
erDiagram
    users ||--o{ meals : "食事"
    meals ||--o{ meal_details : "食事の詳細"
    meal_details ||--|| foods : "食べ物リスト"

    users {
        INTEGER user_id PK "1"
        TEXT user_name "taroutanaka"
        TEXT email "tarou@example.com"
	TEXT password "1234"
    }

    meals {
        INTEGER meal_id PK "2"
        INTEGER user_id "1"
        TEXT date "YYYY-MM-DD HH:MM:SS"
    }

    meal_details {
        INTEGER meal_id PK "2"
        INTEGER food_id "3"
    }

    foods {
        INTEGER food_id PK "3"
	TEXT category "main_dish"
        TEXT name "ライス"
        TEXT name_english "Boiled rice"
	INTEGER price "126 (円)"
	INTEGER energy "374 (kcal)"
	FLOAT protein "6.0 (g)"
	FLOAT fat "0.7 (g)"
	FLOAT carbohydrates "89.0 (g)"
	FLOAT salt "0.0 (g)"
	FLOAT calcium "7 (mg)"
	INTEGER vegetable "0 (g)"
	FLOAT iron "0.2 (mg)"
	INTEGER vitamin_a "0 (μg)"
	FLOAT vitamin_b1 "0.05 (mg)"
	FLOAT vitamin_b2 "0.02 (mg)"
	INTEGER vitamin_c "0 (mg)"
	TEXT place_of_origin "米（国産）"
	TEXT allergic_substance ""
	INTEGER rate_good "9"
	INTEGER rate_normal "1"
	INTEGER rate_bad "3"
	TEXT image_url "画像ファイルのURL"
    }
```

