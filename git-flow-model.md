**※※作業はdevelopの最新コミットから作成したfeatureブランチ上で行って下さい！！**

# git flow モデルによるブランチ運用

基本は
[A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/)
と
[その翻訳](keijinsonyaban.blogspot.com/2010/10/a-successful-git-branching-model.html)
を参考に。

分かりやすい図解は
[図解：git flow](https://www.atmarkit.co.jp/ait/articles/1708/01/news015.html)
にあります。

以下各ブランチの運用の日本語的要約
### master
一番大事なブランチ。なるべく触らない。とにかく触らない。

タグでリリースバージョン番号を付ける。
### develop
各人の作業内容が集約されるブランチ。

ここから後述するfeatureブランチを切って、そこで作業した内容をこのdevelopにマージする。featureからマージするときはsquash&mergeする。

必ずsquash&merge。
### feature
各人が実際に作業するブランチ。

何かやりたかったらdevelopの最新コミットから適当な名前のブランチを切って、そこで作業する。

作業が終わったらdevelopに対してsquash&merge。
### release
develop上での機能追加・修正等の作業が終了したらこのreleaseにマージする。

release上では機能変更は無し。バグ修正のみを行う。多分β版みたいなもの。

ここでやったバグ修正はdevelopにも還元する。