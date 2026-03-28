# 回帰分析ダッシュボード — Claude Code 実装指示書

## 📌 プロジェクト概要

時系列データ向けの回帰分析ダッシュボードを **Streamlit + Plotly** で構築する。  
前処理済みデータを読み込み、整形 → 特徴量作成 → 変数選択 → 回帰モデル比較 → 結果出力までを一気通貫で行えるツール。

---

## 🏗 プロジェクト構成

```
regression_dashboard/
├── app.py                          # エントリーポイント（メインページ: 回帰分析）
├── pages/
│   ├── 1_📊_回帰分析.py             # メインの分析フロー（ステップ1〜5）
│   ├── 2_🔍_モデル確認.py           # 保存済みモデルの検証ページ
│   └── 3_📖_取扱説明書.py           # ユーザーマニュアル表示ページ
├── src/
│   ├── __init__.py
│   ├── data_loader.py              # データ読み込み・設定
│   ├── data_preprocessing.py       # データ整形・外れ値除去
│   ├── feature_engineering.py      # 平滑化・特徴量作成・ランダム変数追加
│   ├── feature_selection.py        # LASSO / Boruta による変数選択
│   ├── regression_models.py        # 回帰モデル定義・学習・予測
│   ├── evaluation.py               # 性能評価（RMSE, MAE, R）・グラフ生成
│   ├── model_io.py                 # モデルの保存・読み込み（pickle）
│   ├── i18n.py                     # 日英切替の多言語対応
│   └── theme.py                    # ダーク/ライトテーマ切替
├── assets/
│   ├── style_dark.css              # ダークテーマCSS
│   ├── style_light.css             # ライトテーマCSS
│   └── logo.svg                    # ロゴ（任意）
├── docs/
│   └── manual.md                   # 取扱説明書（Markdownで記述）
├── requirements.txt
└── README.md
```

---

## 🎨 デザイン仕様

### テーマ

- **ダーク/ライト切替対応**（サイドバートグルスイッチ）
- ダークテーマ: 背景 `#0E1117` → `#1A1D23`、カード背景 `#262730`、アクセント `#00D4AA`（ティール）+ `#FF6B6B`（コーラル）+ `#4ECDC4`（シアン）
- ライトテーマ: 背景 `#FFFFFF` → `#F8F9FA`、カード背景 `#FFFFFF` shadow付き、アクセント `#0077B6`（ディープブルー）+ `#E63946`（レッド）+ `#2A9D8F`（ティール）
- フォント: `"Inter", "Noto Sans JP", sans-serif`（Google Fonts CDN読込）
- Plotlyグラフテンプレート: ダーク=`plotly_dark` ベースカスタム / ライト=`plotly_white` ベースカスタム

### UIデザイン方針

- **カード型レイアウト**: 各セクションを `st.container()` + カスタムCSS で角丸カードに
- **ステップインジケーター**: 画面上部に 1→2→3→4→5 のプログレスバー表示（現在ステップをハイライト）
- **アイコン活用**: 各セクション見出しに絵文字アイコン
- **余白を十分に確保**: コンテンツ間 `margin: 1.5rem 0`
- **グラフ配色統一**: Plotly のカラーシーケンスを統一（`px.colors.qualitative.Set2` ベース）
- **トースト通知**: 処理完了時 `st.toast()` で通知
- **スピナー**: 重い処理時 `st.spinner()` でローディング表示

### サイドバー構成

```
┌─────────────────────┐
│  🔬 Regression Lab  │  ← ロゴ + タイトル
│─────────────────────│
│  🌙/☀️ テーマ切替   │  ← トグルスイッチ
│  🌐 言語 / Language │  ← JP / EN セレクト
│─────────────────────│
│  📁 データインポート  │  ← ファイルアップロード or パス入力
│  📁 モデルインポート  │  ← モデル確認ページのみ表示
│─────────────────────│
│  📊 回帰モデル一覧   │
│   ├ OLS             │
│   ├ Ridge           │  ← クリックで説明展開
│   ├ LASSO           │    （expander形式）
│   ├ PCR             │
│   ├ PLS             │
│   ├ Random Forest   │
│   ├ GPR             │
│   └ LightGBM        │
│─────────────────────│
│  📖 取扱説明書       │  ← クリックでページ遷移
└─────────────────────┘
```

---

