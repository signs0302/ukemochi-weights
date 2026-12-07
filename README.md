# Ukemochi model weights

Food detection weights for the Ukemochi server (YOLOv3, trained on UEC FOOD-100).

Ukemochi サーバーの食品検出用の重みです（YOLOv3、UEC FOOD-100 で学習）。

## Download / ダウンロード

The file is attached to the [latest release](https://github.com/signs0302/ukemochi-weights/releases/latest).

ファイルは[最新のリリース](https://github.com/signs0302/ukemochi-weights/releases/latest)に添付しています。

| File | Size | SHA-256 |
|---|---|---|
| `ukemochi_yolov3_uecfood100.pt` | 496,969,007 bytes | `a46bcd27e6e6a1a842978707a935b0b0e0b68099c73219bca16fa0316c251b55` |

The first-time setup of the Ukemochi server downloads this file and checks its size and hash.

Ukemochi サーバーの初回セットアップが、このファイルをダウンロードし、大きさとハッシュを確かめます。

## Terms of use / 利用条件

- These weights were trained on the UEC FOOD-100 dataset. UEC FOOD-100 is provided for research use only, so these weights may be used for research purposes only, and not for any other purpose, including commercial use.
- Do not redistribute the weights to third parties. Point others to this page instead.

- この重みは UEC FOOD-100 データセットで学習したものです。UEC FOOD-100 は研究目的での利用に限って提供されているため、この重みは研究目的に限って利用できます。商用を含む、研究目的以外の利用はできません。
- 重みを第三者に再配布しないでください。入手先としてこのページを案内してください。

The full terms are in [LICENSE](LICENSE).

利用条件の全文は [LICENSE](LICENSE) にあります。

## Credits / クレジット

```text
Ukemochi
Copyright (C) 2020 中野萌士，堀田大地
Copyright (C) 2020 Kizashi Nakano, Daichi Horita
```

This product was supported by the 2019 MITOU IT Human Resources Discovery and Development Program (未踏IT人材発掘・育成事業). See https://signs0302.github.io/ukemochi/ for details.

このプロダクトは2019年度未踏IT人材発掘・育成事業の支援を受けています。

## Citation / 引用のお願い

If you use these weights in research, please cite the Ukemochi paper.

研究でこの重みを使った場合は、Ukemochi の論文を引用してください。

Kizashi Nakano, Daichi Horita, Naoya Isoyama, Hideaki Uchiyama, Kiyoshi Kiyokawa. "Ukemochi: A video see-through food overlay system for eating experience in the metaverse." Proc. CHI EA, pp. 1-8, 2022. doi:10.1145/3491101.3519779

```bibtex
@inproceedings{nakano2022ukemochi,
  author    = {Nakano, Kizashi and Horita, Daichi and Isoyama, Naoya and Uchiyama, Hideaki and Kiyokawa, Kiyoshi},
  title     = {Ukemochi: A video see-through food overlay system for eating experience in the metaverse},
  booktitle = {Proc. CHI EA},
  pages     = {1--8},
  year      = {2022},
  doi       = {10.1145/3491101.3519779}
}
```

## Works used / 使っている研究

The weights were trained on the UECFOOD100 dataset proposed by Matsuda et al.

```bibtex
@InProceedings{matsuda12,
 author="Matsuda, Y. and Hoashi, H. and Yanai, K.",
 title="Recognition of Multiple-Food Images by Detecting Candidate Regions",
 booktitle="Proc. of IEEE International Conference on Multimedia and Expo (ICME)",
 year="2012",
}
```

The model is YOLOv3. The network definition used for training and inference comes from Ultralytics YOLOv3 (GPL-3.0).

```bibtex
@article{yolov3,
  title={YOLOv3: An Incremental Improvement},
  author={Redmon, Joseph and Farhadi, Ali},
  journal = {arXiv},
  year={2018},
}
```
