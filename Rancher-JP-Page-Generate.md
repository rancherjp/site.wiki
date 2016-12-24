# Rancher JP Page Generate
この `www.rancher.jp/site` で使用してる静的サイト自動生成について

## `www.rancher.jp` に `site` レポジトリーの内容を反映
CircleCIでページの自動buildを行っています。
Git のコミットメッセージに `[Site Update]` を含める事で `test-hugo.sh` 内で処理分岐し `www.rancher.jp` に反映する事ができます。

## CircleCI を スキップする
CircleCIをスキップしたい場合は `[ci skip]` を Git コミットメッセージに含める事でスキップされます。  
※その際、CircleCIをスキップするのでページの更新は発生しません。