## 🌐 多言語対応 (i18n)

### 実装方法: `src/i18n.py`

- 辞書ベースで日本語/英語を管理
- `st.session_state["lang"]` に `"ja"` or `"en"` を保持
- ヘルパー関数 `t("key")` で呼び出し

```python
# src/i18n.py
TEXTS = {
    "app_title": {"ja": "回帰分析ダッシュボード", "en": "Regression Analysis Dashboard"},
    "step1_title": {"ja": "1. データインポート", "en": "1. Data Import"},
    "step2_title": {"ja": "2. データセット整形", "en": "2. Data Preprocessing"},
    "step3_title": {"ja": "3. 特徴量作成", "en": "3. Feature Engineering"},
    "step4_title": {"ja": "4. 変数選択", "en": "4. Feature Selection"},
    "step5_title": {"ja": "5. 回帰モデル", "en": "5. Regression Models"},
    # ... 全UI文言をここに網羅（最低100項目以上想定）
}

def t(key: str) -> str:
    lang = st.session_state.get("lang", "ja")
    return TEXTS.get(key, {}).get(lang, key)
```

- **全てのUI文言**（ボタン名、ラベル、説明文、エラーメッセージ、トースト通知含む）を `i18n.py` に集約
- ハードコードの日本語文字列は禁止

---

## 📦 対応ファイル形式

| 形式 | 拡張子 | 読み込みライブラリ |
|------|--------|-------------------|
| CSV | `.csv` | `pd.read_csv()` |
| Excel | `.xlsx` | `pd.read_excel()` (openpyxl) |
| Pickle | `.pkl`, `.pickle` | `pd.read_pickle()` |

---

## 🔄 ステップ詳細仕様

---

### ステップ1: データインポート (`data_loader.py`)

#### 1-1. インポート方法（サイドバー）

- **方法A**: `st.file_uploader()` でドラッグ&ドロップ（CSV / XLSX / Pickle）
- **方法B**: `st.text_input()` でファイルパスを入力 → `Load` ボタンで読み込み
- 読み込み成功時: `st.toast("✅ データ読み込み完了")` + `st.session_state["raw_df"]` に保存
- 読み込み失敗時: `st.error()` でエラーメッセージ表示

#### 1-2. データの設定

- **インデックス列の指定**: `st.selectbox()` でカラム名を選択
- **インデックスの型変換**: 「datetime型に変換」ボタン
  - `pd.to_datetime()` を実行
  - datetimeフォーマットは自動推定 + 手動指定オプション（`st.text_input` で `%Y-%m-%d %H:%M:%S` など入力可能）
- **ヘッダー行の指定**: `st.number_input()` で何行目がカラム名か指定（デフォルト: 1行目 = 0）

#### 1-3. データセット表示

- `st.dataframe()` でインタラクティブ表示（ソート・フィルタ可能）
- 行数・列数を `st.metric()` で表示
- 表示行数は `st.slider()` で制御（デフォルト先頭100行）

#### 1-4. データセット詳細

- `df.describe()` の結果を `st.dataframe()` で表示
- 欠損値の数・割合を別テーブルで表示
- 各カラムのデータ型一覧表示

---

### ステップ2: データセット整形 (`data_preprocessing.py`)

#### 2-1. 使用するインデックスとカラムの選択

- **使用範囲指定モード**と**除外範囲指定モード**を `st.radio()` で切替
  - 使用範囲指定: インデックス範囲（開始〜終了の日時）+ カラム選択（`st.multiselect`）
  - 除外範囲指定: 除外するインデックス範囲 + 除外するカラム選択
- デフォルト: 全データ使用
- 範囲指定後 → `df.describe()` を自動更新表示

#### 2-2. キーカラム表示

- **キーカラム設定**: `st.multiselect()` で複数選択（目的変数・重要説明変数・稼働フラグなど）
- **キーカラムの可視化**（各カラムごとに1つのPlotlyグラフ）:
  - トレンドグラフ（折れ線）
  - グラフ下に統計値カード: 最大値 / 最小値 / 平均値 / 標準偏差 を `st.metric()` 4列で表示
- **その他の変数**: `st.selectbox()` で選択 → 同様のトレンドグラフ + 統計値表示

#### 2-3. 外れ値除去

