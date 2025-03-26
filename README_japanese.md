# 空間的な編集指示に忠実な画像編集モデル

![spatial_definition](img/spatial_definition_japanese.png)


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


## データセットの概要

![edit](img/edit_japanese.png)

Spatial-COCOデータセットは，空間操作を伴う画像編集モデルの実現および評価を目的として作成されました．
従来の画像編集モデルでは，複数のオブジェクトの位置関係や空間的な操作を正確に行うことが難しく，ユーザの意図を正確に反映しきれないという課題がありました．
そこで，本データセットを用いて，オブジェクトの位置の移動や回転に関する指示に関する学習を強化したところ，忠実に画像編集を行うモデルの構築に成功しました．

### データセットの内訳

|  | 平行(x) | 平行(y) | 拡大 | 縮小 | 回転 | total |
| :-- | --: | --: | --: | --: | --: | --: |
| train | 1,715 | 928 | 908 | 212 | 434 | 4,197 |
| test | 215 | 87 | 93 | 28 | 43 | 466 |
| total | 1,930 | 1,015 | 1,001 | 240 | 477 | 4,663 |


### データ構成

```
Spatial-COCO (2.91 GB)
│
├── Spatial-COCO_test (0.29 GB)
│   ├── 9000014
│   │   ├── 000000098950_0.jpg
│   │   ├── 000000098950_1.jpg
│   │   └── prompt.json
│   └── 9004658
│   │   ├── 000000008138_0.jpg
│   │   ├── 000000008138_1.jpg
│   │   └── prompt.json
│   └── seeds.json
│
└── Spatial-COCO_train (2.62 GB)
    ├── 9000000
    │   ├── 000000000544_0.jpg
    │   ├── 000000000544_1.jpg
    │   └── prompt.json
    ├── 9004662
    │   ├── 000000325602_0.jpg
    │   ├── 000000325602_1.jpg
    │   └── prompt.json
    └── seeds.json
```

### ファイルごとの概説

| ファイル名 | 説明 |
| :-- | :-- |
| *_0.jpg | 編集前の画像 |
| *_1.jpg | 編集後の画像 |
| prompt.json | 画像の説明が記載されたファイル |
| seeds.json | データ構成が記載されたファイル |


### prompt.jsonの内容

```json
{
  "edit": "編集指示",
  "input": "編集前の画像に対するキャプション",
  "output": "編集後の画像に対するキャプション",
}
```

### seeds.jsonの内容
```json
[
  [
    "Spatial-COCOデータセットの連番（ディレクトリ名）",
    [
      "MS-COCOデータセットの識別番号（ファイル名）"
    ]
  ],
                ・
                ・
                ・
  [
    "Spatial-COCOデータセットの連番（ディレクトリ名）",
    [
      "MS-COCOデータセットの識別番号（ファイル名）"
    ]
  ]
]
```


## 空間操作に基づく画像編集指示の分類

![classification_spatial_manipulation](img/classification_spatial_manipulation_japanese.png)


## License
CC-BY-4.0 license
