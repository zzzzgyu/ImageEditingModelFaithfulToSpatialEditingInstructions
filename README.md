# Image editing model faithful to spatial editing instructions

![spatial_definition](img/spatial_definition.png)


## Abstract
This paper addresses the problem of image editing with spatial manipulation.
Recent advances in image generation models, such as Stable Diffusion and DALL-E, have led to significant progress in research on image editing techniques that edit images based on text provided by the user.
However, most conventional image editing models focus on color and style changes, leaving issues to be addressed, especially in image editing that involves spatial manipulation.
For example, spatial operations such as moving an object to a specified position or scaling an object often cannot be adequately reflected in the generated result by conventional models.
Therefore, this study focuses on spatial operations in image editing models and aims to realize an image editing model that reflects user-specified spatial operations.
In the proposed method, a dataset reflecting spatial operations such as translation, rotation, and scaling of objects is constructed and trained with Stable Diffusion.


## Download Datasets

Download the **Spatial-COCO dataset** [here](https://drive.google.com/file/d/1BF6TvoBVpszBzi2XTDbnHXlbKaB03_Bl/view?usp=sharing)

https://drive.google.com/file/d/1BF6TvoBVpszBzi2XTDbnHXlbKaB03_Bl/view?usp=sharing


## Dataset Overview

![edit](img/edit.png)

The Spatial-COCO dataset was created to realize and evaluate image editing models with spatial manipulation.
Conventional image editing models have difficulty in accurately manipulating the positional and spatial relationships of multiple objects, and thus fail to accurately reflect the user's intentions.
Using this dataset, we enhanced the learning of instructions regarding object positioning and rotation, and succeeded in building a model that faithfully performs image editing.

### Dataset Breakdown

|  | Horizontal Translation | Vertical Translation | Enlargement | Shrinkage | Rotation | Total |
| :-- | --: | --: | --: | --: | --: | --: |
| Train | 1,715 | 928 | 908 | 212 | 434 | 4,197 |
| Test | 215 | 87 | 93 | 28 | 43 | 466 |
| Total | 1,930 | 1,015 | 1,001 | 240 | 477 | 4,663 |


### Data Structure

```
Spatial-COCO (2.92 GB)
│
├── test (0.29 GB)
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
└── train (2.63 GB)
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

### File-by-file Overview

| File name | Description |
| :-- | :-- |
| *_0.jpg | Original image |
| *_1.jpg | Edited Image |
| prompt.json | File with description of the image |
| seeds.json | File with data structure |


### prompt.jsonの内容

```json
{
  "edit": "Editing instructions",
  "input": "Caption for unedited image",
  "output": "Caption for edited image",
}
```

### seeds.jsonの内容
```json
[
  [
    "Sequential number of the Spatial-COCO dataset (directory name)",
    [
      "MS-COCO dataset identification number (file name)"
    ]
  ],
                ・
                ・
                ・
  [
    "Sequential number of the Spatial-COCO dataset (directory name)",
    [
      "MS-COCO dataset identification number (file name)"
    ]
  ]
]
```


## Classification of image editing instructions based on spatial manipulation

![classification_spatial_manipulation](img/classification_spatial_manipulation.png)


## License
CC-BY-4.0 license


## Caution
- Spatial-COCO dataset differs from clip-filtered-dataset in the creation procedure. clip-filtered-dataset generates edit instructions and post-edit captions from the pre-edit captions, and uses the Stable Diffusion The clip-filtered-dataset generates edit instructions and post-edit captions from the pre-edit captions, and uses the Stable Diffusion model to generate images (pre-edit and post-edit images) corresponding to the pre-edit and post-edit captions, respectively.

- The InstructPix2Pix model follows a step-by-step procedure to create the post-edit image from the image and editing instructions provided in the COCO dataset, while the captions included in the Spatial-COCO dataset are created by the procedure of generating captions for the pre-edit and post-edit images respectively. The captions included in the Spatial-COCO dataset are created in the following steps.

- In the Spatial-COCO dataset, although we have tried to create captions of different lengths for the pre- and post-edited images, we have not found any differences in the captions that correspond to editing instructions at this time.

## Reference
[1] Rina Ishii, Hisashi Miyamori: Image editing model that faithfully follows spatial editing instructions (in Japanese), 17th Forum on Data Engineering and Information Management(DEIM2025), 9H-04, April 2025.
[https://pub-files.atlas.jp/fs/public/deim2025/ver_19/abstract/ja/9H-04.pdf](url)

[2] Rina Ishii, Hisashi Miyamori: Image editing model that faithfully follows spatial editing instructions (in Japanese), Japan Database Society Data-Driven Studies, Vol.4, Article 1, 2026
[https://dbsj.org/journal/data-driven_studies/dbsj_journal_d_vol_4_01/](url)

## How to cite
Please cite the following, if you use this dataset.
```
@inproceedings{Spatial-COCO,
  title={Image editing model that faithfully follows spatial editing instructions (in Japanese)},
  author={Rina Ishii, Hisashi Miyamori},
  booktitle={Database Society Data-Driven Studies},
  volume=4,
  number=1,
  year={2026}
}
```