- **キーカラムの上下限設定**:
  - キーカラムを一覧表示（テーブル形式）
  - 各行に `下限値` `上限値` の `st.number_input()` を配置
  - デフォルト: 下限 = `mean - 3σ`、上限 = `mean + 3σ`（参考値として表示）
- **その他カラムの上下限設定**:
  - `st.multiselect()` で対象カラムを複数選択
  - 選択したカラムを一覧テーブルで表示し、上下限を入力
- **適用ボタン**: 外れ値を NaN に置換 → 行削除 or 補間 を選択可能（`st.radio`）
- 適用後 → `df.describe()` を自動更新表示

#### 2-4. 整形結果の確認

- キーカラムのトレンドグラフ（全て表示）
- その他のカラム: `st.multiselect()` で複数選択 → トレンドグラフ表示
- 外れ値除去前後の比較表示オプション（`st.checkbox("外れ値除去前後を比較")`）

---

### ステップ3: 特徴量作成 (`feature_engineering.py`)

#### 3-0. 対象カラム選択

- `st.multiselect()` で対象カラムを複数選択
- 選択したカラムのトレンドグラフを個別に表示（元データのみ）

#### 3-1. 平滑化

- `st.radio()` で手法選択:
  - **移動平均**: `st.number_input("窓サイズ", min_value=2, value=5)`
  - **Savitzky-Golayフィルタ**: `window_length` と `polyorder` を入力
- **5パターン比較機能**:
  - 5行のパラメータ入力欄を配置（各行に手法選択 + パラメータ入力）
  - 「比較グラフ表示」ボタン → 元データ + 5パターンを同一Plotlyグラフに重ねて描画
  - 凡例でON/OFF切替可能
- **変数追加**:
  - 最終パラメータを入力 → 「変数追加」ボタン
  - 新カラム名を自動生成（例: `col1_ma5`, `col1_savgol_11_3`）
  - `st.session_state["df"]` に列追加
  - `st.toast("✅ 変数を追加しました: col1_ma5")`

#### 3-2. 特徴量作成（数式エディタ）

- **数式ビルダーUI**:
  - 数式の各要素を順番に選択して組み立てる方式
  - **要素タイプ**: カラム選択 / 演算子選択 / 定数入力 / 括弧
  - **演算子選択肢**: `+`, `-`, `×`, `÷`, `^`（べき乗）, `sqrt()`, `log()`, `abs()`, `exp()`
  - 要素を追加するたびにリアルタイムで数式プレビュー表示
  - 例: `[カラム1] × [カラム2] ^ 2 ÷ ( [カラム3] + [カラム4] )`
- **数式バリデーション**: 「テスト実行」ボタンで先頭10行に適用してエラーチェック
- **結果確認**: トレンドグラフでプレビュー
- **変数追加**: 新カラム名を入力 → 「変数追加」ボタン → データセットに追加

#### 3-3. ランダム変数追加（多項式特徴量）

- `st.checkbox("2乗項を追加")`: 選択したカラムの2乗項を自動生成
- `st.checkbox("交差項を追加")`: 選択したカラムの全組み合わせ交差項を自動生成
- 対象カラムは `st.multiselect()` で選択
- 生成結果のカラム名一覧を表示
- 「追加」ボタンでデータセットに反映

---

### ステップ4: 変数選択 (`feature_selection.py`)

- `st.radio()` で手法選択:

#### 4-1. LASSO による変数選択

- `sklearn.linear_model.LassoCV` でクロスバリデーション
- 正則化パラメータ α の収束過程をグラフ表示
- 回帰係数が 0 でない説明変数のみ残す
- 削除された変数と残った変数のリストを表示

#### 4-2. Boruta による変数選択

- `boruta` パッケージ使用（`BorutaPy` + `RandomForestRegressor`）
- `n_estimators` と `max_iter` をパラメータ入力
- 結果: Confirmed / Tentative / Rejected のカラム分類を表示
- Confirmed のみ or Confirmed + Tentative を選択可能

#### 共通

- 変数選択前後のカラム数を `st.metric()` で表示（デルタ付き）
- 選択後のデータセットを `st.session_state["df_selected"]` に保存
- 「変数選択をスキップ」オプションも用意（全変数使用）

---

### ステップ5: 回帰モデル (`regression_models.py`, `evaluation.py`)

#### 5-1. 回帰モデルの指定

