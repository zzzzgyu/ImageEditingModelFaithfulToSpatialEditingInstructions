# 空間的な編集指示に忠実な画像編集モデル

![spatial_definition](img/spatial_definition.png)


## 概要
本稿では，空間操作を伴う画像編集の問題に取り組む．
近年，Stable DiffusionやDALL-Eをはじめとする画像生成モデルの進化により，ユーザから与えられたテキストに基づいて画像を編集する画像編集技術の研究が大きく進展している．
しかし，従来の画像編集モデルでは，色やスタイルの変更に焦点を当てたものが多く，特に空間操作を伴う画像編集において課題が残されている．
例えば，オブジェクトの指定した位置への移動や拡大縮小などの空間操作は，従来のモデルでは十分生成結果に反映できないことが多い． 
そこで，本研究では画像編集モデルにおける空間操作に焦点を当て，ユーザの指定した空間操作を反映する画像編集モデルの実現を目指す．
提案手法では，オブジェクトの平行移動や回転，拡大縮小といった空間操作を反映するデータセットを構築し，Stable Diffusionで学習を行う．


## データセットのダウンロード

**Spatial-COCOデータセット** のダウンロードは [こちら](https://drive.google.com/file/d/17EeQBfeJoz1BZ95q9BRRe4GUBAnlgB0a/view?usp=drive_link)

https://drive.google.com/file/d/17EeQBfeJoz1BZ95q9BRRe4GUBAnlgB0a/view?usp=drive_link

![edit](img/edit.png)
