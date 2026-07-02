# GitHubへのアップロード手順

## 方法1: Web画面からアップロード

1. GitHubで新しいリポジトリを作成します。
2. `Add file` → `Upload files` を選択します。
3. このフォルダ内の4つのNotebook、`README.md`、`.gitignore` をアップロードします。
4. Commit messageを入力して `Commit changes` を押します。

## 方法2: gitコマンドでアップロード

```bash
git clone https://github.com/<USER>/<REPO>.git
cd <REPO>
cp /path/to/01_yahoo_news_dataset_builder.ipynb .
cp /path/to/02_company_name_extraction_experiment.ipynb .
cp /path/to/03_company_name_classification_vectorizer_comparison_w2v_fasttext.ipynb .
cp /path/to/04_company_formal_name_linking_experiment.ipynb .
cp /path/to/README.md .
cp /path/to/.gitignore .

git add .
git commit -m "Add company name extraction and linking notebooks"
git push origin main
```

## 公開時の注意

Notebookには実験データや個人情報を含めないようにしてください。  
GitHubにアップロードする前に、出力セルにデータ本文、APIレスポンス、個人情報、Driveパスなどが残っていないか確認してください。