- `st.multiselect()` で比較するモデルを選択
- **選択肢**:

| モデル名 | ライブラリ | 主要ハイパーパラメータ |
|---------|-----------|---------------------|
| OLS | `sklearn.linear_model.LinearRegression` | なし |
| Ridge | `sklearn.linear_model.Ridge` | `alpha` |
| LASSO | `sklearn.linear_model.Lasso` | `alpha` |
| PCR | `sklearn.decomposition.PCA` + `LinearRegression` | `n_components` |
| PLS | `sklearn.cross_decomposition.PLSRegression` | `n_components` |
| Random Forest | `sklearn.ensemble.RandomForestRegressor` | `n_estimators`, `max_depth`, `min_samples_split`, `min_samples_leaf` |
| GPR | `sklearn.gaussian_process.GaussianProcessRegressor` | `kernel` (後述), `alpha` (ノイズレベル) |
| LightGBM | `lightgbm.LGBMRegressor` | `n_estimators`, `max_depth`, `learning_rate`, `num_leaves`, `subsample` |

- **デフォルト選択**: PLS, GPR, LightGBM の3つ
- **目的変数 (y)**: `st.selectbox()` で1つ選択
- **説明変数 (X)**: 残りの全カラム（手動除外も可能）

#### GPR カーネル選択

- `st.selectbox()` でカーネルを選択:
  - `RBF`（ガウスカーネル）
  - `Matérn`（ν = 0.5 / 1.5 / 2.5 選択可能）
  - `RationalQuadratic`
  - `DotProduct + WhiteKernel`
  - `自動選択（CV）`: 上記すべてでCVし最良を採用
- カーネルのパラメータ初期値はデフォルトのまま（最適化はフィッティング時に実行）

#### 5-2. テストデータの指定

- `st.radio()` で指定方法を選択:
  - **比率指定**: `st.slider("テストデータ比率", 0.1, 0.5, 0.2, 0.05)`
  - **期間指定**: `st.date_input()` × 2（開始日・終了日）で指定
- 時系列データなので、**常にデータの後半をテストデータ**にする（シャッフルしない）
- Train / Test の分割点をトレンドグラフ上に縦線で表示

#### 5-3. ハイパーパラメータ調整（クロスバリデーション）

- **分割数**: `st.number_input("CV分割数", 2, 20, 5)`
- **分割方法**: `st.radio()` で選択
  - `TimeSeriesSplit`（デフォルト・推奨）
  - `KFold`（シャッフル有無選択可能）
- **「CV実行」ボタン**:
  - `st.spinner("ハイパーパラメータを最適化中...")` 表示
  - 各モデルの最適ハイパーパラメータを `GridSearchCV` or `Optuna` で探索
  - 結果を `st.dataframe()` で表で表示（モデル名 × パラメータ名 × 最適値）
  - 各モデルのCV内スコア推移も折りたたみ（`st.expander`）で表示

##### ハイパーパラメータ探索範囲

```python
PARAM_GRIDS = {
    "Ridge": {"alpha": [0.001, 0.01, 0.1, 1.0, 10.0, 100.0]},
    "LASSO": {"alpha": [0.0001, 0.001, 0.01, 0.1, 1.0]},
    "PCR": {"n_components": range(1, min(n_features, 20) + 1)},
    "PLS": {"n_components": range(1, min(n_features, 20) + 1)},
    "RandomForest": {
        "n_estimators": [50, 100, 200, 500],
        "max_depth": [3, 5, 10, 20, None],
        "min_samples_split": [2, 5, 10],
    },
    "GPR": {
        "kernel": [RBF(), Matern(nu=1.5), Matern(nu=2.5), RationalQuadratic(), DotProduct() + WhiteKernel()],
        # カーネルは5-1のUI選択で「自動選択」の場合のみ複数探索
    },
    "LightGBM": {
        "n_estimators": [50, 100, 200, 500],
        "max_depth": [3, 5, 7, -1],
        "learning_rate": [0.01, 0.05, 0.1],
        "num_leaves": [15, 31, 63],
    },
}
```

#### 5-4. 回帰分析実行

- **「実行」ボタン** → `st.spinner()` で処理中表示
- 学習データで学習 → テストデータで予測
- 結果を `st.session_state` に保存

##### 表示内容

