基本的には[GitHub Flow](http://scottchacon.com/2011/08/31/github-flow.html)と[その日本語訳](https://gist.github.com/Gab-km/3705015)、及び[図解](https://www.atmarkit.co.jp/ait/articles/1708/01/news015.html)を参考に。

そこで説明されているGitHub Flowというモデルに倣っている。

GitHub Flowは[git flow](https://github.com/mikami-mikami/OkiLabMathematica/wiki/git-flow-model)よりも仕組みが簡単・単純で、ブランチは以下の２種類しか使用しない。

## master

一番大事なブランチ。

ここのコミットは全て利用可能な状態のファイルである必要がある。そのため、ここにマージする前に必ず動作確認をしておかなければならない。

## topic（ブランチ名は作業内容）

実際にファイルを編集したりするブランチ。

作業内容が分かるようなブランチ名を付ける。

ここで一通りの作業が終わったら、**動作確認をした後で**、masterにマージする。