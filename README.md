# Company Name Extraction and Formal Name Linking Notebooks

ニュース記事中に出現する企業名表記を抽出し、企業名・非企業名分類を行い、正式社名へ対応付けるための Google Colab 用 Notebook 一式です。

## Notebook 構成

| Notebook | 内容 |
|---|---|
| `01_yahoo_news_dataset_builder.ipynb` | Yahoo!ニュースRSSから記事データを取得し、正解データ入力用テンプレートを作成します。 |
| `02_company_name_extraction_experiment.ipynb` | MeCab + NEologD を用いて社名候補を抽出し、正解データと比較して Precision / Recall / F1 を評価します。 |
| `03_company_name_classification_vectorizer_comparison_w2v_fasttext.ipynb` | 抽出された候補を企業名・非企業名に分類します。TF-IDF、Word2Vec、FastText、BERT などの特徴量と複数分類器を比較します。 |
| `04_company_formal_name_linking_experiment.ipynb` | ニュース中の企業名表記から正式社名を推定します。外部知識源を用いた候補生成とランキングを行います。 |

## 想定する実行順序

1. `01_yahoo_news_dataset_builder.ipynb`
   - 記事CSVと正解入力テンプレートを作成します。
   - `gold_annotation_filled.csv` の `gold_mentions` 列に、記事中に出現する企業名表記を入力します。
2. `02_company_name_extraction_experiment.ipynb`
   - 社名候補抽出を行い、抽出精度を評価します。
3. `03_company_name_classification_vectorizer_comparison_w2v_fasttext.ipynb`
   - 企業名・非企業名の分類実験を行います。
4. `04_company_formal_name_linking_experiment.ipynb`
   - 企業名表記から正式社名を推定します。

## Drive上のデータ保存先

各Notebookでは、先頭の設定セルで `DRIVE_PROJECT_ROOT` と `DATASET_NAME` を指定します。  
同じ実験データセットを使う場合は、4本のNotebookで同じ値を指定してください。

例：

```python
DATASET_NAME = "yahoo_news_one_month_v1"
DRIVE_PROJECT_ROOT = Path("/content/drive/MyDrive/company_extraction_experiment")  # 必要に応じて変更
```

## 注意

- Yahoo!ニュースRSSから取得できるのは、RSSで配信されている範囲のタイトル・要約・URL・公開日時です。記事本文全文を取得するNotebookではありません。
- 実験用データ、キャッシュ、API取得結果、評価結果はGitHubには含めず、Google Drive側に保存する想定です。
- 実験結果を公開する場合は、利用したデータの著作権・利用規約・再配布可否を確認してください。