**① トレンドグラフ**
- X軸: 時間（インデックス）
- Y軸: 目的変数の値
- 実測値 y を太線で表示
- 各回帰モデルの予測値 ŷ を色分けで重ねて表示
- Train / Test の境界を縦点線で表示
- GPRの場合: 信頼区間を帯（fill_between）で表示
  - `st.radio("信頼区間", ["1σ", "2σ", "3σ"])` で選択

**② 予測性能評価テーブル**
- `st.dataframe()` で表表示

| モデル | RMSE (Train) | RMSE (Test) | MAE (Train) | MAE (Test) | R (Train) | R (Test) |
|-------|-------------|-------------|-------------|------------|-----------|---------|

- 最良値をハイライト（`st.dataframe` の `highlight_max` / `highlight_min` 相当のカスタムスタイル）

**③ 散布図（各モデル別）**
- X軸: 実測値 y
- Y軸: 予測値 ŷ
- Train / Test を色分け
- 対角線（y = x）を黒点線で表示
- グラフ内にテキストアノテーション: RMSE, MAE, R の値を表示
- 各モデルを `st.columns()` で横並び or `st.tabs()` でタブ切替

#### 5-5. 回帰モデルの解釈

- **線形モデル（OLS, Ridge, LASSO, PCR, PLS）**:
  - 標準回帰係数の棒グラフ（横向き、絶対値降順ソート）
  - 正の係数 = ティール / 負の係数 = コーラル で色分け
  - `st.dataframe()` で数値テーブルも表示

- **非線形モデル（RF, GPR, LightGBM）**:
  - **SHAP値**で特徴量寄与度を算出
  - `shap.Explainer` → `shap.summary_plot` 相当のPlotlyグラフ
    - Beeswarm plot（特徴量ごとのSHAP値分布）
    - Bar plot（平均絶対SHAP値の棒グラフ）
  - ※SHAP計算は重いため `st.spinner("SHAP値を計算中...")` を表示
  - GPRの場合: SHAP計算が極めて遅い可能性あり → サンプル数制限（max 500行）+ 警告表示

#### 5-6. 回帰モデルの出力

- 各ボタンは `st.download_button()` を使用

| 出力内容 | ファイル形式 | ボタンラベル |
|---------|------------|------------|
| 各回帰モデル | `.pkl` (pickle) | 「{モデル名}をダウンロード」 |
| 特徴量作成後のデータセット | `.csv` | 「特徴量データセットをDL」 |
| 変数選択後のデータセット | `.csv` | 「最終データセットをDL」 |
| グラフ一覧 | 個別 `.html` (Plotly) | 各グラフ横のDLボタン |

**グラフのダウンロード管理**:
- ステップ5-4以降で生成した全グラフを `st.session_state["figures"]` にリストで保持
  - 各要素: `{"name": "トレンドグラフ_予測結果", "fig": plotly.Figure, "step": "5-4"}`
- 一覧テーブルを `st.dataframe()` で表示（グラフ名 / ステップ / DLボタン）
- DLボタン: `fig.to_html()` → `st.download_button()` でHTMLファイルとしてダウンロード

---

## 🔍 おまけ: モデル確認ページ (`pages/2_🔍_モデル確認.py`)

### サイドバー

- **データインポート**: メインページと同じUI（CSV / XLSX / Pickle）
- **回帰モデルインポート**: 
  - `st.file_uploader("回帰モデル (.pkl)", accept_multiple_files=True)`
  - 複数pickleファイルをアップロード可能
  - 各ファイルごとにモデル名を自動取得（`model.__class__.__name__`）
  - アップロード済みモデルのリストを `st.sidebar` に表示

### メインエリア

- **目的変数の選択**: `st.selectbox()` で指定
- **「予測実行」ボタン**: アップロードした全モデルでデータを予測

#### 各モデルごとの表示（`st.expander` or `st.tabs` でモデル別表示）

1. **トレンドグラフ**: 実測値 y + 予測値 ŷ
2. **散布図**: y vs ŷ、対角線、RMSE / MAE / R 表示

#### 全モデル比較

- 全回帰モデルの性能評価テーブル: RMSE, MAE, 相関係数R を一覧表示
- 最良モデルをハイライト

---

## 📖 取扱説明書ページ (`pages/3_📖_取扱説明書.py`)

