# anzu-sns-images

あんずSNS（Instagram・Threads・X）投稿用画像の公開置き場。

## 使い方

1. 投稿する画像をこのリポジトリのルートに置いて push する（ファイル名は `YYYY-MM-DD-morning-xxx.png` のような日付つき）。
2. 画像は GitHub Pages で `https://anz-ms.github.io/anzu-sns-images/<ファイル名>` として公開される。
3. Buffer の `create-post --image-url <そのURL>` で、公開URLのまま画像を添付して投稿する。

置くのは投稿予定の画像のみ。個人情報は含めない。
