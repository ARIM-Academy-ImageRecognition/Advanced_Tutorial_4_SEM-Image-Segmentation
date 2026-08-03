# Advanced Tutorial 11: SEM Image Segmentation

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ARIM-ACADEMY-2026/Advanced_Tutorial_11_SEM-Image-Segmentation/blob/main/1_segmentation.ipynb)

決定木系機械学習アルゴリズム（決定木・ランダムフォレスト・XGBoost・LightGBM）を用いて、グラフェンの光学顕微鏡（OM）画像から単層グラフェン領域を画素単位で自動検出するチュートリアル教材です。

以下の論文の手法を、著者らが公開している実データで再現しています。

> Woon Hyung Cho, Jiseon Shin, Young Duck Kim, George J Jung,
> "Pixel-wise classification in graphene-detection with tree-based machine learning algorithms",
> *Machine Learning: Science and Technology* **3** 045029 (2022).
> DOI: [10.1088/2632-2153/aca744](https://doi.org/10.1088/2632-2153/aca744)（Open Access, CC BY 4.0）
> 公式リポジトリ: [gjung-group/Graphene_segmentation](https://github.com/gjung-group/Graphene_segmentation)

## 対象読者

ARIMデータポータル会員の研究者・技術者を想定しています。Pythonの基礎文法は理解しているが、pandas・scikit-learn・XGBoost・LightGBMには初めて触れる方、機械学習・統計学の予備知識がない方でも読み進められる構成です。

## 学べる内容

1. 画像から画素単位で特徴量（HSV色空間・エッジ検出・ガウシアン平滑化）を抽出する方法
2. 決定木・ランダムフォレスト・XGBoost・LightGBMの4種類の決定木系分類アルゴリズムの違い
3. 5分割層化交差検証によるモデル評価（Accuracy・Precision・Recall・F1・AUC・IOU）
4. 複数分類器の確率的な融合（アンサンブル）による性能改善
5. marching squares法による後処理で誤検出を減らす方法
6. 画素単位の分割評価と画像単位の分割評価（GroupKFold）の違いと、汎化性能評価における注意点

## 実行方法

### Google Colabで実行する（推奨）

上部の **Open In Colab** バッジをクリックすると、ブラウザだけで環境構築なしに実行できます。ノートブック内のセットアップセルの指示に従って、リポジトリ内の`Mono/`・`Mask/`データフォルダをColab環境に配置（`git clone`または手動アップロード）してから実行してください。

### ローカル環境で実行する

```bash
git clone https://github.com/ARIM-ACADEMY-2026/Advanced_Tutorial_11_SEM-Image-Segmentation.git
cd Advanced_Tutorial_11_SEM-Image-Segmentation
pip install opencv-python scikit-learn scikit-image scipy pandas matplotlib xgboost lightgbm
jupyter notebook code/segmentation.ipynb
```

- **Python**: 3.10以降を推奨
- **GPU**: 不要（決定木系アルゴリズムはCPUのみで実用的な速度で動作します）

## リポジトリ構成

```
.
├── README.md
├── papers/
│   └── Cho_2022_Mach._Learn.__Sci._Technol._3_045029.pdf   # 底本論文
└── code/
    ├── segmentation.ipynb   # 本チュートリアル本体
    ├── Mono/
    │   ├── train/           # 学習用OM画像 5枚（2〜6.jpg）
    │   └── test/            # 評価用OM画像 1枚（1.jpg、学習に未使用）
    ├── Mask/                # 正解ラベル（単層グラフェン領域の二値マスク、*_Mono.ome.tiff）
    └── output/              # ノートブック実行時に生成される図（fig01〜fig06等）
```

## ライセンス

底本論文はCC BY 4.0で公開されています。本チュートリアルが使用する画像データ（`Mono/`・`Mask/`）は、論文著者らが公開しているサンプルデータです。