- `docs/manual.md` を読み込んで `st.markdown()` で表示
- 目次（Table of Contents）はアンカーリンクで実装
- `manual.md` は日本語と英語を両方記述（`## 🇯🇵 日本語` / `## 🇬🇧 English` のタブ切替 or `i18n.py` の `lang` で切替）

### manual.md の構成

```
# 取扱説明書 / User Manual

## 概要 / Overview
## 動作環境 / Requirements
## 起動方法 / How to Start
## 操作手順 / How to Use
  ### ステップ1: データインポート / Step 1: Data Import
  ### ステップ2: データ整形 / Step 2: Data Preprocessing
  ### ステップ3: 特徴量作成 / Step 3: Feature Engineering
  ### ステップ4: 変数選択 / Step 4: Feature Selection
  ### ステップ5: 回帰モデル / Step 5: Regression Models
## モデル確認ページ / Model Verification Page
## トラブルシューティング / Troubleshooting
## FAQ
```

---

## ⚙️ 技術仕様

### requirements.txt

```
streamlit>=1.30.0
pandas>=2.0.0
numpy>=1.24.0
plotly>=5.18.0
scikit-learn>=1.3.0
lightgbm>=4.0.0
shap>=0.43.0
boruta>=0.3
scipy>=1.11.0
openpyxl>=3.1.0
```

### session_state 管理

- `st.session_state` をデータパイプライン全体の状態管理に使用
- 主要キー:

```python
# データ関連
st.session_state["raw_df"]          # 読み込んだ生データ
st.session_state["df"]              # 整形後データ（ステップ2完了後）
st.session_state["df_featured"]     # 特徴量追加後データ（ステップ3完了後）
st.session_state["df_selected"]     # 変数選択後データ（ステップ4完了後）

# 設定関連
st.session_state["key_columns"]     # キーカラムリスト
st.session_state["target_column"]   # 目的変数名
st.session_state["lang"]            # "ja" or "en"
st.session_state["theme"]           # "dark" or "light"

# モデル関連
st.session_state["models"]          # {モデル名: 学習済みモデル}
st.session_state["predictions"]     # {モデル名: {"train": array, "test": array}}
st.session_state["metrics"]         # {モデル名: {"rmse_train": float, ...}}
st.session_state["best_params"]     # {モデル名: {パラメータ名: 値}}

# グラフ関連
st.session_state["figures"]         # [{"name": str, "fig": Figure, "step": str}]
```

### エラーハンドリング

- 全ての処理を `try-except` で囲む
- エラー時: `st.error(t("error_message_key") + str(e))` で表示
- 警告: `st.warning()` でユーザーに注意喚起
  - 例: 欠損値が多い場合、GPRのデータ件数が多い場合

### パフォーマンス考慮

- `@st.cache_data` / `@st.cache_resource` を適切に活用
  - データ読み込み: `@st.cache_data`
  - モデル学習結果: `@st.cache_resource`
- GPR: データ件数が 2000 行以上の場合は警告を出し、サブサンプリングオプションを表示
- SHAP計算: `max_samples` パラメータで計算対象行数を制限
- LightGBM: `n_jobs=-1` で並列化

---

## 🔧 カスタムCSS テンプレート

### `assets/style_dark.css` の骨格

```css
/* Google Fonts Import */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Noto+Sans+JP:wght@300;400;500;700&display=swap');

/* ダークテーマ全体 */
.stApp {
    background: linear-gradient(135deg, #0E1117 0%, #1A1D23 100%);
    font-family: 'Inter', 'Noto Sans JP', sans-serif;
}

/* サイドバー */
section[data-testid="stSidebar"] {
    background: #16181D;
    border-right: 1px solid #2D3139;
}

/* カード風コンテナ */
div[data-testid="stVerticalBlock"] > div {
    background: #262730;
    border-radius: 12px;
    padding: 1.5rem;
    margin: 0.75rem 0;
    border: 1px solid #2D3139;
    box-shadow: 0 4px 24px rgba(0, 0, 0, 0.3);
}

/* メトリクスカード */
div[data-testid="stMetric"] {
    background: linear-gradient(135deg, #1E2028, #262730);
    border-radius: 10px;
    padding: 1rem;
    border-left: 4px solid #00D4AA;
}

/* ボタン */
.stButton > button {
    background: linear-gradient(135deg, #00D4AA, #00B894);
    color: #0E1117;
    border: none;
    border-radius: 8px;
    font-weight: 600;
    padding: 0.5rem 2rem;
    transition: all 0.3s ease;
}
.stButton > button:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 16px rgba(0, 212, 170, 0.4);
}

/* プログレスステッパー */
.step-indicator {
    display: flex;
    justify-content: center;
    gap: 2rem;
    padding: 1rem;
    margin-bottom: 2rem;
}
.step-item {
    width: 48px;
    height: 48px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 700;
    background: #2D3139;
    color: #6C7280;
    transition: all 0.3s ease;
}
.step-item.active {
    background: linear-gradient(135deg, #00D4AA, #00B894);
    color: #0E1117;
    box-shadow: 0 0 20px rgba(0, 212, 170, 0.4);
}
.step-item.completed {
    background: #00D4AA;
    color: #0E1117;
}
```

