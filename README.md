# Ovarian Tumor Detection in Ultrasound with YOLOv8

**Maham Abbas** | mahamabbas463@gmail.com | https://www.linkedin.com/in/maham-abbas-257562200/ 
Biomedical Engineering (B.Sc.) | Full Stack Developer & Researcher | Healthcare | Machine Learning | Deep Learning | Mental Health Counselling 

Companion project: [breast-ultrasound-tumor-detection-yolov8](https://github.com/mahamabbas112002/breast_ultrasound_tumour_detection_yolov8-)

## Why I built this

Following on from my breast ultrasound detection project, this moves a step closer to reproductive-organ imaging — the domain most directly relevant to the PhD projects I'm applying for (AI/ultrasound education, and adolescent endometriosis detection from imaging). Ovarian ultrasound shares the same imaging modality, similar structure-localization challenge, and — notably — one of this dataset's eight tumor classes is the **chocolate cyst (endometrioma)**, a cyst directly caused by endometriosis. Detecting it here is a genuine, if early, step toward the imaging task those PhD projects focus on.

## Dataset

[MMOTU (Multi-Modality Ovarian Tumor Ultrasound) — OTU_2d subset](https://github.com/cv516Buaa/MMOTU_DS2Net) — 1,469 transvaginal ultrasound images from 294 patients, collected at the Department of Gynecology and Obstetrics, Beijing Shijitan Hospital, Capital Medical University. Eight tumor classes with pixel-level masks and expert-verified category labels.

Citation: Zhao Q, Lyu S, Bai W, Cai L, Liu B, Wu M, Sang X, Yang M, Chen L. *MMOTU: A Multi-Modality Ovarian Tumor Ultrasound Image Dataset for Unsupervised Cross-Domain Semantic Segmentation.* arXiv:2207.06799 (2022).

Binary lesion masks were converted to YOLO-format bounding boxes via contour detection; class labels came from the dataset's own `train_cls.txt`/`val_cls.txt` files. The dataset's official train/val split was used as-is (no test split exists in the released files — see Limitations).

## Method

- Model: YOLOv8n (Ultralytics), fine-tuned from COCO-pretrained weights
- Classes (8): chocolate cyst, serous cystadenoma, teratoma, theca cell tumor, simple cyst, normal ovary, mucinous cystadenoma, high-grade serous carcinoma
- Training: 80 epochs, image size 640, batch size 16, early stopping (patience=20)
- Hardware: Google Colab, Tesla T4 GPU

## Results

| Class | Images | AP@50 |
|---|---|---|
| Chocolate cyst (endometrioma) | 110 | 0.798 |
| Serous cystadenoma | 66 | 0.758 |
| Teratoma | 108 | 0.846 |
| Theca cell tumor | 31 | 0.671 |
| Simple cyst | 19 | 0.626 |
| Normal ovary | 87 | 0.725 |
| Mucinous cystadenoma | 33 | 0.660 |
| High-grade serous carcinoma | 15 | 0.395 |
| **Overall mAP@50** | 469 (val) | **0.685** |
| Overall mAP@50-95 | | 0.510 |

![Training curves](results.png)
![Confusion matrix](confusion_matrix.png)
![Normalized confusion matrix](confusion_matrix_normalized.png)
![Per-class AP](per_class_ap.png)

### Predictions on validation images
![Prediction grid](prediction_grid.png)

### Confidence distribution
![Confidence distribution](confidence_hist.png)

## What I noticed

Performance tracks training-set size closely — classes with 100+ images (teratoma, chocolate cyst) scored 0.80+ AP, while the rarest class, high-grade serous carcinoma (only 15 images), scored just 0.395. This is the expected effect of class imbalance in a small medical dataset rather than a modeling failure, but it's the clearest limitation of this run: a clinically important, aggressive malignant subtype is exactly the class with the least data and lowest performance, which is precisely the imbalance problem a real deployment would need to solve first, e.g. via class-weighted loss, targeted oversampling, or synthetic augmentation for the rare classes.

The chocolate cyst class — the one most relevant to endometriosis — performed strongly (0.798 AP@50), which is an encouraging early signal for the direction I want to pursue.

## Limitations & next steps

- This dataset covers ovarian tumors broadly, not endometriosis-specific pelvic imaging (e.g. deep infiltrating endometriosis, adhesions, non-cystic manifestations) — chocolate cysts are one endometriosis-related finding, not the full clinical picture.
- No held-out test split exists in the released MMOTU files; reported metrics use the official validation split, which was also used for early stopping — a genuinely held-out test set would give a less optimistic, more reliable estimate.
- Rare-class performance (high-grade serous, simple cyst) needs targeted handling before this approach could support any real screening/triage use.
- Next step: apply the same detection pipeline to endometriosis-specific ultrasound data, if accessible through the research group, and explore segmentation (not just bounding-box detection) since lesion boundaries matter clinically.

## Reproducing this

Full pipeline (Kaggle API dataset download → mask-to-YOLO conversion → training → evaluation → visualization) is in `otu2d_ovarian_ultrasound_yolov8.ipynb` — runs end-to-end on a free Google Colab GPU runtime.
