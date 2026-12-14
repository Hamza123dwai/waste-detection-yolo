# Street Waste Monitoring with YOLO11

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square) ![YOLO11](https://img.shields.io/badge/YOLO11-00FFFF?style=flat-square) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square)

> نظام مراقبة الشوارع: كشف النفايات المرمية وتصنيف حاويات القمامة (نظيفة / ممتلئة) باستخدام YOLO11.

A computer-vision system for smart-city street monitoring with two models:

1. **Litter detection:** finds and classifies litter in street images (object detection).
2. **Container status:** classifies garbage containers as **clean** or **dirty/overflowing** (image classification).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Hamza123dwai/waste-detection-yolo/blob/main/notebooks/01_litter_detection_yolo11_taco.ipynb)

## Results

| Task | Dataset | Model | Metric |
|---|---|---|---|
| Container clean/dirty | CDCM, Montevideo (1,195 test images) | YOLO11n-cls | **Top-1 accuracy 0.913** |
| Litter detection (6 classes) | TACO | YOLO11n (960 px) | mAP50 0.236 (plastic 0.41, metal 0.31, paper 0.33) |

## Engineering steps

- **Label taxonomy redesign:** TACO's 60 fine-grained COCO categories were mapped to 6 practical classes: `plastic, paper_cardboard, glass, metal, cigarette, other_litter`. The new COCO annotations were rebuilt and converted to YOLO format.
- Analysed the class distribution and ran several training runs (for example `v2` and `v5_clean`) at 960 px input with cleaned labels.
- For CDCM, the dataset metadata (image sources, versions) was inspected before building the classification splits.

TACO detection is a hard benchmark (small objects, about 1.5K images), so the results are a baseline. Next steps include larger YOLO variants, tiling for small objects, and more data.

## Repository structure

```text
notebooks/
├── 01_litter_detection_yolo11_taco.ipynb
└── 02_container_clean_dirty_classification.ipynb
```

## Data

- [TACO trash dataset](https://www.kaggle.com/datasets/kneroma/tacotrashdataset)
- [Clean/Dirty Containers in Montevideo](https://www.kaggle.com/datasets/rodrigolaguna/clean-dirty-containers-in-montevideo)

Both are downloaded with the Kaggle API. Upload your own `kaggle.json` when prompted and never commit it.

## How to run

The notebooks were developed on **Google Colab** (GPU runtime recommended).

1. Open a notebook with the Colab badge above, or clone the repo:
   ```bash
   git clone https://github.com/Hamza123dwai/waste-detection-yolo.git
   cd waste-detection-yolo
   pip install -r requirements.txt
   ```
2. In Colab choose **Runtime → Change runtime type → GPU**.
3. Update the Google Drive paths at the top of each notebook (`/content/drive/MyDrive/...`) to where you keep the data.
4. Run the cells from top to bottom.

> Datasets and trained weights are not stored in this repository because of their size. Each notebook downloads or loads them as described in the **Data** section.
