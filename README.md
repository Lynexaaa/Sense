# SenseMate: YOLOv4-tiny object detection

Object detection with deep learning: YOLOv4-tiny (Darknet), transfer learning, custom dataset from Roboflow. Author: Yomna.

## Run it in Google Colab
1. Upload `Yomna_YOLOv4_Training_SenseMate.ipynb` to [Colab](https://colab.research.google.com).
2. *Runtime → Change runtime type → T4 GPU*.
3. Add a secret named `ROBOFLOW_API_KEY` and allow the notebook to read it.
4. *Runtime → Run all*, and approve Google Drive access.

To use a ZIP instead of Roboflow, unzip a Darknet-format export and set `DATASET_DIR` to that folder.

## What the notebook does
Builds Darknet (pinned commit, cuDNN off), downloads and checks the data, writes the config from the real class count, trains with resume support, plots loss and mAP, evaluates on validation and test, shows predictions and exports the model.

## Results
Fill in from `results.json` after your run.

| Split | mAP@0.50 |
|---|---|
| Validation | |
| Test | |

## Limitations
- Images from the same video can look nearly identical across splits. The notebook only removes training images that share an exact source name with validation or test, so scores may still be optimistic.
- Classes with no training boxes are removed. Classes with few examples will be unreliable.
- No baseline or detailed error analysis was done.

## Credits
[Darknet by AlexeyAB](https://github.com/AlexeyAB/darknet). The original notebook was adapted from a Roboflow YOLOv4-tiny tutorial.
