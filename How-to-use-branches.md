基本的には[GitHub Flow](http://scottchacon.com/2011/08/31/github-flow.html)と[その日本語訳](https://gist.github.com/Gab-km/3705015)、及び[図解](https://www.atmarkit.co.jp/ait/articles/1708/01/news015.html)を参考に。

そこで説明されているGitHub Flowというモデルに倣っている。

GitHub Flowは[git flow](git-flow-model)よりも仕組みが簡単・単純で、ブランチは以下の２種類しか使用しない。

## master（ブランチ名はmaster）

一番大事なブランチ。

ここのコミットは全て利用可能な状態のファイルである必要がある。

そのため、ここにマージする前に必ず動作確認をしておかなければならない。

## hoobar（ブランチ名hoobarは作業内容）

実際にファイルを編集したりするブランチ。

分類としてtopicブランチと総称されたりする。

作業内容が分かるようなブランチ名を付ける。

ここで一通りの作業が終わったら、**動作確認をした後で**、masterにマージする。

## よって

基本的な作業手順は以下のようになる。

1. masterの更新を確認し、必要ならpullする。

2. 作業内容に合わせた名前のbranchをmasterの最新コミットから作成する。

3. 作業する。（内容は適宜commitしたりpushしたりしておく）

4. 動作確認する。問題があれば修正する。

5. branch上での作業が終了したら、pushしたあとに[Pull requests](../pulls)（master <- hoobar）を作成する。

6. 問題が無ければmasterにmerge。