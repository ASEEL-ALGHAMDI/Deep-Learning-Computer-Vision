# Eagle Eye | PCB defect detection

[Open the notebook in Google Colab](https://colab.research.google.com/github/ASEEL-ALGHAMDI/Deep-Learning-Computer-Vision/blob/main/Eagle_Eye_PCB.ipynb)

Does inspecting a circuit board in smaller regions help a detector find tiny defects? This project compares full-image inference with two overlapping tile grids using the same YOLOv8n weights. It was developed for the *Computer Vision for Developers* course at [SDAIA Academy](https://github.com/SDAIAAcademy).

## Data and training

The [PCB Defects dataset](https://www.kaggle.com/datasets/akhatova/pcb-defects) contains 693 original images with six annotated defect classes. Rotated copies were excluded. Images were grouped by board design before splitting: 420 images for training, 180 for validation and 93 for testing. The detector was fine-tuned for 20 epochs at an input size of 640 pixels, using full views and defect-centered crops.

## Test results

| Inference setting | Confidence | mAP50 | Precision | Recall |
| --- | ---: | ---: | ---: | ---: |
| Full image | 0.25 | 27.0% | 42.7% | 21.3% |
| 2 × 2 tiles | 0.25 | 56.0% | 37.6% | 65.9% |
| 3 × 3 tiles | 0.35 | 64.5% | 35.0% | 67.4% |

The 3 × 3 setting achieved the highest mAP50 and recall on the held-out test boards. The 2 × 2 setting provided a better precision–recall balance at the reported thresholds. Grid size and confidence were selected on the validation images. mAP50 uses confidence-ranked predictions and an IoU threshold of 0.50. Test results cover two board designs with simulated defects.

## Run the notebook

1. Open the Colab link above. The saved figures and tables are available immediately.
2. Choose **Runtime → Change runtime type → GPU**, then **Run all**. The notebook downloads the public dataset through KaggleHub. Allow about 2 GB for the archive and additional space for extraction.
3. A fresh Colab session trains the model. To evaluate the published weights instead, place [best.pt](saved_run/weights/best.pt) and [results.csv](saved_run/results.csv) under `saved_run/weights/` and `saved_run/`, respectively, in the runtime working directory. Cloning the repository preserves this layout.

The notebook includes labeled examples, training curves, a side-by-side comparison of inspection methods and a class-level evaluation. The model is intended for coursework; deployment would require independent production images, including defect-free boards.