---

## 📝 実装上の注意事項

1. **Streamlit のバージョン**: 1.30 以上を前提（`st.toast`, `st.tabs`, `st.columns` のネスト対応）
2. **Plotly テンプレート**: ダーク/ライト切替時にグラフテンプレートも連動して切り替えること
3. **日本語フォント**: Plotly グラフ内の日本語ラベルは `fig.update_layout(font=dict(family="Noto Sans JP"))` で指定
4. **GPR の計算量**: データ数 O(n³) なので、大規模データでは警告を出す
5. **SHAP の互換性**: `shap.Explainer` は各モデルに応じた Explainer を自動選択（`TreeExplainer` for RF/LightGBM, `KernelExplainer` for GPR/PLS）
6. **Pickle セキュリティ**: モデル読込時に警告文を表示（信頼できるファイルのみ読み込むこと）
7. **数式エディタ**: `eval()` は使用禁止。`numexpr` or `pandas.eval()` を使用し安全に計算
8. **Boruta**: インストールが難しい環境向けに `try-except` でインポートし、未インストール時は LASSO のみ表示

---

## 🚀 開発手順（Claude Code への指示）

### フェーズ1: 基盤構築
1. プロジェクト構造の作成（ディレクトリ・ファイル）
2. `requirements.txt` の作成
3. `src/i18n.py` の全文言定義
4. `src/theme.py` のテーマ切替ロジック
5. CSSファイル（dark / light）の作成
6. `app.py` のメインレイアウト（サイドバー・ステッパー・テーマ/言語切替）

### フェーズ2: データパイプライン
7. ステップ1: データインポート機能
8. ステップ2: データ整形機能
9. ステップ3: 特徴量作成機能（平滑化 → 数式エディタ → ランダム変数）

### フェーズ3: モデリング
10. ステップ4: 変数選択機能
11. ステップ5-1〜5-3: モデル選択・テストデータ指定・CV
12. ステップ5-4: 回帰分析実行・結果表示
13. ステップ5-5: モデル解釈（標準回帰係数・SHAP）
14. ステップ5-6: モデル出力・ダウンロード

### フェーズ4: 追加機能
15. モデル確認ページ
16. 取扱説明書ページ + `manual.md` の作成
17. 最終テスト・デバッグ

---

## ✅ 品質チェックリスト

- [ ] 全UIが日英切替で正しく表示される
- [ ] ダーク/ライトテーマが全ページ・全グラフで正しく連動する
- [ ] CSV / XLSX / Pickle の全形式で正常にデータ読み込みできる
- [ ] 外れ値除去が正しく動作し、describe が更新される
- [ ] 平滑化の5パターン比較が正しくグラフ表示される
- [ ] 数式エディタで構文エラーが発生しない
- [ ] LASSO / Boruta の変数選択が正しく動作する
- [ ] 全8種の回帰モデルが学習・予測できる
- [ ] GPR の信頼区間（1σ/2σ/3σ）が正しく表示される
- [ ] TimeSeriesSplit / KFold の両方でCV が動作する
- [ ] SHAP 値の計算とグラフ表示が正常に動作する
- [ ] pickle 出力・データセットCSV出力が正常に動作する
- [ ] グラフDL機能が全グラフで動作する
- [ ] モデル確認ページで複数モデルの比較が正常に動作する
- [ ] 取扱説明書が正しく表示される
- [ ] session_state の状態管理が一貫している
- [ ] エラーハンドリングが全ステップで機能する
