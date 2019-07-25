基本的には[GitHub Flow](http://scottchacon.com/2011/08/31/github-flow.html)と[その日本語訳](https://gist.github.com/Gab-km/3705015)、及び[図解](https://www.atmarkit.co.jp/ait/articles/1708/01/news015.html)を参考に。

ここで説明されている、GitHub Flowというモデルに倣っている。

GitHub Flowは[git flow](https://github.com/mikami-mikami/OkiLabMathematica/wiki/git-flow-model)よりも仕組みが簡単・単純で、ブランチは以下の２種類しか使用しない。

## master

一番大事なブランチ。

ここのコミットは全て利用可能な状態のファイルである必要がある。そのため、ここにマージする前に必ず動作確認をしておかなければならない。