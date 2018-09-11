# vatic-docker使用方法

## インストール
1. 作業ディレクトリを作成
2. 作業ディレクトリ内にdataディレクトリを作成
3. dataディレクトリ内にlabels.txtを作成
4. dataディレクトリ内にvideos_inディレクトリを作成
5. videos_inディレクトリ内に複数の動画をコピー
6. 作業ディレクトリ内で `sudo docker run -it -p 8111:80 -v $PWD/data:/root/vatic/data wnseko/vatic-docker` を実行
7. docker内で `bash /root/vatic/example.sh` を実行

## アノテーション方法
1. `http://localhost:8111/directory` にアクセス
2. アノテーションしたいファイル名をクリック
3. アノテーション実行
4. 完了次第 "Save Work" をクリック
5. トップに戻ってファイル名横の "output" をクリック（自動でmysqlのダンプも取られます）
6. 2-5の繰り返し

## リストア方法（修正の場合）
1. dockerを再起動すると自動でリストアされます

## リストア方法（レビュアーの場合）
1. 作業ディレクトリを作成
2. 作業ディレクトリ内にdataディレクトリを作成
3. dataディレクトリ内にdb.mysqlをコピー
4. インストール方法の3-7を実行

