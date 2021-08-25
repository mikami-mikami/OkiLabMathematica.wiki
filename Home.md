# What's OkiLabMathematica

OkiLabで開発された、Mathematicaの独自initファイル及びpackageファイルの公開バージョン。
GitHubを用いた開発環境構築中。

# 主な内容

## init中の関数一覧

removeContext

zimg系

	zimgCompress
	zimgUncompress
	zimgTag
	zimgConvert
	zimgCompressAuto

stps

LensObject系

	convexLensObject
	concaveLensObject
	areaObject

Rules系

	pickRules
	replaceRules
	mergeRules
	removeTrue
	magnitudeRules

removeUnits

complexArg

besselRules

Profile系

	gaussianProfile
	LorentzianProfile

Distribution系

	gaussianDistribution
	lorentzianDistribution

物理定数

	Subscript[\[CurlyEpsilon], m]
	Subscript[v, p]

photonDensity

opticalIntensity

bandGap系

	bandGapList
	bandGap

ciestandardluminosity

discreteFourier系

	discreteFourier
	discreteInverseFourier
	discreteFourierPlot

plotOptions

colors

meanSD

## pakcageについて

<<rescaleShow`           異なるY軸での合成
<<zimg`                  zimg関連のQRに関する追加コマンド
<<odb`                   Hansenの溶解パラメーター計算と色素スペクトル，屈折率など
<<optoFormula`           光学の公式集
<<optoManipulate`        manipulateを使った光学デモ
<<maxwell`               Maxwell方程式を呼び出す
<<unitPalette`           単位入りの入力を高速化するパレット
<<rayTrace2D`            2Dレイトレースプログラム
<<rayTrace3D`            3Dレイトレースプログラム
<<saveWithTimestamp`     タイムスタンプ付きファイル保存
どういうコマンドが使えるかは，各ファイルを読み混んだ後に，??\" rayTrace2D`*\" のようにして確認してください．