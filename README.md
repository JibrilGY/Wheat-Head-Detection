# Wheat Head Detection with YOLO11n

This deep learning course project detects and counts wheat heads in field images using YOLO11n. The project notebook covers dataset exploration, annotated image examples, model training, and evaluation on a held-out test set.

## Dataset

The project uses the **Global Wheat Head Detection 2021** dataset. Each bounding box represents one wheat head.

| Split | Images |
| --- | ---: |
| Training | 3,655 |
| Validation | 1,476 |
| Test | 1,381 |
| **Total** | **6,512** |

## Test Results

| Metric | Result |
| --- | ---: |
| Precision | 0.7159 |
| Recall | 0.5631 |
| mAP@50 | 0.6035 |
| mAP@50–95 | 0.2612 |
| Mean absolute counting error | 9.68 heads per image |
| Mean signed counting error | −5.87 heads per image |

At a confidence threshold of 0.25, the model undercounted by an average of 5.87 wheat heads per image. The notebook includes training curves, a confusion matrix, and a scatter plot comparing predicted and reference counts.

## Notebook

Open the [project notebook](global_wheat_head_detection.ipynb) to view the code and saved outputs. To rerun it in Google Colab, mount Google Drive and place the dataset under `MyDrive/Projeler/object-detection/dataset/gwhd_2021`, or update the dataset path in the first code cell.
