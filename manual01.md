# memo

## git init
Gitリポジトリの新規作成。<br>
実行時、カレントディレクトリをGitリポジトリに変換する（.gitフォルダが作成される）

## git remote
`git remote add origin "URL"`で指定したURLのリモートリポジトリを追加。

## git add
変更内容をインデックスに追加してコミット対象とする。

`git add {ファイル名}`でファイルを指定して追加。複数ファイル指定、ワイルドカードを用いた指定も可。<br>
`git add .`ですべてのファイル、フォルダを対象に含める。

## git commit
変更内容をローカルリポジトリにコミット（リポジトリに記録）する。<br>
`git commit -m "メッセージ"`でコミットメッセージを指定してコミット。

## git push
ローカルリポジトリのコミット内容をリモートリポジトリにプッシュ。<br>
`git push {リモートリポジトリ} {ブランチ名}`で対象のローカルブランチをリモートリポジトリにプッシュ。<br>
リモートリポジトリの名称は `git remote -v` で確認できる（デフォルトは`origin`）

## git fetch
リモートリポジトリの最新の履歴を取得する。

## git merge
`git merge {ブランチ名}` で現在の作業ブランチに指定されたブランチの更新内容を統合。

## git pull
リモートリポジトリの変更を取り込み（`git fetch`と`git merge`を同時に行う）<br>
`git pull {リポジトリ} ｛ブランチ｝`で実行。

## git log
コミットのログを表示。<br>
`git log -個数`で表示するログの個数を指定。

---

いずれかのフォルダで`git init`を実行してリポジトリを作成。<br>
`git remote`にURLを指定してリモートリポジトリを追加。

![01](https://github.com/ns-i-kitamura-s/memo/blob/master/etc/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202022-01-24%20174103.png)

`git fetch`、`git merge`を行い、リモートリポジトリのファイルを取り込み。

![02](https://github.com/ns-i-kitamura-s/memo/blob/master/etc/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202022-01-24%20180419.png)

`git pull`で取り込むことも可。

![03](https://github.com/ns-i-kitamura-s/memo/blob/master/etc/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202022-01-24%20185617.png)

`git add`、`git commit`で変更内容をコミット。

![04](https://github.com/ns-i-kitamura-s/memo/blob/master/etc/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202022-01-24%20191304.png)

`git push`でコミット内容をリモートリポジトリに反映。

![05](https://github.com/ns-i-kitamura-s/memo/blob/master/etc/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202022-01-24%20192038.png)

---

## git checkout

`git checkout -b {作成するブランチ名} {リモートリポジトリ}/{作成元のブランチ名}`でブランチを作成。<br>
`git checkout {ブランチ名}`でブランチ移動。

`git branch -a`でブランチ一覧を確認。

`git push -u {リモートリポジトリ} {ブランチ名}でブランチをリモートに登録。

![](https://github.com/ns-i-kitamura-s/memo/blob/master/etc/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202022-02-10%20104515.png)

![](https://github.com/ns-i-kitamura-s/memo/blob/master/etc/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202022-02-10%20104721.png)

![](https://github.com/ns-i-kitamura-s/memo/blob/master/etc/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202022-02-10%20110639.png)