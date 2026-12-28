# sample_spell_dict
このリポジトリではオリジナルのspell check項目を定義できます。
`/cspell/.cspell.json`の
```json
    "words": [
        "streetsidesoftware",
        "yolo",
        "yolov",
        ...
```
内を更新することで使うことができるようになります。

## 語の登録方法
`/cspell/.cspell.json`の末尾にある`"words"`配列に、登録したい語を1行ずつ追加します。
`"words"`内の語は大文字小文字を区別しないアルファベット順に並べられ、重複は取り除かれます。
リポジトリ直下の`sort_cspell_json.sh`を実行すると、この並び替えをローカルで行えます（内部でjqを使います）。
プルリクエストを作成すると、GitHub Actionsが同じスクリプトを実行し、差分がある場合は自動でコミットします。

## その他の設定
`/cspell/.cspell.json`には`"words"`のほかに、次の項目も定義されています。

- `"flagWords"`: 常にスペルミスとして扱う語（現在は`"planing"`）
- `"languageSettings"`: 言語ごとの設定
- `"overrides"`: ファイルの種類ごとに無視する正規表現のパターン
- `"ignorePaths"`: チェック対象から除外するパス

This repository allows you to define your own spell check items.
in `/cspell/.cspell.json`
```json
    "words": [
        "streetsidesoftware",
        "yolo",
        "yolov",
        ...
```
You can use it by updating here.

## How to add words
Add each word you want to register to the `"words"` array at the end of `/cspell/.cspell.json`, one word per line.
The words in `"words"` are sorted in case-insensitive alphabetical order, and duplicates are removed.
Running `sort_cspell_json.sh` in the repository root performs this sorting locally (it uses jq internally).
When you create a pull request, GitHub Actions runs the same script and commits the result automatically if there are any changes.

## Other settings
In addition to `"words"`, `/cspell/.cspell.json` also defines the following items.

- `"flagWords"`: words that are always treated as spelling errors (currently `"planing"`)
- `"languageSettings"`: settings for each language
- `"overrides"`: regular expression patterns to ignore for each file type
- `"ignorePaths"`: paths excluded from checking
